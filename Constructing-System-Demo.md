# Overview

1. Package Management
- Install apache onto load balancer
- Install php on webservers and load balancer

2. Configure Infrastructure
- upload index.php app file
- configure php.ini on webserver
- configure Load Balancer to point to each webserver

3. Service Handlers
- restart services when changes are detected in configs


# Create Playbook to Update All Inventory Items

Create new file: yum-update.yml

    # yum-update.yml
    
    ---
      - hosts: webservers:loadbalancers
        become: true
        tasks:
          - name: Updating yum packages
            yum: name=* state=latest


_If you don't specify `become: true`, it will not run as root and fail. When a playbook fails, a retry file is created. You can figure your ansible.cfg file to not save retry files by adding `retry_files_enabled = False`_

Run the playbook `ansible-playbook playbooks/yum-update.yml`


# Create Playbook to Install Services

    # install-services.yml
    
    ---
      - hosts: loadbalancers
        become: true
        tasks:
          - name: Installing apache
            yum: name=httpd state=present
          - name: Ensure apache starts
            service: name=httpd state=started enabled=yes
    
      - hosts: webservers
        become: true
        tasks:
          - name: Installing services
            yum:
              name: 
                - httpd
                - php
              state: present
          - name: Ensure apache starts
            service: name=httpd state=started enabled=yes

# Create index.php file

For the configuration portion, we can upload a simple index.php file and apache will serve it up because of how apache and php work together. It is possible to use `<?` instead of `<?php` but PHP documentation does not encourage this. If you really want to allow PHP compiler to recognize short opening tags, then set the /etc/php.ini file to reflect short_open_tag=On.  

    <?php
     echo "<h1>Hello, World! This is my Ansible page.</h1>";
    ?>


# Create a Playbook to Set Up Our App

Because we like DevOps, We use this playbook to keep us from manually copying index.php using ftp from our local system onto our webservers. Without `become: true` we will not have sufficient permissions to access html directories on the webservers. If it works, then we should be able to navigate to any of our webservers and see hello world displayed. Open a browser and paste in the IP of our webservers. 

    # setup-app.yml
    
    ---
      - hosts: webservers
        become: true
        tasks:
          - name: Upload application file
            copy:
              src: ../index.php
              dest: /var/www/html
              mode: 0755
          
          - name: Configure php.ini file
            lineinfile:
              path: /etc/php.ini
              regexp: ^short_open_tag
              line: 'short_open_tag=On'
    
          - name: restart apache
            service: name=httpd state=restarted

# Configure Load Balancer

You can either configure a static or dynamic file. Static would be that you manually add load balancer members to the load balancer config file each time a new node is added to the inventory file. Dynamic would have the load balancer config file loop through the inventory file and have new nodes automatically added as members. We will do this with the `lb-config.j2` file. 

    ...
    <Proxy>
        BalancerMember http://<IP_ADDRESS>
        BalancerMember http://<IP_ADDRESS>
        ...
        BalancerMember http://<IP_ADDRESS>
    <Proxy>
    ...

    VS
    
    ProxyRequests off
    <Proxy balancer://webcluster >
      {% for hosts in groups['webservers'] %}
        BalancerMember http://{{hostvars[hosts]['ansible_host']}}
      {% endfor %}
        ProxySet lbmethod=byrequests
    </Proxy>
    
    # Optional
    <Location /balancer-manager>
      SetHandler balancer-manager
    </Location>
    
    ProxyPass /balancer-manager !
    ProxyPass / balancer://webcluster/

Create a playbook to setup the load balancer

    # setup-lb.yml
    
    --- 
      - hosts: loadbalancers
        become: true 
        tasks:
          - name: Creating template
            template:
              src: ../config/lb-config.j2
              dest: /etc/httpd/conf.d/lb.conf
              owner: bin
              group: wheel
              mode: 064
    
          - name: restart apache
            service: name=httpd state=restarted 

Open a browser and input the load balancer IP address. It should redirect to one of the webservers and display the hello world page. To see more info on how the lb is configured, tack on /balancer-manager to the end of the url


# Configure Service Handlers

If you only want services started ONLY if changes were made to the config, then handlers need to be configured. Handlers are defined at the same level as tasks. You need a notify tag and then a matching name for the handler. Handlers are an important part of Ansible and should be used throughout playbooks. 

    ...
        notify: restart apache

    handlers:
      - name: restart apache
        service: name=httpd state=restarted


# Create check-status.yml Playbook

These types of playbooks are helpful if you want to check if the services you think should be running are actually running. 

    # check-status.yml
    ---
      - hosts: webservers:loadbalancers
        become: true
        tasks: 
          - name: Check status of apache
            command: service httpd status

To test this playbook, you can run the following command to take down apache:

`ansible -m service -a "name=httpd state=stopped" --become loadbalancers`

`ansible-playbook playbooks/check-status.yml`

`ansible -m service -a "name=httpd state=started" --become loadbalancers`

`ansible-playbook playbooks/check-status.yml`



# Congregate Playbooks

Create a playbook to run all playbooks in sequential order. That way, we can just run one thing on a new system. 

    # all-playbooks.yml
    ---
      - import_playbook: yum-update.yml
      - import_playbook: install-services.yml
      - import_playbook: setup-app.yml
      - import_playbook: setup-lb.yml
      - import_playbook: check-status.yml

`ansible-playbook playbooks/all-playbooks.yml`


### Documentation

https://github.com/ACloudGuru-Resources/Course_Introduction_to_Ansible/tree/master/04_03_Introduction_To_Ansible

https://www.php.net/manual/en/language.basic-syntax.phptags.php

https://jinja.palletsprojects.com/en/3.1.x/

https://docs.ansible.com/ansible/latest/user_guide/playbooks_handlers.html

https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_conditionals.html

https://docs.ansible.com/ansible/latest/collections/ansible/builtin/import_playbook_module.html
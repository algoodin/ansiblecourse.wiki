https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html

Playbook are a way to congregate ordered processes and manage configuration needed to build out a remote system. They make configuration management easy because we can deploy to multiple machines at once in a consistent manner. Tasks within playbooks can be run synchronously and asynchronously. Playbooks can be run multiple times without affecting previous runs, AKA idempotent. 

Group plays according to configuration usage and ensure they are in a logically defined order. 

Turn a task `ansible -m ping all` into a playbook like this

    # ping.yml
    ---
      - hosts: all
        tasks:
        - name: Pinging all servers
          action: ping

Run the playbook like this

`ansible-playbook playbooks/ping.yml`

Check out the other simple playbooks in the playbooks/ directory

The first thing that the ansible-playbook command does is determine where it will run the playbook, in this case it is all nodes in our inventory

The second thing it does is what's called 'gathering facts' which is just it logging into each node and gathering information about them. 

The third thing it does is run the ping task on the nodes specified. 

When running playbooks, we do not care as much about the full output, but instead whether is was successful or not in a simple recap. 


# Constructing a System Using Playbooks

1. Package Management
2. Configure Infrastructure
3. Service Handlers

## Package Management

What packages will our system need? For example, we may want to install apache onto our load balancers and webservers and then PHP onto our webservers. Ansible has a built in module for yum that we can use to install these packages. You can set state to different variables besides latest, like present, install, absent, or removed. Refer to Ansible documentation on modules for more info on this. Yum is not the only package manager we can use in Ansible. For example, we can use apt if our servers are Ubuntu. 

    ---
      - hosts: loadbalancers
        tasks:
        - name: Install apache
          yum: name=httpd state=latest

## Configure Infrastructure

After packages are installed, now we determine how we want our system configured. Like, which configuration files need to be changed or uploaded. Do we need to download anything from source control or set environment properties? 

    ---
      - hosts: loadbalancers
        tasks:
        - name: Copy config file
          copy: src=./config.cfg dest=/etc/config.cfg
      - hosts: webservers
        tasks:
        - name: Synchronize folders
          synchronize: src=./app dest=/var/www/html/app

## Service Handlers

After configs are made, you may need to start, stop, or restart the system. 

    ---
      - hosts: loadbalancers
        tasks:
        - name: Configure port number
          lineinfile: path=/etc/config.cfg regexp='^port' line='port=80'
          notify: Restart apache

        handlers:
        - name: Restart apache
          service: name=httpd status=restarted


# --check

Use check mode to detect changes that will happen when you run a playbook without actually making any changes to your system

AKA 'dry run'


# Error Handling

Change default behavior of Ansible when certain events happen that may or may not need to report as a failure or changed status. Like, if I know that a non-zero exit code or a change status will be returned but is okay, we can tell Ansible not to report it as a failure. 

    # check-status.yml
    ---
      - hosts: webservers:loadbalancers
        become: true
        tasks:
        - name: Check status of apache
          command: service httpd status
          args:
            warn: no
          changed_when: false
    
        - name: This will not fail
          command: /bin/false
          ignore_errors: yes

# --tags and --skip-tags

Assigning tags to specific tasks in playbooks allows you to only call certain tasks in a very long playbook instead of all the tasks. Add tags to any tasks and reuse if needed.

    tasks: 
      - name: Upload application file
        copy:
          src: ../index.php
          dest: "{{ path_to_app }}"
        tags: upload

`ansible-playbook setup-app.yml --tags <name of tag>`



# Ansible Vault

It's a way to keep sensitive information in encrypted files, rather than plain text, in your playbooks.

`ansible-vault` commands encrypts just about any file. But most of the time, it will be a variable file. They can be shared through source control.


Create encrypted data file

`ansible-vault create secret-variables.yml`


It's going to ask to input password by opening vim

type `secret_password: "supersecretpassword123"`

To change the password, use `ansible-vault edit /vars/secret-variables.yml`


Prompt for password

`ansible-playbook setup-app.yml --ask-vault-pass`



# vars_prompt

Prompt user for certain input

Run certain tasks with conditional logic or to ask for sensitive data

    vars_prompt:
      - name: "upload_var"
        prompt: "Upload index.php file?"
      - name: "create_var"
        prompt: "Create info.php page?"
    
    tasks:
      - name: Upload application file
        copy:
          src: ../index.php
          dest: "{{ path_to_app }}"
          mode: 0755
        when: upload_var == 'yes'
        tags: upload
    
      - name: Create simple info page
        copy:
          dest: "{{ path_to_app }}/info.php"
          content: "<h1> Info about our webserver {{ ansible_hostname }}.
        when: create_var == 'yes'
        tags: create



        
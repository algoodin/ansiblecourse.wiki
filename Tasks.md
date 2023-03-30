https://docs.ansible.com/ansible/2.9/modules/modules_by_category.html

https://docs.ansible.com/ansible/latest/cli/ansible.html

Ansible tasks are a way to run adhoc commands against our inventory in a one-line single executable. Tasks are the basic building blocks of Ansible's execution and configuration. 

Commands consist of the Ansible command > module flag > module name > inventory

`ansible -m ping all`

Running this command would be the equivalent of SSH'ing into each server and running the ping command on that server's shell. Ansible returns the results of the command from each node in sequential order of the inventory list. 

However, the ansible.cfg file will need to be updated for the above command to work. 

Add the following code to the ansible.cfg file:

    remote_user = ec2-user
    private_key_file = ~/.ssh/ansible-course-kp.pem
    host_key_checking = false


try this command now

`ansible -m shell -a "uname" webservers:loadbalancers`


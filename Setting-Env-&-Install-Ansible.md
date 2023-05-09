# Setup Environment

On a Mac or Linux machine, Setup three EC2 instances with basic linux AMIs

Create keypair that we'll use to SSH into our servers. Name it ansible-course-kp and download it. 

`mv ~/Downloads/ansible-course-kp.pem ~/.ssh/`

`chmod 400 ~/.ssh/ansible-course-kp.pem`

In CloudFormation, create new stack with template 'ansible-cf-template.yaml'

Name it 'AnsibleCourseStack'
Give it keypair created earlier

Make sure you stop the servers/elastic IPs or delete the stack each time


# Install Ansible

https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html#installing-the-control-machine

`sudo easy_install pip`

`sudo pip install ansible`

`ansible --version`


# Test Connectivity

https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html

`ssh -i ~/.ssh/ansible-course-kp.pem ec2-user@<EC2_ip-addr>`


# Alternate instructions for Debian

Setup SSH

    sudo apt-get install openssh-server
    ssh-keygen
    ssh-copy-id <hostname>
    ssh <nodeName>

Install Ansible

    sudo apt-add-repository ppa:ansible/ansible
    sudo apt-get update
    sudo apt-get install ansible
    ansible -version


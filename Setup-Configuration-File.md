https://docs.ansible.com/ansible/latest/reference_appendices/config.html#ansible-configuration-settings

https://docs.ansible.com/ansible/latest/inventory_guide/intro_patterns.html

    # ansible.cfg
    
    [defaults]
    inventory = ./hosts-dev
    remote_user = ec2-user
    private_key_file = ~/.ssh/ansible-course-kp.pem
    host_key_checking = false


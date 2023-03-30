## Variables from gathering facts step

The first way that Ansible provides us variables is through the metadata that we retrieved through the TASK [Gathering Facts] dictionary. During this step, Ansible creates a variable for us called ansible_facts. This variable holds all kinds of information and metadata about the host we're interacting with.

Use the setup module to see all the facts gathered during this step. Scroll up to "ansible_facts" section. 

`ansible -m setup app1`

To inject variables throughout our playbooks, we use Jinja2 templating to evaluate these expressions.

`{{ ansible_hostname }}`


## Local variables

Another way that we can create variables is to create local variables at the top of our our playbooks like in traditional programming languages. We can do this by using the vars keyword and creating key value pairs that evaluate to a dictionary or a map of variables. This is nice to have when we just want to create variables at a playbook level.

So not only are we able to create variables at a playbook level, but we can also create variables in a completely separate file and then import that file into our playbook. This allows you to create files that only hold variables and then import those into your playbook. That way it's not cluttering up your playbook.

    vars:
      path_to_app: "/var/www/html"
      another_variable: "something else"
    
    tasks:
      - name: Add webserver info
        copy:
          dest: "{{ path_to_app }}/info.php"
          content: "<h1>Hello, Wodl!</h1>


## Register variables from tasks

Another way that Ansible allows us to create variables within our playbooks is to register variables from tasks that run to get information about its execution. So for instance, if we run some task and the information returned from that task is important to us, we can register it as a variable and then later use it throughout our playbooks. This gives us the ability to create variables from any info return, from a task execution, or some command ran within Ansible playbooks. 
Once we've created these registered variables, we can then call them in subsequent task or have it evaluate some logic. And one of the last things I want to discuss is that we can use the debug module anytime to see variables or just debug our playbooks. This is a really important module to use when writing playbooks, because it allows you to debug your playbooks and actually see output or standard output from tasks that are ran or variables that are set. It'll give you a better idea of what's actually going on within your playbooks and give you the ability to debug your playbooks accordingly.

    vars:
      path_to_app: "/var/www/html"
    
    tasks:
      - name: See directory contents
        command: ls -la {{ path_to_app }}
        register: dir_contents
    
    - name: Debug directory contents
      debug:
        msg: "{{ dir_contents }}"

## Other methods

Ansible provides many ways to include variables throughout your playbooks,
including values passed in through the command line,
you can include variables in your inventory file, you can set up external files,
and a few other ways to include variables in your playbooks.


## Debug Module

It allows us to print out values when running our playbooks, so we're able to see additional information about our playbooks running, and also for general debugging purposes.


### Documentation

[Using Variables](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_variables.html)

[Registering Variables](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_variables.html#registering-variables)

[Debug Module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/debug_module.html)




https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html

Playbook are a way to congregate ordered processes and manage configuration needed to build out a remote system. They make configuration management easy because we can deploy to multiple machines at once in a consistent manner. Tasks within playbooks can be run synchronously and asynchronously. 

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

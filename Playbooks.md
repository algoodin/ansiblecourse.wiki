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

`ansible-playbook ping.yml`


It's a way to keep sensitive information in encrypted files, rather than plain text, in your playbooks.

`ansible-vault` commands encrypts just about any file. But most of the time, it will be a variable file. They can be shared through source control. 


Create encrypted data file

`ansible-vault create secret-variables.yml`

It's going to ask to input password by opening vim

type `secret_password: "supersecretpassword123"`

To change the password, use `ansible-vault edit /vars/secret-variables.yml`



Prompt for password

`ansible-playbook setup-app.yml --ask-vault-pass`



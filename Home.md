`*   python --version`
`*   apt-get update`
`*   apt install python-pip`
`*   pip install --upgrade pip`
`*   curl -O https://releases.hashicorp.com/terraform/0.11.2/terraform_0.11.2_linux_amd64.zip`
`*   ls`
`*   mkdir /bin/terraform`
`*   unzip  terraform_0.11.2_linux_amd64.zip -d /bin/terraform/`
`*   ls /bin/terraform/`
`*   export PATH=$PATH:/bin/terraform`
`*   terraform --version`
`*   pip install awscli --upgrade`
`*   asw --version`
`*   aws --version`
`*   apt-get update`
`*   apt-get install software-properties-common `
`*   apt-add-repository ppa:ansible/ansible`
`*   apt-get update`
`*   apt-get install ansible`
`*   ansible --version`
`*   ssh-keygen `
`*   ssh-add ~/.ssh/gb_test_id_rsa`
`*   ssh-add -l`
`*   vim /etc/ansible/ansible.cfg `
`*   mkdir terransible`
`*   cd terransible/`
`*   history`
`*   exit`
`*   ssh-agent bash`
`*   ssh linuxacademy@34.205.8.205`
`*   clear`
`*   cd terransible/`
`*   ls`
`*   touch main.tf terraform.tfvars variables.tf`
`*   ls`
`*   ll`
`*   touch userdata aws_hosts wordpress.yml s3update.yml`
`*   ls`
`*   ll`
`*   vim main.tf `
`*   vim variables.tf `
`*   vim terraform.tfvars `
`*   terraform init`
`*   terraform plan`
`*   vim main.tf `
`*   terraform plan`
`*   terraform fmt --diff`
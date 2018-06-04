    2  python --version
    3  apt-get update
    4  apt install python-pip
    5  pip install --upgrade pip
    6  curl -O https://releases.hashicorp.com/terraform/0.11.2/terraform_0.11.2_linux_amd64.zip
    7  ls
    8  mkdir /bin/terraform
    9  unzip  terraform_0.11.2_linux_amd64.zip -d /bin/terraform/
   10  ls /bin/terraform/
   11  export PATH=$PATH:/bin/terraform
   12  terraform --version
   13  pip install awscli --upgrade
   14  asw --version
   15  aws --version
   16  apt-get update
   17  apt-get install software-properties-common 
   18  apt-add-repository ppa:ansible/ansible
   19  apt-get update
   20  apt-get install ansible
   21  ansible --version
   22  ssh-keygen 
   23  ssh-add ~/.ssh/gb_test_id_rsa
   24  ssh-add -l
   25  vim /etc/ansible/ansible.cfg 
   26  mkdir terransible
   27  cd terransible/
   28  history
   29  exit
   30  ssh-agent bash
   31  ssh linuxacademy@34.205.8.205
   32  clear
   33  cd terransible/
   34  ls
   35  touch main.tf terraform.tfvars variables.tf
   36  ls
   37  l
   38  ll
   39  touch userdata aws_hosts wordpress.yml s3update.yml
   40  ls
   41  ll
   42  vim main.tf 
   43  vim variables.tf 
   44  vim terraform.tfvars 
   45  terraform init
   46  terraform plan
   47  vim main.tf 
   48  terraform plan
   49  terraform fmt --diff
This guide provides step-by-step instructions for setting up the necessary infrastructure for the Shopping App project. It covers the installation of essential tools, provisioning AWS resources using Terraform, and configuring the environment with Ansible.

# Prerequisites
* A Unix-based operating system (Linux or macOS) or Windows Subsystem for Linux (WSL).
* Access to the AWS account with permissions to create resources.
* SSH access to the EC2 instances.
* Git installed on your local machine.
## Step 1: Install Required Tools

**1.1 Install Ansible**

Ansible is used for configuration management and automation.

```
# Navigate to the utils directory
cd aws-setup/utils
# Run the installation script
bash install-ansible.sh
```

**1.2 Install AWS CLI V2**

AWS CLI is used to interact with AWS services.

```
# Run the installation script
bash install-aws-cli-v2.sh
```

**1.3 Install Terraform**

Terraform is used to define and provision AWS infrastructure.

```
# Run the installation script
bash install-terraform.sh
```

## Step 2: Provision AWS Infrastructure

**2.1 Configure AWS Credentials**

Ensure your AWS credentials are configured. You can do this by running: `aws configure`

Enter your AWS Access Key, Secret Key, region, and output format when prompted.

**2.2 Initialize and Apply Terraform Configuration**

Navigate to the `aws-setup` directory and run the following commands:

```
# Initialize Terraform
terraform init
# Apply the Terraform configuration
terraform apply
```

Review the plan and type yes to confirm the creation of resources. This will set up the VPC, subnet, internet gateway, route table, security group, key pair, and EC2 instance.

## Step 3: Configure EC2 Instances with Ansible

**3.1 Update Ansible Inventory**

Ensure the hosts.ini file in the ansible/inventories directory contains the correct IP address of the EC2 instance:

```
[web]
<EC2_INSTANCE_IP> ansible_user=ec2-user ansible_ssh_private_key_file=aws-setup/key-pair/shopping-app-key-pair.pem ansible_python_interpreter=/usr/bin/python3 ansible_ssh_common_args='-o ForwardAgent=yes'
```

**3.2 Run Ansible Playbook**

Navigate to the `ansible` directory and run the playbook: `ansible-playbook -i inventories/hosts.ini site.yml`

This will configure the EC2 instance by setting up Git SSH, installing NVM and Node.js, and cloning the Git repository.

## Summary

By following these steps, you will have a fully provisioned and configured infrastructure for the Shopping App project. The process automates the setup of AWS resources and the configuration of the application environment, making it easy to replicate and manage.

For any issues or further customization, refer to the respective script and configuration files in the `aws-setup` directory.
The [cassandra-image](https://github.com/cloudurable/cassandra-image) project has been using Vagrant and Ansible to setup a Cassandra Cluster for local testing.

[Packer](https://www.packer.io/) is used to creating machine and container images for multiple platforms from a single source configuration. We use Packer to create AWS EC2 AMIs (images) and docker images. Packer like Vagrant is from [HashiCorp](https://www.hashicorp.com/). [Packer can use Ansible playbooks](https://www.packer.io/docs/provisioners/ansible-local.html). 


#### packer-ec2.json
```javascript
{
  "variables": {
    "aws_access_key": "",
    "aws_secret_key": "",
    "aws_region": "us-west-2",
    "aws_ami_image": "ami-d2c924b2",
    "aws_instance_type": "m4.large",
    "image_version" : "0.2.2"
  },
  "builders": [
    {
      "type": "amazon-ebs",
      "access_key": "{{user `aws_access_key`}}",
      "secret_key": "{{user `aws_secret_key`}}",
      "region": "{{user `aws_region`}}",
      "source_ami": "{{user `aws_ami_image`}}",
      "instance_type": "{{user `aws_instance_type`}}",
      "ssh_username": "centos",
      "ami_name": "cloudurable-cassandra-{{user `image_version`}}",
      "tags": {
        "Name": "cloudurable-cassandra-{{user `image_version`}}",
        "OS_Version": "LinuxCentOs7",
        "Release": "7",
        "Description": "CentOS 7 image for Cloudurable Cassandra image"
      },
      "user_data_file": "config/user-data.sh"
    }
  ],
  "provisioners": [
    {
      "type": "file",
      "source": "scripts",
      "destination": "/home/centos/"
    },
    {
      "type": "file",
      "source": "resources",
      "destination": "/home/centos/"
    },
    {
      "type": "shell",
      "scripts": [
        "scripts/000-ec2-provision.sh"
      ]
    },
    {
      "type": "ansible-local",
      "playbook_file": "playbooks/ssh-addkey.yml"
    }
  ]
}
```

Notice that we are using a [packer `amazon-ebs` builder](https://www.packer.io/docs/builders/amazon-ebs.html) to build an AMI image based on our local dev boxes EC2 setup. 

Also notice that we use a series of Packer provisioners. The [packer `file` provisioner](https://www.packer.io/docs/provisioners/file.html) can copy files or directories to a machine image. 
The [packer `shell` provisioner](https://www.packer.io/docs/provisioners/shell.html) can run shell scripts. Lastly the [packer `ansible-local` provisioner](https://www.packer.io/docs/provisioners/ansible-local.html) can run ansible playbooks. 

Before we started using ansible to do provisioning, we started using bash scripts that get reused for packer/docker, packer/aws and vagrant/virtual-box. The script `000-ec2-provision.sh` calls these provisioning scripts which were covered at varying degrees of coverage by the first three articles in this series. 

#### scripts/000-ec2-provision.sh
```
#!/bin/bash
set -e


sudo cp -r /home/centos/resources/ /root/
sudo mv /home/centos/scripts/ /root/


echo RUNNING PROVISION
sudo /root/scripts/000-provision.sh
echo Building host file
sudo /root/scripts/002-hosts.sh
echo RUNNING TUNE OS
sudo /root/scripts/010-tune-os.sh
echo RUNNING INSTALL CASSANDRA
sudo /root/scripts/020-cassandra.sh
echo RUNNING INSTALL CASSANDRA CLOUD
sudo /root/scripts/030-cassandra-cloud.sh
echo RUNNING INSTALL CERTS
sudo /root/scripts/040-install-certs.sh
echo RUNNING SYTSTEMD SETUP
sudo /root/scripts/050-systemd-setup.sh


sudo chown -R cassandra /opt/cassandra/

sudo sysctl --system

sudo chown -R cassandra /etc/cassandra/


```


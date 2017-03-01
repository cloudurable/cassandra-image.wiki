The [cassandra-image](https://github.com/cloudurable/cassandra-image) project has been using Vagrant and Ansible to setup a Cassandra Cluster for local testing.

### Packer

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
The [packer `shell` provisioner](https://www.packer.io/docs/provisioners/shell.html) can run shell scripts. Lastly the [packer `ansible-local` provisioner](https://www.packer.io/docs/provisioners/ansible-local.html) can run ansible playbooks. We covered what `playbooks/ssh-addkey.yml` does in the previous article, but in short it sets up the keys so we use ansible with our Cassandra cluster nodes. 

### Bash provisioning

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

### metricsd to send OS metrics to AWS

We are using [metricsd to read OS metrics and send data to AWS CloudWatch Metrics](https://github.com/cloudurable/metricsd). Metricsd gathers OS KPIs for [AWS CloudWatch Metrics](http://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CW_Support_For_AWS.html). We install this as a systemd process which depends on cassandra. We also install Cassandra as a [systemd process](http://cloudurable.com/blog/systemd-dependencies/index.html). 

We use systemd unit quite a bit. We use systemd to start up Cloudurable Cassandra config scripts. We use systemd to start up Cassandra/Kafka, and to shut Cassandra/Kakfa down nicely. Since systemd is pervasive in all new mainstream Linux distributions, you can see that systemd is an important concept for DevOps.

Metricsd gets installed as a systemd service by our provisioning scripts. 

#### Installing metricsd systemd from our provisioning scripts
```sh
cp ~/resources/etc/systemd/system/metricsd.service /etc/systemd/system/metricsd.service
cp ~/resources/etc/metricsd.conf /etc/metricsd.conf
systemctl enable metricsd
systemctl start  metricsd
```

We use `systemctl enable` to install `metricsd` to start up on system start. 
We then use `systemctl start` to start `metricsd`.

The metricsd system unit depends on the Cassandra service. 
The unit file is as follows.

#### /etc/systemd/system/metricsd.service
```
[Unit]
Description=MetricsD OS Metrics
Requires=cassandra.service
After=cassandra.service

[Service]
ExecStart=/opt/cloudurable/bin/metricsd

WorkingDirectory=/opt/cloudurable
Restart=always
RestartSec=60
TimeoutStopSec=60
TimeoutStartSec=60


[Install]
WantedBy=multi-user.target

``` 


### systemd-cloud-watch to send OS logs to AWS log aggregation

We are using [systemd-cloud-watch to read OS logs from systemd/journald and send data to AWS CloudWatch Log](https://github.com/cloudurable/systemd-cloud-watch). The `systemd-cloud-watch` daemon journald logs and aggregates them to [AWS CloudWatch Logging](http://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html). Just like `metricsd` we install `systemd-cloud-watch` as a systemd process which depends on cassandra. Remember that we also install Cassandra as a [systemd process](http://cloudurable.com/blog/systemd-dependencies/index.html), which we will cover in a moment. 

The `systemd-cloud-watch` daemon gets installed as a ***systemd service*** by our provisioning scripts. 

#### Installing systemd-cloud-watch systemd service from our provisioning scripts
```sh
cp ~/resources/etc/systemd/system/systemd-cloud-watch.service /etc/systemd/system/systemd-cloud-watch.service
cp ~/resources/etc/systemd-cloud-watch.conf /etc/systemd-cloud-watch.conf
systemctl enable systemd-cloud-watch
systemctl start  systemd-cloud-watch
```

We use `systemctl enable` to install `systemd-cloud-watch` to start up on system start. 
We then use `systemctl start` to start `systemd-cloud-watch`.

The `systemd-cloud-watch` system unit depends on the Cassandra service. 
The unit file is as follows.

#### /etc/systemd/system/systemd-cloud-watch.service
```
[Unit]
Description=SystemD Cloud Watch Sends Journald logs to CloudWatch
Requires=cassandra.service
After=cassandra.service

[Service]
ExecStart=/opt/cloudurable/bin/systemd-cloud-watch /etc/systemd-cloud-watch.conf

WorkingDirectory=/opt/cloudurable
Restart=always
RestartSec=60
TimeoutStopSec=60
TimeoutStartSec=60


[Install]
WantedBy=multi-user.target
``` 

Note in order to use `metricsd` and `systemd-cloud-watch` we have to set up the right [AWS IAM roles](http://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/auth-and-access-control-cw.html), and the associate that with our instances when we start them up. 

The systemd-cloud-watch.conf is set up to use the AWS log group `cassandra` as follows:

#### systemd-cloud-watch.conf
```
log_priority=7
debug=true
log_group="cassandra"
batchSize=5

```

For this to work, we will have to create a log group.

#### Creating a AWS CloudWatch log group
```sh
$ aws logs create-log-group  --log-group-name cassandra
``` 

### Running Cassandra as a systemd service

If Cassandra stops for whatever reason, we can attempt to restart it. The systemd unit file can ensure that our
Cassandra service stays running.

#### /etc/systemd/system/cassandra.service
```
[Unit]
Description=Cassandra Service

[Service]
Type=forking
PIDFile=/opt/cassandra/PID

ExecStartPre=- /sbin/swapoff -a
ExecStartPre=- /bin/chown -R cassandra /opt/cassandra
ExecStart=/opt/cassandra/bin/cassandra  -p /opt/cassandra/PID

WorkingDirectory=/opt/cassandra
Restart=always
RestartSec=60
TimeoutStopSec=60
TimeoutStartSec=60
User=cassandra

[Install]
WantedBy=multi-user.target
```

The above will tells systemd to restart Cassandra in one minute if it goes down. Since we are using OS log aggregation to AWS Cloudwatch every time Cassandra goes down or is restarted by systemd, we will get log messages that we can create alerts and trigger in CloudWatch to then run AWS Lambdas that work with the rest of the AWS ecosystem. Critical bugs in queries or UDF or UFA could cause Cassandra to go down. These could be hard to track down and sporadic. 

### Using Packer to build our ec2 AMI

To build the AWS AMI, we use `packer build` as follows.

#### Building the AWS AMI
```sh
$ packer build packer-ec2.json
```






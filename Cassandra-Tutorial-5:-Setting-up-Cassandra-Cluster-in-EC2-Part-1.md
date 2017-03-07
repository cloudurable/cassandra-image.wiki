#### Status: Very rough draft. Examples / code is complete. 

### Creating a simple VPC with 1 private subnet and 1 public subnet for our ***Cassandra Cluster***

We describe the process here to create a [VPC](http://cloudurable.com/blog/aws-vpc/index.html), but we have a script (CloudFormation template) to save you the trouble.

Let's create a new VPC. To start things off, you can use the [AWS VPC creation wizard](http://docs.aws.amazon.com/AmazonElastiCache/latest/UserGuide/AmazonVPC.CreatingVPC.html). 
Before you do that, create an elastic IP, which you will use for the [NatGateway](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/vpc-nat-gateway.html).
 
First created a new EIP to associate with the new VPC. The wizard will ask you to select a VPC template, pick the one with one private network and one public network. It will ask you for the EIP id for the NatGateway. 

Don't worry, we did all of this and created a [CloudFormation](https://aws.amazon.com/cloudformation/) template which we will cover in a bit, you can 
use the CloudFormation script instead of the Wizard, but we want to describe how we created the CloudFormation template.   

When using the VPC wizard, it says it is waiting for a Nat Gateway, but the NatGateway seems to be waiting for a subnet, but it is not. All you need is the EIP to give the VPC wizard, it creates the NatGateway for you. 

After you are done creating something in AWS/EC2 that you want to automate. Do the following.
Tag all of the resources, VPC, NAT gateway, etc. For this we used `cloudgen=cassandra-test`.

Then you want to start up the [AWS CloudFormer](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-using-cloudformer.html). To do this in the AWS Console, go to CloudFormation, you should see a wizard, pick the 3rd option down on home page of CloudFormation (or pick create stack and choose CloudFormer from templates examples dropdown). Then select the CloudFormer from list of templates. Run this CloudFormation template to create a CloudFormer. Give a username and password that you will have to use later. Run the CloudFormation for CloudFormer (very meta). After the CloudFormation completes, go to the link provided in the CloudFormation stack output. Enter your user name and password. Launch the CloudFormer, then use the filter `cloudgen=cassandra-test`. 
Walk through the wizard, and it will create a CloudFormation template that you can run (it won't work but it gets you 99% of the way there as CloudFormer came out before NatGateways). First time I created it the username and password did not work. I had to pick a shorter password. 

Here is the CloudFormation template that we derived from the above process with some edits to make it more readable.

#### CloudFormation Template
```javascript
{
  "AWSTemplateFormatVersion": "2010-09-09",
  "Description": "Setup VPC for Cassandra",
  "Resources": {
    "vpcMain": {
      "Type": "AWS::EC2::VPC",
      "Properties": {
        "CidrBlock": "10.0.0.0/16",
        "InstanceTenancy": "default",
        "EnableDnsSupport": "true",
        "EnableDnsHostnames": "true",
        "Tags": [
          {
            "Key": "cloudgen",
            "Value": "cassandra-test"
          },
          {
            "Key": "Name",
            "Value": "CassandraTestCluster"
          }
        ]
      }
    },
    "subnetPublic": {
      "Type": "AWS::EC2::Subnet",
      "Properties": {
        "CidrBlock": "10.0.0.0/24",
        "AvailabilityZone": "us-west-2a",
        "VpcId": {
          "Ref": "vpcMain"
        },
        "Tags": [
          {
            "Key": "cloudgen",
            "Value": "cassandra-test"
          },
          {
            "Key": "Name",
            "Value": "Public subnet"
          }
        ]
      }
    },
    "subnetPrivate": {
      "Type": "AWS::EC2::Subnet",
      "Properties": {
        "CidrBlock": "10.0.1.0/24",
        "AvailabilityZone": "us-west-2a",
        "VpcId": {
          "Ref": "vpcMain"
        },
        "Tags": [
          {
            "Key": "cloudgen",
            "Value": "cassandra-test"
          },
          {
            "Key": "Name",
            "Value": "Private subnet"
          }
        ]
      }
    },
    "internetGateway": {
      "Type": "AWS::EC2::InternetGateway",
      "Properties": {
      }
    },
    "dhcpOptions": {
      "Type": "AWS::EC2::DHCPOptions",
      "Properties": {
        "DomainName": "us-west-2.compute.internal",
        "DomainNameServers": [
          "AmazonProvidedDNS"
        ]
      }
    },
    "networkACL": {
      "Type": "AWS::EC2::NetworkAcl",
      "Properties": {
        "VpcId": {
          "Ref": "vpcMain"
        },
        "Tags": [
          {
            "Key": "cloudgen",
            "Value": "cassandra-test"
          },
          {
            "Key": "Name",
            "Value": "CassandraTestNACL"
          }
        ]
      }
    },
    "routeTableMain": {
      "Type": "AWS::EC2::RouteTable",
      "Properties": {
        "VpcId": {
          "Ref": "vpcMain"
        },
        "Tags": [
          {
            "Key": "cloudgen",
            "Value": "cassandra-test"
          }
        ]
      }
    },
    "routeTablePublic": {
      "Type": "AWS::EC2::RouteTable",
      "Properties": {
        "VpcId": {
          "Ref": "vpcMain"
        },
        "Tags": [
          {
            "Key": "cloudgen",
            "Value": "cassandra-test"
          }
        ]
      }
    },
    "eipForNatGateway": {
      "Type": "AWS::EC2::EIP",
      "Properties": {
        "Domain": "vpc"
      }
    },
    "natGateway": {
      "Type": "AWS::EC2::NatGateway",
      "Properties": {
        "AllocationId": {
          "Fn::GetAtt": [
            "eipForNatGateway",
            "AllocationId"
          ]
        },
        "SubnetId": {
          "Ref": "subnetPublic"
        }
      }
    },
    "securityGroupDefault": {
      "Type": "AWS::EC2::SecurityGroup",
      "Properties": {
        "GroupDescription": "default VPC security group",
        "VpcId": {
          "Ref": "vpcMain"
        },
        "Tags": [
          {
            "Key": "cloudgen",
            "Value": "cassandra-test"
          },
          {
            "Key": "Name",
            "Value": "CassandraTestSG"
          }
        ]
      }
    },
    "aclEntryAllowAllEgress": {
      "Type": "AWS::EC2::NetworkAclEntry",
      "Properties": {
        "CidrBlock": "0.0.0.0/0",
        "Egress": "true",
        "Protocol": "-1",
        "RuleAction": "allow",
        "RuleNumber": "100",
        "NetworkAclId": {
          "Ref": "networkACL"
        }
      }
    },
    "aclEntryAllowAllIngress": {
      "Type": "AWS::EC2::NetworkAclEntry",
      "Properties": {
        "CidrBlock": "0.0.0.0/0",
        "Protocol": "-1",
        "RuleAction": "allow",
        "RuleNumber": "100",
        "NetworkAclId": {
          "Ref": "networkACL"
        }
      }
    },
    "subnetAclAssociationPublic": {
      "Type": "AWS::EC2::SubnetNetworkAclAssociation",
      "Properties": {
        "NetworkAclId": {
          "Ref": "networkACL"
        },
        "SubnetId": {
          "Ref": "subnetPublic"
        }
      }
    },
    "subnetAclAssociationPrivate": {
      "Type": "AWS::EC2::SubnetNetworkAclAssociation",
      "Properties": {
        "NetworkAclId": {
          "Ref": "networkACL"
        },
        "SubnetId": {
          "Ref": "subnetPrivate"
        }
      }
    },
    "vpcGatewayAttachment": {
      "Type": "AWS::EC2::VPCGatewayAttachment",
      "Properties": {
        "VpcId": {
          "Ref": "vpcMain"
        },
        "InternetGatewayId": {
          "Ref": "internetGateway"
        }
      }
    },
    "subnetRouteTableAssociationPublic": {
      "Type": "AWS::EC2::SubnetRouteTableAssociation",
      "Properties": {
        "RouteTableId": {
          "Ref": "routeTablePublic"
        },
        "SubnetId": {
          "Ref": "subnetPublic"
        }
      }
    },
    "routeNatGateway": {
      "Type": "AWS::EC2::Route",
      "Properties": {
        "DestinationCidrBlock": "0.0.0.0/0",
        "NatGatewayId": {
          "Ref": "natGateway"
        },
        "RouteTableId": {
          "Ref": "routeTableMain"
        }
      }
    },
    "routeInternetGateway": {
      "Type": "AWS::EC2::Route",
      "Properties": {
        "DestinationCidrBlock": "0.0.0.0/0",
        "RouteTableId": {
          "Ref": "routeTablePublic"
        },
        "GatewayId": {
          "Ref": "internetGateway"
        }
      },
      "DependsOn": "vpcGatewayAttachment"
    },
    "vpcDHCPOptionsAssociation": {
      "Type": "AWS::EC2::VPCDHCPOptionsAssociation",
      "Properties": {
        "VpcId": {
          "Ref": "vpcMain"
        },
        "DhcpOptionsId": {
          "Ref": "dhcpOptions"
        }
      }
    },
    "securityGroupIngressDefault": {
      "Type": "AWS::EC2::SecurityGroupIngress",
      "Properties": {
        "GroupId": {
          "Ref": "securityGroupDefault"
        },
        "IpProtocol": "-1",
        "SourceSecurityGroupId": {
          "Ref": "securityGroupDefault"
        }
      }
    },
    "securityGroupEgressDefault": {
      "Type": "AWS::EC2::SecurityGroupEgress",
      "Properties": {
        "GroupId": {
          "Ref": "securityGroupDefault"
        },
        "IpProtocol": "-1",
        "CidrIp": "0.0.0.0/0"
      }
    }
  }
}
```

We use the [AWS CloudFormation CommandLine](http://docs.aws.amazon.com/cli/latest/reference/cloudformation/index.html#cli-aws-cloudformation) to create the VPC, subnets, Network ACL, etc. for our ***Cassandra Cluster***.
 
#### Using aws cloudformation command line to create VPC for Cassandra Cluster
```
#!/usr/bin/env bash
set -e

source bin/ec2-env.sh

aws --region ${REGION} s3 cp cloud-formation/vpc.json s3://$CLOUD_FORMER_BUCKET
aws --region ${REGION} cloudformation create-stack --stack-name ${ENV}-vpc-cassandra \
--template-url "https://s3-us-west-2.amazonaws.com/$CLOUD_FORMER_BUCKET/vpc.json" \

```

This is our base VPC setup. We will add to it as we continue. 

We added three more variables to our `ec2-env.sh` file as follows:

#### ec2-env.sh - KEY name, aws REGION, name of S3 bucket to store CloudFormation templates
```sh
export KEY=KEY_NAME_CASSANDRA
export REGION=us-west-2
export CLOUD_FORMER_BUCKET=cloudurable-cloudformer-templates
```

You might recall that our `ec2-env.sh` file specifies security groups id, subnets id, IAM profile name, etc. 

We were using the default VPC, but now we want to use the VPC, subnet, etc. that we just created. We could just look that up using the console but a better way would be to add [***Outputs*** to our VPC CloudFormation](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/outputs-section-structure.html) for our *Cassandra Cluster*. The *CloudFormation Outputs* section declares values that can be imported into other CloudFormation stacks or queried by the command line, or just displayed in the *AWS CloudFormation* console. 

### Adding outputs to CloudFormation.

#### cloud-formation/vpc.json - adding output variables
```javascript
{
  "AWSTemplateFormatVersion": "2010-09-09",
  "Description": "Setup VPC for Cassandra",
  "Outputs": {
      "subnetPublicOut": {
        "Description": "Subnet Public Id",
        "Value": {
          "Ref": "subnetPublic"
        },
        "Export": {
          "Name": {
            "Fn::Sub": "${AWS::StackName}-subnetPublic"
          }
        }
      },
      "subnetPrivateOut": {
        "Description": "Subnet Private Id",
        "Value": {
          "Ref": "subnetPrivate"
        },
        "Export": {
          "Name": {
            "Fn::Sub": "${AWS::StackName}-subnetPrivate"
          }
        }
      }
  },
...
```


### Setting up Bastion Security Group

#### cloud-formation/vpc.json - Bastion Security Group for Ansible Mgmt of Cassandra Database Nodes
```javascript
    "securityGroupBastion": {
      "Type": "AWS::EC2::SecurityGroup",
      "Properties": {
        "GroupDescription": "Security group for bastion server.",
        "VpcId": {
          "Ref": "vpcMain"
        },
        "SecurityGroupIngress": [
          {
            "IpProtocol": "tcp",
            "FromPort": "22",
            "ToPort": "22",
            "CidrIp": "0.0.0.0/0"
          }
        ],
        "SecurityGroupEgress": [
          {
            "IpProtocol": "-1",
            "CidrIp": "0.0.0.0/0"
          }
        ],
        "Tags": [
          {
            "Key": "Name",
            "Value": "bastionSecurityGroup"
          },
          {
            "Key": "cloudgen",
            "Value": "cassandra-test"
          }
        ]
      }
    },
```

### Setting up Security Group for Cassandra Nodes

asdf

#### cloud-formation/vpc.json - Security group for Cassandra Database nodes in Cassandra Cluster
```javascript
    "securityGroupCassandraNodes": {
      "Type": "AWS::EC2::SecurityGroup",
      "Properties": {
        "GroupDescription": "Security group for Cassandra Database nodes in Cassandra Cluster",
        "VpcId": {
          "Ref": "vpcMain"
        },
        "SecurityGroupIngress": [
          {
            "IpProtocol": "-1",
            "CidrIp": "10.0.0.0/8"
          }
        ],
        "SecurityGroupEgress": [
          {
            "IpProtocol": "-1",
            "CidrIp": "0.0.0.0/0"
          }
        ],
        "Tags": [
          {
            "Key": "Name",
            "Value": "cassandraSecurityGroup"
          },
          {
            "Key": "cloudgen",
            "Value": "cassandra-test"
          }
        ]
      }
    }
```

### Output new security groups as CloudFormation outputs. 


#### cloud-formation/vpc.json - output new security groups
```javascript
{
  "AWSTemplateFormatVersion": "2010-09-09",
  "Description": "Setup VPC for Cassandra Cluster for Cassandra Database",

  "Outputs": {
    "subnetPublicOut": {
      "Description": "Subnet Public Id",
      "Value": {
        "Ref": "subnetPublic"
      },
      "Export": {
        "Name": {
          "Fn::Sub": "${AWS::StackName}-subnetPublic"
        }
      }
    },
    "subnetPrivateOut": {
      "Description": "Subnet Private Id",
      "Value": {
        "Ref": "subnetPrivate"
      },
      "Export": {
        "Name": {
          "Fn::Sub": "${AWS::StackName}-subnetPrivate"
        }
      }
    },
    "securityGroupBastionOutput": {
      "Description": "Security Group Bastion for managing Cassandra Cluster Nodes with Ansible",
      "Value": {
        "Ref": "securityGroupBastion"
      },
      "Export": {
        "Name": {
          "Fn::Sub": "${AWS::StackName}-securityGroupBastion"
        }
      }
    },
    "securityGroupCassandraNodesOutput": {
      "Description": "Cassandra Database Node security group for Cassandra Cluster",
      "Value": {
        "Ref": "securityGroupCassandraNodes"
      },
      "Export": {
        "Name": {
          "Fn::Sub": "${AWS::StackName}-securityGroupCassandraNodes"
        }
      }
    }
  },
```

### Updating CloudFormation

#### bin/update-vpc-cloudformation.sh
```sh
#!/usr/bin/env bash
set -e

source bin/ec2-env.sh

aws --region ${REGION} s3 cp cloud-formation/vpc.json s3://$CLOUD_FORMER_BUCKET
aws --region ${REGION} cloudformation update-stack --stack-name ${ENV}-vpc-cassandra \
--template-url "https://s3-us-west-2.amazonaws.com/$CLOUD_FORMER_BUCKET/vpc.json" \

```

http://docs.aws.amazon.com/cli/latest/reference/cloudformation/update-stack.html


#### List the output variables
```sh

$ aws cloudformation describe-stacks --stack-name dev-vpc-cassandra | jq .Stacks[].Outputs[]

```

Output
```javascript
{
  "Description": "Subnet Private Id",
  "OutputKey": "subnetPrivateOut",
  "OutputValue": "subnet-XXe5453a"
}
{
  "Description": "Cassandra Database Node security group for Cassandra Cluster",
  "OutputKey": "securityGroupCassandraNodesOutput",
  "OutputValue": "sg-XX527048"
}
{
  "Description": "Subnet Public Id",
  "OutputKey": "subnetPublicOut",
  "OutputValue": "subnet-XXe5453c"
}
{
  "Description": "Security Group Bastion for managing Cassandra Cluster Nodes with Ansible",
  "OutputKey": "securityGroupBastionOutput",
  "OutputValue": "sg-XX527040"
}

```


Now we can modify the `bin/ec2-env.sh`.

#### env file
```sh
#!/bin/bash
set -e


export REGION=us-west-2
export ENV=dev
export KEY_PAIR_NAME="cloudurable-$REGION"
export PEM_FILE="${HOME}/.ssh/${KEY_PAIR_NAME}.pem"
export SUBNET_PUBLIC=subnet-XXe5453a
export SUBNET_PRIVATE=subnet-XXe5453b
export CLOUD_FORMER_S3_BUCKET=cloudurable-cloudformer-templates
export HOSTED_ZONE_ID="XXNXWWXWZXEXHJ-NOT-REAL"



export BASTION_NODE_SIZE=t2.small
export BASTION_SECURITY_GROUP=sg-XX527040
export BASTION_AMI=ami-XXb3310e
export BASTION_EC2_INSTANCE_NAME="bastion.${ENV}.${REGION}"
export BASTION_DNS_NAME="bastion.${ENV}.${REGION}.cloudurable.com."


export CASSANDRA_NODE_SIZE=m4.large
export CASSANDRA_AMI=ami-XXb3310f
export CASSANDRA_SECURITY_GROUP=sg-XX527048
export CASSANDRA_IAM_PROFILE=IAM_PROFILE_CASSANDRA
export CASSANDRA_EC2_INSTANCE_NAME="cassandra-node.${ENV}.${REGION}"
export CASSANDRA_DNS_NAME="node0.${ENV}.${REGION}.cloudurable.com."

``` 


Just like a war plan does not survive the first battle, variable names do not survive the first refactor to add a feature. 

### Why a Bastion server

http://blog.scottlowe.org/2015/12/24/running-ansible-through-ssh-bastion-host/
http://blog.scottlowe.org/2015/11/21/using-ssh-bastion-host/
https://medium.com/@paulskarseth/ansible-bastion-host-proxycommand-e6946c945d30#.u9j1nowx2
https://alexbilbie.com/2014/07/using-ansible-with-a-bastion-host/
https://10mi2.wordpress.com/2015/01/14/using-ssh-through-a-bastion-host-transparently/


### Creating bastion server

We updated the ***log into server bash script***, the ***associate DNS with IP bash scripts***, and the ***get IP address of ec2 instance bash scripts*** to take arguments and we renamed them to work with bastion EC2 instance and Cassandra Database instances. Then we created a new script called `bin/create-ec2-instance-bastion.sh` to use the new scripts and the appropriate environment variables. 

Here is the create bastion script.

#### create-ec2-instance-bastion.sh - bastion for ansible and ssh bridge
```sh
#!/bin/bash
set -e

source bin/ec2-env.sh

instance_id=$(aws ec2 run-instances --image-id "$BASTION_AMI" --subnet-id  "$SUBNET_PUBLIC" \
 --instance-type "$BASTION_NODE_SIZE" --iam-instance-profile "Name=$CASSANDRA_IAM_PROFILE" \
 --associate-public-ip-address --security-group-ids "$BASTION_SECURITY_GROUP" \
 --key-name "$KEY_PAIR_NAME" | jq --raw-output .Instances[].InstanceId)

echo "bastion ${instance_id} is being created"

aws ec2 wait instance-exists --instance-ids "$instance_id"

aws ec2 create-tags --resources "${instance_id}" --tags Key=Name,Value="${BASTION_EC2_INSTANCE_NAME}" \
Key=Role,Value="Bastion" Key=Env,Value="DEV"

echo "${instance_id} was tagged waiting to login"

aws ec2 wait instance-status-ok --instance-ids "$instance_id"


bin/associate-route53-DNS-with-IP.sh ${BASTION_EC2_INSTANCE_NAME} ${BASTION_DNS_NAME}
bin/login-ec2-instance.sh ${BASTION_EC2_INSTANCE_NAME}

```

If you followed along with the previous articles, the above will all make sense. Essentially, we are just launching and EC2 instance using the [AMI/image we created with packer from Packer/Ansible/Cassandra Tutorial](http://cloudurable.com/blog/aws-ansible-packer-ssh-for-devops/index.html). Then the script waits for the image to become active, then it associates the bastion DNS name with the IP of this image. 

Note since we are launching the Cassandra node in a private subnet, we will not be able to log into it direct any longer. We will have to log into the bastion server first. 


Now let's run this script.

#### Running bin/create-ec2-instance-bastion.sh - to create ansible bastion AWS ec2 instance
```sh
$ bin/create-ec2-instance-bastion.sh
bastion i-069819c22bbd379ab is being created
i-069819c22bbd379ab was tagged waiting to login
IP ADDRESS 55.222.33.66 bastion.dev.us-west-2.cloudurable.com.

{
"Changes":[
    {
        "Action": "UPSERT",
        "ResourceRecordSet": {
                "Type": "A",
                "Name": "bastion.dev.us-west-2.cloudurable.com.",
                "TTL": 300,
                "ResourceRecords": [{
                    "Value": "55.222.33.66"
                }]
        }
    }
]
}

IP ADDRESS 55.222.33.66
ECDSA key fingerprint is SHA256:DzyRqdhPPUlTf8ZPAH6XtGe0SRNthSoMXK4cZCpGGME.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '54.202.31.60' (ECDSA) to the list of known hosts.
...
```

Let's also startup the Cassandra Database Node which will be a seed server in the Cassandra Cluster.

#### Run bin/create-ec2-instance-cassandra.sh - Create Cassandra instance
```sh
 $ bin/create-ec2-instance-cassandra.sh 
Cassandra Database: Cassandra Cluster Node i-0602e8b4d75020438 is being created
Cassandra Node i-0602e8b4d75020438 was tagged waiting for status ready
```

### Logging into Bastion
#### Using login-ec2-instance.sh
```sh
$ bin/login-ec2-instance.sh bastion.dev.us-west-2
centos@ip-10-0-0-220 ~]$ 
```

The private IP address of the Cassandra instance is 10.0.1.10.
To log into that server, we would first need to log into bastion (private IP 10-0-0-220)  as follows.

#### Logging into Cassandra node from bastion
```sh 
centos@ip-10-0-0-220 ~]$ ssh -i ~/resources/server/certs/test_rsa ansible@10.0.1.138
[ansible@ip-10-0-1-10 ~]$ 
```

Notice we are using the [`test_rsa` that we setup for ssh access from our first Ansible/Cassandra Tutorial](http://cloudurable.com/blog/ansible-cassandra-vagrant-devops/index.html).


### Setup 

Before we setup

### Try to connect to Cassandra seed node via ssh bastion tunnel 
```
$ ssh -t bastion ssh -t -i /home/ansible/.ssh/test_rsa ansible@10.0.1.10
```

This trick of ssh bastion tunneling from the cmd line was described [Using SSH through a Bastion tunnel](https://10mi2.wordpress.com/2015/01/14/using-ssh-through-a-bastion-host-transparently/).


#### ~/.ssh/config
```
Host *.us-west-2.compute.amazonaws.com
  ForwardAgent yes
  IdentityFile ~/.ssh/test_rsa
  User ansible

Host bastion
  Hostname bastion.dev.us-west-2.cloudurable.com
  ForwardAgent yes
  IdentityFile ~/.ssh/test_rsa
  User ansible

Host cassandra.node0
  Hostname 10.0.1.10
  ForwardAgent yes
  IdentityFile ~/.ssh/test_rsa
  ProxyCommand ssh bastion  -W  %h:%p
  User ansible

```

First we create `Host bastion` alias that sets up access to `bastion.dev.us-west-2.cloudurable.com`, your 
DNS name will vary. Then we use this `bastion` to tunnel ssh to the Cassandra instance using the `ProxyCommand`.
This `ProxyCommand` of the [ssh client config](https://linux.die.net/man/5/ssh_config) runs the command `ssh `bastion -W host:port` and then talk to the standard in/out of that command as if the remote connection (specified by `-W`). The `%h` is for the hostname and the `%p` is port.


Now `cassandra.node0` is a bit special because it is a seed server, but other Cassandra Nodes will be a bit nameless so to speak. We want a way to configure them without naming each one, and while we are at for speed we want to use ***SSH multiplexing***.

 

#### ~/.ssh/config
```
Host 10.0.1.*
    ForwardAgent yes
    IdentityFile ~/.ssh/test_rsa
    ProxyCommand ssh bastion  -W  %h:%p
    User ansible
    ControlMaster auto
    ControlPath ~/.ssh/ansible-%r@%h:%p
    ControlPersist 5m

```
Ideas for this setup came from the [running ansible through SSH bastion host](http://blog.scottlowe.org/2015/12/24/running-ansible-through-ssh-bastion-host/) on Scott's WebLog. 

#### ansible.cfg -
```
...
[ssh_connection]
ssh_args = -o ControlMaster=auto -o ControlPersist=30m
control_path = %(directory)s/%%h-%%p-%%r

```

#### inventory.ini -
```
[cassandra-nodes]
cassandra.node0


[bastion]
bastion

```

### Side Note: Local to project ssh config so we can check it in. 

If we use the `-F` parameter as an `ssh_args` in `ansible.cfg/ssh_connection` then we can specify . Now we can keep all these files in source control by adding this `[ssh_connection] \n ssh_args =  -F ssh/ssh.config -o ControlMaster=auto -o ControlPersist=30m` to `ansible.cfg` in the project directory of this Ansible/Cassandra tutorial. This is another trick from [blog post: running ansible through a bastion](http://blog.scottlowe.org/2015/12/24/running-ansible-through-ssh-bastion-host/)


### Running ansible commands via a bastion server
```sh

$ ansible cassandra.node0 -m ping 

cassandra.node0 | SUCCESS => {
    "changed": false, 
    "ping": "pong"
}

$ ansible bastion -m ping 

bastion | SUCCESS => {
    "changed": false, 
    "ping": "pong"
}


```

### Installing more than one node to the cluster 

#### resources/user-data/cassandra - AWS EC2 User-Data for Cassandra Database Node 
```sh
#!/bin/bash
set -e

export BIND_IP=`curl http://169.254.169.254/latest/meta-data/local-ipv4`

/opt/cloudurable/bin/cassandra-cloud -cluster-name test \
                -client-address  ${BIND_IP} \
                -cluster-address  ${BIND_IP} \
                -cluster-seeds 10.0.1.10

/bin/systemctl restart  cassandra

```

We also added an extra param to `bin/create-ec2-instance-cassandra.sh`.

#### bin/create-ec2-instance-cassandra.sh -
```
#!/bin/bash
set -e

source bin/ec2-env.sh

if [ -z "$1" ]
    then
        PRIVATE_IP_ADDRESS=10.0.1.10
    else
        PRIVATE_IP_ADDRESS=$1
fi

instance_id=$(aws ec2 run-instances --image-id "$CASSANDRA_AMI" --subnet-id  "$SUBNET_PRIVATE" \
 --instance-type ${CASSANDRA_NODE_SIZE} --private-ip-address ${PRIVATE_IP_ADDRESS}  \
 --iam-instance-profile "Name=$CASSANDRA_IAM_PROFILE" \
 --security-group-ids "$CASSANDRA_SECURITY_GROUP" \
 --user-data file://resources/user-data/cassandra \
 --key-name "$KEY_PAIR_NAME" | jq --raw-output .Instances[].InstanceId)

echo "Cassandra Database: Cassandra Cluster Node ${instance_id} is being created"

aws ec2 wait instance-exists --instance-ids "$instance_id"

aws ec2 create-tags --resources "${instance_id}" --tags Key=Name,Value="${CASSANDRA_EC2_INSTANCE_NAME}" \
Key=Cluster,Value="Cassandra" Key=Role,Value="Cassandra_Database_Cluster_Node" Key=Env,Value="DEV"

echo "Cassandra Node ${instance_id} was tagged waiting for status ready"

aws ec2 wait instance-status-ok --instance-ids "$instance_id"

```

If you run it with no logs, then it creates the Cassandra Seed Server. 
If you run it with an IP address it creates and instance with that private IP.
(Note that the IP must be in the range of the private subnet we created.)

#### Running bin/create-ec2-instance-cassandra.sh 10.0.1.11
```sh
$ bin/create-ec2-instance-cassandra.sh 10.0.1.11
Cassandra Database: Cassandra Cluster Node i-0e9939e9f62ae33d4 is being created
Cassandra Node i-0e9939e9f62ae33d4 was tagged waiting for status ready
```

Now we need to make sure it is working. We can do this by ssh-ing into `cassandra.node0` and 
checking the status and describing the cassandra cluster with `nodetool`. 

#### Check *Cassandra node* status with nodetool
```sh
$ /opt/cassandra/bin/nodetool status
Datacenter: datacenter1
=======================
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address    Load       Tokens       Owns (effective)  Host ID                               Rack
UN  10.0.1.10  132.06 KiB  32           100.0%            95794596-7dbe-4ec9-8c35-f4f49a5bb999  rack1
UN  10.0.1.11   94.97 KiB  32           100.0%            eb35bb65-c582-4fa9-9069-fd5222830c99  rack1
```

Notice that both `10.0.1.10` (the seed server), and `10.0.1.11` are seen.
We will setup a seed server per availability zone. 

#### Check *Cassandra node* status with nodetool
```sh
[ansible@ip-10-0-1-10 ~]$ /opt/cassandra/bin/nodetool describecluster
Cluster Information:
        Name: test
        Snitch: org.apache.cassandra.locator.DynamicEndpointSnitch
        Partitioner: org.apache.cassandra.dht.Murmur3Partitioner
        Schema versions:
                86afa796-d883-3932-aa73-6b017cef0d19: [10.0.1.10, 10.0.1.11]


```

### Up next
In the next article we will use `Ec2Snitch` and setup a second subnet and availability zone. 

### Bonus lap
We are using the OpenJDK and Cassandra gives warning messages not to. Let's use Ansible to fix that.
We will use a [ansible playbook for installing jdk-8 on CentOS](https://gist.github.com/andershedstrom/7c7d0bb5b9450c54a907).

#### inventory.ini - add new Cassandra node to file
```
[cassandra-nodes]
cassandra.node0
10.0.1.11

...
```

#### playbooks-oracle-8.jdk.yml
```sh
---
- hosts: cassandra-nodes
  gather_facts: no
  become: true
  remote_user: ansible
  vars:
    download_url: http://download.oracle.com/otn-pub/java/jdk/8u121-b13/e9e7ea248e2c4826b92b3f075a80e441/jdk-8u121-linux-x64.tar.gz
    download_folder: /opt
    java_name: "{{download_folder}}/jdk1.8.0_121"
    java_archive: "{{download_folder}}/jdk-8u121-linux-x64.tar.gz"


  tasks:
  - name: Download Java
    command: "curl -L -b 'oraclelicense=a' {{download_url}} -o {{java_archive}} creates={{java_archive}}"

  - name: Unpack archive
    command: "tar -zxf {{java_archive}} -C {{download_folder}} creates={{java_name}}"

  - name: Fix ownership
    file: state=directory path={{java_name}} owner=root group=root recurse=yes

  - name: Remove previous
    command: 'alternatives --remove "java" /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.121-0.b13.el7_3.x86_64/jre/bin/java'

  - name: Make Java available for system
    command: 'alternatives --install "/usr/bin/java" "java" "{{java_name}}/bin/java" 2000'

  - name: Clean up
    file: state=absent path={{java_archive}}

```

#### Running playbook
```sh
$ ansible-playbook playbooks/install-oracle-8-jdk.yml 

PLAY [cassandra-nodes] *********************************************************

TASK [Download Java] ***********************************************************
changed: [cassandra.node0]
 [WARNING]: Consider using get_url or uri module rather than running curl

changed: [10.0.1.11]

TASK [Unpack archive] **********************************************************
changed: [cassandra.node0]
 [WARNING]: Consider using unarchive module rather than running tar

changed: [10.0.1.11]

TASK [Fix ownership] ***********************************************************
changed: [10.0.1.11]
changed: [cassandra.node0]

TASK [Remove previous] *********************************************************
changed: [cassandra.node0]
changed: [10.0.1.11]

TASK [Make Java available for system] ******************************************
changed: [10.0.1.11]
changed: [cassandra.node0]

TASK [Clean up] ****************************************************************
changed: [cassandra.node0]
changed: [10.0.1.11]

PLAY RECAP *********************************************************************
10.0.1.11                  : ok=6    changed=6    unreachable=0    failed=0   
cassandra.node0            : ok=6    changed=6    unreachable=0    failed=0   


```

### Resources
* http://blog.scottlowe.org/2015/12/24/running-ansible-through-ssh-bastion-host/ on Scott's Weblog
* https://alexbilbie.com/2014/07/using-ansible-with-a-bastion-host/ by Alex Bilbie
* https://medium.com/@paulskarseth/ansible-bastion-host-proxycommand-e6946c945d30#.u9j1nowx2 by Paul Skarseth
* http://blog.scottlowe.org/2015/11/21/using-ssh-bastion-host/
* https://10mi2.wordpress.com/2015/01/14/using-ssh-through-a-bastion-host-transparently/
* http://www.ipaddressguide.com/cidr


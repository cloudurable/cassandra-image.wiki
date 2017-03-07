#### Status extreme rough draft, mostly just notes at this point. 
### Scope
Multi AZs, EC2Snitch


### Modifying CloudFormation

#### vpc.json - renamed subnetPrivate to subnetPrivate1, and added subnetPrivate2.
```javascript
{
  "AWSTemplateFormatVersion": "2010-09-09",
  "Description": "Setup VPC for Cassandra Cluster for Cassandra Database",

  "Outputs": {
...
    "subnetPrivate2Out": {
      "Description": "Subnet Private Id",
      "Value": {
        "Ref": "subnetPrivate2"
      },
      "Export": {
        "Name": {
          "Fn::Sub": "${AWS::StackName}-subnetPrivate2"
        }
      }
    },
  "Resources": {
...
    "subnetPrivate2": {
      "Type": "AWS::EC2::Subnet",
      "Properties": {
        "CidrBlock": "10.0.2.0/24",
        "AvailabilityZone": "us-west-2b",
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
            "Value": "Private subnet2"
          }
        ]
      }
...
    "subnetPrivate2AclAssociation": {
      "Type": "AWS::EC2::SubnetNetworkAclAssociation",
      "Properties": {
        "NetworkAclId": {
          "Ref": "networkACL"
        },
        "SubnetId": {
          "Ref": "subnetPrivate2"
        }
      }
    },
...
   "subnetPrivate2RouteTableAssociation": {
      "Type": "AWS::EC2::SubnetRouteTableAssociation",
      "Properties": {
        "RouteTableId": {
          "Ref": "routeTablePrivate"
        },
        "SubnetId": {
          "Ref": "subnetPrivate"
          "Ref": "subnetPrivate2"
        }
      }
    },
...
```

Notice that private subnet is in the AZ `us-west-2b` (subnet 1 is in AZ `us-west-2a`), and it has the
CIDR block `10.0.2.0/24` (subnet 1 has CIDR block `10.0.3.0/24`).

#### vpc.json - subnetPrivate2 in different AvailabilityZone
```
    "subnetPrivate2": {
      "Type": "AWS::EC2::Subnet",
      "Properties": {
        "CidrBlock": "10.0.2.0/24",
        "AvailabilityZone": "us-west-2b",
        "VpcId": {
          "Ref": "vpcMain"
        },
```

### Update the stack 

#### update-vpc-cloudformation.sh
```sh
#!/usr/bin/env bash
set -e

source bin/ec2-env.sh

aws --region ${REGION} s3 cp cloud-formation/vpc.json s3://$CLOUD_FORMER_S3_BUCKET
aws --region ${REGION} cloudformation update-stack --stack-name ${ENV}-vpc-cassandra \
--template-url "https://s3-us-west-2.amazonaws.com/$CLOUD_FORMER_S3_BUCKET/vpc.json" \

```

#### Running update-vpc-cloudformation.sh
```sh
bin/update-vpc-cloudformation.sh 
upload: cloud-formation/vpc.json to s3://cloudurable-cloudformer-templates/vpc.json
{
    "StackId": "arn:aws:cloudformation:us-west-2:821683928919:stack/dev-vpc-cassandra/39987f10-0303-11e7-b054-50a686be7356"
}

```

### Side Note: Update failed
The update failed because we renamed `subnetPrivate` to `subnetPrivate1`. And then there was a conflict with the CIDR addresses. We went into the AWS CloudFormation GUI and deleted the stack manually. The moral of that story is if you plan to have multiple subnets (future subnets), then get the naming down correctly so you can update (faster) instead of delete and re-create the stack (much longer). 

### Side Note: Delete failed too
Deleting the CloudFormation stack that has a NATGateway takes a long time. It is like watching a complete baseball game with no beer, and 6 extra innings. Also I stop my instances at the end of a workday and they were preventing a security group or two from getting deleted which were in turn preventing the VPC and subnets from being deleted. I had to go terminate the instances. Also sometimes manually deleting a VPC through the AWS GUI console gives more detailed error messages than deleting through the CloudFormation GUI. After manually attempting a VPC delete, fixing the problem of instances being stopped instead of terminated, I then went back and ran delete from the CloudFormation GUI and it worked. 

### Creating the VPC with CloudFormation (recreate)

#### run-vpc-cloudformation.sh - create our cloudformation stack with an extra AZ
```
#!/usr/bin/env bash
set -e

source bin/ec2-env.sh

aws --region ${REGION} s3 cp cloud-formation/vpc.json s3://$CLOUD_FORMER_S3_BUCKET
aws --region ${REGION} cloudformation create-stack --stack-name ${ENV}-vpc-cassandra \
--template-url "https://s3-us-west-2.amazonaws.com/$CLOUD_FORMER_S3_BUCKET/vpc.json" 

```

#### Run run-vpc-cloudformation.sh to recreate the VPC
```sh
bin/run-vpc-cloudformation.sh 
upload: cloud-formation/vpc.json to s3://cloudurable-cloudformer-templates/vpc.json
{
    "StackId": "arn:aws:cloudformation:us-west-2:821683928919:stack/dev-vpc-cassandra/f40d2dc0-0379-11e7-8ebb-503aca41a035"
}

```

#### get output variable and edit `bin/ec2-env.sh` to match.
```sh
$ aws cloudformation describe-stacks --stack-name dev-vpc-cassandra | jq .Stacks[].Outputs[]
{
  "Description": "Subnet Private Id",
  "OutputKey": "subnetPrivate1Out",
  "OutputValue": "subnet-7bf75abc"
}
{
  "Description": "Subnet Private Id",
  "OutputKey": "subnetPrivate2Out",
  "OutputValue": "subnet-e2e56abc"
}
{
  "Description": "Subnet Public Id",
  "OutputKey": "subnetPublicOut",
  "OutputValue": "subnet-7af75abc"
}
{
  "Description": "Cassandra Database Node security group for Cassandra Cluster",
  "OutputKey": "securityGroupCassandraNodesOut",
  "OutputValue": "sg-48ffdabc"
}
{
  "Description": "Security Group Bastion for managing Cassandra Cluster Nodes with Ansible",
  "OutputKey": "securityGroupBastionOut",
  "OutputValue": "sg-4affdabc"
}
```

Modify env to match. 

#### bin/ec2-env.sh - Modify subnets and security groups to match
```
#!/bin/bash
set -e


export REGION=us-west-2
export ENV=dev
export KEY_PAIR_NAME="cloudurable-$REGION"
export PEM_FILE="${HOME}/.ssh/${KEY_PAIR_NAME}.pem"
export SUBNET_PUBLIC=subnet-7af75abc
export SUBNET_PRIVATE1=subnet-7bf75abc
export SUBNET_PRIVATE1=subnet-e2e56abc
export CLOUD_FORMER_S3_BUCKET=cloudurable-cloudformer-templates

export BASTION_NODE_SIZE=t2.small
export BASTION_SECURITY_GROUP=sg-4affdabc
export BASTION_AMI=ami-6db33abc
export BASTION_EC2_INSTANCE_NAME="bastion.${ENV}.${REGION}"
export BASTION_DNS_NAME="bastion.${ENV}.${REGION}.cloudurable.com."

export CASSANDRA_NODE_SIZE=m4.large
export CASSANDRA_AMI=ami-6db33abc
export CASSANDRA_SECURITY_GROUP=sg-48ffdabc
...
```





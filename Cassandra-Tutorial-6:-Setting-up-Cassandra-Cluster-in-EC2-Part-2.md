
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

### Update failed
The update failed because we renamed `subnetPrivate` to `subnetPrivate1`. And then there was a conflict with the CIDR addresses. We went into the AWS CloudFormation GUI and deleted the stack manually. The moral of that story is if you plan to have multiple subnets (future subnets), then get the naming down correctly so you can update (faster) instead of delete and re-create the stack (much longer). Deleting the CloudFormation stack that has a NATGateway takes a long time. It is like watching a complete baseball game with no beer, and 6 extra innings. 


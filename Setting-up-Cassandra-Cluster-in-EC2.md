
### Creating a simple VPC with 1 private subnet and 1 public subnet

We descibe the process here, but we have a script (CloudFormation template) to save you the trouble.
Let's create a new VPC. To start things off, you can use the [AWS VPC creation wizard](http://docs.aws.amazon.com/AmazonElastiCache/latest/UserGuide/AmazonVPC.CreatingVPC.html). 
Before you do that, create an elastic IP, which you will use for the [NatGateway](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/vpc-nat-gateway.html).
 
First created a new EIP to associate with the new VPC. The wizard will ask you to select a VPC template, pick the one with one private network and one public network. It will ask you for the EIP id for the NatGateway. 

Don't worry, we did all of this and created a CloudFormation script which we will cover in a bit, you can 
use the CloudFormation script instead of the Wizard, but we want to describe how we created the CloudFormation template.   Use wizard, it says it is waiting for a Nat Gateway, but the NatGateway seems to be waiting for a subnet, but it is not. All you need is the EIP to give the wizard, it creates the NatGateway for you. 

After you are done creating something in AWS/EC2 that you want to automate. Do the following.
Tag all of the resources, VPC, NAT gateway, etc. For this we used `cloudgen=cassandra-test`

Then you want to start up the [AWS CloudFormer](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-using-cloudformer.html).
 
3rd option down on home page of cloud formation. 
Select CloudFormer from list of templates. 

Launch 
CloudFormer (sample template) from AWS CloudFormation. 


Run this CloudFormation template to create a CloudFormation template. 

Look into outputs. 

First time I created it the username and password did not work. 

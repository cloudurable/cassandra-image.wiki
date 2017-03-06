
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

```
 


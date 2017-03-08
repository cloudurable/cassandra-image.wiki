In the previous *Cassandra Cluster tutorial*, we setup a Cassandra cluster that works in two AZs. 
In this *Cassandra Cluster tutorial*, we will pick up where the last one left off and connect two regions. 
You might recall that regions are datacenters with the `Cassandra Database` `Ec2Snitch` and racks are Amazon Availability Zones (AZs). Now it is time to have more than one datacenter, i.e., it is time to run our Cassandra cluster in more than one AWS region. 

The Cassandra Database `Ec2MultiRegionSnitch` snitch uses public IP designated in the `broadcast_address` of the Cassandra YAML config. Specifying the broadcast_address allow the *Cassandra Cluster* to connect to another *AWS region* which acts like a second datacenter. 

Like before we want to configure the cassandra.yaml, to the listen_address of the private IP address of the *Cassandra node*. Now we also want to set the `broadcast_address` to the public IP address of the *Cassandra node EC2 instance*.

This will connect the Cassandra Cluster nodes in one *AWS region* to bind to nodes in another AWS/region (Cassandra datacenter). For traffic in the same AWS region/Casandra datacenter, Cassandra switches to the private IP after establishing a connection.

Just like in the last tutorial we will use the `cassandra-cloud` project to generate the cassandra.yaml config.
We can get the `broadcast_address` with `curl http://instance-data/latest/meta-data/public-ipv4`.

We have to ensure that the `storage_port` or `ssl_storage_port` (Cassandra yaml) is routable and open. This means for this Cassandra Cluster tutorial that we will need to launch our Cassandra clusters in the public subnet (unless you have a VPC gateway setup). 

### Relaunch Cassandra Cluster Nodes in public subnet
I am not a fan of this, but unless we are using a private VPC gateway, we will need to launch our nodes into public subnets. This means we will need to lock down access to the Cassandra Cluster Security Group (AWS firewall). We could also lock down the Network ACL, but will leave that as an exercise for the reader.

Also calling the subnet for clusters `subnetPrivate1` and `subnetPrivate2`, does make no sense any longer so let's rename them to `subnetCluster1` and `subnetCluster2`.  We don't need a NatGateway any longer since the Cassandra nodes will live in a public subnet (even saying this hurts me). We will also need to create a new route table for the clusters and route the InternetGateway via this new route table. 

> If you did not get this already, the only time I would use `Ec2MultiRegionSnitch` is if first you are using a Customer VPN Gateway (Amazon VPC VPN to a AWS Customer Gateway).

#### vpc.json - CloudFormation
```javascript
```
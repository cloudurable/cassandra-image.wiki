The `cassandra-image` project creates CentOS/Cassandra images for docker, virtualbox/vagrant and AWS/EC2. It is nice to use vagrant and/or docker for local development. At this time it is hard to develop [systemd](https://www.freedesktop.org/wiki/Software/systemd/) services using Docker so we use [Vagrant](https://www.vagrantup.com/). 

The `cassandra-image` project packages [systemd utilities](http://cloudurable.com/blog/systemd-dependencies/index.html) 
* [to monitor the OS and send metrics](https://github.com/cloudurable/metricsd) to [AWS CloudWatch](https://aws.amazon.com/cloudwatch/) metrics
* [to monitor logs from the OS and send them](https://github.com/cloudurable/systemd-cloud-watch) to [AWS CloudWatch logs](http://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html).
* to monitor logs from Cassandra and send them to [AWS CloudWatch Logs](https://aws.amazon.com/cloudwatch/details/).
* to monitor ***Cassandra*** stats and send them to [AWS CloudWatch Metrics](http://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ec2-metricscollected.html)


The [cassandra-image](https://github.com/cloudurable/cassandra-image) project uses the [Cassandra cloud project](https://github.com/cloudurable/cassandra-cloud) to configure Cassandra running in instances to aid in setting up the cluster. 


With this in mind, let's setup Vagrant to launch a Cassandra cluster locally.

We are going to setup three nodes as follows that use our provision scripts to install Cassandra and utilities:
* 192.168.50.4 node0
* 192.168.50.5 node1
* 192.168.50.5 node2

#### Setup network of boxes.
```ruby

Vagrant.configure("2") do |config|


  # Use CentOS 7
  config.vm.box = "centos/7"

  # Setup 4 cpus and 3096 MB of memory for each instance
  config.vm.provider "virtualbox" do |vb|
       vb.memory = "3096"
       vb.cpus = 4
  end

  # Run the provision install scripts
  config.vm.provision "shell", inline: <<-SHELL
        sudo /vagrant/scripts/000-vagrant-provision.sh
  SHELL


  config.vm.define "node0" do |node0|
    ...
    # Node 0 is 192.168.50.4
    node0.vm.network "private_network", ip: "192.168.50.4"
   ...
  end

  config.vm.define "node1" do |node1|
    ...
    # Node 1 is 192.168.50.5
    node1.vm.network "private_network", ip: "192.168.50.5"
    ...
  end

  config.vm.define "node2" do |node2|
    ...
    # Node 2 is 192.168.50.6
    node2.vm.network "private_network", ip: "192.168.50.6"
  end
```


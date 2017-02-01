The `cassandra-image` project creates CentOS/Cassandra images for docker, virtualbox/vagrant and AWS/EC2. It is nice to use vagrant and/or docker for local development. At this time it is hard to develop [systemd](https://www.freedesktop.org/wiki/Software/systemd/) services using Docker so we use [Vagrant](https://www.vagrantup.com/). 

The `cassandra-image` project packages [systemd utilities](http://cloudurable.com/blog/systemd-dependencies/index.html) 
* [to monitor the OS and send metrics](https://github.com/cloudurable/metricsd) to [AWS CloudWatch](https://aws.amazon.com/cloudwatch/) metrics
* [to monitor logs from the OS and send them](https://github.com/cloudurable/systemd-cloud-watch) to [AWS CloudWatch logs](http://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html).
* to monitor logs from Cassandra and send them to [AWS CloudWatch Logs](https://aws.amazon.com/cloudwatch/details/).
* to monitor ***Cassandra*** stats and send them to [AWS CloudWatch Metrics](http://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ec2-metricscollected.html)


The [cassandra-image](https://github.com/cloudurable/cassandra-image) project uses the [Cassandra cloud project](https://github.com/cloudurable/cassandra-cloud) to configure Cassandra running in instances. 


With this in mind, let's setup Vagrant to launch a Cassandra cluster locally.

Cassandra writes to four areas 
* commit logs
* SSTable 
* an index file
* a bloom filter

The compaction process of SSTable data makes heavy use of the disk.
`LeveledCompactionStrategy` may need 10 to 20% overhead.
`SizeTieredCompactionStrategy` worse case is 50% overhead needed to perform compaction.

It makes sense if possible to have commit logs on a separate disk if using magnetic disks. 
`SSTables` are written to in streams but are read from using random access if data not found in cache.
`SSTables` can benefit from SSD drives. 

Magnetic disks in EC2 have greater throughput but less IOPS which is good for `SSTables` compaction but not good for random reads. 

If you use RAID, RAID 0, which focuses on speed, is sufficient for Cassandra because Cassandra has replication and data-safety built-in. 

[XFS](https://en.wikipedia.org/wiki/XFS) is the preferred file system since it has very little size constraints (`sudo mkfs.xfs -K /dev/xvdb`) and excels at writing in parallel. 

Until recently using Cassandra and AWS EBS was not a good idea. The latest generation of EBS-optimized instances offer a good mix of performance and for many use cases rivaling instance storage. One still has to keep an eye out for issues with EBS like poor throughput, performance degrading over time, and instances not cleanly dying. EC2 instances we use tend to be from the M4 family and the I2 family. M4 is AWS EC2s newest generation of general purpose instances with EBS optimized storage whilst the I2 family includes fast SSD-backed instance storage optimized for very high random I/O performance. I2s provide high IOPS at a low cost. For tiny read/writes benchmarking i2 EC2 instances are better instances than m4s (EC2 instances) at 8x the read speed. For medium read/writes, m4 are equivalent (EBS optimized) but at 8x less cost than i2s.  There has been some reports of EBS storage degrading over time. But for 8x the cost, and with some monitoring and replication, you could automate the retirement of degrading EC2 instances using optimized EBS that are degrading. 

References:

* Azar, Jean-Paul (2016-11-7). Data safety with EBS - Backup/Recovery - Cloudurable Blog.
* Azar, Jean-Paul (2016-11-7). Amazon Elastic Compute Cloud (Amazon EC2) - Cloudurable Blog. http://cloudurable.com/blog/aws-ec2/index.html
* Slater, Ben  (2015-10-8). Cassandra on AWS EBS Infrastructure - Instaclustr Blog. https://www.instaclustr.com/blog/2015/10/28/cassandra-on-aws-ebs-infrastructure/
* Neeraj, Nishant (2015-03-26). Mastering Apache Cassandra - Second Edition (Kindle Locations 2700-2701). Packt Publishing. Kindle Edition. Chapter 4 Deploying a Cluster. 




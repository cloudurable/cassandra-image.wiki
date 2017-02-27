[Ansible](https://www.ansible.com/) is an essential ***DevOps*** tool for managing backups and rolling upgrades Cassandra in AWS/EC2. A nice aspect of Ansible is that it uses ssh so you do not have to install an agent to use Ansible. 

The first article in this series was about setting up a Cassandra [cluster with Vagrant](http://cloudurable.com/blog/cassandra-image-vagrant-cluster-example/index.html) (also appeared on DZone with some additional content [DZone Setting up a Cassandra Cluster with Vagrant](https://dzone.com/articles/setting-up-a-cassandra-cluster-with-vagrant). The second article in this series was about [setting up SSL for a Cassandra cluster using Vagrant](http://cloudurable.com/blog/cassandra-image-vagrant-cluster-example/index.html) (which also appeared with more content as [DZone Setting up a Cassandra Cluster with SSL](https://dzone.com/articles/setting-up-a-cassandra-cluster-with-ssl)). You don't actually need those articles to follow along, but they might provide a lot of context. You can find the source for the first and second article at our [Cloudurable Cassandra Image for Docker, AWS and Vagrant](https://github.com/cloudurable/cassandra-image).


## Create key for test cluster

In order to use Ansible, we will need to setup ssh keys as Ansible uses ssh instead of running an agent on each server like Chef and Puppet. 


The tool ***ssh-keygen*** manages authentication keys for ***ssh***(secure shell).  The utility ***ssh-keygen*** generates RSA or DSA keys for SSH (secure shell) protocol version 1 and 2.  You can specify the key type with the -t option. 

#### bin/setupkeys-cassandra-security.sh
```sh
CLUSTER_NAME=test
...
ssh-keygen -t rsa -C "your_email@example.com" -N "" -C "setup for cloud" \
 -f "$PWD/resources/server/certs/${CLUSTER_NAME}_rsa"

chmod 700 "$PWD/resources/server/certs/"*
cp "$PWD/resources/server/certs/"* ~/.ssh
...

```

Let's break that down. 

We use ***ssh-keygen*** to create a private key that we will use to log into our boxes.

#### ssh-keygen to create private key for ssh
```
ssh-keygen -t rsa -C "your_email@example.com" -N "" -C "setup for cloud" \
 -f "$PWD/resources/server/certs/${CLUSTER_NAME}_rsa"
```

Then we restrict the access to the file of the key otherwise ansible, ssh and scp (secure copy) will not let us use it. 
#### Change the access of the key
```

chmod 400 "$PWD/resources/server/certs/"*

```
The above `chmod 400` changes the cert files so only the owner can read the file. This makes sense. The certification file should be private to the user. 

#### Copy keys to area where it will be copied by provisioning
```
cp "$PWD/resources/server/certs/"* ~/.ssh
```

The above just puts the files where are provisioners (we use Packer and Vagrant) can pick them up and deploy them with the image. 

Locally we are using Vagrant to launch a cluster to do some tests on our laptop. 
We also use Packer and *aws* command line tools to create EC2 AMIs (and Docker images), but that is not covered in this article. 

## Create a bastion server

Eventually we would like to use a ***bastion server*** that is a ***public subnet*** to send commands to our Cassandra nodes that are in a ***private subnet*** in EC2. For local testing we setup a bastion server, which is really well explained in this [guide to Vagrant and Ansible](https://sysadmincasts.com/episodes/45-learning-ansible-with-vagrant-part-2-4). 

We used [Learning Ansible with Vagrant (Part 2/4)](Learning Ansible with Vagrant (Part 2/4)) as a guide for some of the setup we performed. It is a good source of Ansible and Vagrant knowledge for DevOps. Their ***mgmt*** node corresponds to what we call a ***bastion*** server.  Notable difference is we are using CentOS 7 not Ubuntu, and we made some slight syntax updates to some of the Ansible commands that we are using.

We added a ***bastion server*** to our Vagrant config as follows:

#### Vagrantfile

```ruby

  # Define Bastion Node
  config.vm.define "bastion" do |node|
            node.vm.network "private_network", ip: "192.168.50.20"
            node.vm.provider "virtualbox" do |vb|
                   vb.memory = "256"
                   vb.cpus = 1
            end


            node.vm.provision "shell", inline: <<-SHELL
                yum install -y epel-release
                yum update -y
                yum install -y  ansible

                mkdir /home/vagrant/resources
                cp -r /vagrant/resources/* /home/vagrant/resources/

                mkdir -p ~/resources
                cp -r /vagrant/resources/* ~/resources/

                mkdir  -p  /home/vagrant/.ssh/
                cp /vagrant/resources/server/certs/*  /home/vagrant/.ssh/

                sudo  /vagrant/scripts/002-hosts.sh

                ssh-keyscan node0 node1 node2  >> /home/vagrant/.ssh/known_hosts


                mkdir ~/playbooks
                cp -r /vagrant/playbooks/* ~/playbooks/
                sudo cp /vagrant/resources/home/inventory.ini /etc/ansible/hosts
                chown -R vagrant:vagrant /home/vagrant
            SHELL
```

The bastion server which could be on a public subnet in AWS in a VPC uses the `ssh-keyscan` to add nodes that we setup in the host file into `/home/vagrant/.ssh/known_hosts`.

#### Running ssh-keyscan
```
ssh-keyscan node0 node1 node2  >> /home/vagrant/.ssh/known_hosts
```

This is to get around the problem of needing to verify nodes, and getting this: `The authenticity of host ... can't be established. ... Are you sure you want to continue connecting (yes/no)? no` when we are trying to run ansible command line tools.


## Modify the Vagrant provision script 
Since we are using provision files to create different types of images (Docker, EC2 AMI, Vagrant/VirtualBox), then we use a provision script specific to ***vagrant***.

In this vagrant provision script, we call another provision script to setup a hosts file.

#### 000-vagrant-provision.sh
```
mkdir  -p  /home/vagrant/.ssh/
cp /vagrant/resources/server/certs/*  /home/vagrant/.ssh/
...

scripts/002-hosts.sh
echo RUNNING TUNE OS

```

The provision script `002-hosts.sh` configures `/etc/ssh/sshd_config/sshd_config` to allow public key auth.
Then it restarts the daemon for ssh communication `sshd`.

LEFT OFF HERE.

#### scripts/002-hosts.sh
```
#!/bin/bash
set -e



## Copy csqlshrc file that controls csqlsh connections to ~/.cassandra/cqlshrc.
mkdir ~/.cassandra
cp ~/resources/home/.cassandra/cqlshrc ~/.cassandra/cqlshrc

## Allow password login to ssh.
sed -ie 's/#PubkeyAuthentication no/PubkeyAuthentication yes/g' /etc/ssh/sshd_config

## System control restart sshd daemon to take sshd_config into effect.
systemctl restart sshd

# Create host file so it is easier to ssh from box to box
cat >> /etc/hosts <<EOL

192.168.50.20  bastion

192.168.50.4  node0
192.168.50.5  node1
192.168.50.6  node2
192.168.50.7  node3
192.168.50.8  node4
192.168.50.9  node5
EOL
```



#### Working with ansible from bastion

```sh
$ vagrant ssh bastion
```



First setup ssh-agent and add keys to it.

#### Start ssh-agent and add keys
```
$ ssh-agent bash
$ ssh-add ~/.ssh/test_rsa
```

#### Ansible Ping server
```sh
$ ansible node0 -m ping
```

Output
```
node0 | SUCCESS => {
    "changed": false, 
    "ping": "pong"
}

```



#### Ansible Ping servers

```sh
$ ansible nodes  -m ping
```

Output
```
node0 | SUCCESS => {
    "changed": false, 
    "ping": "pong"
}
node2 | SUCCESS => {
    "changed": false, 
    "ping": "pong"
}
node1 | SUCCESS => {
    "changed": false, 
    "ping": "pong"
}

```

## Setting up my MacOSX to run Ansible against instances

Move to the where you checked out the [project](https://github.com/cloudurable/cassandra-image).

```sh
cd ~/github/cassandra-image
```

#### Add bastion, node0, etc. to /etc/hosts
```sh
$ cat /etc/hosts

### Used for ansible/ vagrant
192.168.50.20  bastion
192.168.50.4  node0
192.168.50.5  node1
192.168.50.6  node2
192.168.50.7  node3
192.168.50.8  node4
192.168.50.9  node5

```

#### Add keys to known_hosts to avoid prompts
```sh
$ ssh-keyscan node0 node1 node2  >> ~/.ssh/known_hosts

```


#### Start ssh-agent and add keys
```
$ ssh-agent bash
$ ssh-add ~/.ssh/test_rsa
```

#### Notice the ansible.cfg file and inventory.ini file in the project dir

```
$ cd ~/github/cassandra-image

$ cat ansible.cfg 
[defaults]
hostfile = inventory.ini

cat inventory.ini 
[nodes]
node0 ansible_user=vagrant
node1 ansible_user=vagrant
node2 ansible_user=vagrant


```

Ansible will use these. 



#### Ansible Ping server
```sh
$ ansible node0 -m ping
```

Output
```
node0 | SUCCESS => {
    "changed": false, 
    "ping": "pong"
}

```



#### Ansible Ping servers

```sh
$ ansible nodes  -m ping
```

Output
```
node0 | SUCCESS => {
    "changed": false, 
    "ping": "pong"
}
node2 | SUCCESS => {
    "changed": false, 
    "ping": "pong"
}
node1 | SUCCESS => {
    "changed": false, 
    "ping": "pong"
}

```

## Resources

* http://www.slideshare.net/DataStax/cassandra-backups-and-restorations-using-ansible-joshua-wickman-knewton-c-summit-2016
* https://sysadmincasts.com/episodes/45-learning-ansible-with-vagrant-part-2-4
* https://github.com/cloudurable/cassandra-image

## Cluster set up

1. We need to install aws cluster config tool

```
sudo easy_install cfncluster
# then configure it
cfncluster configure

# Fill appropriate names and keys

Cluster Template [mycluster]:

AWS Access Key ID []:
AWS Secret Access Key ID []:
AWS Region ID []:
VPC Name [myvpc]:
Acceptable Values for Key Name:
    some keys
Key Name []:
VPC ID []:
# you may see subnets in aws console network & security / network interfaces
Acceptable Values for Master Subnet ID:
    subnet-9k284a6f
    subnet-1k01g357
    subnet-b921nv04
Master Subnet ID []:
```
2. You need also edit configuration in ~/.cfncluster/config.
    If you want specify the number of computing nodes, you need to add field `initial_queue_size`. Default is 2. All nodes default are on free tier.
   
    You should also specify the `base_os` option for your copmpute nodes. I had to choose centos7, as there is only ubuntu 14.04 on aws, but cluster checker does not support it.

All options of configuration are [here](http://cfncluster.readthedocs.io/en/latest/configuration.html)

``` 
#then create cluster
cfncluster create mycluster
#It take some time to create a cluster
```
You can see the status of deployment on aws console.

4. You should also correct the security group of cluster on aws console. You should open ssh ports there. It's done in order to connect from master to slaves via ssh.

5. Now you can connect to master node via ssh with appropriate key.

Now you should copy you package with Inter Cluster Checker on master node, unpack it and install it.

You will be asked about license and the target of installation. In target of installation you can specify the list of machines to install. You should specify list of public DNS of worker nodes(like ec2-SOMEIP-AWSREGION.compute.amazonaws.com).

Found out that with aws it's impossible to install simultaniousely. As I understood, it happens because of aws. Intel Cluster Checker wants to have root access to nodes. But aws gives users only sudos.
This problem was discussed [here](https://software.intel.com/en-us/forums/intel-clusters-and-hpc-technology/topic/610648) (Cluster Checker is built on Parallel Studio)
### Running cluster checker
```
# first configure it with in-box config
source /opt/intel/some-path/bin/clkcvars.sh

#edit the nodefile. You should fill there the hostnames of nodes (not ips, but DNS names)
#run the data collection process
clck-collect -a -f nodefile
File /home/centos/nodefile does not contain accessible nodes. Please check your 
cluster description file
```
Well, I had to install Checker on all nodes manually. Then, it came out that, I had to correct the security group of aws, because aws term "all open protocols" is likely not to imply ssh protocol. Here I hoped that everything is ok, but I got that.

```
............................................................................................................................................................ec2-54-245-155-72.us-west-2.compute.amazonaws.com: Connection to ec2-54-245-155-72.us-west-2.compute.amazonaws.com closed by remote host.
pdsh@ip-172-31-25-203: ec2-54-245-155-72.us-west-2.compute.amazonaws.com: ssh exited with exit code 255
ec2-54-149-170-122.us-west-2.compute.amazonaws.com: Connection to ec2-54-149-170-122.us-west-2.compute.amazonaws.com closed by remote host.
pdsh@ip-172-31-25-203: ec2-54-149-170-122.us-west-2.compute.amazonaws.com: ssh exited with exit code 255
ec2-54-245-39-133.us-west-2.compute.amazonaws.com: Connection to ec2-54-245-39-133.us-west-2.compute.amazonaws.com closed by remote host.
pdsh@ip-172-31-25-203: ec2-54-245-39-133.us-west-2.compute.amazonaws.com: ssh exited with exit code 255
ec2-54-218-126-217.us-west-2.compute.amazonaws.com: The following command has timed out and will be killed: CLCK_TIMEOUT=60 /sbin/service --status-all
................pdsh@ip-172-31-25-203: ec2-54-245-155-72.us-west-2.compute.amazonaws.com: ssh exited with exit code 255
pdsh@ip-172-31-25-203: ec2-54-218-126-217.us-west-2.compute.amazonaws.com: ssh exited with exit code 255
pdsh@ip-172-31-25-203: ec2-54-149-170-122.us-west-2.compute.amazonaws.com: ssh exited with exit code 255
pdsh@ip-172-31-25-203: ec2-54-245-39-133.us-west-2.compute.amazonaws.com: ssh exited with exit code 255
```
I don't know what to do here. My current idea is to try use only four identical nodes without cfncluster, because its security network policy can't live with the requirements of Cluster Checker.


As I've seen in [user' guide to Intel Cluster Checker](https://software.intel.com/sites/default/files/managed/ab/ff/intel-cluster-checker-users-guide.pdf), it includes some benchmarks inside. So I just have to launch it with appropriate config.
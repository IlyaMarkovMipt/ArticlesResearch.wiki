## Cluster set up
We need to install aws cluster config tool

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
Acceptable Values for Master Subnet ID:
    subnet-9k284a6f
    subnet-1k01g357
    subnet-b921nv04
Master Subnet ID []:

#then create cluster
cfncluster create mycluster
#It take some time to create a cluster 
```

If you want specify the number of computing nodes, you need to add field `initial_queue_size` in file ~/.cfncluster/config. Default is 2. All nodes default are on free tier.
All options of configuration are [here](http://cfncluster.readthedocs.io/en/latest/configuration.html)

You should also specify the base_os option for your copmute nodes. I had to choose centos7, as there are only ubuntu 14.04 on aws, but cluster checker does not support it.

Then you should see the master node IP. But I was always catching SSL Errors about the connection, so I have seen the new instances in AWS console.
Then you can connect to master node via ssh. 

Then you should copy you package with Inter Cluster Checker on master node, unpack it and install it.

You will be asked about license and the target of installation. In target of installation you can specify the list of machines to install. But that I got, when I tried to install easily.

It was some trouble with aws. My compute node were all terminated.
```
File /home/centos/nodefile does not contain accessible nodes. Please check your 
cluster description file  
```

As I've seen in [user' guide to Intel Cluster Checker](https://software.intel.com/sites/default/files/managed/ab/ff/intel-cluster-checker-users-guide.pdf), it includes some benchmarks inside. So I just have to launch it with appropriate config.
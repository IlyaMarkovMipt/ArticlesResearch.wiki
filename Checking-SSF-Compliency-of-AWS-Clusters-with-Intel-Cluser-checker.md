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

Then you get the cluster master node's IP
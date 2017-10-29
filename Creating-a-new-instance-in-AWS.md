## Creating an AWS instance

This is the current EC2 instances. These are not currently using the elastic IP addresses defined in the Resources tab of the OpsWorks Stack for production, but I think eventually we will want to define those.
(https://imgur.com/xlW6JtO)

I have created recent images of the two servers that we don't have access to in case we want to start instances from the images. We still won't be able to login to these.
(https://imgur.com/lz27J0G)

We also have snapshots of those volumes in case we find that we need them.
(https://imgur.com/WLdXHBh)

I removed the two instances from the bicycle-touring-companion OpWorks Stack and added two new instances that will start in the us-east-1a availability zone. The servers have new city names which are arlington and seattle.
(https://imgur.com/KvuP1Ec)

I executed the Setup command on the Stack.


## Changes to be made to new instance

Modifications that must be executed on a fresh instance:

1. Install updated version of node to Program Files directory on VM (NOT x86 Program Files)
2. Remove references to old version of node from path/Program Files directory

New files can NOT be installed through web browser on the default Administrator account. New admin accounts were created to facilitate the downloading of new programs. Refer to Drive documentation/John for more info.


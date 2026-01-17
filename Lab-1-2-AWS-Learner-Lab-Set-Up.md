> ***

## Overview of Lab 1 2: AWS Learner-Lab Set-Up

In this lab the goals are to get a basic understanding how how to create a keypair, and to create a security group on AWS.


***

## Steps In Order

### Creating a Keypair

Go to Amazon EC2 Console and from there select EC2 from the services pane

In the navigation pane choose Key Pairs, then choose create key pair

For name pick something you will remember

For file format chose pem, this will allow you to SSH into the instance.

Choose create key pair

The private key file will be automatically downloaded by your browser and the name will be whatever you chose earlier.

**Save the private key file in a safe place this is the only chance for you to save the private key.**

### creating a security group

First find the public IPv4 address of your local computer, I just searched on google "what is my IP address" and that will give it. If you are connecting though an ISP or from behind a firewall without a static IP address you also need to find the range of IP addresses used by client computers. For our labs we use /24 for public ip

In the Amazon EC2 console look and see what region is selected, security groups are specific to a region so you should select the same region in which the keypair was created

in the navigation panel select Security Groups and Choose create security group

For basic details enter a name for the new security group and add a description

in the VPC list select your default VPC for the Region

For inbound rules choose Add rule to create the following rules 
 
Choose HTTP from the Type list and make sure that Source is set to Anywhere (0.0.0.0/0).

Choose HTTPS and  make sure that Source is set to Anywhere (0.0.0.0/0).

Choose SSH and in the Source box choose Custom and specify the public IPv4 address of your network in CIDR notation using the IP network you documented above ( Format example: 203.0.113.0/24).
  

And then Choose Create Security Group


**Both are now Created**


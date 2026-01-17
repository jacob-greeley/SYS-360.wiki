***

## Overview of Lab 1 1: Accessing the AWS Sandbox in Cloud Foundations Course

This is one of the first of many labs for the year, and its purpose is to Learn about the AWS Academy Terminal, AWS Academy Console, and How to Launch an EC2 Instance.

***

## Steps In Order

### 1

**From Within the AWS Console Home**

Search EC2 at the top

Go to EC2 Dashboard

Look and click on Instances from the side menu

The "Launch instances" button will take you to a page called "Launch an Instance"

Use Jacob for the Name field under "Names and Tags" section

Make sure Amazon Linux, t3.micro free tier, and vockey is set

Create a new Security Group that allows Inbound SSH from anywhere

Then Launch a Instance, it might take a few minutes to initialize!

### 2

**SSH to new Instance**

From within the AWS Console home click details in the top right and a credentials window will open

Choose to download as PEM to save the labsuser.pem file

usually it will be downloaded to the downloads folder on your computer

open PowerShell and get to the downloads folder "cd ~/downloads"

Now go to the AWS Management Console and in the EC2 service, choose Instances and check the box next to the instance you want to connect to

In the Description tab copy the IPv4 Public IP 

return to powershell and run "ssh -i labsuser.pem ec2-user@<public-ip>"

When prompted to allow a first connection click yes

**Now you Should be successfully SSHd into the Instance**

***

## Things I did not know 

PEM file

It is a container format that could include just the public certificate (like Apache installs, and CA certificate files), or may just include an entire certificate chain including public key, private key, and root certificates. It also can encode a CSR (Certificate Signing Request) as the PKCS10 format can be translated into PEM. PEM also stand for Privacy Enhanced Mail, its a failed method for secure email but the container format it used still lives on and is a base64 translation of the x509 ASN.1 keys.

   PKCS10 Format?

It is a standard format for CSR which is a message sent to a CA to request a digital certificate. It contains your public key, indentifying information like name, organization, and country, it is also digitally signed with your private key to prove ownership allowing the CA to ussye a trusted X.509 certificate.

   x509 ASN.1 keys?

Abstract Syntax Notion One, it defines text rules which describe format of some data structures and is used in most of cryptography standards. X.509 standard is built on an IDL known as ASN.1 with the help of this the X.509 certificate format uses associated public and private key pairs for encrypting and decrypting a message.



EC2 - what does it mean?

EC2 stands for Amazon Elastic Compute Cloude, its a AWS service that provides secure, resizable compute capacity (instances) in the cloud that allow you to rent virtual machines to run applications its pay only for what you use and you can easily scale resources up or down as needed.



*** 

## Links Used

[.pem file info](https://serverfault.com/questions/9708/what-is-a-pem-file-and-how-does-it-differ-from-other-openssl-generated-key-file)

[x.509 info](https://www.geeksforgeeks.org/computer-networks/x-509-authentication-service/)

[EC2 info](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
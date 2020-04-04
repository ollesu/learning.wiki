### Security groups in EC2

SSH for admin access
HTTP for web traffic

Create a key pair to stop other people access your instance. 

• Use `chmod 400 filename` to protect it from accidental overwriting or removal, grans only read permissions to the file. 
• Run `ssh <awsusername@ec2IPaddress> -i <keyPairFile>` to connect to EC2 instance.
• Run `sudo su` to elevate your privileges to a root user.
• Type `yum update` to update your ec2 instance. 
• To turn the EC2 server into a web server, install Apache with `yum install httpd -y`
• To make sure Apache comes back if we terminate and then restart an EC2 instance, type `chkconfig httpd on`. 
• `service httpd status` 
• `cd /var/www/html` is the root directory of the web server. 
• Use `cd ~/.aws` to access hidden directory of your EC2 instance with config and credentials info. 

Roles are preferred from a security perspective. Roles are controlled by policies. Roles are universal and you can apply them across several instances. Roles allow you to not use Access Key IDs and Secret Access Keys. 


## Elastic Load Balancers

Three types of load balancers in AWS:
1. Application Load Balancer - OSI Layer 7, smart application-aware routing, best suited for HTTP & HTTPS traffic. 
2. Network Load Balancer - OSI Layer 4. Really fast performance and speed (most expensive). Best for TCP traffic. Can handle millions of requests per seconds with low latency.  
3. Classic Load Balancer - not recommended. Can use layer 4 and layer 7 load balancing, but not as intelligent as above (X-Forwarded-For and sticky sessions). If application stops responding, the ELB responds with a `504` (so something below the LB is broken). 

### X-Forwarded-For 

When user makes a DNS request and the balancer is hit, it takes a private IP address and sends this on to the EC2 instance (which can only see the private IP address). However, to find the location of the user (ie IPv4 address of your end user), look in this header!

## Route 53

Connect your domain name with 3 different endpoints: EC2, LB and S3 buckets. 

Create a record set, just like a telephone book record. 
Naked domain name or zone apex record - domain name without `www`. 


## Encrypting EBS volumes

If an EBS volume was created from encrypted snapshots, it'll be automatically encrypted. Otherwise, if it was created from unencrypted snapshots, it is not encrypted by default. 

Run `lsblk` to see all EBS volumes on the EC2 instance.

Run `file -s/dev/<ebsName>` to see whether there is already a file system on your newly created ESB volume. To create one,  `mkfs -t ext4 /dev/<ebsName>`. 

You can create a file directory in your root directory (/) with `mkdir <filesystemName>`.`Mount /dev/<ebsName> /<filesystemName>`. 

To unmount, `umount -d /dev/<ebsName>`. 

Create snapshot -> create a new EBS volume with this snapshot.

You can encrypt a root volume in two ways:

1. Through operating system;
2. Through creating a snapshot, making a copy of this snapshot, which will give you an option to encrypt this copy. 

You can create an image (Amazon Machine Image) from an EBS snapshot to deploy a new EC2 instance with an encrypted root volume. 

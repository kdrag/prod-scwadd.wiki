# Quick Start

The following prerequisite conditions are assumed:

* Amazon AWS is the installation account.
* Registration with PG&E’s SMD service as a third party, at https://sharemydata.pge.com/#login
* Upload SSL cert
* Perform two SMD tests to be approved as third party
* Prepare the launch script
* Edit scwadd-ec2-launch-user-data.txt
* Rename file to scwadd-ec2-lauch-user-data.bash

Given that the above conditions have been met, SCWADD is run by initiating an EC2 instance on AWS, and copying the public IPv4 URL to the third party portal page, under third party redirect URL of https://sharemydata.pge.com/#login, under managing registration page.

## Steps to configure AWS EC2 instance for SCWADD
* Launch instance of EC2, and select the first “Amazon Linux 2 AMI, 64-bit (x86), “Free Tier Eligible” version.
* Select t2.micro, Free tier eligible, from the list of t2 instances.
* Go to “Configure Instance Details” and scroll down to “Advanced Details”.
* For “User data”, select “As file” and choose your locally stored and edited (Edit of the content is explained in separate section) scwadd-ec2-launch-user-data.bash file.
* Accept as default for configuration until “Configure Security Group”. Add ports 80 (http) & 443 (https). If desired, add 22 (ssh) but know that you will be required to have an ssh key set up with AWS in the region that runs your instance of EC2.
Review and Launch. If ssh is selected, you will be prompted to select the key-value pair for the shared key between AWS and your local environment.

When an EC2 instance is run, it takes some minutes for the Status check of the EC2 instance to pass all its checks; the Public IPv4 DNS value will be populated and should look something like “ec2-ip1-ip2-ip3-ip4-us-{region}-n.compute.amazonaws.com”, where IPv4 address is “ip1.ip2.ip3.ip4”. Copy this onto your clipboard.

In the manage registration dashboard of sharemydata.pge.com/#login, paste the Public IPv4 DNS with “/OAuthCallback” appended, in the third party redirect URL field. This will register the callback of ShareMyData to your instance of EC2 running SCWADD.

The secure directory http://ec2-ip1-ip2-ip3-ip4-us-{region}-n.compute.amazonaws.com/output will contain the customer authorized data, accessible by the preconfigured username and password for the directory access from the bash file.
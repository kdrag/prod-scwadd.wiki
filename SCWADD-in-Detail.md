ShareMyData Client Web Application Data Download (SCWADD) tool is a client web application running server side Javascript using NodeJS and applying the ExpressJS application framework. It uses AXIOS library to perform HTTP request/responses and interacts with PG&E’s ShareMyData API service.

SCWADD runs on a Linux-based environment, and the current code is written with Amazon Web Services Elastic Cloud Computing (AWS EC2) in mind; the environment that SCWADD assumes is a Linux server running Docker container with NGINX proxy gateway.

SCWADD is executed in the Docker container with a BASH script upon initialization of EC2 virtual server. The BASH script is prototyped in a template in GITHUB here.

The main code of SCWADD is in the GITHUB repository, under /src/server.js and less than 500 lines of code. The code executes the following features:

* Initiate Authentication with PG&E
* Follow-up authorization by customer with bearer token processing
* Pull customer name to use in filename later
* Pull authorization information
* Pull one year worth of electric usage data
* Close (cancel) the authorization
* Store the pulled data in a CSV file with the customer’s name and timestamp of transaction
* Make the CSV file downloadable by registered third party

## Launch BASH Script Description

The BASH script is described below scwadd-ec2-launch-user-data.txt. This script’s file extension needs to be renamed from txt -> bash for use on AWS EC2 instance initialization.

—————————————————————————————————————

\# !/bin/bash

yum update -y

yum install docker git -y

service docker start

usermod -a -G docker ec2-user

curl -L https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose

chmod +x /usr/local/bin/docker-compose

git clone https://github.com/kdrag/prod-scwadd

cd prod-scwadd

git checkout master

\# These URL values can be modified for different environments

echo “

SMD_AUTH_BASE_URL=https://sharemydata.pge.com/myAuthorization

REDIRECT_BASE_URL=$(/opt/aws/bin/ec2-metadata -p | sed ‘s/public-hostname: /http:\/\//g’)

PGE_API_BASE_URL=https://api.pge.com

PGE_API_BASE_AUTHORIZE_URL=https://api.pge.com/datacustodian/oauth/v2/authorize

PGE_API_BASE_TOKEN_URL=https://api.pge.com/datacustodian/oauth/v2/token

\# CLIENT_ID value from ShareMyData portal

CLIENT_ID=

\# CLIENT_SECRET value from ShareMyData portal

CLIENT_SECRET=

” >> /prod-scwadd/.env

\# CERTIFICATE value from SSL

echo “

” >> /prod-scwadd/ssl/certs/certificate.crt

\# PRIVATE KEY value from SSL

echo “

” >> /prod-scwadd/ssl/private/private.key

mkdir -p nginx/config/auth

\# insert username:{SHA} between the “” below, where username is some string value, and is given by

\# using a tool such as from https://hostingcanada.org/htpasswd-generator/ to help create the encoding.

echo “” >> prod-scwadd/nginx/config/auth/htpasswd

docker-compose up –build -d

—————————————————————————————————————-

The BASH script file is very important to autoconfigure the EC2 instance and get SCWADD running. There are specific items in the model BASH file that need to be specified by you.

CLIENT ID: value obtained from SMD third party portal registration management page
* CLIENT_ID=insert value here

CLIENT SECRET: value obtained from SMD third party portal registration management page
* CLIENT_SECRET=insert value here

CERTIFICATE value from SSL
* echo “insert value here” >> /prod-scwadd/ssl/certs/certificate.crt

PRIVATE KEY value from SSL
* echo “insert value here” >> /prod-scwadd/ssl/private/private.key

USERNAME/PASSWORD for Data Access directory: insert username:{SHA} between the “” below, where username is some string value, and is given by using a tool such as from https://hostingcanada.org/htpasswd-generator/ to help create the encoding
* echo “insert value here” >> /prod-scwadd/nginx/conf/auth/htpasswd

## Code Description
The following describes each portion of server.js for its functionality.

### Initializations and Definitions
### Authentication with PG&E
### Getting Access Token based on Authorization
### Getting Customer Name
### Getting Energy Usage Data
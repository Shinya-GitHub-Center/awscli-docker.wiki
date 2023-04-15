# Deploying WordPress via shell script and aws commands (required to login to web and db server)
![aws-icons-01](https://user-images.githubusercontent.com/129726604/232223039-678c4a6b-9141-4747-af98-1930d62f968c.jpg)

**Architecture Diagram :**
![aws-arch-01](https://user-images.githubusercontent.com/129726604/232223055-0b751c30-ebc9-4b4f-b06a-b11bea908bcf.jpg)
## Create basic VPC and basic EC2 instances into your AWS account
### @aws-cli container
Please execute the following shell script from awscli container. Do not forget to modify the Custom Variables first.
* The REGION value has to be the same as the logged in region in this container.
* Warning : Each VPC must obtain each unique 1st and 2nd octet pairing, with the 3rd and 4th octets always have to be set to 0
* Warning : The pair of 1st and 2nd octets has to be the same among VPC, Public Subnet CIDR, Private Subnet CIDR, and Private IP Addresses (e.g. if you created CIDR 10.5.0.0/16 with your VPC, you can not create 10.6.10.0/24 with the public subnet)
* [Reference site 1](https://www.manning.com/books/amazon-web-services-in-action-second-edition) : [Reference site 2](https://qiita.com/hyj624117615/items/420991512e94ab46221b) : [Reference site 3](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/vpc-subnets-commands-example.html)

`vim aws-iaas-basic.sh` `bash ./aws-iaas-basic.sh`
```
#!/bin/bash
set -eu

# Automatic AWS infrastructure building tool
# Suitable for a basic LAMP environment such as WordPress

# This script will create 1 VPC on a 1 specific Region,
# 1 Public Subnet and 1 Private Subnet on a 1 specific availability zone,
# 1 Internet Gateway, 2 Route Tables associated with public and private subnet,
# 1 default (private) Security Group, 1 public (SSH/HTTP/HTTPS) Security Group,
# 1 Network ACL, 1 key pair (private key is automatically stored in the local directory),
# 1 EC2 instance creating at public subnet, and 1 EC2 instance creating at private subnet

# Reference : https://www.manning.com/books/amazon-web-services-in-action-second-edition
# Reference : https://qiita.com/hyj624117615/items/420991512e94ab46221b
# Reference : https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/vpc-subnets-commands-example.html

# Custom Variables
# (Each VPC must obtain each unique 1st and 2nd octet pairing, with the 3rd and 4th octets always have to be set to 0)
# (The pair of 1st and 2nd octets has to be the same among VPC, Pub Subnet CIDR, Pvt Subnet CIDR, and Private IP Addresses)
#########################################################
VPC_CIDR="10.0.0.0/16"
PRJ_NAME="myblog"
PUBLIC_SUBNET="10.0.10.0/24"
PRIVATE_SUBNET="10.0.20.0/24"
SSH_CIDR="0.0.0.0/0"
REGION="us-east-1"
AZ="a"
KEY_NAME="myblogkey"
# Please use Ubuntu Server for your instances (not Amazon Linux)
# Find your desired AMI Image from below
# https://cloud-images.ubuntu.com/locator/ec2/
AMI_ID="ami-0b9a603c10937a61b"
INST_TYPE="t2.micro"
PVTIP_ADDR_INSTWEB="10.0.10.83"
PVTIP_ADDR_INSTDB="10.0.20.83"
# Set this value to "true" if Elastic IP Address is required for the web server 
EIP_CHECK="false"
#########################################################

# Main Script from here

echo "Creating VPC and more..."
# Create VPC and return VPC_ID
VPC_ID=$(aws ec2 create-vpc --cidr-block "${VPC_CIDR}" --query Vpc.VpcId --output text)
# Attach a tag to the created VPC
aws ec2 create-tags --resources "${VPC_ID}" --tags Key=Name,Value="${PRJ_NAME}-vpc"

# Create Public Subnet and return PUBLIC_SUBNET_ID
PUBLIC_SUBNET_ID=$(aws ec2 create-subnet --vpc-id "${VPC_ID}" --cidr-block "${PUBLIC_SUBNET}" --availability-zone "${REGION}${AZ}" --query Subnet.SubnetId --output text)
# Attach a tag to the created Public Subnet
aws ec2 create-tags --resources "${PUBLIC_SUBNET_ID}" --tags Key=Name,Value="${PRJ_NAME}-subnet-public-${REGION}${AZ}"

# Create Private Subnet and return PRIVATE_SUBNET_ID
PRIVATE_SUBNET_ID=$(aws ec2 create-subnet --vpc-id "${VPC_ID}" --cidr-block "${PRIVATE_SUBNET}" --availability-zone "${REGION}${AZ}" --query Subnet.SubnetId --output text)
# Attach a tag to the created Private Subnet
aws ec2 create-tags --resources "${PRIVATE_SUBNET_ID}" --tags Key=Name,Value="${PRJ_NAME}-subnet-private-${REGION}${AZ}"

# Create Internet Gateway and return IGW_ID
IGW_ID=$(aws ec2 create-internet-gateway --query InternetGateway.InternetGatewayId --output text)
# Attach a tag to the created Internet Gateway
aws ec2 create-tags --resources "${IGW_ID}" --tags Key=Name,Value="${PRJ_NAME}-igw"
# Connect Internet Gateway to the created VPC
aws ec2 attach-internet-gateway --vpc-id "${VPC_ID}" --internet-gateway-id "${IGW_ID}"

# Create Route Table for public subnet
PUBLIC_RTB_ID=$(aws ec2 create-route-table --vpc-id "${VPC_ID}" --query RouteTable.RouteTableId --output text)
# Attach a tag to the created Route Table for public subnet
aws ec2 create-tags --resources "${PUBLIC_RTB_ID}" --tags Key=Name,Value="${PRJ_NAME}-rtb-public"
# Associate the created Route Table with public subnet
RTBASSOC_PUB_ID=$(aws ec2 associate-route-table  --subnet-id "${PUBLIC_SUBNET_ID}" --route-table-id "${PUBLIC_RTB_ID}" --output text)

# Create Route Table for private subnet
PRIVATE_RTB_ID=$(aws ec2 create-route-table --vpc-id "${VPC_ID}" --query RouteTable.RouteTableId --output text)
# Attach a tag to the created Route Table for private subnet
aws ec2 create-tags --resources "${PRIVATE_RTB_ID}" --tags Key=Name,Value="${PRJ_NAME}-rtb-private-${REGION}${AZ}"
# Associate the created Route Table with private subnet
RTBASSOC_PVT_ID=$(aws ec2 associate-route-table  --subnet-id "${PRIVATE_SUBNET_ID}" --route-table-id "${PRIVATE_RTB_ID}" --output text)

# Create a new Security Group intended for attaching to the web server EC2 instance
NEW_SG_ID=$(aws ec2 create-security-group --group-name "addition" --description "Security group for SSH, HTTP, and HTTPS accesses" --vpc-id "${VPC_ID}" --output text)
# Add custom inbound rules
SGR_SSH_ID=$(aws ec2 authorize-security-group-ingress --group-id "${NEW_SG_ID}" --protocol tcp --port 22 --cidr "${SSH_CIDR}")
SGR_HTTP_ID=$(aws ec2 authorize-security-group-ingress --group-id "${NEW_SG_ID}" --protocol tcp --port 80 --cidr 0.0.0.0/0)
SGR_HTTPS_ID=$(aws ec2 authorize-security-group-ingress --group-id "${NEW_SG_ID}" --protocol tcp --port 443 --cidr 0.0.0.0/0)
# Extract the created VPC's default Security Group ID
DEF_SG_ID=$(aws ec2 describe-security-groups --query "SecurityGroups[*].GroupId" --filters Name=vpc-id,Values="${VPC_ID}" Name=group-name,Values=default --output text)

# Add Internet Gateway Route for public subnet route table
ROUTE_IGW_BOOLEAN=$(aws ec2 create-route --route-table-id "${PUBLIC_RTB_ID}" --destination-cidr-block 0.0.0.0/0 --gateway-id "${IGW_ID}" --output text)

# So that the web server instance can automatically receive a dynamic public IP address upon launching
aws ec2 modify-subnet-attribute --subnet-id "${PUBLIC_SUBNET_ID}" --map-public-ip-on-launch

# Enable DNS hostname and DNS resolution for the created VPC
aws ec2 modify-vpc-attribute --region "${REGION}" --vpc-id "${VPC_ID}" --enable-dns-hostnames '{"Value":true}'
aws ec2 modify-vpc-attribute --region "${REGION}" --vpc-id "${VPC_ID}" --enable-dns-support '{"Value":true}'

#########################################################
# Create key pair file used for instance access
KEY_CHECK=$(aws ec2 describe-key-pairs --filters Name=key-name,Values="${KEY_NAME}" --query "KeyPairs[*].KeyPairId" --output text)
if [ -z "${KEY_CHECK}" ]; then
    aws ec2 create-key-pair \
    --key-name "${KEY_NAME}" \
    --key-type rsa \
    --key-format pem \
    --query "KeyMaterial" \
    --output text > ~/.ssh/keyfiles/"${KEY_NAME}".pem
else
    echo "Error : The keypair ${KEY_NAME} already exists."
    echo "Change the key Name and try again."
    exit 1
fi

# Change permission for the created key
chmod 600 ~/.ssh/keyfiles/"${KEY_NAME}".pem

# Create EC2 instance for web server
INSTWEB_ID=$(aws ec2 run-instances \
           --region "${REGION}" \
           --image-id "${AMI_ID}" --count 1 \
           --instance-type "${INST_TYPE}" --key-name "${KEY_NAME}" \
           --subnet-id "${PUBLIC_SUBNET_ID}" --private-ip-address "${PVTIP_ADDR_INSTWEB}" \
           --security-group-ids "${NEW_SG_ID}" "${DEF_SG_ID}" \
           --private-dns-name-options "EnableResourceNameDnsARecord=true" \
           --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value='${PRJ_NAME}-i-web'}]" \
           --query Instances[0].InstanceId --output text)

# Create EC2 instance for database server
INSTDB_ID=$(aws ec2 run-instances \
           --region "${REGION}" \
           --image-id "${AMI_ID}" --count 1 \
           --instance-type "${INST_TYPE}" --key-name "${KEY_NAME}" \
           --subnet-id "${PRIVATE_SUBNET_ID}" --private-ip-address "${PVTIP_ADDR_INSTDB}" \
           --security-group-ids "${DEF_SG_ID}" \
           --private-dns-name-options "EnableResourceNameDnsARecord=true" \
           --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value='${PRJ_NAME}-i-db'}]" \
           --query Instances[0].InstanceId --output text)

# Return to prompt only after both instances successfully running
echo "Waiting for ${INSTWEB_ID} and ${INSTDB_ID} to be running..."
aws ec2 wait instance-running --instance-ids "${INSTWEB_ID}" "${INSTDB_ID}"

# Execute only if EIP_CHECK value is set to "true"
if [ "${EIP_CHECK}" == "true" ]; then
    # Create Elastic IP Address for the web server
    EIP_ALLOC_ID=$(aws ec2 allocate-address --domain vpc --query AllocationId --output text)
    # Attach a tag to the created Elastic IP Address
    aws ec2 create-tags --resources "${EIP_ALLOC_ID}" --tags Key=Name,Value="${PRJ_NAME}-eip-${REGION}${AZ}"
    # Associate the created Elastic IP address with the target instance
    EIP_ASSOC_ID=$(aws ec2 associate-address --instance-id "${INSTWEB_ID}" --allocation-id "${EIP_ALLOC_ID}")
fi
```
## Create NAT Gateway for a temporary internet connection via private subnet
* Warning : It is strongly advisable to delete NAT Gateway as soon as you have finished this WordPress setting up (the reason is AWS will steal your precious $$$$ if you leave NAT Gateway alive)
### @aws-cli container
1. First of all, please execute the following command to identify the target's VPC ID.
```
aws ec2 describe-vpcs --output json | jq '.Vpcs[] | { VpcName : .Tags[].Value, VpcID : .VpcId, CIDR : .CidrBlock, OwnerID : .OwnerId }'
```
2. Then, paste it into the following script's Custom Variables (TARGET_VPC_ID) and execute the shell script

`vim create-nat.sh` `bash ./create-nat.sh`
```
#!/bin/bash
set -eu

# Create NAT Gateway for a temporary internet connection from database server

# Custom Variables
#########################################################
TARGET_VPC_ID="vpc-xxxxxxxxxxxxxxx"
#########################################################

# Main Script from here
echo "Creating NAT Gateway..."

# Create Elastic IP Address
ALLOC_ID=$(aws ec2 allocate-address --domain vpc --query AllocationId --output text)
# Attach a tag to the created Elastic IP Address
aws ec2 create-tags --resources "${ALLOC_ID}" --tags Key=Name,Value="temp-my-intcon-eip"

# Extract the target's public subnet ID
TARGET_PUBSUB_ID=$(aws ec2 describe-subnets --query "Subnets[*].SubnetId" --filters Name=vpc-id,Values="${TARGET_VPC_ID}" Name=tag:Name,Values=*public* --output text)
# Create NAT Gateway
NAT_ID=$(aws ec2 create-nat-gateway --subnet-id "${TARGET_PUBSUB_ID}" --allocation-id "${ALLOC_ID}" --query NatGateway.NatGatewayId --output text)
# Attach a tag to the created NAT Gateway
aws ec2 create-tags --resources "${NAT_ID}" --tags Key=Name,Value="temp-my-intcon-nat"
# Wait until NAT Gateway is completely available
echo "Waiting for ${NAT_ID} to be available..."
aws ec2 wait nat-gateway-available --nat-gateway-ids "${NAT_ID}"

# Extract the target's route table ID
TARGET_RTB_ID=$(aws ec2 describe-route-tables --query "RouteTables[*].RouteTableId" --filters Name=vpc-id,Values="${TARGET_VPC_ID}" Name=tag:Name,Values=*private* --output text)
# Add NAT Gateway route to private subnet route table
ROUTE_NAT_BOOLEAN=$(aws ec2 create-route --route-table-id "${TARGET_RTB_ID}" --destination-cidr-block 0.0.0.0/0 --nat-gateway-id "${NAT_ID}" --output text)
```
## Database and WordPress installation into the each EC2 instance
### @aws-cli container
1. Modify `~/.ssh/config` file to suit to your environment :e.g.
```
# in order to keep connection for all hosts
Host *
    ServerAliveInterval 60
    TCPKeepAlive yes

# myblog web server
Host web
    HostName 12.34.56.78
    User ubuntu
    IdentityFile /home/aws-iam/.ssh/keyfiles/myblogkey.pem

# myblog database server - using ProxyJump
Host db
    HostName 10.0.20.83
    User ubuntu
    IdentityFile /home/aws-iam/.ssh/keyfiles/myblogkey.pem
    ProxyJump web
```
* Web server's HostName is a public IP address, which is allocated from the instance in a public subnet
* Database server's HostName is a private IP address, which is allocated from the instance in a private subnet
2. Connect to the database server (you will be asked for a confirmation at the first time of connection, just type yes!)
```
ssh <db_server_host>
```
For example,
```
ssh db
```
### @Database server
1. Create the shell script file using for database installation : `vim db-init.sh`
```
#!/bin/bash

# Shell Variables (Modify here)
DB_NAME="wp_aws_server"
DB_USER="aws"
DB_PASSWORD="aws0000"
DB_CHARSET="utf8mb4"
DB_COLLATE="utf8mb4_0900_ai_ci"

# Main Shell Script (No need to modify) 
apt-get update && apt-get install -y mysql-server
mysql -u root -e "CREATE DATABASE ${DB_NAME} DEFAULT CHARACTER SET ${DB_CHARSET} COLLATE ${DB_COLLATE};"
mysql -u root -e "CREATE USER '${DB_USER}'@'%' IDENTIFIED BY '${DB_PASSWORD}';"
mysql -u root -e "GRANT ALL PRIVILEGES ON ${DB_NAME}.* TO '${DB_USER}'@'%';"
sed -i -e '$a #\n\[mysqld\]\nbind-address = 0.0.0.0\nmysqlx-bind-address = 0.0.0.0' /etc/mysql/my.cnf
#sed -i "s/bind-address.*/bind-address = 0.0.0.0/" /etc/mysql/mysql.conf.d/mysqld.cnf
systemctl enable mysql
systemctl restart mysql
```
2. Execute the shell script file (with sudo) to install and initialize database
```
sudo bash ./db-init.sh
```
3. Go back to the aws-cli container
```
exit
```
### @aws-cli container
1. Connect to the web server
```
ssh <web_server_host>
```
For example,
```
ssh web
```
### @Web server (install apache, php and wordpress)
1. Create the shell script file using for wordpress installation : `vim wp-init.sh`
```
#!/bin/bash

# Main Shell Script (No need to modify)
apt-get update && apt-get install -y \
apache2 php php-mysql php-curl \
php-gd php-mbstring php-xml php-xmlrpc \
php-soap php-intl php-zip mysql-client

wget https://wordpress.org/latest.tar.gz
tar xzf latest.tar.gz
rm latest.tar.gz
rm -rf /var/www/html/
mv wordpress/ /var/www/html/
sed -i '/<Directory \/var\/www\/>/,/<\/Directory>/ s/AllowOverride None/AllowOverride All/' \
/etc/apache2/apache2.conf
#sed -i -e "s/AllowOverride None/AllowOverride All/g" /etc/apache2/apache2.conf
chown -R www-data:www-data /var/www/html/

systemctl enable apache2
systemctl restart apache2
```
2. Execute the shell script file (with sudo) to install and initialize WordPress
```
sudo bash ./wp-init.sh
```
3. Go back to the aws-cli container
```
exit
```
### @Your web browser
1. Connect to the apache root document directory in order to proceed WordPress initial setting
```
http://<public_IP_address_of_the_web_server>
```
For example,
```
http://12.34.56.78
```
2. Enter your database connection details: e.g.
    * Database Name (set the same as DB_NAME in the db-init.sh): wp_aws_server
    * Username (set the same as DB_USER in the db-init.sh) : aws
    * Password (set the same as DB_PASSWORD in the db-init.sh) : aws0000
    * Database Host (private IP address of the db server): 10.0.20.83
    * Table Prefix : myblog_
3. Set your blog details and logging in: e.g.
    * Site Title: myblog
    * Username: wp-user
    * Password: wp-user
    * Confirm Password: Check
    * Your Email: hoge-at-example.com
    * Search engine visibility: Check
4. Set up finished, Congrats!
## Delete NAT Gateway
### @aws-cli container
1. First of all, please execute the following command to identify the target's VPC ID.
```
aws ec2 describe-vpcs --output json | jq '.Vpcs[] | { VpcName : .Tags[].Value, VpcID : .VpcId, CIDR : .CidrBlock, OwnerID : .OwnerId }'
```
2. Then, paste it into the following script's Custom Variables (TARGET_VPC_ID) and execute the shell script

`vim delete-nat.sh` `bash ./delete-nat.sh`
```
#!/bin/bash
set -eu

# Delete NAT Gateway created for a temporary internet connection from a private subnet

# Custom Variables
#########################################################
TARGET_VPC_ID="vpc-xxxxxxxxxxxxxxx"
#########################################################

# Main Script from here
echo "Deleting NAT Gateway..."

# Extract NAT Gateway ID
NAT_ID=$(aws ec2 describe-route-tables --query RouteTables[*].Routes[*].NatGatewayId --filters Name=vpc-id,Values="${TARGET_VPC_ID}" --output text)
# Delete NAT Gateway
DEL_NAT_ID=$(aws ec2 delete-nat-gateway --nat-gateway-id "${NAT_ID}" --output text)

# Extract Route Table ID where NAT route was created
PRIVATE_RTB_ID=$(aws ec2 describe-route-tables --query "RouteTables[*].RouteTableId" --filters Name=route.nat-gateway-id,Values="${NAT_ID}" --output text)
# Delete NAT Gateway route
aws ec2 delete-route --route-table-id "${PRIVATE_RTB_ID}" --destination-cidr-block 0.0.0.0/0

# Wait until NAT Gateway is completely deleted
echo "Waiting for ${NAT_ID} to be deleted..."
aws ec2 wait nat-gateway-deleted --nat-gateway-ids "${NAT_ID}"

# Extract Allocation ID
ALLOC_ID=$(aws ec2 describe-nat-gateways --query "NatGateways[*].NatGatewayAddresses[*].AllocationId" --filter Name=nat-gateway-id,Values="${NAT_ID}" --output text)
# Delete EIP Address used for NAT Gateway connection
aws ec2 release-address --allocation-id "${ALLOC_ID}"
```
## If the public IP Address has been changed... (in case of no Elastic IP Address created)
Everytime you stop any instances and re-run them, you will encounter this issue, you can not access to the WordPress site anymore.  
The problem is that the WordPress database remembered the previous IP Address, and it has to be changed to a newly generated public IP Address to solve this.
1. Close the WordPress web browser
2. Renew the public IP address in the `~/.ssh/config` file (@aws-cli container)
3. Login to the web server by `ssh web` or `mssh ubuntu@<target_instance_id>`
4. Add the following definitions between `/* Add any custom values between this line and the "stop editing" line. */` and `/* That's all, stop editing! Happy publishing. */` lines of the `wp-config.php` file

`sudo vim /var/www/html/wp-config.php`
```
/** Auto-renew site address everytime public IP address has been changed */
$PUB_IP_ADDR = `curl -s 'http://169.254.169.254/latest/meta-data/public-ipv4'`;

/** The address where WordPress core files reside */
define( 'WP_HOME', 'http://' . $PUB_IP_ADDR );

/** The address for people to type in to reach WordPress */
define( 'WP_SITEURL', 'http://' . $PUB_IP_ADDR );
```
5. On your browser, access to the WordPress site with newly generated public IP address
```
http://<new_public_ip_address>/wp-admin
```
## Delete EC2 instances, key pair, VPC and its dependencies
### @aws-cli container
1. First of all, please execute the following command to identify this project's Instances IDs and Key Name.
```
aws ec2 describe-instances --filters Name=instance-state-name,Values=pending,running,stopping,stopped --output json | jq '.Reservations[] | { InstanceName : .Instances[].Tags[].Value, InstanceID : .Instances[].InstanceId, KeyName : .Instances[].KeyName, OwnerID : .OwnerId }'
```
2. Please fill in the values for the web server's Instance ID, the database server's Instance ID, and Key Name, then run the shell script (if you do not want to delete key pair, please leave blank with KeyName's value)

`vim delete-iaas-basic.sh` `bash ./delete-iaas-basic.sh`
```
#!/bin/bash
set -eu

# Delete EC2 instances, key pair, VPC and its dependencies

# Custom Variables
#########################################################
TARGET_INSTWEB_ID="i-xxxxxxxxxxxxxxx"
TARGET_INSTDB_ID="i-xxxxxxxxxxxxxxx"
# Leave blank at KEY_NAME value if you don't want to delete key pair
KEY_NAME=""
#########################################################

# Main Script from here
echo "Preparing for deletion..."

# Extract IDs required for the upcoming deletion of the target VPC and dependencies
VPC_ID=$(aws ec2 describe-instances --filters Name=instance-id,Values="${TARGET_INSTWEB_ID}" --query "Reservations[*].Instances[*].VpcId" --output text)
NEW_SG_ID=$(aws ec2 describe-security-groups --filters Name=vpc-id,Values="${VPC_ID}" Name=group-name,Values=addition --query "SecurityGroups[*].GroupId" --output text)
PUBLIC_SUBNET_ID=$(aws ec2 describe-instances --filters Name=instance-id,Values="${TARGET_INSTWEB_ID}" --query "Reservations[*].Instances[*].SubnetId" --output text)
PRIVATE_SUBNET_ID=$(aws ec2 describe-instances --filters Name=instance-id,Values="${TARGET_INSTDB_ID}" --query "Reservations[*].Instances[*].SubnetId" --output text)
PUBLIC_RTB_ID=$(aws ec2 describe-route-tables --filters Name=association.subnet-id,Values="${PUBLIC_SUBNET_ID}" --query "RouteTables[*].Associations[*].RouteTableId" --output text)
PRIVATE_RTB_ID=$(aws ec2 describe-route-tables --filters Name=association.subnet-id,Values="${PRIVATE_SUBNET_ID}" --query "RouteTables[*].Associations[*].RouteTableId" --output text)
IGW_ID=$(aws ec2 describe-internet-gateways --filters Name=attachment.vpc-id,Values="${VPC_ID}" --query "InternetGateways[*].InternetGatewayId" --output text)
PUBIP_ADDR=$(aws ec2 describe-instances --filters Name=instance-id,Values="${TARGET_INSTWEB_ID}" --query "Reservations[*].Instances[*].NetworkInterfaces[*].Association.PublicIp" --output text)
ALLOC_ID=$(aws ec2 describe-addresses --filters Name=public-ip,Values="${PUBIP_ADDR}" --query "Addresses[*].AllocationId" --output text)
NAT_ID=$(aws ec2 describe-nat-gateways --filter Name=vpc-id,Values="${VPC_ID}" Name=state,Values=pending,failed,available --query "NatGateways[*].NatGatewayId" --output text)

# If NAT Gateway is existing in the target VPC, terminate this procedure
if [ -n "${NAT_ID}" ]; then
    echo "NAT Gateway is still activated."
    echo "Please execute the deleting nat shell script prior to this procedure."
    exit 1
fi

# Delete EC2 instances
echo "Deleting EC2 instances..."
OUTPUT=$(aws ec2 terminate-instances --instance-ids "${TARGET_INSTWEB_ID}" "${TARGET_INSTDB_ID}")
# Wait until the target instances are completely deleted
echo "Waiting for ${TARGET_INSTWEB_ID} and ${TARGET_INSTDB_ID} to be deleted..."
aws ec2 wait instance-terminated --instance-ids "${TARGET_INSTWEB_ID}" "${TARGET_INSTDB_ID}"

# Delete key pair from remote and local
if [ -n "${KEY_NAME}" ]; then
    echo "Deleting key pair..."
    aws ec2 delete-key-pair --key-name "${KEY_NAME}"
    rm -f ~/.ssh/keyfiles/"${KEY_NAME}".pem
fi

# Delete VPC and its dependencies
echo "Deleting VPC and dependencies..."
if [ -n "${ALLOC_ID}" ]; then
    # Delete EIP Address only if allocated to the web server
    aws ec2 release-address --allocation-id "${ALLOC_ID}"
fi
aws ec2 delete-security-group --group-id "${NEW_SG_ID}"
aws ec2 delete-subnet --subnet-id "${PUBLIC_SUBNET_ID}"
aws ec2 delete-subnet --subnet-id "${PRIVATE_SUBNET_ID}"
aws ec2 delete-route-table --route-table-id "${PUBLIC_RTB_ID}"
aws ec2 delete-route-table --route-table-id "${PRIVATE_RTB_ID}"
aws ec2 detach-internet-gateway --internet-gateway-id "${IGW_ID}" --vpc-id "${VPC_ID}"
aws ec2 delete-internet-gateway --internet-gateway-id "${IGW_ID}"
aws ec2 delete-vpc --vpc-id "${VPC_ID}"
```

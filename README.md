# N-2-AWS--public-network
Create VPC, Subnet, Route Table and Launch EC2 and internet gateway


VPC → Subnet → Route Table → Internet Gateway → EC2

# Step 1: Login to AWS

Open AWS Management Console.

Login with your IAM user / root account.

In the search bar, type VPC and open the VPC Dashboard.

# Step 2: Create VPC

Click Create VPC.

Select VPC only.

Enter details:

Name: my-vpc

IPv4 CIDR block: 10.0.0.0/16

Tenancy: Default

Click Create VPC.

Now your private network is ready.

# Step 3: Create Subnet

In the VPC dashboard, click Subnets.

Click Create subnet.

Fill details:

VPC: my-vpc

Subnet name: my-subnet

Availability Zone: choose any (ex: ap-south-1a)

IPv4 CIDR block: 10.0.1.0/24

Click Create subnet.

The subnet is now part of the VPC.

# Step 4: Create Route Table

Go to Route Tables in the VPC dashboard.

Click Create route table.

Enter details:

Name: my-route-table

VPC: my-vpc

Click Create route table.

# Step 5: Associate Route Table with Subnet

Select my-route-table.

Click Subnet Associations tab.

Click Edit subnet associations.

Select my-subnet.

Click Save associations.

Now the subnet uses this route table.

# Step 6: Create Internet Gateway

Go to Internet Gateways.

Click Create Internet Gateway.

Name it my-igw.

Click Create.

Now attach it:

Select my-igw.

Click Actions → Attach to VPC.

Select my-vpc.

# Step 7: Add Route to Internet

Go back to Route Tables.

Select my-route-table.

Click Routes → Edit routes.

Click Add route.

Enter:

Destination: 0.0.0.0/0

Target: Internet Gateway → my-igw

Click Save changes.

Now the subnet can reach the internet.

# Step 8: Launch EC2 Instance

Go to EC2 Dashboard.

Click Launch Instance.

Enter details:

Name: my-ec2

AMI: Amazon Linux

Instance type: t2.micro (free tier)

Network settings:

VPC: my-vpc

Subnet: my-subnet

Auto assign Public IP: Enable

Create or select Key Pair.

Click Launch Instance.

# Step 9: Connect to EC2

Go to Instances.

Select my-ec2.

Click Connect → EC2 Instance Connect or SSH.

Example SSH command:    ssh -i mykey.pem ec2-user@public-ip

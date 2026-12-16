# AWS Services: Step by Step Blueprint

## EC2

Virtual server in the cloud.

**1. Launch Instance**

- AMI → Amazon Linux
- Instance Type → t2.micro
- Key Pair → create or select
- Select VPC and Subnet
- Select Security Group

**2. Public or Private**

- Public → Public IP ON + Public SG
- Private → Public IP OFF + Private SG

**3. Verify** → Instance Running → SSH login

**Flow:** Your PC → SSH → EC2

---

## EBS Volume Attach

Extra hard disk for EC2.

**1. Create Volume** → size, type, same AZ as instance

**2. Attach** → Actions → Attach volume → select instance

**3. Format and Mount** (`lsblk` shows the disk name; format new disks only)

```bash
sudo mkfs -t ext4 /dev/xvdf
sudo mkdir -p /mnt/data
sudo mount /dev/xvdf /mnt/data
```

**4. Verify** → `df -h`

**Flow:** EC2 → EBS Volume → /mnt/data

---

## S3

Stores files as objects in a bucket.

**1. Create Bucket** → unique name, region

**2. Settings** → Block public access ON, Versioning ON

**3. Upload** → console or `aws s3 cp file.png s3://bucket-name/`

**4. Verify** → file visible in bucket

**Flow:** User → S3 Bucket → Object

---

## IAM

Who can do what: User, Group, Role, Policy.

**1. Create Role** → Trusted entity: AWS service → Lambda

**2. Attach Policy** → sns:Publish only

**3. Name and Create**

**4. Attach Role to Lambda**

**Flow:** Lambda → IAM Role → SNS

---

## Load Balancer (ALB / NLB)

Distributes traffic. ALB → HTTP/HTTPS. NLB → TCP/UDP.

**1. Create Target Group**

- Target Type → Instances
- HTTP, Port 80
- Health Check Path → /
- Register instances

**2. Create Load Balancer**

- Application Load Balancer
- Internet-facing
- VPC + 2 subnets in different AZs
- Security Group → HTTP 80
- Listener HTTP 80 → Target Group

**3. Test** → `http://ALB-DNS`

**Flow:** Internet → ALB → Target Group → EC2

---

## Auto Scaling Group

Adds or removes EC2 instances based on demand.

**1. Create Launch Template** → AMI (with app installed), instance type, key pair, SG

**2. Create ASG** → template, VPC, subnets in multiple AZs

**3. Attach** → Load Balancer Target Group

**4. Capacity** → Min 1, Desired 2, Max 3

**5. Scaling Policy** → average CPU 70%

**6. Verify** → instances launch, targets Healthy

**Flow:** ALB → Target Group → ASG → EC2

---

## RDS

Managed database. Multi-AZ → failover. Read Replica → read scaling.

**1. Create Database** → MySQL → Free tier

**2. Set** username, password, instance class

**3. Connectivity**

- Select VPC
- DB Subnet Group → private subnets, 2 AZs
- Public access → No
- Security Group → MySQL 3306 from App SG

**4. Verify** → connect from EC2 using the endpoint

**Flow:** EC2 → RDS

---

## DynamoDB

Serverless NoSQL database.

**1. Create Table** → table name

**2. Keys** → Partition key (Sort key optional)

**3. Capacity** → On-demand

**4. Verify** → Create item → Explore items

**Flow:** App → DynamoDB Table

---

## IP and CIDR

- /16 → 65,536 IPs (VPC)
- /24 → 256 IPs (subnet)
- /32 → 1 IP (single host)

Smaller number → bigger range.

**Example:** VPC 10.0.0.0/16 → 10.0.1.0/24 (public) + 10.0.2.0/24 (private)

---

## VPC

Your private network in AWS.

**1. Create VPC** → VPC only, name, 10.0.0.0/16

**2. Create Subnets**

- Public → 10.0.1.0/24 → AZ-a
- Private → 10.0.2.0/24 → AZ-b

**3. Internet Gateway** → Create → Attach to VPC

**4. Route Tables**

- Public → 0.0.0.0/0 → IGW → public subnet
- Private → 0.0.0.0/0 → NAT Gateway → private subnet

**5. Security Groups**

- Public SG → HTTP 80, HTTPS 443 from anywhere; SSH 22, RDP 3389 from My IP
- Private SG → All TCP, source = Public SG

**Flow:** Internet → IGW → Route Table → Subnet → SG → EC2

---

## NAT Gateway

Outbound internet for private instances.

**1. Create NAT Gateway** → public subnet

**2. Allocate Elastic IP**

**3. Private Route Table** → 0.0.0.0/0 → NAT Gateway

**4. Associate** private subnet

**5. Verify** → from private EC2: `ping google.com`

**Flow:** Private EC2 → NAT Gateway → IGW → Internet

---

## VPC Peering

Private link between two VPCs. Not transitive. CIDRs must not overlap.

**1. Create Peering** → requester VPC → accepter VPC ID, region

**2. Accept** request on the other side

**3. Route Tables**

- Mumbai → 12.0.0.0/16 → peering
- US → 10.0.0.0/16 → peering

**4. Security Group** → allow the other VPC CIDR

**5. Verify** → connect using private IP

**Flow:** VPC-A ↔ Peering ↔ VPC-B

---

## SNS

One message → all subscribers.

**1. Create Topic** → Standard → copy ARN

**2. Create Subscription** → Email / SMS / Lambda / SQS

**3. Confirm** email link

**4. Verify** → Publish message

**Flow:** Publisher → SNS Topic → Subscribers

---

## SQS

Messages wait in a queue.

**1. Create Queue** → Standard or FIFO

**2. Send** message

**3. Poll** → process → delete

**Flow:** Producer → SQS Queue → Consumer

---

## CloudWatch

Monitors performance.

**1. Create Alarm** → EC2 CPUUtilization

**2. Threshold** → above 80% for 5 minutes

**3. Action** → SNS topic

**Flow:** EC2 → CloudWatch Alarm → SNS → Email

---

## CloudTrail

Logs who did what, and when.

**1. Create Trail** → name

**2. S3 Bucket** for logs

**3. All regions** → Create

**4. Verify** → log files in S3

**Flow:** AWS API calls → CloudTrail → S3

---

## Lambda (PNG upload → SNS alert)

Runs code only when triggered.

**1. Create Function** → Author from scratch → Python

**2. Role** → sns:Publish permission

**3. Code**

```python
import boto3, urllib.parse
sns = boto3.client('sns')

def lambda_handler(event, context):
    for r in event['Records']:
        key = urllib.parse.unquote_plus(r['s3']['object']['key'])
        if key.lower().endswith('.png'):
            sns.publish(TopicArn='YOUR_TOPIC_ARN', Message=key)
```

**4. S3 Trigger** → Properties → Event notifications → PUT → Lambda

**5. Verify** → upload .png → email arrives

**Flow:** S3 → Lambda → SNS → Email

**Launch an Amazon EC2 Instance with AWS CLI**

Steps
1. Choose region
   aws configure get region  --> returns ap-south-1(Mumbai) -->  if empty set region by command :- aws configure set region ap-south-1
2. Find a Free-Tier Amazon Linux AMI(AWS own Linux OS).
command:- aws ec2 describe-images ^
   --owners amazon ^
   --filters "Name=name,Values=al2023-ami-*-x86_64" ^
   --query "Images[*].[ImageId,Name]" ^
   --output table
   Copy one ImageId (example): ami-003c4e453d6057f7d
3. Create a Key Pair (for SSH login)
command :- aws ec2 create-key-pair ^
   --key-name my-key ^
   --query "KeyMaterial" ^
   --output text > my-key.pem
   File created in current folder
4. Create a Security Group :- A Security Group acts as a virtual firewall that controls who can access your EC2 instance and on which ports.
You create (or select) a security group before or during EC2 creation so AWS knows what network traffic is allowed from the first second the instance starts.
command:- aws ec2 create-security-group ^
   --group-name my-sg ^
   --description "Allow SSH" 
output:-
   {
   "GroupId": "sg-01945dc6ef1397f84",
   "SecurityGroupArn": "arn:aws:ec2:ap-south-1:877566731137:security-group/sg-01945dc6ef1397f84"
   }
copy this grp id
5. Allow SSH (port 22)
command:-
aws ec2 authorize-security-group-ingress ^
   --group-id sg-0abc1234 ^
   --protocol tcp ^
   --port 22 ^
   --cidr 0.0.0.0/0
   This allows SSH from anywhere (OK for learning)
6. Launch the EC2 Instance
   aws ec2 run-instances ^
   --image-id ami-0abcd1234efgh5678 ^
   --instance-type t2.micro ^
   --key-name my-key ^
   --security-group-ids sg-0abc1234 ^
   --count 1
give image id and security group id
instance is launched
7. Check Instance Status
aws ec2 describe-instances ^
   --query "Reservations[*].Instances[*].[InstanceId,State.Name,PublicIpAddress]" ^
   --output table
Output
-----------------------------------------------------
|                 DescribeInstances                 |
+----------------------+----------+-----------------+
|  i-0a9db4c00328a85a0 |  running |  3.108.185.162  |
+----------------------+----------+-----------------+

NOTE:-  Cleanup (IMPORTANT to avoid charges)

aws ec2 terminate-instances --instance-ids i-0123abcd






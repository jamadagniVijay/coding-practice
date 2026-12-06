## Task : 
Create a EC2 key pair with the following requirements:
Name of the key pair should be datacenter-kp.
Key pair type must be rsa
All the above steps can be executed in UI
    Created an EC2 instance
    Created a security group

sudo yum install -y git -> used yum to install git

### Show if the availabality zone is accessible
aws ec2 describe-availability-zones --region us-east-1 --query "AvailabilityZones[0].ZoneName" --output text

Create a volume with the following requirements:
- Name of the volume should be devops-volume.
- Volume type must be gp3.
- Volume size must be 2 GiB.

aws ec2 create-volume --region us-east-1 --availability-zone us-east-1a --volume-type gp3 --size 2 --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=devops-volume}]'

python3 -m pytest tests/ -q

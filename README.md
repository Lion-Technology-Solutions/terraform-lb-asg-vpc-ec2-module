
# Production Terraform: VPC + ALB + ASG

## Features
- Multi-AZ VPC
- Application Load Balancer
- Target Group + Listener
- Auto Scaling Group
- Launch Template
- Dynamic AMI
- Security groups (least exposure)

## Usage
terraform init
terraform apply

## Improvements over demo
- High availability (multi-AZ)
- Auto scaling
- No direct SSH to instances
- Proper ALB routing

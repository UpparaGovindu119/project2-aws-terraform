# AWS Infrastructure with Terraform

I made this project to create AWS setup using code. I didn't want to click in AWS console every time, so I used Terraform.

---

## What I used

Terraform
AWS - VPC, Subnets, Internet Gateway, NAT Gateway, Route Tables
EC2, IAM, S3, DynamoDB, CloudWatch, SNS

---

## What I did in this project

First I made a VPC with public and private subnets. Public side has Internet Gateway. Private side uses NAT Gateway to go to internet safely.

Then I launched an EC2 server. I used IAM roles for it, so I didn't have to put any keys or .pem file in code.

For Terraform state, I used S3 bucket. And for locking, I used DynamoDB. So if two people run apply at same time, it won't create problem.

At last, I added CloudWatch alarm for high CPU. If CPU goes high, I get an email from SNS.

---

## Files

- main.tf - Main things like VPC, EC2, IAM
- variables.tf - All values I change
- outputs.tf - EC2 IP like that
- backend.tf - S3 and DynamoDB setup
- cloudwatch.tf - CPU alarm
- sns.tf - Email alert setup

---

## How to run

```bash
terraform init
terraform validate
terraform plan
terraform apply
terraform destroy

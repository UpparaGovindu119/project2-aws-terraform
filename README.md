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

    terraform init
    terraform validate
    terraform plan
    terraform apply
    terraform destroy

init - to start
plan - to see what will happen
apply - to create everything
destroy - to delete everything

---

## Before and after - Time and Cost

Before, if I did all this manually in console, it would take 1 to 2 hours to create VPC, subnets, NAT, EC2, IAM, alarms - everything. And I might miss something.

After Terraform, I just run terraform apply and everything is ready in 5 to 10 minutes. Same setup every time.

Time saved: 1 to 2 hours to 5 to 10 minutes.
Cost saved: NAT Gateway and EC2 cost money if they keep running. With Terraform, when I don't need it, I run terraform destroy and everything is deleted. So I don't pay for things I am not using. Also CloudWatch alert helps me know early if CPU is high, so I can fix it before it becomes a big problem.

---

## What I learnt

- How VPC and subnets actually work
- How NAT and route tables work
- How to use IAM roles instead of keys
- How to keep Terraform state safe in S3
- How to get alerts from CloudWatch and SNS

---

## About me

I am Govindu Uppara from Hyderabad.
I am looking for a DevOps Intern / Junior DevOps role.
I can join immediately.

LinkedIn: linkedin.com/in/govindu-uppara-771a5822a
GitHub: github.com/UpparaGovindu119

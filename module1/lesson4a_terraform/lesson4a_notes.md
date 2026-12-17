# Lesson 4A – Terraform Notes

## What Terraform did

Terraform init initialized my working directory and downloaded the AWS provider. Terraform validate checked my configuration for errors. Terraform plan showed which infrastructure would be created before I deployed it. I used the aws_vpc resource with my personalized CIDR block of 10.169.0.0/16. Terraform apply created the VPC in us-east-1. Terraform recorded the deployed resource in a local state file. I verified the VPC ID, CIDR and tags against the AWS console.

## Mistakes I made

- My initial configuration included six subnets, resulting in a plan to create seven resources.
- I separated the VPC configuration into its own directory to meet the Week 8 requirements.
- I initially attempted to run Git commands outside my homework repository.

## Commands I now know by heart

- terraform init
- terraform fmt
- terraform validate
- terraform plan
- terraform apply
- terraform state list
- terraform state show

## Security considerations

Terraform state files must not be committed to GitHub. AWS account numbers were covered in the screenshots before submission.

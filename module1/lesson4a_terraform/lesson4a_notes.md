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

## My own VPC (BAM_8.1)

- Completed: December 28, 2026
- Region: eu-west-1
- VPC name: bam8-SidOwsley
- VPC ID: vpc-034e2f27476e47c22
- CIDR: 10.169.0.0/16
- Owner: Chewbacca
- Project: seir-bam-8-1
- AWS provider: 3.76.1

### Verification Results

- Terraform init: successful.
- Terraform plan: 1 to add.
- Terraform apply: 1 resource added.
- Terraform destroy: 1 resource destroyed.
- Terraform state list: empty.
- AWS Console: practice VPC removed.

### Default Tags and State Isolation

The Owner tag came from default_tags in
0-Auth.tf rather than 1-VPC.tf.
Terraform displays inherited tags in tags_all
when running terraform state show aws_vpc.mine.

Keeping bam8_mine separate from class5 provides
an independent local Terraform state file.
Destroying resources managed by this state
does not target the class VPC.

### IPAD Verification
I did not skip any IPAD steps.
All four steps were completed:
init, plan, apply, and destroy.

### Evidence

- [State verification](screenshots/BAM_8.1.jpg)
- [Destroy verification](screenshots/BAM_8.1_destroy.jpg)
- [AWS Console](screenshots/BAM_8.1_console.jpg)
- [Identity and date](screenshots/BAM_8.1_identity.jpg)
  

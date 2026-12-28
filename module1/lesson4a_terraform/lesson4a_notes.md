# Lesson 4A – Terraform Notes

## What Terraform did

Terraform init downloaded the AWS provider version
3.76.1. Terraform validate checked my configuration.
Terraform plan showed that one VPC would be created.

The resource address aws_vpc.app1 identifies the VPC
resource type and its Terraform name. Terraform apply
created the VPC in eu-west-1 with CIDR 10.32.0.0/16.

Terraform stores its local state in terraform.tfstate.
The state file tracks the resources Terraform manages and must not be deleted or committed to GitHub.
I resolved the OneDrive provider download timeout by
setting TF_DATA_DIR to a local directory.

I backed up and reconciled the stale Terraform state
after verifying the previous VPC no longer existed.

The class VPC remains deployed for Week 9.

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
  

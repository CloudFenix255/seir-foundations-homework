# Module 1 – Lesson 4A: Terraform (Week 8)

## Deployment Evidence

| Date (local) | Time zone | Region | VPC ID | CIDR | Terraform version | AWS provider version | Apply result | Screenshots |
|---|---|---|---|---|---|---|---|---|
| 2026-12-28 | BRT (UTC-3) | eu-west-1 | vpc-01287a8b17d655ab5 | 10.32.0.0/16 | 1.17.3 | 3.76.1 | 1 added, 0 changed, 0 destroyed | [Terraform apply](screenshots/tf_apply.jpg), [AWS Console](screenshots/tf_vpc_console.jpg) |

The class VPC app1 remains deployed for Week 9.

## Evidence Checklist

| Item | File | Done? |
|---|---|---|
| Week 7 including BAM 7.1–7.7 | ../lesson4_vpc/ | Pending BAM 7.3 review |
| Terraform prerequisite check | [Evidence](screenshots/tf_prereq_check.jpg) | Yes |
| Terraform build | [Evidence](screenshots/tf_apply.jpg) | Yes |
| VPC app1 in eu-west-1 | [Evidence](screenshots/tf_vpc_console.jpg) | Yes |
| Terraform deployment evidence table | README.md | Yes |
| Terraform lesson notes | [Notes](lesson4a_notes.md) | Yes |

**Week 7 items completed:** Main homework and BAM 7.1, 7.2, 7.4, 7.5, 7.6 and 7.7. BAM 7.3 is awaiting Alex's reciprocal review.

**Prerequisite check:** All checks passed successfully.

**My VPC ID from Terraform:** vpc-01287a8b17d655ab5

The original Week 8 VPC was deleted on
December 23, 2026, during AWS resource teardown.

## BAM 8.1 - Terraform VPC Lifecycle

Completed: December 28, 2026

- [x] Terraform initialization
- [x] Terraform plan
- [x] Terraform apply
- [x] Terraform state verification
- [x] Terraform destroy
- [x] Empty Terraform state verified
- [x] AWS Console verification
- [x] Lesson notes updated

### Evidence

- [State verification](screenshots/BAM_8.1.jpg)
- [Destroy verification](screenshots/BAM_8.1_destroy.jpg)
- [AWS Console](screenshots/BAM_8.1_console.jpg)
- [Identity and date](screenshots/BAM_8.1_identity.jpg)
- 

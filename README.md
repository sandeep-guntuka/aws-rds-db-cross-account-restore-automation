# 🚀 Automated RDS DB Refresh Across AWS Accounts and Regions using AWS-CDK
This Repository provides an automated solution for refreshing Amazon RDS databases across multiple AWS accounts and regions using AWS Step Functions.
The workflow leverages various AWS services for orchestration, security, automation, and notifications, enabling databases(snapshots) to be refreshed with no manual effort.

## 📌 Features
- 🔄 Automates RDS snapshot creation, sharing, and restoration across AWS accounts and regions.
- 🔒 Ensures security using KMS-encrypted snapshots and cross-account IAM roles.
- 🛠 Modular architecture powered by AWS Lambda functions.
- 📧 Sends email confirmation via Amazon SES after successful database refresh.
- 🌐 Supports multi-region, multi-account refresh with proper VPC and subnet configurations.
- 🧩 Fully orchestrated with AWS Step Functions for reliability and monitoring.


⚙️ Workflow
- Trigger → State Machine execution is initiated (manual or scheduled).
- Snapshot Creation → Lambda creates a snapshot of the source RDS instance.
- Encryption & Sharing → Snapshot encrypted with KMS and shared to the target account.
- Cross-Region Copy → Snapshot copied to the target region (if different).
- Restore DB → Lambda restores the snapshot into a new RDS instance in the target account/region.
- Password Rotation → After restore, rotates the cluster password using AWS Secrets Manager for enhanced security.  
- Validation → Step Functions uses wait states between Lambda invocations to periodically check the DB status until available.
- Notification → SES sends an email confirmation of successful refresh.

🔧 Prerequisites
- AWS accounts with IAM cross-account roles configured
- RDS instances with automated snapshot permissions
- KMS key policy allowing cross-account sharing
- Verified email identities in Amazon SES
- VPC, subnets, and security groups pre-configured in target account

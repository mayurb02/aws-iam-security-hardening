# IAM Security Hardening & AWS Access Governance

## Overview
Simulated a real-world enterprise IAM setup by creating users, groups, 
and roles with distinct permission levels. Implemented MFA enforcement, 
password policies, and CloudTrail logging for full audit compliance.

## AWS Services Used
`IAM` `CloudTrail` `S3` `EC2` `AWS CLI`

## Architecture
- IAM Users created: Admin, Developer, ReadOnly — each with unique access levels
- IAM Groups: Admins (AdministratorAccess), Developers (EC2+S3), Auditors (ReadOnly)
- Custom JSON IAM Policies for granular S3 bucket and EC2 access control
- IAM Role for EC2 instance with S3 read access (no hardcoded credentials)
- MFA enforcement via deny policy — all sensitive actions blocked without MFA
- Password Policy: 12 character minimum, complexity requirements, 90-day rotation
- CloudTrail trail logging all AWS API calls to encrypted S3 bucket
- 90-day audit retention configured on CloudTrail S3 bucket lifecycle policy
- Access testing: verified Developer cannot access billing, Auditor cannot create resources

## Key Achievements
- 100% API activity logged via CloudTrail — full audit trail for compliance
- MFA enforced on all sensitive actions via custom IAM deny policy
- Least-privilege access validated across all 3 user types
- Zero hardcoded credentials — all EC2 access via IAM roles only

## Skills Demonstrated
IAM Security | Access Governance | MFA Enforcement | 
CloudTrail Auditing | Least Privilege | Compliance | AWS CLI

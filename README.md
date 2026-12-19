# AWS Cloud Log Monitoring with CloudTrail

## Overview
Extended my SOC lab to AWS by enabling CloudTrail and simulating a suspicious IAM privilege escalation action.

## Pipeline
AWS Console → CloudTrail → S3 Bucket → (optional Wazuh aws-s3 module) → Investigation

## What I Did
1. Created a multi-region CloudTrail trail (`soc-lab-trail`) with management events (Read + Write).
2. Simulated privilege escalation: created IAM user `soc-test-admin` and attached `AdministratorAccess`.
3. Investigated logs in CloudTrail Event History (us-east-1).
4. Confirmed `CreateUser` and `AttachUserPolicy` events.
5. Created a read-only IAM user (`wazuh-cloudtrail-reader`) with S3 read policy for Wazuh integration.

## Triage Summary
- **Events:** CreateUser, AttachUserPolicy (AdministratorAccess)
- **Verdict:** True Positive (authorized lab test)
- **Recommendation:** Alert on any AdministratorAccess attachment; enforce MFA and least privilege.

## Security Note
AWS account ID, access keys, secret keys, and all sensitive tokens have been redacted. Test resources cleaned up after use.

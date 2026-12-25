# AWS Cloud Activity Monitoring and Security Audit

## Project Overview
This project investigates AWS account activities using Amazon CloudTrail Event History.

## AWS Services
- AWS CloudTrail
- Amazon S3
- Amazon CloudFront

## Investigation 1: S3 Bucket Creation

| Attribute | Finding |
|---|---|
| Event | CreateBucket |
| Service | Amazon S3 |
| Resource | not-the-sample9 |
| Identity | Root |
| Result | No error reported |

## Investigation 2: CloudFront Distribution Creation

| Attribute | Finding |
|---|---|
| Event | CreateDistributionWithTags |
| Service | Amazon CloudFront |
| Distribution | cloudsecure-static-website |
| Identity | Root |
| Result | AccessDenied |

### Root Cause

CloudTrail recorded the following error:

"Your account must be verified before you can add new CloudFront resources."

AWS account verification is required before creating CloudFront resources.

### Security Observations
1. CloudTrail provides visibility into AWS management events.
2. Failed API operations are useful for security investigations.
3. MFA was authenticated in the investigated session.
4. Root account usage should be minimised.

### Recommendations
- Complete AWS account verification.
- Use IAM Identity Center or an appropriately permissioned IAM identity for routine administration.
- Enable MFA and avoid root access keys for everyday operations.
- Regularly review CloudTrail events.
- Keep sensitive account information out of public repositories.

## Conclusion

This project demonstrated AWS activity monitoring, audit-log analysis, identification of failed API requests and investigation of account-level security restrictions.

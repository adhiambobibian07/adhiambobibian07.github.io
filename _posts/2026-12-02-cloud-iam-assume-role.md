---
title: "Lab: Cloud IAM, Assuming a Role to Create S3 Buckets"
description: Using an IAM user to assume a role, then creating a bucket and uploading an object with temporary credentials.
categories: [Lab Challenges]
tags: [aws, iam, sts, s3, cloud-security]
lab_tools: "AWS CLI · AWS STS · IAM · S3 · awsume"
comments: false
---

*Course: Cloud and Network Security · Week 7 · 2 December 2026*

## Problem statement

IAM roles are preferred over long-lived IAM user keys because they issue short-term credentials. Starting as an IAM user that has **no S3 permissions**, use the pre-created role `AssumableS3Role` to create a bucket and upload an object, and show that the same action fails when sent as the user.

## Approach

1. **Configure the CLI** with the lab user's access key under a profile named `s3` (default region `us-east-1`).
2. **Confirm identity** with `aws sts get-caller-identity --profile s3`, which showed an IAM user.
3. **Find the role** by querying IAM for `AssumableS3Role` and reading its ARN and trust policy. The trust policy allows the lab user to call `sts:AssumeRole`.
4. **Assume the role** with `aws sts assume-role`, which returns an access key, secret key, session token and expiry.
5. **Store the temporary credentials** in a second profile, `s3role`, including the session token.
6. **Verify** with `get-caller-identity --profile s3role`, which now returned an *assumed-role* ARN.
7. **Use S3 through the role:** listed buckets, created a new bucket and uploaded a test file.
8. **Show why the profile matters:** the same `create-bucket` call with the `s3` profile returned `AccessDenied`.
9. **Optional:** installed `awsume` and its console plugin to reach the AWS Console with the role.

```bash
aws sts get-caller-identity --profile s3
aws iam list-roles --query "Roles[?RoleName=='AssumableS3Role']" --profile s3
aws sts assume-role --role-arn <role-arn> --role-session-name S3Role --profile s3
aws configure --profile s3role          # access key, secret key, session token
aws s3api create-bucket --bucket <unique-bucket-name> --profile s3role
aws s3 cp example.txt s3://<unique-bucket-name>/ --profile s3role
```

## Tools used

AWS CLI, AWS STS, IAM, Amazon S3, Windows PowerShell, awsume.

## Screenshots

Access keys and session tokens visible in the original terminal output have been redacted.

**1. Configuring the CLI profile**
![Configuring the AWS CLI profile]({{ '/assets/img/labs/iam/image1.png' | relative_url }})

**2. Verifying the IAM user identity**
![Whoami as the IAM user]({{ '/assets/img/labs/iam/image2.png' | relative_url }})

**3. Finding the pre-created role and its trust policy**
![Finding AssumableS3Role]({{ '/assets/img/labs/iam/image3.png' | relative_url }})

**4. Assuming the role**
![sts assume-role output]({{ '/assets/img/labs/iam/image4.png' | relative_url }})

**5. Saving the temporary credentials as a second profile**
![Configuring the s3role profile]({{ '/assets/img/labs/iam/image5.png' | relative_url }})

**6. Confirming the assumed-role identity**
![get-caller-identity through the role]({{ '/assets/img/labs/iam/image6.png' | relative_url }})

**7. Creating a bucket through the role**
![S3 commands through the role]({{ '/assets/img/labs/iam/image7.png' | relative_url }})

**8. The same command as the IAM user is denied**
![AccessDenied as the IAM user]({{ '/assets/img/labs/iam/image8.png' | relative_url }})

**9. Uploading an object through the role**
![Uploading to the bucket]({{ '/assets/img/labs/iam/image9.png' | relative_url }})

**10. Installing awsume for console access**
![Installing awsume]({{ '/assets/img/labs/iam/image10.png' | relative_url }})
![Installing the console plugin]({{ '/assets/img/labs/iam/image11.png' | relative_url }})

**11. Lab complete**
![Lab completion]({{ '/assets/img/labs/iam/image12.png' | relative_url }})

## Key lessons

- A role's permissions are separate from the user's. The user could not create buckets, but could assume a role that could, which is how permission delegation works in AWS.
- Role credentials are temporary and need a session token, so a leak has a limited lifetime compared with a long-term access key.
- The trust policy controls *who* may assume a role, while the permissions policy controls *what* it can do.
- Credentials in terminal output are sensitive, so they should be redacted before sharing screenshots.

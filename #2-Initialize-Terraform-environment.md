# Create AWS Environment

## Create S3 Bucket

Bucket name: byfs-terraform

Tags
- Name: byfs-terraform
- organization: devops
- owner: devops

## Create IAM User

User name: byfs-terraform

Access Type
- [x] Programmatic access
- [ ] AWS Management Console access

Tags
- Name: byfs-terraform
- organization: devops
- owner: devops

### Add inline policy

Name: byfs-terraform-state

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket",
                "s3:GetBucketLocation",
                "s3:ListBucketMultipartUploads"
            ],
            "Resource": [
                "arn:aws:s3:::byfs-terraform"
            ]
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:PutObjectACL",
                "s3:GetObject",
                "s3:GetObjectACL",
                "s3:DeleteObject",
                "s3:ListMultipartUploadParts",
                "s3:AbortMultipartUpload"
            ],
            "Resource": [
                "arn:aws:s3:::byfs-terraform/*"
            ]
        }
    ]
}
```

Name: byfs-terraform-webhosting

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": "s3:*",
            "Resource": [
                "arn:aws:s3:::daily*.ghilbut.com",
                "arn:aws:s3:::s3.daily*.ghilbut.com"
            ]
        }
    ]
}
```

Name: byfs-terraform-iam

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "iam:GenerateCredentialReport",
                "iam:GetAccountPasswordPolicy",
                "iam:GetServiceLastAccessedDetailsWithEntities",
                "iam:ListServerCertificates",
                "iam:GenerateServiceLastAccessedDetails",
                "iam:ListPoliciesGrantingServiceAccess",
                "iam:GetServiceLastAccessedDetails",
                "iam:ListVirtualMFADevices",
                "iam:GetOrganizationsAccessReport",
                "iam:SetSecurityTokenServicePreferences",
                "iam:SimulateCustomPolicy",
                "iam:CreateAccountAlias",
                "iam:GetAccountAuthorizationDetails",
                "iam:DeleteAccountAlias",
                "iam:GetCredentialReport",
                "iam:ListPolicies",
                "iam:DeleteAccountPasswordPolicy",
                "iam:ListSAMLProviders",
                "iam:ListRoles",
                "iam:GetContextKeysForCustomPolicy",
                "iam:UpdateAccountPasswordPolicy",
                "iam:ListOpenIDConnectProviders",
                "iam:ListAccountAliases",
                "iam:ListUsers",
                "iam:ListGroups",
                "iam:GetAccountSummary"
            ],
            "Resource": "*"
        },
        {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": "iam:*",
            "Resource": "arn:aws:iam::*:user/byfs/byfs-*"
        }
    ]
}
```
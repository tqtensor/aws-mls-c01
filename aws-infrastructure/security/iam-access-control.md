# IAM Roles & Access Control

## Core Knowledge & Implementation Details

- **Securing SageMaker API Calls in VPCs**
  - Use a **VPC interface endpoint** (AWS PrivateLink) for Amazon SageMaker Service API to keep traffic within AWS network.
  - Attach a **VPC endpoint policy** to restrict API access to specific IAM users/roles.
    ```json
    {
      "Statement": [
        {
          "Effect": "Allow",
          "Principal": {"AWS": "arn:aws:iam::<account-id>:user/<username>"},
          "Action": "sagemaker:*",
          "Resource": "*"
        }
      ]
    }
    ```
  - Modify the **security group** on the endpoint network interface to restrict access to specific EC2 instances (by instance IP or security group).
  - **Network ACLs** are not typically used for VPC interface endpoints for SageMaker; use security groups instead.

- **SageMaker Notebook Secure S3 Access**
  - Attach an **IAM role** to the SageMaker notebook instance with a policy granting `s3:GetObject`, `s3:PutObject`, and `s3:ListBucket` permissions to the specific S3 bucket.
    ```json
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::my-bucket",
        "arn:aws:s3:::my-bucket/*"
      ]
    }
    ```
  - Avoid using access keys or bucket policies referencing notebook ARNs; IAM roles are the recommended approach.

- **Private S3 Access for Regulatory Compliance**
  - Launch SageMaker notebook instances **inside a VPC** with **internet access disabled** (private subnet, no NAT gateway).
  - Create and attach an **S3 VPC endpoint** (Gateway endpoint) to the VPC to route S3 traffic privately.
  - This ensures all S3 data access remains within AWS and is not exposed to the public internet.

- **S3 Data Sharing & Access Control**
  - For departmental access control, use a **single S3 bucket** with folders (prefixes) for sensitive and non-sensitive datasets.
  - Attach **IAM policies** to user groups/roles:
    - Finance group: access to both sensitive and non-sensitive folders.
    - Other groups: access only to non-sensitive folder.
    ```json
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": [
        "arn:aws:s3:::company-datasets/non-sensitive/*",
        "arn:aws:s3:::company-datasets/sensitive/*"
      ]
    }
    ```
  - **IAM groups cannot be principals** in S3 bucket policies; use IAM roles or users.

- **Cross-Account Access for SageMaker Feature Store**
  - Create an **IAM role** in the source (development) account with trust relationships allowing integration/production accounts to assume the role.
  - Attach policies to the role for access to the feature repository and S3 buckets.
  - Use **AWS Resource Access Manager (RAM)** to share the SageMaker Feature Store resource across accounts.
  - For S3, cross-account access is managed via bucket policies or IAM roles, not RAM (unless using S3 on Outposts).

- **IAM Policy Attachment Best Practices**
  - Always attach policies to **IAM roles** associated with compute resources (e.g., SageMaker notebooks, EC2 instances).
  - Use **least privilege**: restrict actions and resources as tightly as possible.

- **S3 Bucket Policy vs IAM Policy**
  - Use **IAM policies** for internal access control (within the same account).
  - Use **S3 bucket policies** for cross-account access or to restrict access via VPC endpoints.
  - Bucket policies can restrict access to specific VPCs or VPC endpoints using `aws:SourceVpc` or `aws:SourceVpce` conditions.

- **S3 VPC Endpoint Configuration**
  - Gateway endpoints for S3 are configured at the VPC level.
  - No need for NAT gateway or internet gateway for S3 access when using VPC endpoints.

- **Lifecycle Configuration & Credentials**
  - Do **not** use lifecycle scripts to inject AWS credentials (access key/secret) into notebook instances; use IAM roles.

- **S3 ACLs vs Bucket Policies**
  - Avoid using S3 ACLs for fine-grained access control; prefer bucket policies and IAM policies for scalability and manageability.

- **AWS STS for Cross-Account Access**
  - Use **STS AssumeRole** for temporary credentials when accessing resources across accounts.
  - Trust relationship must be established in the source account's IAM role.

## Exam-Critical Points

- **Security Group vs Network ACL for VPC Endpoints**
  - **Security groups** control instance-level access and are stateful; use them to restrict which instances can access VPC endpoints.
  - **Network ACLs** are stateless and operate at the subnet level; not typically used for SageMaker endpoints.

- **IAM Role vs IAM User/Group in Policies**
  - **IAM roles** are preferred for resource access from AWS services (e.g., SageMaker, EC2).
  - **IAM groups** cannot be used as principals in resource-based policies (e.g., S3 bucket policies).

- **S3 Bucket Policy Principal Limitations**
  - Only IAM users, roles, federated users, and AWS accounts can be principals.
  - Cannot specify IAM groups as principals.

- **S3 VPC Endpoint Policy**
  - Use endpoint policies to restrict which IAM users/roles can access S3 via the endpoint.
  - Example condition:
    ```json
    "Condition": {
      "StringEquals": {
        "aws:SourceVpce": "vpce-1a2b3c4d"
      }
    }
    ```

- **RAM for Resource Sharing**
  - **AWS RAM** can share SageMaker Feature Store resources across accounts.
  - RAM cannot share standard S3 buckets (except S3 on Outposts).

- **Cross-Account S3 Access**
  - Use bucket policies or IAM roles with trust relationships for cross-account access.
  - Example bucket policy for cross-account access:
    ```json
    {
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::<account-id>:role/<role-name>"},
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
    ```

- **Disabling Internet Access for Compliance**
  - For regulatory requirements, always launch SageMaker notebooks in a VPC with internet access disabled and use VPC endpoints for S3.

- **Avoiding Credential Leakage**
  - Never configure AWS CLI on instances with static access keys; always use IAM roles for temporary credentials.

- **S3 Data Organization**
  - Use bucket prefixes (folders) for logical separation of sensitive/non-sensitive data.
  - Attach IAM policies to roles for granular access control.

- **Common Gotchas**
  - S3 ACLs are legacy and not recommended for fine-grained access.
  - S3 bucket policies cannot reference IAM groups.
  - RAM cannot share S3 buckets except for S3 on Outposts.
  - Security groups only allow traffic; they do not explicitly deny.

- **Decision Tree for S3 Access Control**
  - Internal access: IAM role policy.
  - Cross-account: bucket policy or IAM role with trust.
  - VPC-only access: S3 VPC endpoint + bucket policy with `aws:SourceVpce`.
  - Sensitive data: organize with prefixes, restrict via IAM policies.

## References
- [Securing SageMaker API calls with AWS PrivateLink](https://aws.amazon.com/blogs/machine-learning/securing-all-amazon-sagemaker-api-calls-with-aws-privatelink/)
- [SageMaker notebook internet access](https://docs.aws.amazon.com/sagemaker/latest/dg/appendix-notebook-and-internet-access.html)
- [S3 bucket policy examples for VPC endpoints](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-endpoints-access.html)
- [IAM Policy Elements: Principal](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html)
- [AWS RAM shareable resources](https://docs.aws.amazon.com/ram/latest/userguide/shareable.html)

---

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.
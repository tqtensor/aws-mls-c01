# Data Encryption & Privacy

## Core Knowledge & Implementation Details

- **Amazon S3 Data Access from VPC (PII Data):**
  - Use **VPC endpoints** (Gateway endpoints for S3) to ensure S3 traffic does not traverse the public internet.
  - Restrict S3 bucket access using **bucket policies** with conditions on `aws:SourceVpce` (VPC endpoint ID) and/or `aws:SourceVpc` (VPC ID).
    ```json
    {
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": "arn:aws:s3:::your-bucket/*",
      "Condition": {
        "StringNotEquals": {
          "aws:SourceVpce": "vpce-1a2b3c4d"
        }
      }
    }
    ```
  - Do **not** rely on EC2 security groups or NACLs for S3 access control.

- **SageMaker Notebook Security (No Internet):**
  - Place notebook instances in a **private subnet** within a VPC.
  - Attach **VPC endpoints** for both **S3** and **SageMaker** to the VPC to keep all traffic within AWS.
  - Avoid NAT gateways if the requirement is to prevent internet access; NAT enables outbound internet connectivity.

- **Accessing KMS-Encrypted S3 Data from SageMaker:**
  - Assign an **IAM role** to the SageMaker notebook instance with:
    - S3 read permissions (`s3:GetObject`)
    - KMS decrypt permissions (`kms:Decrypt`) for the relevant key
  - Update the **KMS key policy** to allow the notebook's IAM role to use the key.
    ```json
    {
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::<account-id>:role/<role-name>"},
      "Action": "kms:Decrypt",
      "Resource": "*"
    }
    ```
  - You do **not** assign KMS keys directly to notebook instances for S3 access.

- **SageMaker Processing Jobs with Private, Encrypted S3 Data:**
  - Use **two IAM roles**:
    - One for the notebook instance (to create jobs)
    - One for the Processing job (with S3 read/write, KMS decrypt, and ECR access)
  - Attach the Processing job role when launching the job from the notebook.
  - Principle of **least privilege**: Notebook role does not need S3/KMS/ECR access.

- **Encrypting Data at Rest for SageMaker & S3:**
  - Use **customer-managed AWS KMS keys** for:
    - SageMaker storage volumes (EBS)
    - Model artifacts
    - S3 data
  - KMS provides centralized key management, audit logging (CloudTrail), and AWS maintains the root of trust.
  - Enable server-side encryption on S3 buckets using KMS CMKs.

- **KMS Key Usage Logging:**
  - All KMS key usage is logged via **AWS CloudTrail** for auditability.
  - This meets compliance requirements for sensitive data handling.

- **SageMaker Storage Encryption:**
  - Specify KMS key ID when creating SageMaker notebook, training, or endpoint instances for EBS volume encryption.
  - If no key is specified, SageMaker uses a system-managed key (not suitable for customer-controlled trust).

- **ECR Access for SageMaker Processing:**
  - Processing job IAM role must have permissions to pull container images from ECR (`ecr:GetAuthorizationToken`, `ecr:BatchGetImage`, etc.).

- **S3 Bucket Policy for VPC Endpoint Restriction:**
  - Example condition:
    ```json
    "Condition": {
      "StringEquals": {
        "aws:SourceVpce": "vpce-xxxxxxx"
      }
    }
    ```
  - This blocks access from outside the specified VPC endpoint.

- **IAM Role Assignment Patterns:**
  - Notebook instance role: minimal permissions (create jobs)
  - Processing/Training job role: S3, KMS, ECR as needed
  - Avoid using access keys/secrets for jobs; always use IAM roles.

## Exam-Critical Points

- **VPC Endpoint vs. NAT Gateway:**
  - VPC endpoints keep traffic within AWS; NAT gateways allow internet access.
  - For privacy/compliance, always prefer VPC endpoints for S3/SageMaker.

- **S3 Bucket Placement:**
  - S3 buckets are global AWS resources, not placed "inside" a VPC.
  - Access is controlled via bucket policies and VPC endpoints.

- **IAM Role vs. Key Assignment:**
  - You **never** assign KMS keys directly to SageMaker instances for S3 access.
  - Always use IAM roles with appropriate permissions and update KMS key policies.

- **Least Privilege Principle:**
  - Separate roles for notebook and jobs; jobs get only the permissions they need.
  - Avoid over-permissioning notebook instances.

- **KMS vs. CloudHSM:**
  - KMS is preferred for most use cases (lower operational overhead, AWS-managed root of trust, logging).
  - CloudHSM is for advanced, custom key management (higher complexity).

- **AWS STS Misconception:**
  - STS is for temporary credentials, **not** for encryption key management.

- **Transient Keys in SageMaker:**
  - Transient keys are ephemeral and not suitable for compliance or audit requirements.

- **S3 Endpoint Policy Gotchas:**
  - Security groups and NACLs do **not** control S3 access; bucket policies do.
  - Always use `aws:SourceVpce` or `aws:SourceVpc` in bucket policies for endpoint restriction.

- **SageMaker Processing Job Permissions:**
  - The job runs on separate infrastructure; notebook instance permissions do **not** transfer.
  - Always specify the job's IAM role with S3/KMS/ECR access.

- **KMS Key Policy Configuration:**
  - Must explicitly allow the SageMaker job's IAM role to use `kms:Decrypt`.
  - Without this, jobs will fail to read encrypted S3 data.

- **Audit Logging for Compliance:**
  - KMS key usage is logged in CloudTrail; this is required for sensitive data scenarios.

- **Exam Pattern Recognition:**
  - If the scenario mentions "no internet," "private," or "PII," look for VPC endpoints and bucket policies.
  - If the scenario mentions "encryption at rest," "root of trust," or "audit logging," look for KMS CMKs and CloudTrail.

## References
- [S3 VPC Endpoint Bucket Policy Examples](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies-vpc-endpoint.html)
- [SageMaker Notebook VPC Endpoints](https://docs.aws.amazon.com/sagemaker/latest/dg/notebook-interface-endpoint.html)
- [KMS Key Policy for S3 Access](https://aws.amazon.com/premiumsupport/knowledge-center/decrypt-kms-encrypted-objects-s3/)
- [SageMaker Encryption at Rest](https://docs.aws.amazon.com/sagemaker/latest/dg/encryption-at-rest.html)

---

**Tip:** For exam scenarios, always justify your answer with AWS service configuration, IAM role assignment, and explicit policy controls. Avoid answers that rely on implicit permissions, internet access, or non-standard AWS patterns.

---

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.
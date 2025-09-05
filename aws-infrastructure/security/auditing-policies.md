# Auditing & Policy Management

## Core Knowledge & Implementation Details

- **Dimensionality Reduction for Highly Correlated Features**
  - Use **Principal Component Analysis (PCA)** to reduce the impact of highly correlated features in linear models (e.g., linear/logistic regression).
  - PCA transforms the feature space into orthogonal components, mitigating instability due to multicollinearity.
  - Implementation: `from sklearn.decomposition import PCA; pca = PCA(n_components=...)`

- **Amazon SageMaker Secure Networking**
  - To comply with strict data security policies (no internet access), use **Amazon SageMaker VPC Interface Endpoints** powered by **AWS PrivateLink**.
  - VPC interface endpoints allow private connectivity between your VPC and SageMaker, avoiding public internet exposure.
  - Configuration: Create endpoint via AWS Console or CLI (`aws ec2 create-vpc-endpoint --service-name com.amazonaws.region.sagemaker.api`).

- **Controlling Data Egress in SageMaker**
  - Mechanisms to control data egress:
    - **VPC Interface Endpoints (AWS PrivateLink):** Ensures all SageMaker traffic stays within AWS network.
    - **Network Isolation:** Enable for training jobs and models to prevent containers from making outbound network calls (`EnableNetworkIsolation=True` in SageMaker SDK).
    - **Restrict Notebook Presigned URLs:** Limit access to notebook instances by restricting presigned URLs to specific company IP ranges.
  - Encryption (at rest/in transit) and KMS are important for data protection but do **not** control egress.

- **IAM Policy for SageMaker Notebook Access**
  - Restrict access to notebook instances by creating IAM policies that allow actions (e.g., `sagemaker:CreatePresignedNotebookInstanceUrl`, `sagemaker:DescribeNotebookInstance`) **only from VPC endpoints**.
  - Example IAM Condition:
    ```json
    "Condition": {
      "StringEquals": {
        "aws:SourceVpce": "vpce-xxxxxxxx"
      }
    }
    ```
  - Apply this policy to all users, groups, and roles accessing SageMaker notebooks.

- **Security Groups vs. IAM Policies**
  - Security groups control inbound/outbound traffic at the instance level, but SageMaker notebook instances are managed by AWS and may not expose direct SG modification.
  - IAM policies are the recommended way to restrict access to SageMaker notebooks, especially for presigned URLs.

- **Network Isolation in SageMaker**
  - When enabled, containers used for training/inference cannot make outbound network calls except to Amazon S3 (if allowed).
  - Set via SageMaker SDK: `EnableNetworkIsolation=True` in `CreateTrainingJob` or `CreateModel`.

- **Restricting Notebook Access**
  - Use presigned URLs with IP restrictions to ensure only authorized company IPs can access SageMaker notebook instances.
  - Implementation: Use IAM policy conditions with `aws:SourceIp`.

- **VPC Endpoint Creation for SageMaker**
  - Required endpoints:
    - `com.amazonaws.<region>.sagemaker.api`
    - `com.amazonaws.<region>.sagemaker.runtime`
    - `com.amazonaws.<region>.sagemaker.notebook`
  - Ensure security groups associated with endpoints allow only necessary traffic.

- **Encryption Best Practices**
  - Use **AWS KMS** for managing encryption keys for data at rest and in transit.
  - Specify KMS key in SageMaker resource creation (`KmsKeyId` parameter).

- **SCPs (Service Control Policies)**
  - SCPs restrict access to AWS services at the organization/account level but do **not** directly control data egress from SageMaker.

- **NAT Gateway vs. VPC Endpoints**
  - **NAT Gateway** allows outbound internet access from private subnets—**not suitable** for environments with strict no-internet policies.
  - **VPC Endpoints** (PrivateLink) keep all traffic within AWS, meeting compliance requirements.

- **Common Use Cases**
  - Financial services, healthcare, and regulated industries require strict control over data egress and network isolation for ML workloads.
  - Use VPC endpoints, network isolation, and IAM policies for compliance.

## Exam-Critical Points

- **PCA vs. One-Hot Encoding/Correlation Coefficient**
  - PCA is the correct approach for reducing dimensionality and handling highly correlated features.
  - One-hot encoding increases feature space and does not address correlation.
  - Pearson correlation coefficient is for measuring correlation, not for dimensionality reduction.

- **VPC Endpoints vs. NAT Gateway**
  - VPC endpoints (AWS PrivateLink) are required for private, secure connectivity—**do not use NAT Gateway** if internet access is prohibited.
  - NAT Gateway enables internet access, violating strict security policies.

- **Data Egress Control Mechanisms**
  - Only VPC endpoints, network isolation, and presigned URL IP restrictions directly control data egress.
  - Encryption (KMS) protects data but does **not** prevent egress.
  - SCPs restrict service access, not egress.

- **IAM Policy for Notebook Access**
  - Must restrict `sagemaker:CreatePresignedNotebookInstanceUrl` and `sagemaker:DescribeNotebookInstance` to VPC endpoints.
  - Security groups may not be directly modifiable for managed SageMaker notebook instances.

- **Network Isolation**
  - Prevents containers from making outbound calls except to S3 (if allowed).
  - Essential for preventing data leakage during training/inference.

- **Presigned URLs**
  - Can be restricted by IP using IAM policy conditions (`aws:SourceIp`).
  - Prevents unauthorized access from outside company IP ranges.

- **Security Group Limitations**
  - For managed SageMaker notebook instances, security group changes may not fully restrict access—use IAM policies for robust control.

- **Common Misconceptions**
  - NAT Gateway is **not** a security solution for environments with no internet access.
  - Encryption is **not** an egress control mechanism.
  - SCPs do **not** control data egress, only service access.

- **Decision Tree for Secure SageMaker Deployment**
  - If **no internet access allowed**: Use VPC endpoints (PrivateLink), enable network isolation, restrict presigned URLs by IP, and apply IAM policies.
  - If **internet access allowed**: NAT Gateway may be used, but not recommended for sensitive data.

- **Technical Specifications**
  - VPC endpoint creation: Use AWS Console or CLI; associate correct security groups.
  - IAM policy conditions: Use `aws:SourceVpce` and/or `aws:SourceIp` for fine-grained access control.
  - Network isolation: Set `EnableNetworkIsolation=True` in SageMaker job/model creation.

- **Exam Patterns**
  - Questions often test the difference between network-level controls (VPC endpoints, security groups) and IAM-level controls (policies, SCPs).
  - Look for keywords: "no internet access," "data egress," "network isolation," "VPC endpoint," "PrivateLink."

- **Must-Know AWS Service Names**
  - Amazon SageMaker, AWS PrivateLink, VPC Interface Endpoints, IAM, AWS KMS, SCPs, NAT Gateway.

---

## References
- [SageMaker VPC Endpoints](https://docs.aws.amazon.com/sagemaker/latest/dg/interface-vpc-endpoint.html)
- [Controlling Data Egress in SageMaker](https://aws.amazon.com/blogs/machine-learning/millennium-management-secure-machine-learning-using-amazon-sagemaker/)
- [SageMaker Network Isolation](https://docs.aws.amazon.com/sagemaker/latest/dg/data-protection.html#network-isolation)
- [IAM Policy Conditions](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html)

---

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.
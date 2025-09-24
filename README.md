# S3-triggered Lambda Function: Execution Role vs Resource-based Policy

This repository explains the difference between a Lambda execution role and a resource-based policy, specifically in the context of a Lambda function triggered by S3.

---

## 1. Purpose of the Execution Role
- The execution role is the **identity your Lambda function assumes while running**.  
- It grants permissions to the function so it can call AWS services (e.g., write logs to CloudWatch, read/write objects in S3).  
- These are **identity-based policies** attached to the IAM role assumed by Lambda.

---

## 2. Purpose of the Resource-based Policy
- A resource-based policy on the Lambda function defines **who or what can invoke the function**.  
- For S3 triggers, AWS automatically adds a statement that allows the **S3 service (for the specific bucket)** to invoke the Lambda function (`lambda:InvokeFunction`).

---

## 3. If the Function Needs to Upload Files into S3

### Update Needed on the Execution Role
- Add permissions for the Lambda to upload to the target S3 bucket, such as:
  - `s3:PutObject` on the bucket (and preferably restricted to the required key prefix).  
  - Optional additional permissions if required by your use case:  
    - `s3:PutObjectAcl` (to set ACLs).  
    - `kms:Encrypt` / `kms:GenerateDataKey` (if bucket uses SSE-KMS).  
    - `s3:AbortMultipartUpload` (for multipart uploads).  
    - `s3:ListBucket` (if listing is required).  

### New Resource-based Policy on the Lambda?
- **None needed for uploading to S3.**  
- Uploading is the function *calling S3* using its execution role credentials.  
- Only if the **bucket policy is restrictive** would you add permissions on the bucket to allow the Lambda execution role to `PutObject`. This is a **bucket policy change**, not a Lambda resource-based policy.

---

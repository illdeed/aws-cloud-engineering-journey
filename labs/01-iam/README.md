# Lab 02: AWS IAM User and Role Management

**Status:** Completed — Configuration

## 1. Objective

Learn how AWS Identity and Access Management controls access to AWS resources through users, groups, roles, and policies.

## 2. AWS Services Used

- AWS IAM
- IAM Users
- IAM Groups
- IAM Roles
- AWS Managed Policies
- AWS Security Token Service (STS)

## 3. Implementation

### Step 1: Create IAM User

Created an IAM user named `cloud-lab-user`.

Attached the AWS managed policy:

`IAMReadOnlyAccess`

This policy provides read-only access to IAM resources.

### Step 2: Create IAM Group

Created an IAM group named:

`CloudEngineering-Lab`

Added `cloud-lab-user` to the group.

### Step 3: Create IAM Role

Created an IAM role named:

`EC2-S3-ReadOnly-LabRole`

Configured EC2 as the trusted entity.

### Step 4: Attach Permissions

Attached the AWS managed policy:

`AmazonS3ReadOnlyAccess`

This allows an entity assuming the role to perform permitted read-only S3 operations.

### Step 5: Configure Trust Relationship

Verified the trust policy:

- Trusted service: `ec2.amazonaws.com`
- Action: `sts:AssumeRole`
- Maximum session duration: 1 hour

## 4. Security Concepts Learned

- Identity and access management
- Least-privilege access
- IAM policy attachment
- Role-based access management
- Trust relationships
- Temporary AWS credentials

## 5. Results

Successfully created:

- 1 IAM user
- 1 IAM group
- 1 custom IAM role
- IAM read-only permissions
- S3 read-only role permissions
- EC2 trust relationship

No EC2 runtime assumption or S3 access test was performed.

## 6. Challenges and Troubleshooting

Reviewed the distinction between IAM users, groups, roles, and policies.

Verified the role's trust relationship and attached permissions through the AWS Management Console.

## 7. Key Takeaways

IAM provides centralized access control for AWS environments.

IAM users represent identities, groups simplify permission management, policies define permissions, and roles provide temporary credentials to trusted entities.

## 8. Resources

- https://docs.aws.amazon.com/iam/
- https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html

# AWS S3 Bucket Access Using Ubuntu Linux

## Project Overview
This project demonstrates how to create an Amazon S3 bucket and access it from an Ubuntu Linux machine using the AWS Command Line Interface (AWS CLI).

## Technologies Used
- Amazon Web Services (AWS)
- Amazon S3
- AWS IAM
- Amazon EC2
- Ubuntu Linux
- AWS CLI

## Project Implementation

### 1. Create an S3 Bucket
Created an S3 bucket named `khushi-linux-practical` in the Asia Pacific (Mumbai) region.

### 2. Create an IAM User
Created an IAM user named `linux-s3-user` and configured permissions to access Amazon S3.

### 3. Launch an Ubuntu EC2 Instance
Launched an Ubuntu Server EC2 instance on AWS and connected to it using EC2 Instance Connect.

### 4. Install AWS CLI
Installed AWS CLI on the Ubuntu machine to interact with AWS services through Linux commands.

### 5. Configure AWS Credentials
Configured the IAM user's credentials using the AWS CLI named profile.

### 6. Verify S3 Access
Used the following command to list available S3 buckets:

```bash
aws s3 ls --profile linux-s3-user
```

Successfully verified access to the existing S3 bucket.

## Commands Used

```bash
sudo apt update
sudo apt install -y awscli
aws --version
aws configure --profile linux-s3-user
aws sts get-caller-identity --profile linux-s3-user
aws s3 ls --profile linux-s3-user
```

## Learning Outcomes
- Understanding Amazon S3 bucket creation.
- Understanding IAM users and permissions.
- Launching and connecting to an Ubuntu EC2 instance.
- Installing and configuring AWS CLI.
- Accessing AWS S3 using Linux commands.

## Future Steps
- Create a file on Ubuntu.
- Upload the file to the S3 bucket.
- Download the file from S3 and verify its contents.

## Security Note
AWS credentials, secret access keys and private key files should never be uploaded to GitHub.

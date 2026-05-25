# AWS Resource Tracker

## Overview

AWS Resource Tracker is a Bash shell scripting project that automates the monitoring of AWS resources using AWS CLI commands. The script collects information about AWS services such as S3 Buckets, EC2 Instances, Lambda Functions, and IAM Users, then stores the output in a report file.

The project also uses a Linux Cron Job to automatically execute the script every day at 6 PM.

---

## Features

- List AWS S3 Buckets
- List AWS EC2 Instance IDs
- List AWS Lambda Functions
- List AWS IAM Users
- Save output into a report file
- Automate execution using Cron Jobs
- Beginner-friendly DevOps automation project

---

## Technologies Used

- Linux
- Bash Shell Scripting
- AWS CLI
- jq
- Cron Jobs
- EC2 Instance

---

## Project Structure

```bash
aws-resource-tracker/
│
├── aws_resource_tracker.sh
├── aws_report.txt
└── README.md
```

---

## Prerequisites

Before running this project, make sure the following tools are installed:

### 1. Install AWS CLI

```bash
sudo apt update
sudo apt install awscli -y
```

Verify installation:

```bash
aws --version
```

---

### 2. Install jq

`jq` is used to parse JSON output from AWS CLI.

Install jq:

```bash
sudo apt install jq -y
```

Verify installation:

```bash
jq --version
```

---

### 3. Configure AWS Credentials

Configure AWS CLI with your IAM credentials:

```bash
aws configure
```

Enter:
- AWS Access Key ID
- AWS Secret Access Key
- Default Region
- Output Format

Example:

```bash
AWS Access Key ID [None]: ****************
AWS Secret Access Key [None]: ****************
Default region name [None]: ap-south-1
Default output format [None]: json
```

---

## Script

Create a file named:

```bash
aws_resource_tracker.sh
```

Add the following script:

```bash
#!/bin/bash

############################################
# Author : Shubham Bhandari
# Date   : 26/05/2026
# Version: v1
############################################

OUTPUT_FILE="aws_report.txt"

echo "AWS Resource Report" > $OUTPUT_FILE
echo "===================" >> $OUTPUT_FILE

echo "S3 Buckets:" >> $OUTPUT_FILE
aws s3 ls >> $OUTPUT_FILE

echo "" >> $OUTPUT_FILE
echo "EC2 Instances:" >> $OUTPUT_FILE
aws ec2 describe-instances | jq '.Reservations[].Instances[].InstanceId' >> $OUTPUT_FILE

echo "" >> $OUTPUT_FILE
echo "Lambda Functions:" >> $OUTPUT_FILE
aws lambda list-functions >> $OUTPUT_FILE

echo "" >> $OUTPUT_FILE
echo "IAM Users:" >> $OUTPUT_FILE
aws iam list-users >> $OUTPUT_FILE

echo ""
echo "Report saved in $OUTPUT_FILE"
```

---

## How to Run the Project

### Step 1: Give Execute Permission

```bash
chmod +x aws_resource_tracker.sh
```

---

### Step 2: Run the Script

```bash
./aws_resource_tracker.sh
```

---

### Step 3: Check Generated Report

```bash
cat aws_report.txt
```

---

## Automating with Cron Job

### Open Crontab

```bash
crontab -e
```

Select editor:
- Choose `nano` if prompted

---

### Add Cron Job

```bash
0 18 * * * /bin/bash /home/ubuntu/shubham/aws_resource_tracker.sh >> /home/ubuntu/shubham/cron.log 2>&1
```

---

## Cron Job Explanation

```bash
0 18 * * *
```

| Field | Meaning |
|------|------|
| 0 | Minute |
| 18 | 6 PM |
| * | Every Day |
| * | Every Month |
| * | Every Weekday |

This command runs the script automatically every day at 6 PM.

---

## Output File

The script generates:

```bash
aws_report.txt
```

Sample Output:

```bash
AWS Resource Report
===================

S3 Buckets:
demo-s3-xyz-company

EC2 Instances:
i-0123456789abcdef0

Lambda Functions:
my-lambda-function

IAM Users:
Shubham
```

---

## Useful Commands

### View Cron Jobs

```bash
crontab -l
```

### Remove Cron Jobs

```bash
crontab -r
```

### View Cron Logs

```bash
cat cron.log
```

---

## Future Improvements

- Add CloudWatch Monitoring
- Store reports in S3
- Send Email Notifications
- Add AWS Cost Monitoring
- Dockerize the Project
- Terraform Integration

---

## Author

### Shubham Bhandari

DevOps | Cloud | AWS | Linux

---

## License

This project is created for learning and educational purposes.

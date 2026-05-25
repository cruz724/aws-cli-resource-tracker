# AWS Resource Tracker

## Overview
This project is a simple DevOps automation script written in Bash that tracks AWS resources using AWS CLI commands. The script generates a report containing details about AWS services and stores the output in a text file.

The script is automated using a Linux cron job to run daily at 6 PM.

---

## Features
- List AWS S3 Buckets
- List AWS EC2 Instance IDs
- List AWS Lambda Functions
- List AWS IAM Users
- Store output in a report file
- Automate execution using Cron Job

---

## Technologies Used
- Linux
- Bash Shell Scripting
- AWS CLI
- jq
- Cron Jobs

---

## Project Structure

```bash
aws_resource_tracker.sh
aws_report.txt
README.md

# Cloud Lab 6 Submission — AWS Lambda & Amazon S3

- **Student name:** NOY CHHANUN
- **Student ID:** e20220192
- **Learner Lab user name:** voclabs/user5623088=NOY_CHHANUN
- **Date completed:** December 11, 2026

---

## Overview

In this lab, an **AWS Lambda** function (`educative-lambda-function`, Python 3.12 runtime) was created and configured to automatically inspect objects in an **Amazon S3** bucket (`my-bucket-8017-8064-9442`), organize files into extension-based folders (`css/`, `jpg/`, `py/`), and log the summary counts to **Amazon CloudWatch Logs**.

---

## S3 Bucket Organization

The S3 bucket `my-bucket-8017-8064-9442` after the Lambda function organized the uploaded files into `css/`, `jpg/`, and `py/` folders.

![S3 bucket organized into folders](images/01-s3-organized.png)

## CloudWatch Logs

CloudWatch Log events for `/aws/lambda/educative-lambda-function` confirming successful execution (`Duration: 659.20 ms`) and logging the file counts (`We have 1 css file(s).`, `We have 1 jpg file(s).`, `We have 1 py file(s).`).

![CloudWatch logs for Lambda execution](images/02-cloudwatch-logs.png)

---

## Problems and how I solved them (optional)

- **IAM Permissions for S3 & CloudWatch:** Ensured the Lambda execution role had permissions to read, copy, and delete objects in `my-bucket-8017-8064-9442` as well as write log streams to CloudWatch Logs.
- **Verification of Folder Grouping:** Confirmed that files were moved into their respective `css/`, `jpg/`, and `py/` prefixes without leaving duplicate copies at the bucket root.

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.
- An AI tool suggested checking the CloudWatch Log group `/aws/lambda/educative-lambda-function` after invoking the Lambda function to verify both the printed file counts and the `REPORT` line for execution duration. I verified this directly in the CloudWatch Logs console.

## Clean up

- [x] Lambda function `educative-lambda-function` deleted.
- [x] S3 bucket `my-bucket-8017-8064-9442` emptied and deleted.
- [x] CloudWatch log group `/aws/lambda/educative-lambda-function` deleted.

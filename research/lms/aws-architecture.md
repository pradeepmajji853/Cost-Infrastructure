# Option 3: LMS on AWS

> Prices are suppliers' published prices and can change. Rupees use $1 = ₹92.42. Totals are **before GST** unless the table says otherwise. Server sizes and usage are our planning assumptions; change them in the spreadsheets.

![LMS on AWS](diagrams/03-aws-lms.png)

[Open as SVG](diagrams/03-aws-lms.svg) · [Edit the Mermaid source](diagrams/03-aws-lms.mmd)

## 1. Simple overview

AWS rents out building blocks: storage, databases, servers, video conversion. You pay for what you use. Amazon S3 is where we keep the original video files. CloudFront delivers those videos to students quickly. MediaConvert creates different video qualities so students with slower internet can still watch.

## 2. What it is used for

A platform that must stay up during failures, keep data in India, or meet a large customer's security questions.

## 3. How the parts talk to each other

1. The student's browser loads the site and video from **CloudFront**.
2. Requests such as "open lesson 4" pass through the **load balancer** to a **backend** copy.
3. The backend checks the **RDS** database.
4. A teacher's upload goes straight to **S3**. S3 adds a note to a to-do list (**SQS**). **MediaConvert** converts the file and saves the results to S3.
5. **CloudWatch** records what happened and warns you if something breaks.

## 4. Every service in this design

| Service | What it does | Why we may need it | Required or optional |
| --- | --- | --- | --- |
| S3 | Keeps files | Videos must live somewhere that cannot run out of disk | **Required** |
| CloudFront | Delivers files from nearby | Fast video, lower load | **Required** |
| EC2 | A rented computer | Runs the backend in the simple version | **EC2 or Fargate** |
| ECS Fargate | Runs containers without a server to look after | Runs the backend in the scalable version | **EC2 or Fargate** |
| RDS | Managed PostgreSQL or MySQL | Backups and updates done for you | **Required** (or run your own on EC2) |
| MediaConvert | Converts video | No conversion server to maintain | Optional: FFmpeg can do it |
| Amplify | Publishes the website | Easy website releases | Optional: S3 + CloudFront or the backend can serve it. Costs $0.15 per GB delivered, so never send video through it |
| Cognito | Login service | Sign-up, passwords, social login. First 10,000 monthly users free | Optional |
| Lambda | Runs a small piece of code for a few seconds | Reacts to uploads | Optional |
| SQS | A to-do list between programs | Slow work waits its turn | Optional at first |
| CloudWatch | Logs and alarms | You learn about problems before students tell you | Basic use required |
| Secrets Manager | Keeps passwords safely | No passwords in code | Recommended |
| Route 53 | Connects your domain name | Any DNS supplier works | Optional |
| S3 lifecycle and RDS backups | Moves old files to cheaper storage; keeps database copies | Protection and savings | **Required** |

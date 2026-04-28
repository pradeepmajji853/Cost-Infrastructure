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

## 5. Infrastructure requirements

| | A. Simple version | B. Scalable version |
|---|---|---|
| Parts | 1 EC2 server, S3, CloudFront, small RDS, FFmpeg or MediaConvert | CloudFront, S3, MediaConvert, load balancer, 2 to 4 Fargate containers, two-zone RDS, SQS, Lambda, CloudWatch |
| Good for | Up to about 1,000 students | 5,000 and more |
| If one server dies | The site is down until it restarts | Another copy continues |
| Monthly care | About 8 to 12 hours | About 24 to 32 hours |
| Advantages | Cheaper, easy to understand | Survives failures, grows by itself |
| Disadvantages | Downtime during updates | More parts, more charges, needs AWS knowledge |

## 6. Cost breakdown

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| AWS Mumbai | ₹10,468 | ₹10,815 | ₹15,516 | ₹64,688 | ₹2,03,481 |

Up to 1,000 students this is version A; from 5,000 it is version B. Annual figures include a one-off ₹16,636 to convert the first 100 hours of lessons.

**Line by line for 5,000 students**

| Item | Service and setup | Region | Unit price | Quantity | Monthly | Annual |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Frontend hosting | S3 + CloudFront |  | included |  | ₹0 | ₹0 |
| Backend hosting, CPU | AWS Fargate, Linux ARM, per vCPU | Mumbai (ap-south-1) | ₹2.20 / vCPU-hour | 2,920 | ₹6,431 | ₹77,171 |
| Backend hosting, memory | AWS Fargate, Linux ARM, per GB of memory | Mumbai (ap-south-1) | ₹0.24 / GB-hour | 5,840 | ₹1,409 | ₹16,904 |
| Database | AWS RDS PostgreSQL db.t4g.large (2 vCPU, 8 GB), two zones | Mumbai (ap-south-1) | ₹30.87 / hour | 730 | ₹22,534 | ₹2,70,406 |
| Database storage | AWS RDS gp3 storage, two zones | Mumbai (ap-south-1) | ₹24.21 / GB-month | 50 | ₹1,211 | ₹14,528 |
| Video storage, finished versions | AWS S3 Standard storage | Mumbai (ap-south-1) | ₹2.31 / GB-month | 126 | ₹291 | ₹3,493 |
| Video storage, originals | AWS S3 Glacier Instant Retrieval storage | Mumbai (ap-south-1) | ₹0.46 / GB-month | 200 | ₹92 | ₹1,109 |
| Video encoding, 720p | AWS MediaConvert Basic, HD output up to 30 fps | Mumbai (ap-south-1) | ₹1.39 / minute | 600 | ₹832 | ₹9,981 |
| Video encoding, 480p + 360p | AWS MediaConvert Basic, SD output up to 30 fps | Mumbai (ap-south-1) | ₹0.69 / minute | 1,200 | ₹832 | ₹9,981 |
| Video encoding, first library | AWS MediaConvert Basic, HD output up to 30 fps | Mumbai (ap-south-1) | ₹1.39 / minute | 12,000 | ₹0 | ₹16,636 |
| Video delivery | CloudFront flat-rate plan: smallest one whose request and GB allowances both fit (see Usage) | Global | ₹18,484.00 / month | 1 | ₹18,484 | ₹2,21,808 |
| Login and accounts | AWS Cognito Essentials, per monthly user beyond 10,000 free | Mumbai (ap-south-1) | ₹1.39 / user | 0 | ₹0 | ₹0 |
| Backups | AWS RDS backup storage beyond the free allocation | Mumbai (ap-south-1) | ₹8.78 / GB-month | 50 | ₹439 | ₹5,268 |
| Monitoring, logs | AWS CloudWatch Logs, data collected | Mumbai (ap-south-1) | ₹61.92 / GB | 40 | ₹2,477 | ₹29,722 |
| Monitoring, alarms | AWS CloudWatch alarm | Mumbai (ap-south-1) | ₹9.24 / alarm-month | 10 | ₹92 | ₹1,109 |
| Email | AWS SES email | Mumbai (ap-south-1) | ₹9.24 / 1,000 emails | 50 | ₹462 | ₹5,545 |
| Domain and HTTPS certificate | Hostinger .com domain, regular yearly price | India | ₹1,499.00 / year | 0.1 | ₹125 | ₹1,499 |
| Public addresses (IPv4) | AWS Public IPv4 address | Mumbai (ap-south-1) | ₹0.46 / hour | 2,190 | ₹1,012 | ₹12,144 |
| Secrets | AWS Secrets Manager, per secret | Mumbai (ap-south-1) | ₹36.97 / secret-month | 5 | ₹185 | ₹2,218 |
| Background jobs | AWS SQS requests (first million free) | Mumbai (ap-south-1) | ₹36.97 / million | 1 | ₹37 | ₹444 |
| Load balancer | AWS Application Load Balancer, hourly charge | Mumbai (ap-south-1) | ₹2.21 / hour | 730 | ₹1,612 | ₹19,349 |
| Load balancer capacity | AWS Application Load Balancer capacity unit (LCU) | Mumbai (ap-south-1) | ₹0.74 / hour | 1,460 | ₹1,079 | ₹12,954 |
| NAT Gateway, hours | AWS NAT Gateway, hourly charge | Mumbai (ap-south-1) | ₹5.18 / hour | 730 | ₹3,778 | ₹45,338 |
| NAT Gateway, data | AWS NAT Gateway, data processed | Mumbai (ap-south-1) | ₹5.18 / GB | 100 | ₹518 | ₹6,211 |
| Other: test server | AWS EC2 t4g.small (2 vCPU, 2 GB, ARM Linux) | Mumbai (ap-south-1) | ₹1.04 / hour | 730 | ₹756 | ₹9,068 |
| **Total before GST** |  |  |  |  | ₹64,688 | ₹7,92,887 |
| GST 18% |  |  |  |  | ₹11,644 | ₹1,42,720 |
| **Total with GST** |  |  |  |  | ₹76,331 | ₹9,35,606 |

**The most important AWS price choice: how you pay CloudFront**

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Whole LMS, CloudFront monthly plan | ₹10,468 | ₹10,815 | ₹15,516 | ₹64,688 | ₹2,03,481 |
| Whole LMS, CloudFront pay-as-you-go | ₹14,575 | ₹36,894 | ₹69,060 | ₹2,83,150 | ₹5,20,075 |

The monthly plans are $15 (10 million requests, 50 TB), $200 (125 million requests, 50 TB) and from $1,000 up. Three cautions:

- **Requests run out before terabytes.** One hour of video in 6-second pieces is 600 requests. Ten million requests is about 16,700 viewing hours, or 11 TB, not 50 TB.
- There is no extra bill if you go over, but AWS may slow delivery if you stay over for months. It may also serve students from places further away.
- The $15 plan has no uptime promise.

We chose the smallest plan that fits **both** limits. Ask AWS to confirm in writing that your video use is acceptable before relying on it.

**Charges people forget** (one month, before GST): an idle NAT Gateway ₹3,778; an idle load balancer ₹1,612; each public IPv4 address ₹337; 100 GB of logs ₹6,192; 100 GB of forgotten disk ₹843.

## 7. How it grows

Start with version A. Add a second server and a load balancer first, then a two-zone database, then Fargate. Autoscaling adds backend copies when they are busy. S3, CloudFront and SQS grow without any action.

## 8. Security

- Keep the database and backend in a **private network** with no public address.
- Let only CloudFront read the video storage.
- Give each program only the permissions it needs.
- Turn on two-step login and create a **billing alarm on the first day**.
- Put hacking labs in a **different AWS account**.

## 9. Advantages

- Mumbai region
- Very reliable storage
- Grows without moving to a new supplier
- Answers most security questions from large customers

## 10. Disadvantages

- Many small charges that are easy to miss
- Needs someone who knows AWS
- Pay-as-you-go video delivery is the most expensive option we priced
- More than a new platform needs

## 11. When to use it

You have over 5,000 students, or a customer requires data in India and high uptime, and you have AWS skill in the team.

## 12. When not to use it

- You have fewer than 1,000 students and no AWS experience
- Your only reason is that large companies use it

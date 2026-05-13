# Learning platform (LMS): start here

> Prices are suppliers' published prices and can change. Rupees use $1 = ₹92.42. Totals are **before GST** unless the table says otherwise. Server sizes and usage are our planning assumptions; change them in the spreadsheets.

## What an LMS has to do

| Feature | What sits behind it |
|---|---|
| Sign-up and login | A login library inside your app, or a ready-made login service such as Cognito or Supabase Auth |
| Admin dashboard, courses, modules, assignments, quizzes, certificates | Your **backend** (the program that makes decisions) and your **database** (the organised record of everything) |
| Video lessons | Storage, encoding and a delivery network. This is the only heavy part |
| Student progress | One small database update every 30 seconds while a student watches |
| Payments | A payment gateway. It takes a percentage of each sale, so it is a sales cost and is **not** in our tables |
| Access control | The backend checks "has this student paid or been enrolled?" before giving a video link |
| Analytics | Counting what is already in the database |
| Notifications | An email service |

## What happens to one video, from upload to "continue watching"

| Step | What happens | VPS version | AWS version | Bunny version |
|---|---|---|---|---|
| 1. Upload | The teacher sends a 2 GB file | Nginx and backend | Direct to S3 | Direct to Bunny Stream |
| 2. Keep the original | So it can be converted again later | Copied to Cloudflare R2 | S3, cheap tier | Cloudflare R2 |
| 3. Encode | Make 720p, 480p and 360p versions, cut into 6-second pieces | FFmpeg | MediaConvert | Bunny Stream, free standard encoding |
| 4. Open the lesson | Backend checks the student and returns a link that expires soon | Backend | Backend | Backend |
| 5. Deliver | Nearby servers send the small pieces | The VPS itself | CloudFront | Bunny network |
| 6. Save progress | The player reports "student is at 12:30" | PostgreSQL | RDS | Your database |
| 7. Resume | Next visit, the player starts at 12:30 | PostgreSQL | RDS | Your database |

Amazon S3 is where the video files are kept. CloudFront delivers them quickly. MediaConvert creates different qualities so students with slower internet can still watch.

## The three designs

| Design | In one line | Read |
| --- | --- | --- |
| Budget VPS | One rented computer does everything | [vps-architecture.md](vps-architecture.md) |
| Hybrid | Each job goes to a specialist supplier | [hybrid-architecture.md](hybrid-architecture.md) |
| AWS | Everything in one large cloud, in Mumbai | [aws-architecture.md](aws-architecture.md) |

Video costs are in [video-storage-and-delivery.md](video-storage-and-delivery.md). Full line-by-line costs are in [lms-cost-models.md](lms-cost-models.md).

## Monthly cost, expected usage

![Monthly LMS cost](diagrams/chart-lms-monthly-cost.png)

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Budget VPS | ₹3,908 | ₹3,945 | ₹5,991 | ₹17,558 | ₹28,818 |
| Hybrid | ₹8,316 | ₹18,593 | ₹34,258 | ₹1,10,597 | ₹2,09,025 |
| AWS Mumbai | ₹10,468 | ₹10,815 | ₹15,516 | ₹64,688 | ₹2,03,481 |

**What we would choose:** a VPS for the app and a video service for the video. It costs about ₹4,322 a month for 100 students, and ₹6,603 (Bunny Volume network) to ₹19,080 (Standard network) for 1,000.

## Growing from 100 to 50,000 students

Registered students are not simultaneous students. With our expected numbers, 10,000 registered means 4,000 active in the month and only about 548 watching in the busy hour. They create about 18 small progress updates a second, which is light work for one good server. The same students pull 54 TB of video. **Servers grow slowly. Video grows with every hour watched.**

| Stage | Set-up | Stays on the VPS | Moves out | Main cost |
|---|---|---|---|---|
| 1: 100 to 500 students | One VPS + video service | Website, backend, database | Video, backups, email | The VPS and test server |
| 2: 1,000 to 5,000 | Larger VPS, then a second one for the database. Managed database when one bad day would hurt sales | Website, backend | Database, slow jobs into a queue | Video delivery |
| 3: 10,000 to 50,000 | 2 to 4 app servers, load balancer, managed database with standby, cache, queue | Nothing critical | Everything | Video delivery, by far |

When to add each piece:

- **Load balancer and second app server:** when you can no longer accept the site being down during an update. Usually near 5,000 students.
- **Separate database:** at about 5,000 registered, or when the database uses half the server's memory.
- **Queue** (a to-do list for slow work): when certificates, emails or encoding slow down page loading.
- **Autoscaling** (adding servers by itself): when your busy hour needs three or more app servers.
- **Kubernetes:** not for this LMS. Even 50,000 registered students fit on a handful of ordinary servers.

At stage 3, 20,000 active students watching 20 hours each pull about 270 TB a month. That costs about ₹1,24,767 on the Bunny Volume network or ₹20,86,659 on CloudFront pay-as-you-go. At that size, ask suppliers for a private quote.

![Future scalable LMS](diagrams/09-future-scalable-lms.png)

[Open as SVG](diagrams/09-future-scalable-lms.svg) · [Edit the Mermaid source](diagrams/09-future-scalable-lms.mmd)

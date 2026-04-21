# Option 2: Hybrid LMS

> Prices are suppliers' published prices and can change. Rupees use $1 = ₹92.42. Totals are **before GST** unless the table says otherwise. Server sizes and usage are our planning assumptions; change them in the spreadsheets.

![Hybrid LMS](diagrams/02-hybrid-lms.png)

[Open as SVG](diagrams/02-hybrid-lms.svg) · [Edit the Mermaid source](diagrams/02-hybrid-lms.mmd)

## 1. Simple overview

Instead of one company doing everything, each job goes to a supplier that is good at it. Vercel shows the website, Render (or a VPS) runs the backend, a managed database keeps records, and Bunny Stream handles all video.

It is like a small restaurant that buys bread from a baker instead of building an oven.

## 2. What it is used for

A growing LMS of 500 to 10,000 students with a small team that wants to build courses, not repair servers.

## 3. How the parts talk to each other

1. The student opens the site on **Vercel**.
2. The site asks the **backend** on Render for courses and progress.
3. The backend checks the **database** and creates a short-lived video link.
4. The student's player collects the video directly from **Bunny's delivery network**. Video never passes through your backend.
5. New uploads go to Bunny, which converts them automatically.

## 4. Every service in this design

| Part | In plain words | What else could do this job? |
| --- | --- | --- |
| Vercel | Shows the website quickly everywhere. The free plan is for non-commercial use, so a business pays $20 a person | The same VPS as the backend, or Render |
| Render | Runs the backend and restarts it if it crashes. Nearest region to India is Singapore | Hostinger or DigitalOcean VPS |
| Managed PostgreSQL | A database someone else keeps updated and backed up | Supabase, Amazon RDS |
| Bunny Stream | Converts, stores and plays video in one service | Cloudflare R2 + FFmpeg, or S3 + MediaConvert + CloudFront |
| Cloudflare R2 | File storage with no charge for downloads. We keep originals and backups here | Amazon S3, DigitalOcean Spaces |
| Email service | Sends receipts and resets | Amazon SES, or Resend (free up to 3,000 a month, then $20 for 50,000) |

**Which suppliers replace each other, and which work together?**

| Supplier | What it can replace | What it works well with |
|---|---|---|
| Hostinger VPS | Render, Vercel and a managed database, if you do the work | Bunny Stream, R2 |
| DigitalOcean | Hostinger. Costs more, but billed by the second and has a Bangalore region | Bunny Stream, R2 |
| Hetzner | Hostinger, but there is no India region; Singapore is closest and no longer cheap | Background jobs that do not need to be near students |
| Render | Your own VPS | Vercel, Bunny Stream |
| Vercel | Website hosting only. Not a place for long video jobs | Render, Supabase |
| Supabase | Database + login + small file storage | Vercel, Bunny Stream |
| Cloudflare R2 + CDN | S3 + CloudFront | Needs FFmpeg or MediaConvert to make the video versions |
| Bunny Stream | S3 + MediaConvert + CloudFront together | Any backend |

## 5. Infrastructure requirements

- 1 to 3 paid website seats
- 1 to 3 backend copies, from 1 vCPU and 2 GB each
- PostgreSQL with 1 to 8 GB of memory
- 126 GB of finished video and 200 GB of originals (100 lesson hours)
- One person who can connect the services

## 6. Cost breakdown

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Hybrid | ₹8,316 | ₹18,593 | ₹34,258 | ₹1,10,597 | ₹2,09,025 |

Expected range for 10,000 students: ₹1,06,092 (low use) to ₹5,83,326 (high use).

**Line by line for 1,000 students**

| Item | Service and setup | Region | Unit price | Quantity | Monthly | Annual |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Frontend hosting | Vercel Pro plan, per developer seat (includes $20 usage credit) | Global | ₹1,848.40 / seat-month | 2 | ₹3,697 | ₹44,362 |
| Backend hosting | Render Web service 1 CPU, 2 GB | Singapore | ₹2,310.50 / month | 2 | ₹4,621 | ₹55,452 |
| Backend workspace fee | Render Workspace: Pro | Singapore | ₹2,310.50 / month | 1 | ₹2,310 | ₹27,726 |
| Database | Render PostgreSQL 1 CPU, 4 GB | Singapore | ₹5,083.10 / month | 1 | ₹5,083 | ₹60,997 |
| Database storage | Render PostgreSQL storage | Singapore | ₹27.73 / GB-month | 20 | ₹555 | ₹6,654 |
| Video storage | Bunny Stream storage, first region (Singapore) | Singapore | ₹0.92 / GB-month | 126 | ₹116 | ₹1,397 |
| Video encoding | Bunny Stream standard encoding |  | included |  | ₹0 | ₹0 |
| Video delivery | Bunny Stream delivery, Standard network, Asia and Oceania | Asia | ₹2.77 / GB | 5,400 | ₹14,972 | ₹1,79,664 |
| Login and accounts | Built into the application |  | included |  | ₹0 | ₹0 |
| Backups | Cloudflare R2 Standard storage, announced new price (used here) | Global | ₹1.71 / GB-month | 220 | ₹376 | ₹4,514 |
| Monitoring | Suppliers' built-in logs and alerts |  | included |  | ₹0 | ₹0 |
| Email | AWS SES email | Mumbai (ap-south-1) | ₹9.24 / 1,000 emails | 10 | ₹92 | ₹1,109 |
| Domain and HTTPS certificate | Hostinger .com domain, regular yearly price | India | ₹1,499.00 / year | 0.1 | ₹125 | ₹1,499 |
| Other: test backend | Render Web service 1 CPU, 2 GB | Singapore | ₹2,310.50 / month | 1 | ₹2,310 | ₹27,726 |
| **Total before GST** |  |  |  |  | ₹34,258 | ₹4,11,101 |
| GST 18% |  |  |  |  | ₹6,167 | ₹73,998 |
| **Total with GST** |  |  |  |  | ₹40,425 | ₹4,85,099 |

Video delivery is the largest line. Ways to cut the bill:

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Bunny Standard network (above) | ₹8,316 | ₹18,593 | ₹34,258 | ₹1,10,597 | ₹2,09,025 |
| Bunny Volume network | ₹7,068 | ₹12,355 | ₹21,782 | ₹48,214 | ₹84,258 |
| Cloudflare R2, encoded by you | ₹6,918 | ₹11,206 | ₹19,385 | ₹36,302 | ₹60,668 |
| **VPS instead of Vercel + Render**, Bunny Standard | ₹4,322 | ₹10,348 | ₹19,080 | ₹83,737 | ₹1,65,458 |
| **VPS instead of Vercel + Render**, Bunny Volume | ₹3,074 | ₹4,109 | ₹6,603 | ₹21,353 | ₹40,691 |

The Volume network has 10 locations, fewer than Standard. **Test it with students on Indian mobile networks before choosing it.** We could not verify its speed in India.

## 7. How it grows

Video needs no work from you: Bunny simply sends more. For the backend, you add copies with a setting. For the database, you move to a larger plan. This design goes a long way before it needs redesign.

## 8. Security

- Use short-lived video links and allow playback only on your domain.
- Keep the database private; only the backend may connect.
- Turn on two-step login for every supplier account. Five suppliers means five doors.
- Keep keys in each supplier's secret settings, never in the code.
- Note for college contracts: student records sit in Singapore, video in Singapore with copies worldwide.

## 9. Advantages

- Very little server care: about 4 to 20 hours a month in our estimate
- Video conversion and player included
- Any one part can be replaced
- Costs start small

## 10. Disadvantages

- Several bills and several logins
- Standard video delivery costs grow with every hour watched
- The backend is in Singapore, not India, unless you use a VPS in India
- Bills in dollars move with the exchange rate

## 11. When to use it

You want to launch quickly, video matters, and you have one or two developers. **For most new LMSs this is our recommended direction, with a VPS for the app to save money.**

## 12. When not to use it

- A customer insists that all data stays in India
- You already run everything on AWS
- You need one supplier and one contract for a government bid

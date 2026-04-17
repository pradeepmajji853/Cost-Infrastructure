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

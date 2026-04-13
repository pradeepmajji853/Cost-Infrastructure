# Option 1: LMS on one VPS

> Prices are suppliers' published prices and can change. Rupees use $1 = ₹92.42. Totals are **before GST** unless the table says otherwise. Server sizes and usage are our planning assumptions; change them in the spreadsheets.

![LMS on one VPS](diagrams/01-vps-lms.png)

[Open as SVG](diagrams/01-vps-lms.svg) · [Edit the Mermaid source](diagrams/01-vps-lms.mmd)

## 1. Simple overview

A **VPS** is a rented computer that is always on. You get a fixed share of a bigger machine for a fixed monthly price. Here, that one computer runs the website, the backend, the database and the video files.

It is like running a shop from one room: the counter, the stock and the accounts are all in the same place. Cheap and easy to understand, until the room is full or the door jams.

## 2. What it is used for

A first LMS, a pilot with one college, or an internal training site of up to about 500 registered students.

## 3. How the parts talk to each other

1. The student opens the site. **Nginx** receives the visit and passes it to the website or the backend.
2. The **backend** checks the login and reads courses from **PostgreSQL**.
3. When a teacher uploads a video, **FFmpeg** makes smaller versions and saves them on the disk.
4. When a student presses play, Nginx sends the video pieces from the same disk. If you add a CDN, the CDN sends them instead.
5. Every night, the database is copied to a different company.

## 4. Every service in this design

| Part | In plain words | Needed on day one? |
| --- | --- | --- |
| Next.js or React | The screens students see | Yes |
| Node.js backend | Makes decisions: who may watch, what score, what price | Yes |
| PostgreSQL (or MySQL) | The organised record book. Either works; we picked PostgreSQL | Yes |
| Nginx | The front door. Sends each visit to the right program | Yes |
| Docker | Packs each program with everything it needs, so it runs the same on any computer | Recommended |
| FFmpeg | Free tool that converts videos into several qualities | Only if you host video yourself |
| CDN | A network of computers near students that keeps copies of your videos | Strongly recommended |
| Let's Encrypt | Free certificate that gives the padlock (HTTPS) | Yes |
| Backups | Copies kept somewhere else | Yes, from the first student |

## 5. Infrastructure requirements

Hostinger India plans. Prices exclude GST and the first price needs 24 months paid upfront.

| Plan | vCPU / RAM / disk / traffic | Intro per month | Pay upfront | Renewal per month | Intro + GST | Renewal + GST |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| KVM 1 | 1 / 4 GB / 50 GB / 4 TB | ₹599 | ₹14,376 | ₹999 | ₹707 | ₹1,179 |
| KVM 2 | 2 / 8 GB / 100 GB / 8 TB | ₹779 | ₹18,696 | ₹1,199 | ₹919 | ₹1,415 |
| KVM 4 | 4 / 16 GB / 200 GB / 16 TB | ₹1,099 | ₹26,376 | ₹2,399 | ₹1,297 | ₹2,831 |
| KVM 8 | 8 / 32 GB / 400 GB / 32 TB | ₹2,199 | ₹52,776 | ₹4,399 | ₹2,595 | ₹5,191 |

KVM 4 looks like ₹1,099 but renews at ₹2,399, more than double. Our totals use the **renewal** price.

**What if we keep 200 GB of video on the VPS?**

| Question | Answer |
|---|---|
| Will it fit? | Not on KVM 4: its whole disk is 200 GB and the system, database and conversions need about 40 GB. You need KVM 8, which leaves about 160 GB free |
| Can it deliver? | Yes, for small groups. 32 TB of traffic is about 47,000 hours of 720p viewing a month |
| How many at once? | At 1.5 Mbps each, 200 viewers need 300 Mbps. We treat that as the safe limit. The advertised 1 Gbps port is a ceiling, not a promise |
| What if traffic runs out? | Hostinger slows the server to 10 Mbps until the month resets. That is about 6 viewers, and the website slows down too |
| Can it also encode? | Yes, but slowly. Hostinger limits the CPU temporarily after hours of heavy use. A busy conversion in the evening can make pages slow for everyone |
| What if the disk fails? | Website, database and videos fail together |

**Better: VPS for the app only, video elsewhere.** The disk problem, the traffic limit and the encoding problem all disappear. KVM 2 is then enough for the first 500 students.

## 6. Cost breakdown

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Budget VPS | ₹3,908 | ₹3,945 | ₹5,991 | ₹17,558 | ₹28,818 |

Low and high usage only change this from 5,000 students upwards, when video needs its own servers: ₹20,020 to ₹59,611 for 10,000 students.

**Line by line for 500 students**

| Item | Service and setup | Region | Unit price | Quantity | Monthly | Annual |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Frontend hosting | Served by the application VPS |  | included |  | ₹0 | ₹0 |
| Backend hosting | Hostinger KVM 4 renewal price | India | ₹2,399.00 / month | 1 | ₹2,399 | ₹28,788 |
| Database | PostgreSQL on the same VPS |  | included |  | ₹0 | ₹0 |
| Video storage | On the VPS disk |  | included |  | ₹0 | ₹0 |
| Video encoding | FFmpeg on the VPS |  | included |  | ₹0 | ₹0 |
| Video delivery | The VPS's included traffic |  | included |  | ₹0 | ₹0 |
| Login and accounts | Built into the application |  | included |  | ₹0 | ₹0 |
| Backups | Cloudflare R2 Standard storage, announced new price (used here) | Global | ₹1.71 / GB-month | 220 | ₹376 | ₹4,514 |
| Monitoring | Self-hosted uptime checker |  | included |  | ₹0 | ₹0 |
| Email | AWS SES email | Mumbai (ap-south-1) | ₹9.24 / 1,000 emails | 5 | ₹46 | ₹555 |
| Domain and HTTPS certificate | Hostinger .com domain, regular yearly price | India | ₹1,499.00 / year | 0.1 | ₹125 | ₹1,499 |
| Other: test server | Hostinger KVM 1 renewal price | India | ₹999.00 / month | 1 | ₹999 | ₹11,988 |
| **Total before GST** |  |  |  |  | ₹3,945 | ₹47,343 |
| GST 18% |  |  |  |  | ₹710 | ₹8,522 |
| **Total with GST** |  |  |  |  | ₹4,655 | ₹55,865 |

With the VPS for the app and Bunny Stream for video instead: ₹10,348 a month on the Standard network or ₹4,109 on the Volume network, for the same 500 students.

## 7. How it grows

1. Move to a bigger plan (**vertical scaling**: one stronger computer). Takes minutes of downtime.
2. Move video to a video service.
3. Move the database to its own server.
4. Add a second app server and a load balancer (**horizontal scaling**: more computers sharing the work).

Each step is a manual project. Nothing grows by itself.

## 8. Security

- Open only web ports to the public. Allow admin login only with keys, never passwords.
- Keep the database closed to the internet.
- Install updates monthly. Nobody does this for you.
- Keep backups with another company, and practise restoring one.
- Give each video link a short life so it cannot be shared for ever.

## 9. Advantages

- Lowest bill and a price you know in advance
- Generous traffic included
- Easy for one developer to understand
- Simple to move: it is ordinary Linux and Docker

## 10. Disadvantages

- One failure stops everything
- You are the maintenance team: we estimate 12 to 16 hours a month at small size and 60 at 10,000 students
- The intro price ends after the first term
- Traffic above the limit makes the whole site slow
- At 10,000 students it is cheapest on paper (₹28,818), but that means six servers to look after and no protection if one fails at exam time

## 11. When to use it

You have under 500 students, one technical person, a small budget, and can accept a few hours of downtime.

## 12. When not to use it

- A contract promises uptime
- Hundreds of students watch at the same moment
- Nobody on the team can fix a Linux server at night
- You also want to run hacking labs. **Never put labs on this server**

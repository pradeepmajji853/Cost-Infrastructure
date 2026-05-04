# Video: storing it, converting it, delivering it

> Prices are suppliers' published prices and can change. Rupees use $1 = ₹92.42. Totals are **before GST** unless the table says otherwise. Server sizes and usage are our planning assumptions; change them in the spreadsheets.

Storing video is cheap. **Sending it to students is the real cost.**

## Why 200 GB of video can become many terabytes

Think of one cookbook in a library. It takes one space on the shelf. If 1,000 people each photocopy it, the copier prints 1,000 books.

- **Example 1.** You store 200 GB. That is about 296 hours of 720p video. If 1,000 students each watch 20 hours, you deliver 1,000 x 13.5 GB = **13,500 GB (13.5 TB)**: 67 times what you store.
- **Example 2.** One 30-minute lesson is about 0.34 GB. If a class of 60 watches it once, you deliver 20 GB. If they all watch it again before the exam, 40 GB. You still store 0.34 GB.

## The words you will hear

| Word | Plain meaning |
|---|---|
| Storage | Where files rest. Paid per GB per month |
| Encoding (or transcoding) | Converting one big file into versions that play well on phones and laptops. Paid once per video |
| Bandwidth | How much data is moving at one moment, like the width of a pipe |
| Egress | Data leaving a supplier towards students. Often charged per GB |
| CDN | A network of computers near students that keeps copies |
| Adaptive bitrate | The player changes quality by itself when the internet gets slower |
| MP4 | One whole file in one quality. Simple. Fine for short clips |
| HLS | The video cut into pieces of about 6 seconds, in several qualities. The player picks the right quality for each piece. Best for lessons |

## Storage: monthly cost before GST

| Video stored | 100 GB | 200 GB | 500 GB | 1 TB |
| --- | ---: | ---: | ---: | ---: |
| Amazon S3 Standard, Mumbai | ₹231 | ₹462 | ₹1,155 | ₹2,310 |
| Cloudflare R2 (announced new price) | ₹154 | ₹325 | ₹838 | ₹1,693 |
| Bunny Stream, Singapore | ₹92 | ₹185 | ₹462 | ₹924 |
| DigitalOcean Spaces | ₹462 | ₹462 | ₹924 | ₹1,848 |
| AWS server disk (EBS) | ₹843 | ₹1,686 | ₹4,214 | ₹8,429 |
| Hostinger VPS that has room (renewal price) | ₹2,399 | ₹4,399 | ₹8,798 | ₹13,197 |

The VPS row includes the computer itself. It jumps because you must buy a bigger computer, or several, only to get more disk. 500 GB needs two KVM 8 servers and 1 TB needs three. Object storage (S3, R2, Bunny) grows one GB at a time and has no disk to fill.

Bunny bills for every quality version. 100 lesson hours with three qualities is 126 GB in our model, plus 200 GB of originals kept on R2.

## How much each student uses

720p at 1.5 Mbps: 1.5 x 3,600 / 8 / 1,000 = **0.675 GB an hour**.

| Hours a month | 30-minute lessons | GB per student |
| --- | ---: | ---: |
| 10 | 20 | 6.75 |
| 20 | 40 | 13.5 |
| 40 | 80 | 27 |

## Delivery: total and cost per month

"Students" here means **active** students who really watch. Before GST.

| Hours each | Active students | Total TB | CloudFront pay-as-you-go | CloudFront monthly plan | Bunny Standard, Asia | Bunny Volume | Cloudflare R2 reads | KVM 8 servers needed |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 10 | 100 | 0.7 | ₹6,866 | ₹1,386 | ₹1,872 | ₹312 | ₹0 | 1 (₹4,399) |
| 10 | 500 | 3.4 | ₹34,332 | ₹1,386 | ₹9,358 | ₹1,560 | ₹0 | 1 (₹4,399) |
| 10 | 1,000 | 6.8 | ₹68,663 | ₹1,386 | ₹18,715 | ₹3,119 | ₹0 | 1 (₹4,399) |
| 10 | 5,000 | 33.8 | ₹2,90,638 | ₹18,484 | ₹93,575 | ₹15,596 | ₹665 | 2 (₹8,798) |
| 10 | 10,000 | 67.5 | ₹5,54,243 | ₹1,34,009 | ₹1,87,150 | ₹31,192 | ₹1,664 | 4 (₹17,596) |
| 20 | 100 | 1.4 | ₹13,733 | ₹1,386 | ₹3,743 | ₹624 | ₹0 | 1 (₹4,399) |
| 20 | 500 | 6.8 | ₹68,663 | ₹1,386 | ₹18,715 | ₹3,119 | ₹0 | 1 (₹4,399) |
| 20 | 1,000 | 13.5 | ₹1,29,564 | ₹18,484 | ₹37,430 | ₹6,238 | ₹67 | 1 (₹4,399) |
| 20 | 5,000 | 67.5 | ₹5,54,243 | ₹1,34,009 | ₹1,87,150 | ₹31,192 | ₹1,664 | 4 (₹17,596) |
| 20 | 10,000 | 135.0 | ₹10,72,442 | ₹3,23,470 | ₹3,74,301 | ₹62,384 | ₹3,660 | 7 (₹30,793) |
| 40 | 100 | 2.7 | ₹27,465 | ₹1,386 | ₹7,486 | ₹1,248 | ₹0 | 1 (₹4,399) |
| 40 | 500 | 13.5 | ₹1,29,564 | ₹18,484 | ₹37,430 | ₹6,238 | ₹67 | 1 (₹4,399) |
| 40 | 1,000 | 27.0 | ₹2,36,946 | ₹18,484 | ₹74,860 | ₹12,477 | ₹466 | 2 (₹8,798) |
| 40 | 5,000 | 135.0 | ₹10,72,442 | ₹3,23,470 | ₹3,74,301 | ₹62,384 | ₹3,660 | 7 (₹30,793) |
| 40 | 10,000 | 270.0 | ₹20,86,659 | ₹5,54,520 | ₹7,48,602 | ₹1,24,767 | ₹7,652 | 14 (₹61,586) |

![Delivery price comparison](diagrams/chart-video-delivery.png)

How to read this table:

- **CloudFront pay-as-you-go** is the list price per GB delivered to India.
- **CloudFront monthly plan** is the smallest plan that fits both the request and GB limits. See the cautions in [aws-architecture.md](aws-architecture.md).
- **R2** does not charge for delivery, only for file reads beyond 10 million a month. You must make the video versions yourself and test the speed in India. Cloudflare's terms allow video through its CDN when it is stored in a paid service such as R2.
- **KVM 8 servers** shows how many VPSs you would need if you deliver video yourself. Cheap, but you become the CDN company.

## Encoding: three choices

| Choice | Cost for 100 lesson hours in 3 qualities | Good to know |
|---|---|---|
| Bunny Stream standard encoding | Free | Player included |
| AWS MediaConvert, basic | ₹16,636 once (6,000 minutes x $0.030) | No server to maintain |
| FFmpeg on your VPS | No licence fee | Uses your server for many hours; run at night |

## When is Bunny Stream the right choice?

Use it when you want upload, conversion, storage, player and delivery from one supplier, and you deliver less than about 10 TB a month. Start on the Standard network. Once the delivery bill passes about ₹20,000 a month, test the Volume network, R2 or a CloudFront plan.

Do not use it alone if you need strong copy protection. Its enterprise protection costs $99 a month extra. No service can stop a person filming the screen.

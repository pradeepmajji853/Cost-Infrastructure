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

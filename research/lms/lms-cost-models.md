# LMS cost models, line by line

> Prices are suppliers' published prices and can change. Rupees use $1 = ₹92.42. Totals are **before GST** unless the table says otherwise. Server sizes and usage are our planning assumptions; change them in the spreadsheets.

The same tables with live formulas are in [lms-cost-model.xlsx](../../lms-cost-model.xlsx).

## Usage behind the numbers

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Active students: low / expected / high | 25 / 40 / 70 | 125 / 200 / 350 | 250 / 400 / 700 | 1,250 / 2,000 / 3,500 | 2,500 / 4,000 / 7,000 |
| TB delivered: low / expected / high | 0.2 / 0.5 / 1.9 | 0.8 / 2.7 / 9.4 | 1.7 / 5.4 / 18.9 | 8.4 / 27.0 / 94.5 | 16.9 / 54.0 / 189.0 |
| Watching at once in the busy hour | 2 / 6 / 20 | 9 / 28 / 96 | 18 / 55 / 192 | 86 / 274 / 959 | 172 / 548 / 1,918 |

Low is 25% active and 10 hours each. Expected is 40% and 20 hours. High is 70% and 40 hours. Busy hour is 5 times the average hour.

**Why registered students can grow without servers growing as fast:** people sign up once but study at different times. At 1,000 registered, about 55 watch at once. At 10,000, about 548. Both are light work for the app, because the CDN, not the app, sends the video.

## Totals

**Monthly, before GST**

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Budget VPS | ₹3,908 | ₹3,945 | ₹5,991 | ₹17,558 | ₹28,818 |
| Hybrid | ₹8,316 | ₹18,593 | ₹34,258 | ₹1,10,597 | ₹2,09,025 |
| AWS Mumbai | ₹10,468 | ₹10,815 | ₹15,516 | ₹64,688 | ₹2,03,481 |

**Monthly, with 18% GST**

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Budget VPS | ₹4,612 | ₹4,655 | ₹7,070 | ₹20,719 | ₹34,006 |
| Hybrid | ₹9,813 | ₹21,940 | ₹40,425 | ₹1,30,505 | ₹2,46,649 |
| AWS Mumbai | ₹12,353 | ₹12,762 | ₹18,308 | ₹76,331 | ₹2,40,107 |

**Annual, before GST**

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Budget VPS | ₹46,900 | ₹47,343 | ₹71,898 | ₹2,10,698 | ₹3,45,819 |
| Hybrid | ₹99,793 | ₹2,23,118 | ₹4,11,101 | ₹13,27,168 | ₹25,08,295 |
| AWS Mumbai | ₹1,42,256 | ₹1,46,415 | ₹2,02,823 | ₹7,92,887 | ₹24,58,405 |

**Annual, with 18% GST**

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Budget VPS | ₹55,342 | ₹55,865 | ₹84,839 | ₹2,48,624 | ₹4,08,067 |
| Hybrid | ₹1,17,756 | ₹2,63,280 | ₹4,85,099 | ₹15,66,058 | ₹29,59,789 |
| AWS Mumbai | ₹1,67,862 | ₹1,72,770 | ₹2,39,331 | ₹9,35,606 | ₹29,00,918 |

**Monthly per registered student, before GST**

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Budget VPS | ₹39.08 | ₹7.89 | ₹5.99 | ₹3.51 | ₹2.88 |
| Hybrid | ₹83.16 | ₹37.19 | ₹34.26 | ₹22.12 | ₹20.90 |
| AWS Mumbai | ₹104.68 | ₹21.63 | ₹15.52 | ₹12.94 | ₹20.35 |

**Monthly per active student, before GST**

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Budget VPS | ₹97.71 | ₹19.73 | ₹14.98 | ₹8.78 | ₹7.20 |
| Hybrid | ₹207.90 | ₹92.97 | ₹85.65 | ₹55.30 | ₹52.26 |
| AWS Mumbai | ₹261.71 | ₹54.07 | ₹38.79 | ₹32.34 | ₹50.87 |

**Low usage, monthly before GST**

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Budget VPS | ₹3,908 | ₹3,945 | ₹5,991 | ₹13,159 | ₹20,020 |
| Hybrid | ₹7,287 | ₹13,447 | ₹23,965 | ₹59,131 | ₹1,06,092 |
| AWS Mumbai | ₹10,468 | ₹10,815 | ₹15,516 | ₹47,590 | ₹87,956 |

**High usage, monthly before GST**

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Budget VPS | ₹3,908 | ₹3,945 | ₹5,991 | ₹30,755 | ₹59,611 |
| Hybrid | ₹12,059 | ₹37,308 | ₹71,688 | ₹2,97,748 | ₹5,83,326 |
| AWS Mumbai | ₹10,468 | ₹10,815 | ₹32,613 | ₹2,54,149 | ₹3,92,942 |

## Effort, limits and main weakness

| | Budget VPS | Hybrid | AWS |
|---|---|---|---|
| Engineer hours a month, 100 to 10,000 students (our estimate) | 12, 16, 20, 40, 60 | 4, 6, 8, 14, 20 | 8, 10, 12, 24, 32 |
| First thing to break as you grow | Disk, then busy-hour video | Delivery bill | Delivery bill, then complexity |
| Comfortable limit | About 500 students with video on the server; about 5,000 with video elsewhere | 10,000 and beyond | 50,000 and beyond |
| Main limitation | One failure stops everything | Backend in Singapore, several bills | Needs AWS skill |

If an engineer hour costs ₹1,000 (our assumption, not a market survey), the VPS at 10,000 students uses ₹60,000 of time a month, twice its ₹28,818 server bill. The cheapest server bill is not always the cheapest choice.

## Which is most economical?

| Size | Cheapest bill | Our choice, and why |
|---|---|---|
| 100 | VPS + Bunny Volume, ₹3,074 | VPS + Bunny Standard, ₹4,322. The few hundred rupees buy a better network |
| 500 | All on VPS, ₹3,945 | VPS + Bunny, ₹4,109 to ₹10,348 |
| 1,000 | All on VPS, ₹5,991 | VPS + Bunny, ₹6,603 to ₹19,080 |
| 5,000 | All on VPS, ₹17,558 | VPS + Bunny Volume, ₹21,353, or Hybrid with R2, ₹36,302, for less maintenance |
| 10,000 | All on VPS, ₹28,818 | Hybrid with Volume or R2, ₹60,668 to ₹84,258. AWS at ₹2,03,481 if uptime or data location demands it |

# Full tables

## Budget VPS: 100 registered students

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
| Email | AWS SES email | Mumbai (ap-south-1) | ₹9.24 / 1,000 emails | 1 | ₹9 | ₹111 |
| Domain and HTTPS certificate | Hostinger .com domain, regular yearly price | India | ₹1,499.00 / year | 0.1 | ₹125 | ₹1,499 |
| Other: test server | Hostinger KVM 1 renewal price | India | ₹999.00 / month | 1 | ₹999 | ₹11,988 |
| **Total before GST** |  |  |  |  | ₹3,908 | ₹46,900 |
| GST 18% |  |  |  |  | ₹703 | ₹8,442 |
| **Total with GST** |  |  |  |  | ₹4,612 | ₹55,342 |

## Budget VPS: 500 registered students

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

## Budget VPS: 1,000 registered students

| Item | Service and setup | Region | Unit price | Quantity | Monthly | Annual |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Frontend hosting | Served by the application VPS |  | included |  | ₹0 | ₹0 |
| Backend hosting | Hostinger KVM 8 renewal price | India | ₹4,399.00 / month | 1 | ₹4,399 | ₹52,788 |
| Database | PostgreSQL on the same VPS |  | included |  | ₹0 | ₹0 |
| Video storage | On the VPS disk |  | included |  | ₹0 | ₹0 |
| Video encoding | FFmpeg on the VPS |  | included |  | ₹0 | ₹0 |
| Video delivery | The VPS's included traffic |  | included |  | ₹0 | ₹0 |
| Login and accounts | Built into the application |  | included |  | ₹0 | ₹0 |
| Backups | Cloudflare R2 Standard storage, announced new price (used here) | Global | ₹1.71 / GB-month | 220 | ₹376 | ₹4,514 |
| Monitoring | Self-hosted uptime checker |  | included |  | ₹0 | ₹0 |
| Email | AWS SES email | Mumbai (ap-south-1) | ₹9.24 / 1,000 emails | 10 | ₹92 | ₹1,109 |
| Domain and HTTPS certificate | Hostinger .com domain, regular yearly price | India | ₹1,499.00 / year | 0.1 | ₹125 | ₹1,499 |
| Other: test server | Hostinger KVM 1 renewal price | India | ₹999.00 / month | 1 | ₹999 | ₹11,988 |
| **Total before GST** |  |  |  |  | ₹5,991 | ₹71,898 |
| GST 18% |  |  |  |  | ₹1,078 | ₹12,942 |
| **Total with GST** |  |  |  |  | ₹7,070 | ₹84,839 |

## Budget VPS: 5,000 registered students

| Item | Service and setup | Region | Unit price | Quantity | Monthly | Annual |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Frontend hosting | Served by the application VPS |  | included |  | ₹0 | ₹0 |
| Backend hosting | Hostinger KVM 8 renewal price | India | ₹4,399.00 / month | 1 | ₹4,399 | ₹52,788 |
| Database | Hostinger KVM 4 renewal price | India | ₹2,399.00 / month | 1 | ₹2,399 | ₹28,788 |
| Video storage | On the VPS disk |  | included |  | ₹0 | ₹0 |
| Video encoding | FFmpeg on the VPS |  | included |  | ₹0 | ₹0 |
| Video delivery | Hostinger KVM 8 renewal price | India | ₹4,399.00 / month | 2 | ₹8,798 | ₹1,05,576 |
| Login and accounts | Built into the application |  | included |  | ₹0 | ₹0 |
| Backups | Cloudflare R2 Standard storage, announced new price (used here) | Global | ₹1.71 / GB-month | 220 | ₹376 | ₹4,514 |
| Monitoring | Self-hosted uptime checker |  | included |  | ₹0 | ₹0 |
| Email | AWS SES email | Mumbai (ap-south-1) | ₹9.24 / 1,000 emails | 50 | ₹462 | ₹5,545 |
| Domain and HTTPS certificate | Hostinger .com domain, regular yearly price | India | ₹1,499.00 / year | 0.1 | ₹125 | ₹1,499 |
| Other: test server | Hostinger KVM 1 renewal price | India | ₹999.00 / month | 1 | ₹999 | ₹11,988 |
| **Total before GST** |  |  |  |  | ₹17,558 | ₹2,10,698 |
| GST 18% |  |  |  |  | ₹3,160 | ₹37,926 |
| **Total with GST** |  |  |  |  | ₹20,719 | ₹2,48,624 |

## Budget VPS: 10,000 registered students

| Item | Service and setup | Region | Unit price | Quantity | Monthly | Annual |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Frontend hosting | Served by the application VPS |  | included |  | ₹0 | ₹0 |
| Backend hosting | Hostinger KVM 8 renewal price | India | ₹4,399.00 / month | 2 | ₹8,798 | ₹1,05,576 |
| Database | Hostinger KVM 8 renewal price | India | ₹4,399.00 / month | 1 | ₹4,399 | ₹52,788 |
| Video storage | On the VPS disk |  | included |  | ₹0 | ₹0 |
| Video encoding | FFmpeg on the VPS |  | included |  | ₹0 | ₹0 |
| Video delivery | Hostinger KVM 8 renewal price | India | ₹4,399.00 / month | 3 | ₹13,197 | ₹1,58,364 |
| Login and accounts | Built into the application |  | included |  | ₹0 | ₹0 |
| Backups | Cloudflare R2 Standard storage, announced new price (used here) | Global | ₹1.71 / GB-month | 220 | ₹376 | ₹4,514 |
| Monitoring | Self-hosted uptime checker |  | included |  | ₹0 | ₹0 |
| Email | AWS SES email | Mumbai (ap-south-1) | ₹9.24 / 1,000 emails | 100 | ₹924 | ₹11,090 |
| Domain and HTTPS certificate | Hostinger .com domain, regular yearly price | India | ₹1,499.00 / year | 0.1 | ₹125 | ₹1,499 |
| Other: test server | Hostinger KVM 1 renewal price | India | ₹999.00 / month | 1 | ₹999 | ₹11,988 |
| **Total before GST** |  |  |  |  | ₹28,818 | ₹3,45,819 |
| GST 18% |  |  |  |  | ₹5,187 | ₹62,247 |
| **Total with GST** |  |  |  |  | ₹34,006 | ₹4,08,067 |

## Hybrid: 100 registered students

| Item | Service and setup | Region | Unit price | Quantity | Monthly | Annual |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Frontend hosting | Vercel Pro plan, per developer seat (includes $20 usage credit) | Global | ₹1,848.40 / seat-month | 1 | ₹1,848 | ₹22,181 |
| Backend hosting | Render Web service 1 CPU, 2 GB | Singapore | ₹2,310.50 / month | 1 | ₹2,310 | ₹27,726 |
| Backend workspace fee | Render Workspace: Pro | Singapore | ₹2,310.50 / month | 0 | ₹0 | ₹0 |
| Database | Render PostgreSQL 1 GB RAM | Singapore | ₹1,755.98 / month | 1 | ₹1,756 | ₹21,072 |
| Database storage | Render PostgreSQL storage | Singapore | ₹27.73 / GB-month | 10 | ₹277 | ₹3,327 |
| Video storage | Bunny Stream storage, first region (Singapore) | Singapore | ₹0.92 / GB-month | 126 | ₹116 | ₹1,397 |
| Video encoding | Bunny Stream standard encoding |  | included |  | ₹0 | ₹0 |
| Video delivery | Bunny Stream delivery, Standard network, Asia and Oceania | Asia | ₹2.77 / GB | 540 | ₹1,497 | ₹17,966 |
| Login and accounts | Built into the application |  | included |  | ₹0 | ₹0 |
| Backups | Cloudflare R2 Standard storage, announced new price (used here) | Global | ₹1.71 / GB-month | 220 | ₹376 | ₹4,514 |
| Monitoring | Suppliers' built-in logs and alerts |  | included |  | ₹0 | ₹0 |
| Email | AWS SES email | Mumbai (ap-south-1) | ₹9.24 / 1,000 emails | 1 | ₹9 | ₹111 |
| Domain and HTTPS certificate | Hostinger .com domain, regular yearly price | India | ₹1,499.00 / year | 0.1 | ₹125 | ₹1,499 |
| Other: test backend | Render Web service 1 CPU, 2 GB | Singapore | ₹2,310.50 / month | 0 | ₹0 | ₹0 |
| **Total before GST** |  |  |  |  | ₹8,316 | ₹99,793 |
| GST 18% |  |  |  |  | ₹1,497 | ₹17,963 |
| **Total with GST** |  |  |  |  | ₹9,813 | ₹1,17,756 |

## Hybrid: 500 registered students

| Item | Service and setup | Region | Unit price | Quantity | Monthly | Annual |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Frontend hosting | Vercel Pro plan, per developer seat (includes $20 usage credit) | Global | ₹1,848.40 / seat-month | 1 | ₹1,848 | ₹22,181 |
| Backend hosting | Render Web service 1 CPU, 2 GB | Singapore | ₹2,310.50 / month | 1 | ₹2,310 | ₹27,726 |
| Backend workspace fee | Render Workspace: Pro | Singapore | ₹2,310.50 / month | 1 | ₹2,310 | ₹27,726 |
| Database | Render PostgreSQL 1 CPU, 2 GB | Singapore | ₹3,696.80 / month | 1 | ₹3,697 | ₹44,362 |
| Database storage | Render PostgreSQL storage | Singapore | ₹27.73 / GB-month | 10 | ₹277 | ₹3,327 |
| Video storage | Bunny Stream storage, first region (Singapore) | Singapore | ₹0.92 / GB-month | 126 | ₹116 | ₹1,397 |
| Video encoding | Bunny Stream standard encoding |  | included |  | ₹0 | ₹0 |
| Video delivery | Bunny Stream delivery, Standard network, Asia and Oceania | Asia | ₹2.77 / GB | 2,700 | ₹7,486 | ₹89,832 |
| Login and accounts | Built into the application |  | included |  | ₹0 | ₹0 |
| Backups | Cloudflare R2 Standard storage, announced new price (used here) | Global | ₹1.71 / GB-month | 220 | ₹376 | ₹4,514 |
| Monitoring | Suppliers' built-in logs and alerts |  | included |  | ₹0 | ₹0 |
| Email | AWS SES email | Mumbai (ap-south-1) | ₹9.24 / 1,000 emails | 5 | ₹46 | ₹555 |
| Domain and HTTPS certificate | Hostinger .com domain, regular yearly price | India | ₹1,499.00 / year | 0.1 | ₹125 | ₹1,499 |
| Other: test backend | Render Web service 1 CPU, 2 GB | Singapore | ₹2,310.50 / month | 0 | ₹0 | ₹0 |
| **Total before GST** |  |  |  |  | ₹18,593 | ₹2,23,118 |
| GST 18% |  |  |  |  | ₹3,347 | ₹40,161 |
| **Total with GST** |  |  |  |  | ₹21,940 | ₹2,63,280 |

## Hybrid: 1,000 registered students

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

## Hybrid: 5,000 registered students

| Item | Service and setup | Region | Unit price | Quantity | Monthly | Annual |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Frontend hosting | Vercel Pro plan, per developer seat (includes $20 usage credit) | Global | ₹1,848.40 / seat-month | 2 | ₹3,697 | ₹44,362 |
| Backend hosting | Render Web service 2 CPU, 4 GB | Singapore | ₹7,855.70 / month | 2 | ₹15,711 | ₹1,88,537 |
| Backend workspace fee | Render Workspace: Pro | Singapore | ₹2,310.50 / month | 1 | ₹2,310 | ₹27,726 |
| Database | Render PostgreSQL 2 CPU, 8 GB | Singapore | ₹9,242.00 / month | 1 | ₹9,242 | ₹1,10,904 |
| Database storage | Render PostgreSQL storage | Singapore | ₹27.73 / GB-month | 50 | ₹1,386 | ₹16,636 |
| Video storage | Bunny Stream storage, first region (Singapore) | Singapore | ₹0.92 / GB-month | 126 | ₹116 | ₹1,397 |
| Video encoding | Bunny Stream standard encoding |  | included |  | ₹0 | ₹0 |
| Video delivery | Bunny Stream delivery, Standard network, Asia and Oceania | Asia | ₹2.77 / GB | 27,000 | ₹74,860 | ₹8,98,322 |
| Login and accounts | Built into the application |  | included |  | ₹0 | ₹0 |
| Backups | Cloudflare R2 Standard storage, announced new price (used here) | Global | ₹1.71 / GB-month | 220 | ₹376 | ₹4,514 |
| Monitoring | Suppliers' built-in logs and alerts |  | included |  | ₹0 | ₹0 |
| Email | AWS SES email | Mumbai (ap-south-1) | ₹9.24 / 1,000 emails | 50 | ₹462 | ₹5,545 |
| Domain and HTTPS certificate | Hostinger .com domain, regular yearly price | India | ₹1,499.00 / year | 0.1 | ₹125 | ₹1,499 |
| Other: test backend | Render Web service 1 CPU, 2 GB | Singapore | ₹2,310.50 / month | 1 | ₹2,310 | ₹27,726 |
| **Total before GST** |  |  |  |  | ₹1,10,597 | ₹13,27,168 |
| GST 18% |  |  |  |  | ₹19,908 | ₹2,38,890 |
| **Total with GST** |  |  |  |  | ₹1,30,505 | ₹15,66,058 |

## Hybrid: 10,000 registered students

| Item | Service and setup | Region | Unit price | Quantity | Monthly | Annual |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Frontend hosting | Vercel Pro plan, per developer seat (includes $20 usage credit) | Global | ₹1,848.40 / seat-month | 3 | ₹5,545 | ₹66,542 |
| Backend hosting | Render Web service 2 CPU, 4 GB | Singapore | ₹7,855.70 / month | 3 | ₹23,567 | ₹2,82,805 |
| Backend workspace fee | Render Workspace: Pro | Singapore | ₹2,310.50 / month | 1 | ₹2,310 | ₹27,726 |
| Database | Render PostgreSQL 2 CPU, 8 GB | Singapore | ₹9,242.00 / month | 2 | ₹18,484 | ₹2,21,808 |
| Database storage | Render PostgreSQL storage | Singapore | ₹27.73 / GB-month | 200 | ₹5,545 | ₹66,542 |
| Video storage | Bunny Stream storage, first region (Singapore) | Singapore | ₹0.92 / GB-month | 126 | ₹116 | ₹1,397 |
| Video encoding | Bunny Stream standard encoding |  | included |  | ₹0 | ₹0 |
| Video delivery | Bunny Stream delivery, Standard network, Asia and Oceania | Asia | ₹2.77 / GB | 54,000 | ₹1,49,720 | ₹17,96,645 |
| Login and accounts | Built into the application |  | included |  | ₹0 | ₹0 |
| Backups | Cloudflare R2 Standard storage, announced new price (used here) | Global | ₹1.71 / GB-month | 220 | ₹376 | ₹4,514 |
| Monitoring | Suppliers' built-in logs and alerts |  | included |  | ₹0 | ₹0 |
| Email | AWS SES email | Mumbai (ap-south-1) | ₹9.24 / 1,000 emails | 100 | ₹924 | ₹11,090 |
| Domain and HTTPS certificate | Hostinger .com domain, regular yearly price | India | ₹1,499.00 / year | 0.1 | ₹125 | ₹1,499 |
| Other: test backend | Render Web service 1 CPU, 2 GB | Singapore | ₹2,310.50 / month | 1 | ₹2,310 | ₹27,726 |
| **Total before GST** |  |  |  |  | ₹2,09,025 | ₹25,08,295 |
| GST 18% |  |  |  |  | ₹37,624 | ₹4,51,493 |
| **Total with GST** |  |  |  |  | ₹2,46,649 | ₹29,59,789 |

## AWS Mumbai: 100 registered students

| Item | Service and setup | Region | Unit price | Quantity | Monthly | Annual |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Frontend hosting | S3 + CloudFront |  | included |  | ₹0 | ₹0 |
| Backend hosting | AWS EC2 t4g.medium (2 vCPU, 4 GB, ARM Linux) | Mumbai (ap-south-1) | ₹2.07 / hour | 730 | ₹1,511 | ₹18,135 |
| Backend disk | AWS EBS gp3 disk | Mumbai (ap-south-1) | ₹8.43 / GB-month | 50 | ₹421 | ₹5,057 |
| Database | AWS RDS PostgreSQL db.t4g.small (2 vCPU, 2 GB), one zone | Mumbai (ap-south-1) | ₹3.88 / hour | 730 | ₹2,834 | ₹34,003 |
| Database storage | AWS RDS gp3 storage, one zone | Mumbai (ap-south-1) | ₹12.11 / GB-month | 20 | ₹242 | ₹2,906 |
| Video storage, finished versions | AWS S3 Standard storage | Mumbai (ap-south-1) | ₹2.31 / GB-month | 126 | ₹291 | ₹3,493 |
| Video storage, originals | AWS S3 Glacier Instant Retrieval storage | Mumbai (ap-south-1) | ₹0.46 / GB-month | 200 | ₹92 | ₹1,109 |
| Video encoding, 720p | AWS MediaConvert Basic, HD output up to 30 fps | Mumbai (ap-south-1) | ₹1.39 / minute | 600 | ₹832 | ₹9,981 |
| Video encoding, 480p + 360p | AWS MediaConvert Basic, SD output up to 30 fps | Mumbai (ap-south-1) | ₹0.69 / minute | 1,200 | ₹832 | ₹9,981 |
| Video encoding, first library | AWS MediaConvert Basic, HD output up to 30 fps | Mumbai (ap-south-1) | ₹1.39 / minute | 12,000 | ₹0 | ₹16,636 |
| Video delivery | CloudFront flat-rate plan: smallest one whose request and GB allowances both fit (see Usage) | Global | ₹1,386.30 / month | 1 | ₹1,386 | ₹16,636 |
| Login and accounts | AWS Cognito Essentials, per monthly user beyond 10,000 free | Mumbai (ap-south-1) | ₹1.39 / user | 0 | ₹0 | ₹0 |
| Backups | AWS RDS backup storage beyond the free allocation | Mumbai (ap-south-1) | ₹8.78 / GB-month | 20 | ₹176 | ₹2,107 |
| Monitoring, logs | AWS CloudWatch Logs, data collected | Mumbai (ap-south-1) | ₹61.92 / GB | 5 | ₹310 | ₹3,715 |
| Monitoring, alarms | AWS CloudWatch alarm | Mumbai (ap-south-1) | ₹9.24 / alarm-month | 10 | ₹92 | ₹1,109 |
| Email | AWS SES email | Mumbai (ap-south-1) | ₹9.24 / 1,000 emails | 1 | ₹9 | ₹111 |
| Domain and HTTPS certificate | Hostinger .com domain, regular yearly price | India | ₹1,499.00 / year | 0.1 | ₹125 | ₹1,499 |
| Public addresses (IPv4) | AWS Public IPv4 address | Mumbai (ap-south-1) | ₹0.46 / hour | 730 | ₹337 | ₹4,048 |
| Secrets | AWS Secrets Manager, per secret | Mumbai (ap-south-1) | ₹36.97 / secret-month | 5 | ₹185 | ₹2,218 |
| Background jobs | AWS SQS requests (first million free) | Mumbai (ap-south-1) | ₹36.97 / million | 1 | ₹37 | ₹444 |
| Other: test server | AWS EC2 t4g.small (2 vCPU, 2 GB, ARM Linux) | Mumbai (ap-south-1) | ₹1.04 / hour | 730 | ₹756 | ₹9,068 |
| **Total before GST** |  |  |  |  | ₹10,468 | ₹1,42,256 |
| GST 18% |  |  |  |  | ₹1,884 | ₹25,606 |
| **Total with GST** |  |  |  |  | ₹12,353 | ₹1,67,862 |

## AWS Mumbai: 500 registered students

| Item | Service and setup | Region | Unit price | Quantity | Monthly | Annual |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Frontend hosting | S3 + CloudFront |  | included |  | ₹0 | ₹0 |
| Backend hosting | AWS EC2 t4g.medium (2 vCPU, 4 GB, ARM Linux) | Mumbai (ap-south-1) | ₹2.07 / hour | 730 | ₹1,511 | ₹18,135 |
| Backend disk | AWS EBS gp3 disk | Mumbai (ap-south-1) | ₹8.43 / GB-month | 50 | ₹421 | ₹5,057 |
| Database | AWS RDS PostgreSQL db.t4g.small (2 vCPU, 2 GB), one zone | Mumbai (ap-south-1) | ₹3.88 / hour | 730 | ₹2,834 | ₹34,003 |
| Database storage | AWS RDS gp3 storage, one zone | Mumbai (ap-south-1) | ₹12.11 / GB-month | 20 | ₹242 | ₹2,906 |
| Video storage, finished versions | AWS S3 Standard storage | Mumbai (ap-south-1) | ₹2.31 / GB-month | 126 | ₹291 | ₹3,493 |
| Video storage, originals | AWS S3 Glacier Instant Retrieval storage | Mumbai (ap-south-1) | ₹0.46 / GB-month | 200 | ₹92 | ₹1,109 |
| Video encoding, 720p | AWS MediaConvert Basic, HD output up to 30 fps | Mumbai (ap-south-1) | ₹1.39 / minute | 600 | ₹832 | ₹9,981 |
| Video encoding, 480p + 360p | AWS MediaConvert Basic, SD output up to 30 fps | Mumbai (ap-south-1) | ₹0.69 / minute | 1,200 | ₹832 | ₹9,981 |
| Video encoding, first library | AWS MediaConvert Basic, HD output up to 30 fps | Mumbai (ap-south-1) | ₹1.39 / minute | 12,000 | ₹0 | ₹16,636 |
| Video delivery | CloudFront flat-rate plan: smallest one whose request and GB allowances both fit (see Usage) | Global | ₹1,386.30 / month | 1 | ₹1,386 | ₹16,636 |
| Login and accounts | AWS Cognito Essentials, per monthly user beyond 10,000 free | Mumbai (ap-south-1) | ₹1.39 / user | 0 | ₹0 | ₹0 |
| Backups | AWS RDS backup storage beyond the free allocation | Mumbai (ap-south-1) | ₹8.78 / GB-month | 20 | ₹176 | ₹2,107 |
| Monitoring, logs | AWS CloudWatch Logs, data collected | Mumbai (ap-south-1) | ₹61.92 / GB | 10 | ₹619 | ₹7,431 |
| Monitoring, alarms | AWS CloudWatch alarm | Mumbai (ap-south-1) | ₹9.24 / alarm-month | 10 | ₹92 | ₹1,109 |
| Email | AWS SES email | Mumbai (ap-south-1) | ₹9.24 / 1,000 emails | 5 | ₹46 | ₹555 |
| Domain and HTTPS certificate | Hostinger .com domain, regular yearly price | India | ₹1,499.00 / year | 0.1 | ₹125 | ₹1,499 |
| Public addresses (IPv4) | AWS Public IPv4 address | Mumbai (ap-south-1) | ₹0.46 / hour | 730 | ₹337 | ₹4,048 |
| Secrets | AWS Secrets Manager, per secret | Mumbai (ap-south-1) | ₹36.97 / secret-month | 5 | ₹185 | ₹2,218 |
| Background jobs | AWS SQS requests (first million free) | Mumbai (ap-south-1) | ₹36.97 / million | 1 | ₹37 | ₹444 |
| Other: test server | AWS EC2 t4g.small (2 vCPU, 2 GB, ARM Linux) | Mumbai (ap-south-1) | ₹1.04 / hour | 730 | ₹756 | ₹9,068 |
| **Total before GST** |  |  |  |  | ₹10,815 | ₹1,46,415 |
| GST 18% |  |  |  |  | ₹1,947 | ₹26,355 |
| **Total with GST** |  |  |  |  | ₹12,762 | ₹1,72,770 |

## AWS Mumbai: 1,000 registered students

| Item | Service and setup | Region | Unit price | Quantity | Monthly | Annual |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Frontend hosting | S3 + CloudFront |  | included |  | ₹0 | ₹0 |
| Backend hosting | AWS EC2 t4g.large (2 vCPU, 8 GB, ARM Linux) | Mumbai (ap-south-1) | ₹4.14 / hour | 730 | ₹3,023 | ₹36,270 |
| Backend disk | AWS EBS gp3 disk | Mumbai (ap-south-1) | ₹8.43 / GB-month | 50 | ₹421 | ₹5,057 |
| Database | AWS RDS PostgreSQL db.t4g.medium (2 vCPU, 4 GB), one zone | Mumbai (ap-south-1) | ₹7.76 / hour | 730 | ₹5,667 | ₹68,006 |
| Database storage | AWS RDS gp3 storage, one zone | Mumbai (ap-south-1) | ₹12.11 / GB-month | 20 | ₹242 | ₹2,906 |
| Video storage, finished versions | AWS S3 Standard storage | Mumbai (ap-south-1) | ₹2.31 / GB-month | 126 | ₹291 | ₹3,493 |
| Video storage, originals | AWS S3 Glacier Instant Retrieval storage | Mumbai (ap-south-1) | ₹0.46 / GB-month | 200 | ₹92 | ₹1,109 |
| Video encoding, 720p | AWS MediaConvert Basic, HD output up to 30 fps | Mumbai (ap-south-1) | ₹1.39 / minute | 600 | ₹832 | ₹9,981 |
| Video encoding, 480p + 360p | AWS MediaConvert Basic, SD output up to 30 fps | Mumbai (ap-south-1) | ₹0.69 / minute | 1,200 | ₹832 | ₹9,981 |
| Video encoding, first library | AWS MediaConvert Basic, HD output up to 30 fps | Mumbai (ap-south-1) | ₹1.39 / minute | 12,000 | ₹0 | ₹16,636 |
| Video delivery | CloudFront flat-rate plan: smallest one whose request and GB allowances both fit (see Usage) | Global | ₹1,386.30 / month | 1 | ₹1,386 | ₹16,636 |
| Login and accounts | AWS Cognito Essentials, per monthly user beyond 10,000 free | Mumbai (ap-south-1) | ₹1.39 / user | 0 | ₹0 | ₹0 |
| Backups | AWS RDS backup storage beyond the free allocation | Mumbai (ap-south-1) | ₹8.78 / GB-month | 20 | ₹176 | ₹2,107 |
| Monitoring, logs | AWS CloudWatch Logs, data collected | Mumbai (ap-south-1) | ₹61.92 / GB | 15 | ₹929 | ₹11,146 |
| Monitoring, alarms | AWS CloudWatch alarm | Mumbai (ap-south-1) | ₹9.24 / alarm-month | 10 | ₹92 | ₹1,109 |
| Email | AWS SES email | Mumbai (ap-south-1) | ₹9.24 / 1,000 emails | 10 | ₹92 | ₹1,109 |
| Domain and HTTPS certificate | Hostinger .com domain, regular yearly price | India | ₹1,499.00 / year | 0.1 | ₹125 | ₹1,499 |
| Public addresses (IPv4) | AWS Public IPv4 address | Mumbai (ap-south-1) | ₹0.46 / hour | 730 | ₹337 | ₹4,048 |
| Secrets | AWS Secrets Manager, per secret | Mumbai (ap-south-1) | ₹36.97 / secret-month | 5 | ₹185 | ₹2,218 |
| Background jobs | AWS SQS requests (first million free) | Mumbai (ap-south-1) | ₹36.97 / million | 1 | ₹37 | ₹444 |
| Other: test server | AWS EC2 t4g.small (2 vCPU, 2 GB, ARM Linux) | Mumbai (ap-south-1) | ₹1.04 / hour | 730 | ₹756 | ₹9,068 |
| **Total before GST** |  |  |  |  | ₹15,516 | ₹2,02,823 |
| GST 18% |  |  |  |  | ₹2,793 | ₹36,508 |
| **Total with GST** |  |  |  |  | ₹18,308 | ₹2,39,331 |

## AWS Mumbai: 5,000 registered students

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

## AWS Mumbai: 10,000 registered students

| Item | Service and setup | Region | Unit price | Quantity | Monthly | Annual |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Frontend hosting | S3 + CloudFront |  | included |  | ₹0 | ₹0 |
| Backend hosting, CPU | AWS Fargate, Linux ARM, per vCPU | Mumbai (ap-south-1) | ₹2.20 / vCPU-hour | 5,840 | ₹12,862 | ₹1,54,342 |
| Backend hosting, memory | AWS Fargate, Linux ARM, per GB of memory | Mumbai (ap-south-1) | ₹0.24 / GB-hour | 11,680 | ₹2,817 | ₹33,809 |
| Database | AWS RDS PostgreSQL db.m7g.large (2 vCPU, 8 GB), two zones | Mumbai (ap-south-1) | ₹44.27 / hour | 730 | ₹32,317 | ₹3,87,798 |
| Database storage | AWS RDS gp3 storage, two zones | Mumbai (ap-south-1) | ₹24.21 / GB-month | 100 | ₹2,421 | ₹29,057 |
| Video storage, finished versions | AWS S3 Standard storage | Mumbai (ap-south-1) | ₹2.31 / GB-month | 126 | ₹291 | ₹3,493 |
| Video storage, originals | AWS S3 Glacier Instant Retrieval storage | Mumbai (ap-south-1) | ₹0.46 / GB-month | 200 | ₹92 | ₹1,109 |
| Video encoding, 720p | AWS MediaConvert Basic, HD output up to 30 fps | Mumbai (ap-south-1) | ₹1.39 / minute | 600 | ₹832 | ₹9,981 |
| Video encoding, 480p + 360p | AWS MediaConvert Basic, SD output up to 30 fps | Mumbai (ap-south-1) | ₹0.69 / minute | 1,200 | ₹832 | ₹9,981 |
| Video encoding, first library | AWS MediaConvert Basic, HD output up to 30 fps | Mumbai (ap-south-1) | ₹1.39 / minute | 12,000 | ₹0 | ₹16,636 |
| Video delivery | CloudFront flat-rate plan: smallest one whose request and GB allowances both fit (see Usage) | Global | ₹1,34,009.00 / month | 1 | ₹1,34,009 | ₹16,08,108 |
| Login and accounts | AWS Cognito Essentials, per monthly user beyond 10,000 free | Mumbai (ap-south-1) | ₹1.39 / user | 0 | ₹0 | ₹0 |
| Backups | AWS RDS backup storage beyond the free allocation | Mumbai (ap-south-1) | ₹8.78 / GB-month | 100 | ₹878 | ₹10,536 |
| Monitoring, logs | AWS CloudWatch Logs, data collected | Mumbai (ap-south-1) | ₹61.92 / GB | 80 | ₹4,954 | ₹59,445 |
| Monitoring, alarms | AWS CloudWatch alarm | Mumbai (ap-south-1) | ₹9.24 / alarm-month | 10 | ₹92 | ₹1,109 |
| Email | AWS SES email | Mumbai (ap-south-1) | ₹9.24 / 1,000 emails | 100 | ₹924 | ₹11,090 |
| Domain and HTTPS certificate | Hostinger .com domain, regular yearly price | India | ₹1,499.00 / year | 0.1 | ₹125 | ₹1,499 |
| Public addresses (IPv4) | AWS Public IPv4 address | Mumbai (ap-south-1) | ₹0.46 / hour | 2,190 | ₹1,012 | ₹12,144 |
| Secrets | AWS Secrets Manager, per secret | Mumbai (ap-south-1) | ₹36.97 / secret-month | 5 | ₹185 | ₹2,218 |
| Background jobs | AWS SQS requests (first million free) | Mumbai (ap-south-1) | ₹36.97 / million | 1 | ₹37 | ₹444 |
| Load balancer | AWS Application Load Balancer, hourly charge | Mumbai (ap-south-1) | ₹2.21 / hour | 730 | ₹1,612 | ₹19,349 |
| Load balancer capacity | AWS Application Load Balancer capacity unit (LCU) | Mumbai (ap-south-1) | ₹0.74 / hour | 2,190 | ₹1,619 | ₹19,430 |
| NAT Gateway, hours | AWS NAT Gateway, hourly charge | Mumbai (ap-south-1) | ₹5.18 / hour | 730 | ₹3,778 | ₹45,338 |
| NAT Gateway, data | AWS NAT Gateway, data processed | Mumbai (ap-south-1) | ₹5.18 / GB | 200 | ₹1,035 | ₹12,421 |
| Other: test server | AWS EC2 t4g.small (2 vCPU, 2 GB, ARM Linux) | Mumbai (ap-south-1) | ₹1.04 / hour | 730 | ₹756 | ₹9,068 |
| **Total before GST** |  |  |  |  | ₹2,03,481 | ₹24,58,405 |
| GST 18% |  |  |  |  | ₹36,627 | ₹4,42,513 |
| **Total with GST** |  |  |  |  | ₹2,40,107 | ₹29,00,918 |

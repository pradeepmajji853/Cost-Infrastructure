# Final recommendations

> Prices are suppliers' published prices and can change. Rupees use $1 = ₹92.42. Totals are **before GST** unless the table says otherwise. Server sizes and usage are our planning assumptions; change them in the spreadsheets.

The short version: **start simple, keep video and labs away from your main server, and switch labs off.**

| Case | Build | Budget before GST |
|---|---|---|
| 1. New LMS | One VPS + Bunny Stream | ₹4,109 to ₹10,348 a month for 500 students |
| 2. LMS with 5,000 to 10,000 active students | Hybrid, with low-cost video delivery | About ₹61,000 to ₹1,22,000 a month |
| 3. First lab platform | Docker on one lab server, website on another | About ₹11,600 a month |
| 4. 24-hour CTF, 300 people | Short-lived servers, own containers | ₹12,013 an event |
| 5. College, 60 students, 50 hours | Docker, switched on by timetable | ₹9,216 to ₹12,928 for 30 days |

## Case 1: launching a basic LMS

**Build:** Hostinger KVM 2 for website, backend and database. Bunny Stream for video. Cloudflare R2 for backups. A cheap second VPS for testing.

**Why:** one developer can run it. Video cannot fill the disk or slow down the site.

| Registered students | 100 | 500 | 1,000 |
| --- | ---: | ---: | ---: |
| Bunny Volume network | ₹3,074 | ₹4,109 | ₹6,603 |
| Bunny Standard network | ₹4,322 | ₹10,348 | ₹19,080 |

**Limits:** if the VPS fails, the site is down until you restore it. Plan for a few hours.

**What changes as you grow:** move to KVM 4 near 1,000 students; move the database out near 5,000.

**Do not build yet:** Kubernetes, microservices, several regions, your own video player, a mobile app for downloads.

## Case 2: an LMS with 5,000 to 10,000 active students

**Build:** two or three backend copies with a load balancer, a managed database with a standby, and low-cost video delivery (Bunny Volume or Cloudflare R2, after testing in India).

**Why:** the app is still light work. Delivery is 68 to 135 TB a month at 20 hours each, so the delivery price decides the bill.

| Video delivery alone, 20 hours each | 5,000 active | 10,000 active |
| --- | ---: | ---: |
| Cloudflare R2 reads | ₹1,664 | ₹3,660 |
| Bunny Volume | ₹31,192 | ₹62,384 |
| CloudFront monthly plan | ₹1,34,009 | ₹3,23,470 |
| Bunny Standard, Asia | ₹1,87,150 | ₹3,74,301 |
| CloudFront pay-as-you-go | ₹5,54,243 | ₹10,72,442 |

The rest of the platform costs about ₹59,000 a month.

**Choose AWS instead** when a customer demands data in India, written uptime, or one supplier. Agree the CloudFront price in writing first.

**Limits:** low-cost networks have fewer locations. Keep a second delivery supplier ready.

**What changes as you grow:** negotiate prices above 100 TB a month. Add a cache, a queue and a read copy of the database.

**Do not build yet:** Kubernetes, your own CDN.

## Case 3: launching a first cybersecurity lab platform

**Build:** the website on a 4 GB server, labs on one separate 16 GB DigitalOcean server in Bangalore, files in object storage. That holds about 22 small labs at once and costs about ₹11,552 a month. Add one 16 GB server for each 22 more labs.

**Why:** Docker starts fast, costs little, and teaches you what your labs really need.

**Must have from day one:** time limits, a reset button, one private network per student, no outgoing internet, limits on every container, and a second cleaner.

**Limits:** no Windows or Active Directory. Plan those as VM labs, switched on only for the class.

**What changes as you grow:** above 100 at once, start and stop lab servers automatically. Above 300, put labs in their own AWS account with EC2 workers. Above 500, compare ECS and Kubernetes.

**Do not build yet:** Kubernetes, a Windows farm, always-on personal machines, hundreds of lab topics.

## Case 4: a temporary 24-hour CTF

**Build:** a separate AWS account, two scoreboard servers, a two-zone database, and 3 lab servers for 300 people. Own containers for challenges players can change. Shared containers for the rest.

**Why:** ₹12,013 for personal containers against ₹10,711 for shared ones. Fairness costs only ₹1,301 more. Personal VMs cost ₹27,779.

**Limits:** the first 15 minutes are the dangerous part. Processor limits on a new AWS account can stop you growing.

**What changes at scale:** for 1,000 people expect ₹30,191, and for 2,000 expect ₹57,200. Split the labs into two groups of servers.

**Do not build yet:** a permanent CTF platform. If you run one event, pay for a hosted scoreboard or use the open CTFd project. Forgetting to switch off costs ₹4,528 a day.

## Case 5: a 50-hour college programme for 60 students

**Build:** one container per student, three lab servers of 32 GB on AWS (or six of 16 GB on DigitalOcean), started by the timetable. One small website server for 30 days.

**Why:** ₹215 per student on AWS, or ₹154 on DigitalOcean. The same programme on Linux VMs costs ₹593 per student.

**Limits:** one website server, so a failure stops the class. Keep an offline exercise ready. Check the college internet first.

**What changes at scale:** with five colleges at once, share one platform and keep each college's data separate.

**Do not build yet:** VMs for every lesson, 30-day personal machines, Kubernetes.

## Ten rules to keep

1. Never run labs on the server that holds student records.
2. Never sell "unlimited video" before you know your delivery price.
3. Every lab has an owner and an end time.
4. Every event has its own cloud account.
5. Set a spending alarm on day one.
6. Compare renewal prices, not intro prices.
7. Restore one backup every month.
8. Ask for higher cloud limits four weeks before an event.
9. Measure one real lab before buying servers for a thousand.
10. Add a new tool only when a real problem asks for it.

## Check these first

- A one-week delivery trial of Bunny Standard, Bunny Volume and R2 from at least three Indian mobile networks.
- A full-class lab test with your real lab images.
- Written answers from AWS on CloudFront plans and from your VPS company on vulnerable labs.
- GST treatment, with your accountant.

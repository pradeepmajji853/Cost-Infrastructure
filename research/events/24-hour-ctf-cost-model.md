# A 24-hour CTF event

> Prices are suppliers' published prices and can change. Rupees use $1 = ₹92.42. Totals are **before GST** unless the table says otherwise. Server sizes and usage are our planning assumptions; change them in the spreadsheets.

A **CTF** (capture the flag) is a security puzzle contest. Players solve challenges and submit a secret text, the flag, for points.

![24-hour CTF](diagrams/07-ctf-24-hour.png)

[Open as SVG](diagrams/07-ctf-24-hour.svg) · [Edit the Mermaid source](diagrams/07-ctf-24-hour.mmd)

## Choose the cheapest fair home for each challenge

| Challenge type | Where to run it | Cost |
|---|---|---|
| Static web or file download | File storage + CDN | Almost nothing |
| Docker web application | Shared container, or one per team if players can change it | Low |
| Individual Linux environment | One container per player or team | Low to medium |
| Network challenge | Separate private network per team | Medium |
| Shared environment | Several copies behind the gateway | Lowest |
| Windows or heavy machine | One VM per **team**, with a time limit | High |

## What we assumed

- Billed time is 30 hours: 24 for the event and 6 for setup, testing and closing down.
- Half of the participants have a lab open at the same time. Low is 35%, high is 80%.
- Each container uses 0.5 GB of memory. Each VM has 2 vCPU and 4 GB.
- Each participant moves 1.5 GB of internet traffic.
- Everything is in AWS Mumbai at On-Demand prices.

## Total event cost, before GST

![CTF cost](diagrams/chart-ctf-cost.png)

| Participants | A. Shared labs | B. Own container | C. Own VM |
| ---: | ---: | ---: | ---: |
| 100 | ₹7,039<br/>(₹6,282 to ₹8,555) | ₹7,039<br/>(₹6,282 to ₹8,555) | ₹10,994<br/>(₹8,269 to ₹16,443) |
| 300 | ₹10,711<br/>(₹8,438 to ₹15,257) | ₹12,013<br/>(₹9,740 to ₹17,860) | ₹27,779<br/>(₹19,605 to ₹44,128) |
| 500 | ₹15,662<br/>(₹11,874 to ₹23,238) | ₹16,964<br/>(₹11,874 to ₹27,143) | ₹44,543<br/>(₹30,920 to ₹71,790) |
| 1,000 | ₹27,588<br/>(₹20,012 to ₹42,740) | ₹30,191<br/>(₹20,012 to ₹49,247) | ₹86,651<br/>(₹59,404 to ₹1,41,145) |
| 2,000 | ₹50,693<br/>(₹35,541 to ₹80,998) | ₹57,200<br/>(₹36,842 to ₹95,313) | ₹1,71,422<br/>(₹1,16,928 to ₹2,80,411) |

The large number is expected; the brackets show low to high.

**With 18% GST, expected:**

| Participants | A. Shared labs | B. Own container | C. Own VM |
| ---: | ---: | ---: | ---: |
| 100 | ₹8,307 | ₹8,307 | ₹12,972 |
| 300 | ₹12,639 | ₹14,175 | ₹32,780 |
| 500 | ₹18,482 | ₹20,017 | ₹52,561 |
| 1,000 | ₹32,554 | ₹35,625 | ₹1,02,248 |
| 2,000 | ₹59,818 | ₹67,496 | ₹2,02,278 |

**Cost of 24 more hours if nobody switches things off (before GST):**

| Participants | A. Shared labs | B. Own container | C. Own VM |
| ---: | ---: | ---: | ---: |
| 100 | ₹3,469 | ₹3,469 | ₹6,633 |
| 300 | ₹3,487 | ₹4,528 | ₹17,142 |
| 500 | ₹4,528 | ₹5,569 | ₹27,633 |
| 1,000 | ₹6,769 | ₹8,851 | ₹54,020 |
| 2,000 | ₹10,655 | ₹15,860 | ₹1,07,238 |

## What is needed at each size

| Participants | Labs open at once | Lab servers for B (16 vCPU, 64 GB) | Total for B | Total for C | Scoreboard servers | Internet traffic |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 100 | 50 | 2 (one is spare) | 32 vCPU, 128 GB | 100 vCPU, 200 GB, 1 TB disk | 2 | 0.15 TB |
| 300 | 150 | 3 (one is spare) | 48 vCPU, 192 GB | 300 vCPU, 600 GB, 3 TB disk | 2 | 0.45 TB |
| 500 | 250 | 4 (one is spare) | 64 vCPU, 256 GB | 500 vCPU, 1,000 GB, 5 TB disk | 2 | 0.75 TB |
| 1,000 | 500 | 7 (one is spare) | 112 vCPU, 448 GB | 1000 vCPU, 2,000 GB, 10 TB disk | 3 | 1.5 TB |
| 2,000 | 1,000 | 13 (one is spare) | 208 vCPU, 832 GB | 2000 vCPU, 4,000 GB, 20 TB disk | 5 | 3 TB |

Every size also needs one load balancer, four public addresses, a two-zone database, 20 GB of database disk, logs and 100 GB of backups.

## Where the money goes: 300 participants

| Type | A. Shared | B. Own container | C. Own VM |
| --- | ---: | ---: | ---: |
| Compute | ₹2,464 | ₹3,696 | ₹18,632 |
| Transfer | ₹4,546 | ₹4,546 | ₹4,546 |
| Storage | ₹185 | ₹254 | ₹1,086 |
| Network | ₹580 | ₹580 | ₹580 |
| Platform | ₹2,936 | ₹2,936 | ₹2,936 |
| **Total** | **₹10,711** | **₹12,013** | **₹27,779** |

"Compute" is lab machines. "Transfer" is internet traffic. "Platform" is the scoreboard, database, gateway and logs.

### Scenario A: 300 people share 20 environments

| Type | Item | Service (AWS Mumbai) | Price | Units | x hours or month share | Event cost | 24 h more if forgotten |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Platform | Scoreboard and website servers | EC2 m6a.large (2 vCPU, 8 GB, Linux) | ₹5.13 | 2 | 30 | ₹308 | ₹246 |
| Platform | Database | RDS PostgreSQL db.t4g.large (2 vCPU, 8 GB), two zones | ₹30.87 | 1 | 30 | ₹926 | ₹741 |
| Storage | Database disk | RDS gp3 storage, two zones | ₹24.21 | 20 | 0.0411 | ₹20 | ₹16 |
| Platform | Login and lab gateway | EC2 m6a.large (2 vCPU, 8 GB, Linux) | ₹5.13 | 1 | 30 | ₹154 | ₹123 |
| Network | Load balancer | Application Load Balancer, hourly charge | ₹2.21 | 1 | 30 | ₹66 | ₹53 |
| Network | Load balancer capacity | Application Load Balancer capacity unit (LCU) | ₹0.74 | 2 | 30 | ₹44 | ₹35 |
| Network | NAT Gateway | NAT Gateway, hourly charge | ₹5.18 | 1 | 30 | ₹155 | ₹124 |
| Network | NAT data | NAT Gateway, data processed | ₹5.18 | 50 | 1 | ₹259 | ₹0 |
| Network | Public IPv4 addresses | Public IPv4 address | ₹0.46 | 4 | 30 | ₹55 | ₹44 |
| Compute | Lab servers | EC2 m6a.4xlarge (16 vCPU, 64 GB, Linux) | ₹41.07 | 2 | 30 | ₹2,464 | ₹1,971 |
| Storage | Lab server disks | EBS gp3 disk | ₹8.43 | 400 | 0.0411 | ₹139 | ₹111 |
| Transfer | Internet traffic out | Data transfer out to the internet, first 10 TB | ₹10.10 | 450 | 1 | ₹4,546 | ₹0 |
| Storage | Container image store | ECR private image storage | ₹9.24 | 20 | 0.0411 | ₹8 | ₹6 |
| Platform | Logs | CloudWatch Logs, data collected | ₹61.92 | 25 | 1 | ₹1,548 | ₹0 |
| Storage | Backups | EBS snapshot | ₹4.62 | 100 | 0.0411 | ₹19 | ₹15 |
|  | **Total before GST** |  |  |  |  | ₹10,711 | ₹3,487 |
|  | **Total with GST** |  |  |  |  | ₹12,639 | ₹4,115 |

About 7 or 8 people use each environment at once. It is the cheapest, but one player can break a challenge for the others. Use it for challenges that players can only read, not change.

### Scenario B: 300 people, own containers

| Type | Item | Service (AWS Mumbai) | Price | Units | x hours or month share | Event cost | 24 h more if forgotten |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Platform | Scoreboard and website servers | EC2 m6a.large (2 vCPU, 8 GB, Linux) | ₹5.13 | 2 | 30 | ₹308 | ₹246 |
| Platform | Database | RDS PostgreSQL db.t4g.large (2 vCPU, 8 GB), two zones | ₹30.87 | 1 | 30 | ₹926 | ₹741 |
| Storage | Database disk | RDS gp3 storage, two zones | ₹24.21 | 20 | 0.0411 | ₹20 | ₹16 |
| Platform | Login and lab gateway | EC2 m6a.large (2 vCPU, 8 GB, Linux) | ₹5.13 | 1 | 30 | ₹154 | ₹123 |
| Network | Load balancer | Application Load Balancer, hourly charge | ₹2.21 | 1 | 30 | ₹66 | ₹53 |
| Network | Load balancer capacity | Application Load Balancer capacity unit (LCU) | ₹0.74 | 2 | 30 | ₹44 | ₹35 |
| Network | NAT Gateway | NAT Gateway, hourly charge | ₹5.18 | 1 | 30 | ₹155 | ₹124 |
| Network | NAT data | NAT Gateway, data processed | ₹5.18 | 50 | 1 | ₹259 | ₹0 |
| Network | Public IPv4 addresses | Public IPv4 address | ₹0.46 | 4 | 30 | ₹55 | ₹44 |
| Compute | Lab servers | EC2 m6a.4xlarge (16 vCPU, 64 GB, Linux) | ₹41.07 | 3 | 30 | ₹3,696 | ₹2,957 |
| Storage | Lab server disks | EBS gp3 disk | ₹8.43 | 600 | 0.0411 | ₹208 | ₹166 |
| Transfer | Internet traffic out | Data transfer out to the internet, first 10 TB | ₹10.10 | 450 | 1 | ₹4,546 | ₹0 |
| Storage | Container image store | ECR private image storage | ₹9.24 | 20 | 0.0411 | ₹8 | ₹6 |
| Platform | Logs | CloudWatch Logs, data collected | ₹61.92 | 25 | 1 | ₹1,548 | ₹0 |
| Storage | Backups | EBS snapshot | ₹4.62 | 100 | 0.0411 | ₹19 | ₹15 |
|  | **Total before GST** |  |  |  |  | ₹12,013 | ₹4,528 |
|  | **Total with GST** |  |  |  |  | ₹14,175 | ₹5,343 |

### Scenario C: 300 people, own VMs

| Type | Item | Service (AWS Mumbai) | Price | Units | x hours or month share | Event cost | 24 h more if forgotten |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Platform | Scoreboard and website servers | EC2 m6a.large (2 vCPU, 8 GB, Linux) | ₹5.13 | 2 | 30 | ₹308 | ₹246 |
| Platform | Database | RDS PostgreSQL db.t4g.large (2 vCPU, 8 GB), two zones | ₹30.87 | 1 | 30 | ₹926 | ₹741 |
| Storage | Database disk | RDS gp3 storage, two zones | ₹24.21 | 20 | 0.0411 | ₹20 | ₹16 |
| Platform | Login and lab gateway | EC2 m6a.large (2 vCPU, 8 GB, Linux) | ₹5.13 | 1 | 30 | ₹154 | ₹123 |
| Network | Load balancer | Application Load Balancer, hourly charge | ₹2.21 | 1 | 30 | ₹66 | ₹53 |
| Network | Load balancer capacity | Application Load Balancer capacity unit (LCU) | ₹0.74 | 2 | 30 | ₹44 | ₹35 |
| Network | NAT Gateway | NAT Gateway, hourly charge | ₹5.18 | 1 | 30 | ₹155 | ₹124 |
| Network | NAT data | NAT Gateway, data processed | ₹5.18 | 50 | 1 | ₹259 | ₹0 |
| Network | Public IPv4 addresses | Public IPv4 address | ₹0.46 | 4 | 30 | ₹55 | ₹44 |
| Compute | Virtual machines | EC2 t3.medium (2 vCPU, 4 GB, Linux) | ₹4.14 | 150 | 30 | ₹18,632 | ₹14,905 |
| Storage | Virtual machine disks | EBS gp3 disk | ₹8.43 | 3,000 | 0.0411 | ₹1,039 | ₹831 |
| Transfer | Internet traffic out | Data transfer out to the internet, first 10 TB | ₹10.10 | 450 | 1 | ₹4,546 | ₹0 |
| Storage | Container image store | ECR private image storage | ₹9.24 | 20 | 0.0411 | ₹8 | ₹6 |
| Platform | Logs | CloudWatch Logs, data collected | ₹61.92 | 25 | 1 | ₹1,548 | ₹0 |
| Storage | Backups | EBS snapshot | ₹4.62 | 100 | 0.0411 | ₹19 | ₹15 |
|  | **Total before GST** |  |  |  |  | ₹27,779 | ₹17,142 |
|  | **Total with GST** |  |  |  |  | ₹32,780 | ₹20,227 |

The other 12 estimates are in [labs-and-events-cost-model.xlsx](../../labs-and-events-cost-model.xlsx), sheet CTF.

## Seven ways to pay for the same containers

Lab computers only. Half of participants active. Before GST.

| Way to run | 100 | 300 | 500 | 1,000 | 2,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Short-lived On-Demand EC2 (30 hours) | ₹2,464 | ₹3,696 | ₹4,929 | ₹8,625 | ₹16,018 |
| Short-lived Spot EC2 (30 hours) | ₹1,142 | ₹1,713 | ₹2,284 | ₹3,996 | ₹7,421 |
| Always-on EC2 (a month) | ₹59,964 | ₹89,946 | ₹1,19,929 | ₹2,09,875 | ₹3,89,768 |
| Fargate, every lab open for 30 hours | ₹1,798 | ₹5,393 | ₹8,988 | ₹17,977 | ₹35,954 |
| Fargate, only while used (6 hours each) | ₹719 | ₹2,157 | ₹3,595 | ₹7,191 | ₹14,381 |
| Fixed VPS by the hour, DigitalOcean | ₹1,584 | ₹3,169 | ₹5,149 | ₹9,506 | ₹18,220 |
| Fixed VPS by the month, Hostinger | ₹13,197 | ₹21,995 | ₹30,793 | ₹57,187 | ₹1,05,576 |

- **Best default:** short-lived On-Demand servers. No sudden stops.
- **Cheapest short-lived:** Fargate with automatic stop, or Spot servers with a few On-Demand ones as support. Prices for Spot move all day.
- **Simplest:** hourly VPS servers. Ask the supplier to raise your server limit early.
- **Avoid:** monthly servers for a one-day event.

## What real events reported

- **DownUnderCTF 2022**: about 4,200 players in 2,000 teams. Reported Google Cloud total of AUD 378.42 before discounts. Labs were started per team and expired automatically. [Report](https://website-6o9.pages.dev/blog/2022/infra-writeup/)
- **MapleCTF 2022**: about 20 hosted challenges on Kubernetes. One copy of the scoreboard was too little; they raised it to three. [Report](https://maplebacon.org/2022/09/maplectf-infra/)
- **smileyCTF 2025**: the scoreboard on a 2 vCPU, 2 GB machine failed at the start, and a 12 vCPU cloud limit stopped them growing. [Report](https://ctf.gg/blog/smileyctf-2025-infrastructure-postmortem)

These teams used mostly shared or per-team containers, which is why a large event can cost little.

## Timetable

| When | Action |
|---|---|
| 4 weeks before | Ask AWS to raise the processor limit. Create a separate event account |
| 2 weeks before | Build from scripts, then delete and rebuild once |
| 1 week before | Test with twice the expected sign-ins in the first five minutes |
| 6 hours before | Build the real event and start spare servers |
| First 15 minutes | Watch the scoreboard. This is where events fail |
| Hour 24 | Freeze scores. Copy the scores and logs |
| Hour 25 | Delete every lab server automatically |
| Next morning | A person checks that machines, disks, addresses, load balancer and NAT Gateway are gone |

## Budget to approve

For 300 people with their own containers, approve about **₹25,000** including GST. That covers the ₹14,175 estimate, a full rehearsal day and some unexpected traffic. Set a spending alarm at ₹15,000.

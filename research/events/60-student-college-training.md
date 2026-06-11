# College programme: 60 students, 50 hours, 30 days

> Prices are suppliers' published prices and can change. Rupees use $1 = ₹92.42. Totals are **before GST** unless the table says otherwise. Server sizes and usage are our planning assumptions; change them in the spreadsheets.

![College programme](diagrams/08-college-50-hours.png)

[Open as SVG](diagrams/08-college-50-hours.svg) · [Edit the Mermaid source](diagrams/08-college-50-hours.mmd)

## The key question: how long are labs really on?

50 training hours is not 30 days. A month has 720 hours. If labs run only in class, plus 25% for early start and late finish, they run 62.5 hours. That is **9% of the month**.

| Part | Switched on |
|---|---|
| Website, login, database | 30 days, small server |
| Lab servers in class | 62.5 hours |
| Self-practice | One server for 4 hours a day (Docker), or 20 hours per student (VM) |

## Two models

**Model 1: shared Docker labs.** One environment for every 6 students. Cheapest, but students can disturb each other.

**Model 2: one lab per student.** A container for most topics. A VM only for Windows or deep system topics.

## 30-day cost, before GST

| Labs at once | Model | Class only | Class + practice (recommended) | Never switched off, 30 days |
| ---: | --- | ---: | ---: | ---: |
| 15 | Shared Docker labs (AWS) | ₹5,383 | ₹8,617 | ₹19,959 |
| 15 | Own Docker lab (AWS) | ₹5,383 | ₹8,617 | ₹19,959 |
| 15 | Own Docker lab (DigitalOcean Bangalore) | ₹4,331 | ₹5,915 | ₹21,693 |
| 15 | Own Linux VM (AWS) | ₹8,422 | ₹23,907 | ₹54,969 |
| 15 | Own Windows VM (AWS) | ₹14,915 | ₹48,324 | ₹1,29,763 |
| 30 | Shared Docker labs (AWS) | ₹5,383 | ₹8,617 | ₹19,959 |
| 30 | Own Docker lab (AWS) | ₹6,769 | ₹10,772 | ₹35,920 |
| 30 | Own Docker lab (DigitalOcean Bangalore) | ₹5,156 | ₹6,740 | ₹31,199 |
| 30 | Own Linux VM (AWS) | ₹12,523 | ₹27,788 | ₹1,02,214 |
| 30 | Own Windows VM (AWS) | ₹25,508 | ₹58,478 | ₹2,51,801 |
| 60 | Shared Docker labs (AWS) | ₹5,383 | ₹8,617 | ₹19,959 |
| 60 | Own Docker lab (AWS) | ₹8,154 | ₹12,928 | ₹51,881 |
| 60 | Own Docker lab (DigitalOcean Bangalore) | ₹7,631 | ₹9,216 | ₹59,718 |
| 60 | Own Linux VM (AWS) | ₹20,726 | ₹35,552 | ₹1,96,704 |
| 60 | Own Windows VM (AWS) | ₹46,696 | ₹78,787 | ₹4,95,879 |

A full 730-hour month of "never switched off" is about 1% more than the 30-day column.

**With 18% GST, 60 labs at once:**

| Model | Class only | Class + practice | Never switched off |
| --- | ---: | ---: | ---: |
| Shared Docker labs (AWS) | ₹6,352 | ₹10,168 | ₹23,551 |
| Own Docker lab (AWS) | ₹9,622 | ₹15,254 | ₹61,220 |
| Own Docker lab (DigitalOcean Bangalore) | ₹9,005 | ₹10,875 | ₹70,467 |
| Own Linux VM (AWS) | ₹24,456 | ₹41,951 | ₹2,32,111 |
| Own Windows VM (AWS) | ₹55,101 | ₹92,969 | ₹5,85,137 |

**15 or 30 labs at once** means fewer students are active together. If you split 60 students into 4 groups of 15, each group still needs its own 50 hours, so lab servers run four times longer. You then pay the same or slightly more for labs than with 60 at once.

## Cost per person and per hour (60 labs at once, class + practice, before GST)

| Model | Per student | Per training hour | Per student per training hour |
| --- | ---: | ---: | ---: |
| Shared Docker labs (AWS) | ₹144 | ₹172 | ₹2.87 |
| Own Docker lab (AWS) | ₹215 | ₹259 | ₹4.31 |
| Own Docker lab (DigitalOcean Bangalore) | ₹154 | ₹184 | ₹3.07 |
| Own Linux VM (AWS) | ₹593 | ₹711 | ₹11.85 |
| Own Windows VM (AWS) | ₹1,313 | ₹1,576 | ₹26.26 |

## What the estimate includes

| | Shared Docker | Own Docker (AWS) | Own Docker (DigitalOcean) | Own Linux VM |
|---|---|---|---|---|
| Labs | 10 shared environments | 60 containers, 1 GB each | 60 containers, 1 GB each | 60 machines |
| Lab computers | 1 of 8 vCPU, 32 GB | 3 of 8 vCPU, 32 GB | 6 of 8 vCPU, 16 GB | 60 of 2 vCPU, 4 GB |
| Always-on server | 2 vCPU, 4 GB | 2 vCPU, 4 GB | 2 vCPU, 4 GB | 2 vCPU, 4 GB |
| Lab storage | 100 GB | 300 GB | Included | 1,200 GB saved disks |
| Internet traffic | 120 GB | 120 GB | Included | 120 GB |
| Lab runtime in class | 62.5 hours | 62.5 hours | 62.5 hours | 62.5 hours |

Example for one line: 3 lab servers x 62.5 hours x ₹20.54 = ₹3,850.

## Scheduled, or always running?

| 60 labs at once | Class + practice | Never switched off | Waste |
| --- | ---: | ---: | ---: |
| Shared Docker labs (AWS) | ₹8,617 | ₹19,959 | 2.3x |
| Own Docker lab (AWS) | ₹12,928 | ₹51,881 | 4.0x |
| Own Docker lab (DigitalOcean Bangalore) | ₹9,216 | ₹59,718 | 6.5x |
| Own Linux VM (AWS) | ₹35,552 | ₹1,96,704 | 5.5x |
| Own Windows VM (AWS) | ₹78,787 | ₹4,95,879 | 6.3x |

Leaving 60 Linux VMs running costs ₹1,96,704 for 30 days. The same class, planned well, costs ₹35,552, or ₹12,928 with containers.

## How to run it

1. Put the class timetable into the lab controller. Start servers 15 minutes before class and delete them 15 minutes after.
2. Save answers and scores to the database. Throw the labs away.
3. Keep one practice server open 4 hours in the evening.
4. Use VMs only for the Windows sessions. Delete their disks after the class.
5. Set an alarm for any lab server that is on outside the timetable.
6. Try the full class size once before day one, from the college's own network. Ask the college IT team to allow your website address. The college internet connection is a common weak point.

## Our recommendation

Use one container per student. Budget about **₹20,000 including GST** for the 30 days: ₹15,254 on AWS, or ₹10,875 on DigitalOcean, plus a rehearsal and small surprises. If the course has Windows sessions, add those hours as VMs: 60 Windows machines for 10 class hours cost about ₹6,499 before GST and disks.

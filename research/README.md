# CyberMindSpace Infrastructure Handbook

Learning platforms and cybersecurity labs: how they work, what they cost and what to build.

> Prices are suppliers' published prices and can change. Rupees use $1 = ₹92.42. Totals are **before GST** unless the table says otherwise. Server sizes and usage are our planning assumptions; change them in the spreadsheets.

## Five things to remember

1. **Video delivery is the biggest LMS cost, not servers.** Sending the same 54 TB costs ₹24,953 on one network and ₹4,50,603 on another.
2. **A new LMS for 500 students can run for ₹4,109 to ₹10,348 a month.** One VPS for the app, one service for video.
3. **Labs must live apart from the website.** This is a safety rule and it also saves money.
4. **Switched-on hours decide lab cost.** A 60-student programme on personal Linux VMs costs ₹35,552 when planned, and ₹1,96,704 if nobody switches them off.
5. **You do not need Kubernetes now.** Not for 60 students, not for a 300-person CTF, and not for an LMS.

![Monthly LMS cost](lms/diagrams/chart-lms-monthly-cost.png)

## Where to look

| Your question | Read |
|---|---|
| What should we build? | [Final recommendations](recommendations/final-recommendations.md) |
| How does an LMS work? | [LMS overview](lms/README.md), then [VPS](lms/vps-architecture.md), [Hybrid](lms/hybrid-architecture.md) or [AWS](lms/aws-architecture.md) |
| Why is video expensive? | [Video storage and delivery](lms/video-storage-and-delivery.md) |
| What does each LMS size cost? | [LMS cost models](lms/lms-cost-models.md) |
| How do hacking labs work? | [Labs overview](cybersecurity-labs/README.md), then [Docker](cybersecurity-labs/docker-architecture.md), [VMs](cybersecurity-labs/vm-architecture.md) or [Kubernetes](cybersecurity-labs/kubernetes-architecture.md) |
| How do we keep labs safe? | [Security and isolation](cybersecurity-labs/security-isolation.md) |
| What does a CTF or a college course cost? | [Events overview](events/README.md), [24-hour CTF](events/24-hour-ctf-cost-model.md), [60-student programme](events/60-student-college-training.md) |
| Compare everything | [Monthly](pricing/monthly-cost-comparison.md) and [annual](pricing/annual-cost-comparison.md) tables |
| Where do the numbers come from? | [Sources](pricing/source-register.md) and [assumptions](pricing/assumptions.md) |

## Diagrams

| No. | Diagram | Files |
| ---: | --- | --- |
| 1 | LMS on one VPS | [PNG](lms/diagrams/01-vps-lms.png) · [SVG](lms/diagrams/01-vps-lms.svg) · [Mermaid](lms/diagrams/01-vps-lms.mmd) |
| 2 | Hybrid LMS | [PNG](lms/diagrams/02-hybrid-lms.png) · [SVG](lms/diagrams/02-hybrid-lms.svg) · [Mermaid](lms/diagrams/02-hybrid-lms.mmd) |
| 3 | LMS on AWS Mumbai | [PNG](lms/diagrams/03-aws-lms.png) · [SVG](lms/diagrams/03-aws-lms.svg) · [Mermaid](lms/diagrams/03-aws-lms.mmd) |
| 4 | Docker lab infrastructure | [PNG](cybersecurity-labs/diagrams/04-docker-labs.png) · [SVG](cybersecurity-labs/diagrams/04-docker-labs.svg) · [Mermaid](cybersecurity-labs/diagrams/04-docker-labs.mmd) |
| 5 | Virtual machine lab infrastructure | [PNG](cybersecurity-labs/diagrams/05-vm-labs.png) · [SVG](cybersecurity-labs/diagrams/05-vm-labs.svg) · [Mermaid](cybersecurity-labs/diagrams/05-vm-labs.mmd) |
| 6 | Kubernetes lab infrastructure | [PNG](cybersecurity-labs/diagrams/06-kubernetes-labs.png) · [SVG](cybersecurity-labs/diagrams/06-kubernetes-labs.svg) · [Mermaid](cybersecurity-labs/diagrams/06-kubernetes-labs.mmd) |
| 7 | 24-hour CTF event | [PNG](events/diagrams/07-ctf-24-hour.png) · [SVG](events/diagrams/07-ctf-24-hour.svg) · [Mermaid](events/diagrams/07-ctf-24-hour.mmd) |
| 8 | 50-hour college programme, 60 students | [PNG](events/diagrams/08-college-50-hours.png) · [SVG](events/diagrams/08-college-50-hours.svg) · [Mermaid](events/diagrams/08-college-50-hours.mmd) |
| 9 | Future LMS for 10,000 to 50,000 students | [PNG](lms/diagrams/09-future-scalable-lms.png) · [SVG](lms/diagrams/09-future-scalable-lms.svg) · [Mermaid](lms/diagrams/09-future-scalable-lms.mmd) |
| 10 | Future practice platform for 1,000 to 2,000 learners at once | [PNG](cybersecurity-labs/diagrams/10-future-practice-platform.png) · [SVG](cybersecurity-labs/diagrams/10-future-practice-platform.svg) · [Mermaid](cybersecurity-labs/diagrams/10-future-practice-platform.mmd) |
| 11 | Security architecture for labs | [PNG](cybersecurity-labs/diagrams/11-security-architecture.png) · [SVG](cybersecurity-labs/diagrams/11-security-architecture.svg) · [Mermaid](cybersecurity-labs/diagrams/11-security-architecture.mmd) |

Colours mean the same thing in every diagram: blue is what people use, green is application services, yellow is storage, purple is computing power, turquoise is networking, grey is monitoring, and a red dashed line is a security boundary.

## Plain-word dictionary

Each term has two examples.

| Term | Meaning | Example 1 | Example 2 |
|---|---|---|---|
| Server | A computer that answers requests | Your website's computer | A computer running 22 student labs |
| VPS | A rented share of a server at a fixed price | Hostinger KVM 2 for a new LMS | A DigitalOcean server for labs |
| Frontend and backend | What people see, and the program that decides | The "Play" button | The check that the student has enrolled |
| Database | An organised record book | "Asha finished lesson 4" | "Lab 22 ends at 5 pm" |
| Object storage | A store for files with no disk to fill | S3 holds lesson videos | R2 holds backups |
| CDN | Computers near students that keep copies | A student in Chennai gets video from a nearby city | Opening-minute traffic at a CTF |
| Container | A light, sealed box for one program | A Linux terminal for one student | Your backend packed for release |
| Virtual machine | A full computer made by software | A Windows lab | A network with three machines |
| Orchestration | Automatic management of many containers | Restarting a failed lab | Choosing the emptiest server |
| Vertical scaling | One stronger computer | KVM 2 to KVM 4 | More memory for the database |
| Horizontal scaling | More computers sharing the work | Two backend servers instead of one | Three lab servers for 60 students |
| Load balancer | Shares visits between servers | Two scoreboard servers | Updating one server while the other works |
| Ingress | Traffic coming in | A student opens the site | A player opens a challenge |
| Egress | Traffic going out | Video sent to students | A file downloaded from a lab |
| Stateless | Keeps nothing important in itself | Any backend copy can serve any student | A crashed copy is replaced with no loss |
| Ephemeral | Made to be thrown away | A lab deleted after class | A CTF server deleted at hour 25 |
| Concurrent users | People active at the same moment | 55 watching out of 1,000 registered | 150 labs open in a 300-person CTF |
| Queue | A to-do list between programs | Certificates made one after another | Videos waiting for conversion |
| NAT Gateway | A one-way door from private servers to the internet | A server downloads updates | A charge that runs even when idle |
| Spot | Discounted spare cloud machines that can be taken back | Practice labs | Extra CTF servers |
| Snapshot | A saved copy of a disk | Before a risky update | A clean lab image |
| Multi-zone | Copies in two buildings | A standby database | Two load balancer addresses |

## How sure are we?

- **Checked:** unit prices, plan limits and exchange rate, on official pages or AWS's price service.
- **Estimated:** student behaviour, labs per server, traffic, log volume and engineer hours.
- **Not tested:** video speed in India and labs at full size. No servers were bought or run for this research.
- **Expect change:** prices, offers and Spot rates move. Check again before you sign.

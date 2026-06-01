# Cybersecurity practice labs: start here

> Prices are suppliers' published prices and can change. Rupees use $1 = ₹92.42. Totals are **before GST** unless the table says otherwise. Server sizes and usage are our planning assumptions; change them in the spreadsheets.

## What makes labs different from an LMS

An LMS shows pages and video. A lab gives a student a small computer, sometimes a deliberately weak one, and lets them experiment. Two new problems appear:

1. **Every active student uses real memory and processor time.** One server can serve pages to thousands, but holds only tens of labs.
2. **Students run commands you do not control.** So labs must be locked away from everything else.

## Kinds of lab

| Lab | Example | Best home | Why |
| --- | --- | --- | --- |
| Linux practice | Files, permissions, logs | Docker container | Starts in seconds, uses little memory |
| Vulnerable web app | A practice shop with a known weakness | Docker containers, one set per student | Easy to reset |
| Applications in Docker | App + database together | Docker Compose on a lab server | One file describes the whole lab |
| Networking | Routers, packet capture | Containers for simple labs, VMs for realistic ones | Some tools need deep system access |
| CTF challenges | Short puzzles | Static files, shared containers or one container per team | Choose the cheapest that is fair |
| Windows | Event logs, PowerShell | Virtual machine | A Windows desktop needs a full machine |
| Active Directory | A company network with a domain controller | 2 to 4 virtual machines per group | Several Windows servers must talk to each other |
| Shared lab | A trainer demonstration | One environment for many | Cheapest, but students can disturb each other |

## The four ways to run labs

| Option | In one line | Read |
| --- | --- | --- |
| A. Docker | Small locked boxes on ordinary servers | [docker-architecture.md](docker-architecture.md) |
| B. Virtual machines | A complete computer for each student | [vm-architecture.md](vm-architecture.md) |
| C. Kubernetes | An automatic manager for many boxes | [kubernetes-architecture.md](kubernetes-architecture.md) |
| D. Hybrid (our recommendation) | Website in one place, lab servers in another | Below |

### Option D: why the website and the labs must be separate

The website runs on a VPS or AWS. Labs run on **different** servers. A gateway checks each student and connects them to their own lab. The backend creates, resets and destroys labs. The database records who owns each lab and when it ends.

- **Example 1.** A student's lab uses all the processor time. If it shares a server with the website, nobody can log in. If it is separate, only that lab server slows down.
- **Example 2.** A student finds a way out of a container. If the student database is on the same machine, records are at risk. If it is separate, the student finds an empty worker that will be deleted tonight.

It also saves money: the website is small and always on, lab servers are large and can be switched off.

## What the large platforms say in public

We only use their public help pages. **We do not claim to know their private infrastructure.**

- **TryHackMe** says its machines sit in a private cloud network with 10.x.x.x addresses. Students reach them by VPN or through the AttackBox, a machine in the browser. It says no other user can access another person's AttackBox by default, and sessions last 2 hours unless extended. [Network guide](https://help.tryhackme.com/en/articles/8991552-networks-explained-vpn-attackbox-and-security-tips), [AttackBox guide](https://help.tryhackme.com/en/articles/6721845-the-attackbox-explained)
- **Hack The Box** says that since the end of 2025 all users get their own lab instances. Its CTF guide says machines are unique to each team and need a VPN, while many challenges use Docker instances that a team starts itself and reaches on a public address and port. [Machines guide](https://help.hackthebox.com/en/articles/5185338-how-to-play-machines-on-hack-the-box), [CTF guide](https://help.hackthebox.com/en/articles/5200851-ctf-user-s-guide)
- **kCTF**, published by Google, shows an open design for running weak applications on Kubernetes with an extra sandbox around every connection. [Project page](https://google.github.io/kctf/)

Lessons we can copy safely: private network, one instance per user or team, time limits, easy reset, and containers for small challenges with full machines only when needed.

## Monthly cost by platform size

![Practice platform cost](diagrams/chart-practice-platform.png)

**Typical month, before GST** (lab servers shrink when quiet; the VPS row stays on)

| Learners with a lab open at once | 100 | 300 | 500 | 1,000 | 2,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Docker on VPS | ₹67,004 | ₹1,46,855 | ₹2,26,706 | ₹4,21,897 | ₹8,25,588 |
| Docker on EC2 | ₹75,472 | ₹1,14,577 | ₹1,53,143 | ₹2,59,817 | ₹4,59,822 |
| ECS Fargate | ₹69,800 | ₹1,34,286 | ₹1,98,233 | ₹3,59,179 | ₹6,76,908 |
| Kubernetes (EKS) | ₹89,714 | ₹1,28,819 | ₹1,67,385 | ₹2,74,060 | ₹4,74,064 |

**Always on at full size all month, before GST**

| Learners with a lab open at once | 100 | 300 | 500 | 1,000 | 2,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Docker on VPS | ₹67,004 | ₹1,46,855 | ₹2,26,706 | ₹4,21,897 | ₹8,25,588 |
| Docker on EC2 | ₹1,42,932 | ₹2,27,010 | ₹3,10,549 | ₹5,52,144 | ₹9,99,501 |
| ECS Fargate | ₹1,35,415 | ₹3,31,133 | ₹5,26,310 | ₹10,15,334 | ₹19,89,218 |
| Kubernetes (EKS) | ₹1,57,174 | ₹2,41,253 | ₹3,24,791 | ₹5,66,386 | ₹10,13,743 |

**One busy 24-hour day, before GST**

| Learners with a lab open at once | 100 | 300 | 500 | 1,000 | 2,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Docker on VPS | ₹2,203 | ₹4,828 | ₹7,453 | ₹13,871 | ₹27,143 |
| Docker on EC2 | ₹4,704 | ₹7,477 | ₹10,233 | ₹18,199 | ₹32,949 |
| ECS Fargate | ₹4,457 | ₹10,901 | ₹17,327 | ₹33,427 | ₹65,487 |
| Kubernetes (EKS) | ₹5,172 | ₹7,946 | ₹10,701 | ₹18,667 | ₹33,417 |

The full tables are in [labs-and-events-cost-model.xlsx](../../labs-and-events-cost-model.xlsx), sheet Platform. The DigitalOcean rows assume 16 GB servers in Bangalore.

## How the platform grows

| Stage | Set-up | Lab servers (0.5 GB labs) | Add now | Not yet |
|---|---|---|---|---|
| 60 to 100 at once | Website on one VPS, 2 to 6 Docker workers | 3 large EC2 or 6 DigitalOcean 16 GB | Time limits, reset button, monitoring | Load balancer, Kubernetes |
| 300 to 500 at once | Website and database apart; workers grow and shrink | 5 to 7 large EC2 | Separate cloud account for labs, queue, gateway copy, load balancer | Kubernetes unless the team knows it |
| 1,000 to 2,000 at once | Several lab blocks | 13 to 24 large EC2 | Kubernetes or ECS, Spot servers, multiple gateways, managed database with standby | Own data centre |

Main cost at every stage: **hours that lab servers are switched on.** Main cost-saving action: switch them off.

![Future practice platform](diagrams/10-future-practice-platform.png)

[Open as SVG](diagrams/10-future-practice-platform.svg) · [Edit the Mermaid source](diagrams/10-future-practice-platform.mmd)

Security for all options is in [security-isolation.md](security-isolation.md).

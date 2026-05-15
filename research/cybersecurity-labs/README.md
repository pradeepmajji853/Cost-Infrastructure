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

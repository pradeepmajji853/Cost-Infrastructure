# Option B: Virtual machine labs

> Prices are suppliers' published prices and can change. Rupees use $1 = ₹92.42. Totals are **before GST** unless the table says otherwise. Server sizes and usage are our planning assumptions; change them in the spreadsheets.

![Virtual machine labs](diagrams/05-vm-labs.png)

[Open as SVG](diagrams/05-vm-labs.svg) · [Edit the Mermaid source](diagrams/05-vm-labs.mmd)

## 1. Simple overview

A **virtual machine** (VM) is a complete computer made by software: its own operating system, its own disk, its own network card. If a container is a lunch box, a VM is a separate small kitchen.

The walls are stronger, but each kitchen costs more and takes longer to open.

## 2. What it is used for

Windows labs, Active Directory, kernel topics, realistic company networks, and any lab that needs full administrator rights.

## 3. How the parts talk to each other

1. The student clicks **Start**. The controller copies a **golden image**, a clean saved machine.
2. The VM joins that student's private network. Labs with several machines start together.
3. The student connects by remote desktop in the browser or by VPN, through the gateway.
4. When time ends, the machine **and its disk** are deleted.

## 4. Every service in this design

| Way to get VMs | In plain words | Price pointer (before GST) |
| --- | --- | --- |
| EC2 On-Demand | AWS rents you one VM by the second | t3.medium Linux ₹4.14 an hour; t3.large Windows ₹10.83 an hour, licence included |
| EC2 Spot | Spare AWS machines at a discount. AWS can take one back with two minutes of warning | t3.medium ₹1.64 an hour when we checked; it changes constantly |
| KVM | The free Linux engine that creates VMs | Free software; you pay for the server |
| Proxmox | A free screen to manage KVM on your own server | Software is free; paid Basic support costs €370 per processor per year |
| VMs inside an EC2 server | AWS newer machines can host VMs inside them | m8i.4xlarge (16 vCPU, 64 GB) ₹82.33 an hour. About 22 small VMs of 2 GB |
| Own or rented physical server | Good when labs run all day, every day | Hetzner advertises dedicated servers from €86.70 a month in Europe; no India location |

## 5. Infrastructure requirements

| Lab | Per student |
|---|---|
| Linux VM | 2 vCPU, 2 to 4 GB memory, 20 GB disk |
| Windows VM | 2 vCPU, 8 GB memory, 40 GB disk or more |
| Active Directory lab | 3 machines: about 6 vCPU, 20 GB memory, 120 GB disk. Share one between 2 to 4 students if you can |

New AWS accounts have limits on how many processors you can start. 150 student VMs need 300 vCPU. **Ask for a higher limit weeks before.** One public CTF report describes being stopped by a 12 vCPU limit ([smileyCTF 2025](https://ctf.gg/blog/smileyctf-2025-infrastructure-postmortem)).

## 6. Cost breakdown

| 60 students, 50 hours | Class only | Class + practice | Left on for 30 days |
| --- | ---: | ---: | ---: |
| Own Docker lab (AWS) | ₹8,154 | ₹12,928 | ₹51,881 |
| Own Linux VM (AWS) | ₹20,726 | ₹35,552 | ₹1,96,704 |
| Own Windows VM (AWS) | ₹46,696 | ₹78,787 | ₹4,95,879 |

A Linux VM costs about ₹4.14 an hour. A container of similar usefulness costs about ₹0.93 on a full 32 GB server. That is roughly 4 times more.

**Stopped is not free.** A stopped EC2 machine still pays for its disk: 60 disks of 20 GB cost ₹10,114 a month with every machine switched off. On DigitalOcean a switched-off server is charged in full until you delete it.

## 7. How it grows

Start VMs in groups before class, because each needs a few minutes. Use Spot for practice and On-Demand for exams. For constant heavy use, compare a physical server with Proxmox.

## 8. Security

- Strongest separation of the options here, because each student has their own operating system
- Still needs private networks, blocked internet and time limits
- Switch on IMDSv2 and give lab VMs **no** AWS permissions. Better still, block the metadata address completely
- Windows lab images must never contain real passwords

## 9. Advantages

- Real Windows and Active Directory
- Full administrator rights are safer to give
- Closest to a real workplace

## 10. Disadvantages

- Costs several times more per student
- Starts in minutes, not seconds
- Disks cost money even when machines are stopped
- Windows licences and images need care

## 11. When to use it

For the few labs that truly need it, often 10 to 20% of a course.

## 12. When not to use it

- For a Linux terminal or a web application. A container does the same for far less
- For an always-on personal machine for every registered student

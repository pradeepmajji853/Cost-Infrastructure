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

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

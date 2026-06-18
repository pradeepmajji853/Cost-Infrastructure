# Assumptions

Change any of these in the **Assumptions** sheet of the spreadsheets. All totals update.

## Money

- Exchange rate: $1 = ₹92.42 and €1 = ₹100.00 (European Central Bank reference rates).
- If the rupee moves 5%, AWS, Bunny, Render and DigitalOcean bills move 5%. Hostinger India bills do not.
- GST is 18% and shown separately.
- Hostinger uses the **renewal** price, not the intro price.
- Cloudflare R2 uses the announced higher price of $0.0185, not the earlier $0.015, so the estimate stays safe.
- Small free allowances are ignored unless we name them, so real bills may be slightly lower.
- No AWS long-term discounts are included. They can cut server bills, but only commit after three steady months.

## LMS

| Assumption | Value | Unit | Why |
| --- | ---: | --- | --- |
| Hours in a billing month | 730 | hours | Common cloud convention: 8,760 hours / 12 |
| Active share of registered students, low | 25% | share | Assumption. Many registered students do not study in a given month |
| Active share, expected | 40% | share | Assumption. Replace with your own number after the first month |
| Active share, high | 70% | share | Assumption. A compulsory college course can reach this |
| Hours watched per active student per month, low | 10 | hours | Planning target |
| Hours watched, expected | 20 | hours | Planning target |
| Hours watched, high | 40 | hours | Planning target |
| Busy-hour factor | 5 | times average | Assumption. Evenings and exam weeks are busier than the monthly average |
| Emails per registered student per month | 10 | emails | Assumption: receipts, reminders, resets |
| Average video bitrate | 1.5 | Mbps | Planning target (720p) |
| Hours of lessons in the library | 100 | hours | Assumption: 200 lessons of 30 minutes |
| New lesson hours added each month | 10 | hours | Assumption |
| Original file size per lesson hour | 2 | GB | Assumption: about 4.4 Mbps 1080p export. 100 hours is then 200 GB |
| All finished versions per lesson hour (720p + 480p + 360p) | 1.26 | GB | 1.5 + 0.8 + 0.5 Mbps = 2.8 Mbps; 2.8 x 3,600 / 8 / 1,000 |
| Length of each small video piece (HLS segment) | 6 | seconds | Apple recommends about 6 seconds |
| Safe steady delivery per VPS | 300 | Mbps | Assumption. Hostinger advertises a 1 Gbps port but it is shared; do not plan to fill it |
| Safe share of the monthly traffic allowance | 70% | share | Assumption. Above the allowance Hostinger slows the server to 10 Mbps until the month resets |
| Engineer cost per hour | 1000 | INR | Assumption for comparison only. Not a market survey. Never included in the infrastructure totals |

## Labs, CTF and college

| Assumption | Value | Unit | Why |
| --- | ---: | --- | --- |
| Hours in a billing month | 730 | hours | Common cloud convention: 8,760 hours / 12 |
| Memory for an event container | 0.5 | GB | Assumption. Enough for a small web challenge or terminal. Measure your own images |
| CPU set aside for an event container | 0.125 | vCPU | Assumption. Limit each container to 0.5 vCPU; most sit idle while the student thinks |
| Memory for a training container | 1 | GB | Assumption. Training labs include more tools |
| CPU set aside for a training container | 0.25 | vCPU | Assumption |
| Memory for one shared environment | 2 | GB | Assumption: several people use it together |
| How full to pack a lab server | 80% | share | Assumption. Leaves room for spikes |
| Memory kept for the system on a 64 GB server | 8 | GB | Assumption |
| Memory kept for the system on a 32 GB server | 4 | GB | Assumption |
| Memory kept for the system on a 16 GB server | 2 | GB | Assumption |
| Disk per virtual machine | 20 | GB | Assumption for Linux. Windows needs 40 GB or more |
| Event length | 24 | hours | Planning target |
| Extra billed hours for setup, testing and closing down | 6 | hours | Assumption |
| Participants with a lab open at the same time, low | 35% | share | Assumption |
| Participants with a lab open, expected | 50% | share | Planning target |
| Participants with a lab open, high | 80% | share | Assumption for the opening hour |
| Internet traffic per participant | 1.5 | GB | Assumption: pages, downloads and terminal screens. Large downloads push it up |
| Shared environments for every 300 participants | 20 | environments | Planning target |
| Hours each participant really uses a lab during the event | 6 | hours | Assumption, used only for the pay-per-second comparison |
| Average lab use compared with the busiest moment | 25% | share | Assumption: nights, weekends and quiet weeks |
| Internet traffic per busy-hour learner per month | 10 | GB | Assumption |
| Students | 60 | students | Planning target |
| Training hours | 50 | hours | Planning target |
| Setup and overrun time | 25% | share | Assumption: labs start early and finish late |
| Access period | 30 | days | Planning target |
| Self-practice per student over 30 days | 20 | hours | Assumption |
| Hours a day the practice server is open | 4 | hours | Assumption |
| Internet traffic per student | 2 | GB | Assumption |

## Charges people often miss

| Charge | What it is | Cost before GST | How to avoid a surprise |
| --- | --- | --- | --- |
| NAT Gateway | Lets private servers reach the internet | ₹3,778 a month + ₹5.18 per GB | Labs with no internet do not need it |
| Public IPv4 | A public address | ₹337 a month each, even if unused | Release unused addresses |
| Load balancer | Shares traffic | ₹1,612 a month + use | Delete after events |
| CloudWatch logs | Records of activity | ₹61.92 per GB collected | Log less; delete after 14 to 30 days |
| Backups and snapshots | Saved copies | ₹4.62 per GB a month (EBS) | Set an automatic end date |
| Internet egress | Data sent to students | ₹10.10 per GB from AWS Mumbai | Use a CDN |
| Database storage | Disk for RDS | ₹12.11 per GB a month; double for two zones | Keep videos out of the database |
| Database and disk speed (IOPS) | Extra speed above the included level | Not needed in our sizes; gp3 disks include a basic speed. Extra EBS speed is $0.0057 per IOPS a month | Watch for slow queries first |
| Idle servers | Machines nobody is using | ₹29,982 a month for one m6a.4xlarge | End times and alarms |
| Minimum billing | Shortest period you pay for | 1 minute on Fargate Linux and DigitalOcean; 5 minutes on Windows Fargate; a term paid upfront on Hostinger | Match the supplier to the job |
| Taxes | GST | 18% | Register your GST number with AWS |

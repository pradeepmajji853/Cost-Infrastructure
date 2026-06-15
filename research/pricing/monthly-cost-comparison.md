# Monthly cost comparison

> Prices are suppliers' published prices and can change. Rupees use $1 = ₹92.42. Totals are **before GST** unless the table says otherwise. Server sizes and usage are our planning assumptions; change them in the spreadsheets.

## LMS: monthly and annual

| Registered students | VPS monthly | VPS annual | Hybrid monthly | Hybrid annual | AWS monthly | AWS annual |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 100 | ₹3,908 | ₹46,900 | ₹8,316 | ₹99,793 | ₹10,468 | ₹1,42,256 |
| 500 | ₹3,945 | ₹47,343 | ₹18,593 | ₹2,23,118 | ₹10,815 | ₹1,46,415 |
| 1,000 | ₹5,991 | ₹71,898 | ₹34,258 | ₹4,11,101 | ₹15,516 | ₹2,02,823 |
| 5,000 | ₹17,558 | ₹2,10,698 | ₹1,10,597 | ₹13,27,168 | ₹64,688 | ₹7,92,887 |
| 10,000 | ₹28,818 | ₹3,45,819 | ₹2,09,025 | ₹25,08,295 | ₹2,03,481 | ₹24,58,405 |

**Monthly with 18% GST**

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Budget VPS | ₹4,612 | ₹4,655 | ₹7,070 | ₹20,719 | ₹34,006 |
| Hybrid | ₹9,813 | ₹21,940 | ₹40,425 | ₹1,30,505 | ₹2,46,649 |
| AWS Mumbai | ₹12,353 | ₹12,762 | ₹18,308 | ₹76,331 | ₹2,40,107 |

**The same LMS with better choices (monthly, before GST)**

| Choice | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| VPS app + Bunny Standard | ₹4,322 | ₹10,348 | ₹19,080 | ₹83,737 | ₹1,65,458 |
| VPS app + Bunny Volume | ₹3,074 | ₹4,109 | ₹6,603 | ₹21,353 | ₹40,691 |
| Hybrid + Bunny Volume | ₹7,068 | ₹12,355 | ₹21,782 | ₹48,214 | ₹84,258 |
| Hybrid + R2 | ₹6,918 | ₹11,206 | ₹19,385 | ₹36,302 | ₹60,668 |
| AWS + CloudFront pay-as-you-go | ₹14,575 | ₹36,894 | ₹69,060 | ₹2,83,150 | ₹5,20,075 |

## Practice platform: learners with a lab open at once

**One 24-hour day, before GST**

| Architecture | 100 | 300 | 500 | 1,000 | 2,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Docker on VPS | ₹2,203 | ₹4,828 | ₹7,453 | ₹13,871 | ₹27,143 |
| Docker on EC2 | ₹4,704 | ₹7,477 | ₹10,233 | ₹18,199 | ₹32,949 |
| ECS Fargate | ₹4,457 | ₹10,901 | ₹17,327 | ₹33,427 | ₹65,487 |
| Kubernetes (EKS) | ₹5,172 | ₹7,946 | ₹10,701 | ₹18,667 | ₹33,417 |

**Month, always on, before GST**

| Architecture | 100 | 300 | 500 | 1,000 | 2,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Docker on VPS | ₹67,004 | ₹1,46,855 | ₹2,26,706 | ₹4,21,897 | ₹8,25,588 |
| Docker on EC2 | ₹1,42,932 | ₹2,27,010 | ₹3,10,549 | ₹5,52,144 | ₹9,99,501 |
| ECS Fargate | ₹1,35,415 | ₹3,31,133 | ₹5,26,310 | ₹10,15,334 | ₹19,89,218 |
| Kubernetes (EKS) | ₹1,57,174 | ₹2,41,253 | ₹3,24,791 | ₹5,66,386 | ₹10,13,743 |

**Month, typical use, before GST**

| Architecture | 100 | 300 | 500 | 1,000 | 2,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Docker on VPS | ₹67,004 | ₹1,46,855 | ₹2,26,706 | ₹4,21,897 | ₹8,25,588 |
| Docker on EC2 | ₹75,472 | ₹1,14,577 | ₹1,53,143 | ₹2,59,817 | ₹4,59,822 |
| ECS Fargate | ₹69,800 | ₹1,34,286 | ₹1,98,233 | ₹3,59,179 | ₹6,76,908 |
| Kubernetes (EKS) | ₹89,714 | ₹1,28,819 | ₹1,67,385 | ₹2,74,060 | ₹4,74,064 |

**Month, typical use, with 18% GST**

| Architecture | 100 | 300 | 500 | 1,000 | 2,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Docker on VPS | ₹79,065 | ₹1,73,289 | ₹2,67,513 | ₹4,97,839 | ₹9,74,194 |
| Docker on EC2 | ₹89,057 | ₹1,35,201 | ₹1,80,709 | ₹3,06,585 | ₹5,42,590 |
| ECS Fargate | ₹82,364 | ₹1,58,458 | ₹2,33,915 | ₹4,23,831 | ₹7,98,751 |
| Kubernetes (EKS) | ₹1,05,863 | ₹1,52,007 | ₹1,97,514 | ₹3,23,390 | ₹5,59,396 |

## College programme: 60 students

| Model | Labs at once | 30-day programme | Full month if never switched off | Per student |
| --- | ---: | ---: | ---: | ---: |
| Shared Docker labs (AWS) | 15 | ₹8,617 | ₹20,236 | ₹144 |
| Shared Docker labs (AWS) | 30 | ₹8,617 | ₹20,236 | ₹144 |
| Shared Docker labs (AWS) | 60 | ₹8,617 | ₹20,236 | ₹144 |
| Own Docker lab (AWS) | 15 | ₹8,617 | ₹20,236 | ₹144 |
| Own Docker lab (AWS) | 30 | ₹10,772 | ₹36,419 | ₹180 |
| Own Docker lab (AWS) | 60 | ₹12,928 | ₹52,602 | ₹215 |
| Own Docker lab (DigitalOcean Bangalore) | 15 | ₹5,915 | ₹21,994 | ₹99 |
| Own Docker lab (DigitalOcean Bangalore) | 30 | ₹6,740 | ₹31,632 | ₹112 |
| Own Docker lab (DigitalOcean Bangalore) | 60 | ₹9,216 | ₹60,547 | ₹154 |
| Own Linux VM (AWS) | 15 | ₹23,907 | ₹55,732 | ₹398 |
| Own Linux VM (AWS) | 30 | ₹27,788 | ₹1,03,634 | ₹463 |
| Own Linux VM (AWS) | 60 | ₹35,552 | ₹1,99,436 | ₹593 |

The 30-day programme means class time plus self-practice, before GST.

## 24-hour CTF: one event, before GST

| Participants | Shared labs | Own container | Own VM |
| ---: | ---: | ---: | ---: |
| 100 | ₹7,039 | ₹7,039 | ₹10,994 |
| 300 | ₹10,711 | ₹12,013 | ₹27,779 |
| 500 | ₹15,662 | ₹16,964 | ₹44,543 |
| 1,000 | ₹27,588 | ₹30,191 | ₹86,651 |
| 2,000 | ₹50,693 | ₹57,200 | ₹1,71,422 |

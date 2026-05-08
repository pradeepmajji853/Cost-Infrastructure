# LMS cost models, line by line

> Prices are suppliers' published prices and can change. Rupees use $1 = ₹92.42. Totals are **before GST** unless the table says otherwise. Server sizes and usage are our planning assumptions; change them in the spreadsheets.

The same tables with live formulas are in [lms-cost-model.xlsx](../../lms-cost-model.xlsx).

## Usage behind the numbers

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Active students: low / expected / high | 25 / 40 / 70 | 125 / 200 / 350 | 250 / 400 / 700 | 1,250 / 2,000 / 3,500 | 2,500 / 4,000 / 7,000 |
| TB delivered: low / expected / high | 0.2 / 0.5 / 1.9 | 0.8 / 2.7 / 9.4 | 1.7 / 5.4 / 18.9 | 8.4 / 27.0 / 94.5 | 16.9 / 54.0 / 189.0 |
| Watching at once in the busy hour | 2 / 6 / 20 | 9 / 28 / 96 | 18 / 55 / 192 | 86 / 274 / 959 | 172 / 548 / 1,918 |

Low is 25% active and 10 hours each. Expected is 40% and 20 hours. High is 70% and 40 hours. Busy hour is 5 times the average hour.

**Why registered students can grow without servers growing as fast:** people sign up once but study at different times. At 1,000 registered, about 55 watch at once. At 10,000, about 548. Both are light work for the app, because the CDN, not the app, sends the video.

## Totals

**Monthly, before GST**

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Budget VPS | ₹3,908 | ₹3,945 | ₹5,991 | ₹17,558 | ₹28,818 |
| Hybrid | ₹8,316 | ₹18,593 | ₹34,258 | ₹1,10,597 | ₹2,09,025 |
| AWS Mumbai | ₹10,468 | ₹10,815 | ₹15,516 | ₹64,688 | ₹2,03,481 |

**Monthly, with 18% GST**

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Budget VPS | ₹4,612 | ₹4,655 | ₹7,070 | ₹20,719 | ₹34,006 |
| Hybrid | ₹9,813 | ₹21,940 | ₹40,425 | ₹1,30,505 | ₹2,46,649 |
| AWS Mumbai | ₹12,353 | ₹12,762 | ₹18,308 | ₹76,331 | ₹2,40,107 |

**Annual, before GST**

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Budget VPS | ₹46,900 | ₹47,343 | ₹71,898 | ₹2,10,698 | ₹3,45,819 |
| Hybrid | ₹99,793 | ₹2,23,118 | ₹4,11,101 | ₹13,27,168 | ₹25,08,295 |
| AWS Mumbai | ₹1,42,256 | ₹1,46,415 | ₹2,02,823 | ₹7,92,887 | ₹24,58,405 |

**Annual, with 18% GST**

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Budget VPS | ₹55,342 | ₹55,865 | ₹84,839 | ₹2,48,624 | ₹4,08,067 |
| Hybrid | ₹1,17,756 | ₹2,63,280 | ₹4,85,099 | ₹15,66,058 | ₹29,59,789 |
| AWS Mumbai | ₹1,67,862 | ₹1,72,770 | ₹2,39,331 | ₹9,35,606 | ₹29,00,918 |

**Monthly per registered student, before GST**

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Budget VPS | ₹39.08 | ₹7.89 | ₹5.99 | ₹3.51 | ₹2.88 |
| Hybrid | ₹83.16 | ₹37.19 | ₹34.26 | ₹22.12 | ₹20.90 |
| AWS Mumbai | ₹104.68 | ₹21.63 | ₹15.52 | ₹12.94 | ₹20.35 |

**Monthly per active student, before GST**

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Budget VPS | ₹97.71 | ₹19.73 | ₹14.98 | ₹8.78 | ₹7.20 |
| Hybrid | ₹207.90 | ₹92.97 | ₹85.65 | ₹55.30 | ₹52.26 |
| AWS Mumbai | ₹261.71 | ₹54.07 | ₹38.79 | ₹32.34 | ₹50.87 |

**Low usage, monthly before GST**

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Budget VPS | ₹3,908 | ₹3,945 | ₹5,991 | ₹13,159 | ₹20,020 |
| Hybrid | ₹7,287 | ₹13,447 | ₹23,965 | ₹59,131 | ₹1,06,092 |
| AWS Mumbai | ₹10,468 | ₹10,815 | ₹15,516 | ₹47,590 | ₹87,956 |

**High usage, monthly before GST**

| Registered students | 100 | 500 | 1,000 | 5,000 | 10,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Budget VPS | ₹3,908 | ₹3,945 | ₹5,991 | ₹30,755 | ₹59,611 |
| Hybrid | ₹12,059 | ₹37,308 | ₹71,688 | ₹2,97,748 | ₹5,83,326 |
| AWS Mumbai | ₹10,468 | ₹10,815 | ₹32,613 | ₹2,54,149 | ₹3,92,942 |

## Effort, limits and main weakness

| | Budget VPS | Hybrid | AWS |
|---|---|---|---|
| Engineer hours a month, 100 to 10,000 students (our estimate) | 12, 16, 20, 40, 60 | 4, 6, 8, 14, 20 | 8, 10, 12, 24, 32 |
| First thing to break as you grow | Disk, then busy-hour video | Delivery bill | Delivery bill, then complexity |
| Comfortable limit | About 500 students with video on the server; about 5,000 with video elsewhere | 10,000 and beyond | 50,000 and beyond |
| Main limitation | One failure stops everything | Backend in Singapore, several bills | Needs AWS skill |

If an engineer hour costs ₹1,000 (our assumption, not a market survey), the VPS at 10,000 students uses ₹60,000 of time a month, twice its ₹28,818 server bill. The cheapest server bill is not always the cheapest choice.

## Which is most economical?

| Size | Cheapest bill | Our choice, and why |
|---|---|---|
| 100 | VPS + Bunny Volume, ₹3,074 | VPS + Bunny Standard, ₹4,322. The few hundred rupees buy a better network |
| 500 | All on VPS, ₹3,945 | VPS + Bunny, ₹4,109 to ₹10,348 |
| 1,000 | All on VPS, ₹5,991 | VPS + Bunny, ₹6,603 to ₹19,080 |
| 5,000 | All on VPS, ₹17,558 | VPS + Bunny Volume, ₹21,353, or Hybrid with R2, ₹36,302, for less maintenance |
| 10,000 | All on VPS, ₹28,818 | Hybrid with Volume or R2, ₹60,668 to ₹84,258. AWS at ₹2,03,481 if uptime or data location demands it |

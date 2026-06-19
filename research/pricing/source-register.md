# Source register

AWS prices for Mumbai came from AWS's public Price List API. The links go to the matching page for people.

## Price sources

| Source | Link |
| --- | --- |
| ECB reference rates via Frankfurter | [api.frankfurter.dev/v1/latest](https://api.frankfurter.dev/v1/latest?base=USD&symbols=INR,EUR) |
| Hostinger India VPS plans | [www.hostinger.com/in/vps-hosting](https://www.hostinger.com/in/vps-hosting) |
| Hostinger India domain prices | [www.hostinger.com/in/domain-name-search](https://www.hostinger.com/in/domain-name-search) |
| DigitalOcean Droplet prices | [www.digitalocean.com/pricing/droplets](https://www.digitalocean.com/pricing/droplets) |
| DigitalOcean Spaces prices | [docs.digitalocean.com/products/spaces/details/pricing/](https://docs.digitalocean.com/products/spaces/details/pricing/) |
| DigitalOcean bandwidth billing | [docs.digitalocean.com/platform/billing/bandwidth/](https://docs.digitalocean.com/platform/billing/bandwidth/) |
| Hetzner Cloud prices | [www.hetzner.com/cloud/](https://www.hetzner.com/cloud/) |
| Render prices | [render.com/pricing](https://render.com/pricing) |
| Vercel prices | [vercel.com/pricing](https://vercel.com/pricing) |
| Supabase prices | [supabase.com/pricing](https://supabase.com/pricing) |
| Cloudflare R2 prices | [developers.cloudflare.com/r2/pricing/](https://developers.cloudflare.com/r2/pricing/) |
| Bunny Stream prices | [bunny.net/docs/stream/pricing](https://bunny.net/docs/stream/pricing) |
| Bunny CDN prices | [bunny.net/pricing/cdn/](https://bunny.net/pricing/cdn/) |
| Resend email prices | [resend.com/pricing](https://resend.com/pricing) |
| Proxmox VE subscriptions | [www.proxmox.com/en/products/proxmox-virtual-environment/pricing](https://www.proxmox.com/en/products/proxmox-virtual-environment/pricing) |
| CloudFront flat-rate plans | [docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-p](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html) |
| CloudFront prices (cross-checked with AWS Price List API) | [aws.amazon.com/cloudfront/pricing/](https://aws.amazon.com/cloudfront/pricing/) |
| EC2 On-Demand (values read from AWS Price List API, AmazonEC2, ap-south-1) | [aws.amazon.com/ec2/pricing/on-demand/](https://aws.amazon.com/ec2/pricing/on-demand/) |
| EC2 Spot prices (moves all the time) | [aws.amazon.com/ec2/spot/pricing/](https://aws.amazon.com/ec2/spot/pricing/) |
| EBS prices (AWS Price List API) | [aws.amazon.com/ebs/pricing/](https://aws.amazon.com/ebs/pricing/) |
| NAT Gateway, public IPv4 (AWS Price List API) | [aws.amazon.com/vpc/pricing/](https://aws.amazon.com/vpc/pricing/) |
| Load balancer prices (AWS Price List API) | [aws.amazon.com/elasticloadbalancing/pricing/](https://aws.amazon.com/elasticloadbalancing/pricing/) |
| S3 prices (AWS Price List API) | [aws.amazon.com/s3/pricing/](https://aws.amazon.com/s3/pricing/) |
| MediaConvert prices (AWS Price List API) | [aws.amazon.com/mediaconvert/pricing/](https://aws.amazon.com/mediaconvert/pricing/) |
| RDS PostgreSQL prices (AWS Price List API) | [aws.amazon.com/rds/postgresql/pricing/](https://aws.amazon.com/rds/postgresql/pricing/) |
| Fargate prices (AWS Price List API) | [aws.amazon.com/fargate/pricing/](https://aws.amazon.com/fargate/pricing/) |
| EKS prices (AWS Price List API) | [aws.amazon.com/eks/pricing/](https://aws.amazon.com/eks/pricing/) |
| CloudWatch prices (AWS Price List API) | [aws.amazon.com/cloudwatch/pricing/](https://aws.amazon.com/cloudwatch/pricing/) |
| Cognito prices (AWS Price List API) | [aws.amazon.com/cognito/pricing/](https://aws.amazon.com/cognito/pricing/) |
| SES prices (AWS Price List API) | [aws.amazon.com/ses/pricing/](https://aws.amazon.com/ses/pricing/) |
| Secrets Manager prices (AWS Price List API) | [aws.amazon.com/secrets-manager/pricing/](https://aws.amazon.com/secrets-manager/pricing/) |
| Route 53 prices (AWS Price List API) | [aws.amazon.com/route53/pricing/](https://aws.amazon.com/route53/pricing/) |
| SQS prices (AWS Price List API) | [aws.amazon.com/sqs/pricing/](https://aws.amazon.com/sqs/pricing/) |
| Lambda prices (AWS Price List API) | [aws.amazon.com/lambda/pricing/](https://aws.amazon.com/lambda/pricing/) |
| ECR prices (AWS Price List API) | [aws.amazon.com/ecr/pricing/](https://aws.amazon.com/ecr/pricing/) |
| Amplify prices (AWS Price List API) | [aws.amazon.com/amplify/pricing/](https://aws.amazon.com/amplify/pricing/) |

## Evidence sources

| What we used it for | Link |
| --- | --- |
| Hostinger: speed falls to 10 Mbps above the traffic limit | [www.hostinger.com/support/8789965-what-happens-if-your-vps-bandwidth-r](https://www.hostinger.com/support/8789965-what-happens-if-your-vps-bandwidth-resource-limits-are-exceeded/) |
| Hostinger: temporary CPU limit after long heavy use | [www.hostinger.com/support/6899741-what-is-the-cpu-use-limit-for-vps-at](https://www.hostinger.com/support/6899741-what-is-the-cpu-use-limit-for-vps-at-hostinger/) |
| DigitalOcean: billing continues for switched-off servers; per-second billing | [docs.digitalocean.com/products/droplets/details/pricing/](https://docs.digitalocean.com/products/droplets/details/pricing/) |
| Cloudflare: rules for serving video through its CDN | [www.cloudflare.com/service-specific-terms-application-services/](https://www.cloudflare.com/service-specific-terms-application-services/) |
| AWS India: 18% GST, and how a GST number changes it | [aws.amazon.com/tax-help/india/](https://aws.amazon.com/tax-help/india/) |
| Apple: video pieces of about 6 seconds | [developer.apple.com/streaming/hls-authoring-specification-for-apple-de](https://developer.apple.com/streaming/hls-authoring-specification-for-apple-devices.html) |
| AWS: which EC2 machines can host VMs | [docs.aws.amazon.com/AWSEC2/latest/UserGuide/amazon-ec2-nested-virtuali](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/amazon-ec2-nested-virtualization.html) |
| AWS: two-minute Spot warning | [docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-interruptions.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-interruptions.html) |
| AWS: Spot interruption levels | [aws.amazon.com/ec2/spot/instance-advisor/](https://aws.amazon.com/ec2/spot/instance-advisor/) |
| AWS: metadata address and IMDSv2 | [docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metad](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html) |
| AWS: Fargate isolation, no privileged containers | [docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-security-c](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-security-considerations.html) |
| AWS: why to use several accounts | [docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/benefits-of-using-multiple-aws-accounts.html) |
| AWS: security testing policy | [aws.amazon.com/security/penetration-testing/](https://aws.amazon.com/security/penetration-testing/) |
| Docker: no limits by default | [docs.docker.com/engine/containers/resource_constraints/](https://docs.docker.com/engine/containers/resource_constraints/) |
| Docker: security overview | [docs.docker.com/engine/security/](https://docs.docker.com/engine/security/) |
| gVisor: sandbox for containers | [gvisor.dev/docs/](https://gvisor.dev/docs/) |
| Kubernetes: sharing a cluster safely | [kubernetes.io/docs/concepts/security/multi-tenancy/](https://kubernetes.io/docs/concepts/security/multi-tenancy/) |
| Kubernetes: pod security levels | [kubernetes.io/docs/concepts/security/pod-security-standards/](https://kubernetes.io/docs/concepts/security/pod-security-standards/) |
| Kubernetes: network rules | [kubernetes.io/docs/concepts/services-networking/network-policies/](https://kubernetes.io/docs/concepts/services-networking/network-policies/) |
| kCTF: open CTF platform | [google.github.io/kctf/](https://google.github.io/kctf/) |
| TryHackMe: private network and VPN | [help.tryhackme.com/en/articles/8991552-networks-explained-vpn-attackbo](https://help.tryhackme.com/en/articles/8991552-networks-explained-vpn-attackbox-and-security-tips) |
| TryHackMe: AttackBox | [help.tryhackme.com/en/articles/6721845-the-attackbox-explained](https://help.tryhackme.com/en/articles/6721845-the-attackbox-explained) |
| Hack The Box: browser machine | [help.hackthebox.com/en/articles/5185608-introduction-to-pwnbox](https://help.hackthebox.com/en/articles/5185608-introduction-to-pwnbox) |
| Hack The Box: own lab instances | [help.hackthebox.com/en/articles/5185338-how-to-play-machines-on-hack-t](https://help.hackthebox.com/en/articles/5185338-how-to-play-machines-on-hack-the-box) |
| Hack The Box: CTF machines and Docker instances | [help.hackthebox.com/en/articles/5200851-ctf-user-s-guide](https://help.hackthebox.com/en/articles/5200851-ctf-user-s-guide) |
| DownUnderCTF 2022 infrastructure report | [website-6o9.pages.dev/blog/2022/infra-writeup/](https://website-6o9.pages.dev/blog/2022/infra-writeup/) |
| MapleCTF 2022 infrastructure report | [maplebacon.org/2022/09/maplectf-infra/](https://maplebacon.org/2022/09/maplectf-infra/) |
| smileyCTF 2025 infrastructure report | [ctf.gg/blog/smileyctf-2025-infrastructure-postmortem](https://ctf.gg/blog/smileyctf-2025-infrastructure-postmortem) |

## Every price used

| Supplier | Service | Region | Per | Price | Note |
| --- | --- | --- | --- | ---: | --- |
| Hostinger | KVM 1: 1 vCPU, 4 GB RAM, 50 GB disk, 4 TB traffic (intro, 24-month term) | India | month | ₹599 | Pay Rs 14,376 upfront. Promotional price. |
| Hostinger | KVM 2: 2 vCPU, 8 GB, 100 GB, 8 TB (intro, 24-month term) | India | month | ₹779 | Pay Rs 18,696 upfront. Promotional price. |
| Hostinger | KVM 4: 4 vCPU, 16 GB, 200 GB, 16 TB (intro, 24-month term) | India | month | ₹1,099 | Pay Rs 26,376 upfront. Promotional price. |
| Hostinger | KVM 8: 8 vCPU, 32 GB, 400 GB, 32 TB (intro, 24-month term) | India | month | ₹2,199 | Pay Rs 52,776 upfront. Promotional price. |
| Hostinger | KVM 1 renewal price | India | month | ₹999 | Price after the first term |
| Hostinger | KVM 2 renewal price | India | month | ₹1,199 | Price after the first term |
| Hostinger | KVM 4 renewal price | India | month | ₹2,399 | Price after the first term |
| Hostinger | KVM 8 renewal price | India | month | ₹4,399 | Price after the first term |
| Hostinger | .com domain, regular yearly price | India | year | ₹1,499 | First-year offers are lower |
| DigitalOcean | Basic Droplet 2 vCPU, 4 GB, 80 GB, 4 TB traffic | Bangalore (BLR1) | month | $24 |  |
| DigitalOcean | Basic Droplet 4 vCPU, 8 GB, 160 GB, 5 TB traffic | Bangalore (BLR1) | month | $48 |  |
| DigitalOcean | Basic Droplet 8 vCPU, 16 GB, 320 GB, 6 TB traffic | Bangalore (BLR1) | month | $96 |  |
| DigitalOcean | Basic Droplet 8 vCPU, 16 GB, 320 GB | Bangalore (BLR1) | hour | $0.14286 | Billed per second, capped at the monthly price |
| DigitalOcean | Basic Droplet 4 vCPU, 8 GB, 160 GB | Bangalore (BLR1) | hour | $0.07143 | Billed per second, capped at the monthly price |
| DigitalOcean | Extra outbound transfer beyond the pooled allowance | Bangalore (BLR1) | GB | $0.01 | Charged per GiB |
| DigitalOcean | Spaces object storage subscription (250 GiB stored and 1,024 GiB delivered included) | Global | month | $5 |  |
| DigitalOcean | Spaces extra storage | Global | GB-month | $0.02 |  |
| Hetzner | CPX32: 4 vCPU, 8 GB, 160 GB, 2 TB traffic | Singapore | month | €49.49 | Excludes VAT. No India region. |
| Hetzner | CX43: 8 vCPU, 16 GB, 20 TB traffic | Germany/Finland | month | €16.49 | Cheap but far from India |
| Vercel | Pro plan, per developer seat (includes $20 usage credit) | Global | seat-month | $20 | The free Hobby plan is for non-commercial use |
| Render | Workspace: Pro | Singapore | month | $25 | Hobby workspace is $0 |
| Render | Web service 1 CPU, 2 GB | Singapore | month | $25 |  |
| Render | Web service 2 CPU, 4 GB | Singapore | month | $85 |  |
| Render | PostgreSQL 1 GB RAM | Singapore | month | $19 |  |
| Render | PostgreSQL 1 CPU, 2 GB | Singapore | month | $40 |  |
| Render | PostgreSQL 1 CPU, 4 GB | Singapore | month | $55 |  |
| Render | PostgreSQL 2 CPU, 8 GB | Singapore | month | $100 |  |
| Render | PostgreSQL storage | Singapore | GB-month | $0.3 |  |
| Supabase | Pro plan (100,000 monthly users, 8 GB database, 250 GB egress included) | Global | month | $25 |  |
| Cloudflare | R2 Standard storage, earlier price | Global | GB-month | $0.015 |  |
| Cloudflare | R2 Standard storage, announced new price (used here) | Global | GB-month | $0.0185 | Egress is free. |
| Cloudflare | R2 reads (Class B operations) | Global | million | $0.36 | 10 million a month free |
| Bunny | Stream storage, first region (Singapore) | Singapore | GB-month | $0.01 | Billed on every quality version created |
| Bunny | Stream delivery, Standard network, Asia and Oceania | Asia | GB | $0.03 | Standard encoding is free |
| Bunny | Stream delivery, Volume network (10 locations), first 500 TB | Global | GB | $0.005 | Fewer locations; test in India first |
| Resend | Pro plan, 50,000 emails a month | Global | month | $20 | Free plan: 3,000 a month, 100 a day |
| Proxmox | VE Basic support subscription, per CPU socket (the software itself is free) | Global | year | €370 |  |
| AWS | EC2 t4g.small (2 vCPU, 2 GB, ARM Linux) | Mumbai (ap-south-1) | hour | $0.0112 |  |
| AWS | EC2 t4g.medium (2 vCPU, 4 GB, ARM Linux) | Mumbai (ap-south-1) | hour | $0.0224 |  |
| AWS | EC2 t4g.large (2 vCPU, 8 GB, ARM Linux) | Mumbai (ap-south-1) | hour | $0.0448 |  |
| AWS | EC2 t3.small (2 vCPU, 2 GB, Linux) | Mumbai (ap-south-1) | hour | $0.0224 |  |
| AWS | EC2 t3.medium (2 vCPU, 4 GB, Linux) | Mumbai (ap-south-1) | hour | $0.0448 |  |
| AWS | EC2 t3.large (2 vCPU, 8 GB, Windows licence included) | Mumbai (ap-south-1) | hour | $0.1172 |  |
| AWS | EC2 m6a.large (2 vCPU, 8 GB, Linux) | Mumbai (ap-south-1) | hour | $0.05555 |  |
| AWS | EC2 m6a.xlarge (4 vCPU, 16 GB, Linux) | Mumbai (ap-south-1) | hour | $0.1111 |  |
| AWS | EC2 m6a.2xlarge (8 vCPU, 32 GB, Linux) | Mumbai (ap-south-1) | hour | $0.2222 |  |
| AWS | EC2 m6a.4xlarge (16 vCPU, 64 GB, Linux) | Mumbai (ap-south-1) | hour | $0.4444 |  |
| AWS | EC2 m6a.4xlarge Spot (snapshot price) | Mumbai (ap-south-1) | hour | $0.2059 | Changes constantly; AWS can take the machine back with two minutes of warning |
| AWS | EC2 t3.medium Spot (snapshot price) | Mumbai (ap-south-1) | hour | $0.0177 | Changes constantly |
| AWS | EC2 m8i.4xlarge (16 vCPU, 64 GB; can run VMs inside it) | Mumbai (ap-south-1) | hour | $0.8908 | Supports nested virtualization |
| AWS | EBS gp3 disk | Mumbai (ap-south-1) | GB-month | $0.0912 | Charged even when the machine is stopped |
| AWS | EBS snapshot | Mumbai (ap-south-1) | GB-month | $0.05 |  |
| AWS | NAT Gateway, hourly charge | Mumbai (ap-south-1) | hour | $0.056 | Charged while it exists, used or not |
| AWS | NAT Gateway, data processed | Mumbai (ap-south-1) | GB | $0.056 |  |
| AWS | Public IPv4 address | Mumbai (ap-south-1) | hour | $0.005 | Charged whether in use or idle |
| AWS | Application Load Balancer, hourly charge | Mumbai (ap-south-1) | hour | $0.0239 |  |
| AWS | Application Load Balancer capacity unit (LCU) | Mumbai (ap-south-1) | hour | $0.008 |  |
| AWS | Data transfer out to the internet, first 10 TB | Mumbai (ap-south-1) | GB | $0.1093 | First 100 GB a month across AWS is free; ignored here to stay cautious |
| AWS | Data transfer out to the internet, next 40 TB | Mumbai (ap-south-1) | GB | $0.085 |  |
| AWS | CloudFront pay-as-you-go, India, first 10 TB | India | GB | $0.109 |  |
| AWS | CloudFront pay-as-you-go, India, next 40 TB | India | GB | $0.085 |  |
| AWS | CloudFront pay-as-you-go, India, next 100 TB | India | GB | $0.082 |  |
| AWS | CloudFront pay-as-you-go, India, next 350 TB | India | GB | $0.08 |  |
| AWS | CloudFront HTTPS requests, India | India | million | $1.2 | Listed as $0.0120 per 10,000 |
| AWS | CloudFront flat-rate Pro (10M requests, 50 TB) | Global | month | $15 | No uptime SLA on this tier |
| AWS | CloudFront flat-rate Business (125M requests, 50 TB) | Global | month | $200 |  |
| AWS | CloudFront flat-rate Premium (500M requests, 50 TB) | Global | month | $1,000 |  |
| AWS | CloudFront flat-rate Premium (75 TB) | Global | month | $1,450 |  |
| AWS | CloudFront flat-rate Premium (125 TB) | Global | month | $2,250 |  |
| AWS | CloudFront flat-rate Premium (200 TB) | Global | month | $3,500 |  |
| AWS | CloudFront flat-rate Premium (350 TB) | Global | month | $6,000 |  |
| AWS | S3 Standard storage | Mumbai (ap-south-1) | GB-month | $0.025 |  |
| AWS | S3 Glacier Instant Retrieval storage | Mumbai (ap-south-1) | GB-month | $0.005 | For originals that are rarely opened |
| AWS | MediaConvert Basic, HD output up to 30 fps | Mumbai (ap-south-1) | minute | $0.015 | Per minute of finished video, per quality |
| AWS | MediaConvert Basic, SD output up to 30 fps | Mumbai (ap-south-1) | minute | $0.0075 | Per minute of finished video, per quality |
| AWS | RDS PostgreSQL db.t4g.small (2 vCPU, 2 GB), one zone | Mumbai (ap-south-1) | hour | $0.042 |  |
| AWS | RDS PostgreSQL db.t4g.medium (2 vCPU, 4 GB), one zone | Mumbai (ap-south-1) | hour | $0.084 |  |
| AWS | RDS PostgreSQL db.t4g.large (2 vCPU, 8 GB), two zones | Mumbai (ap-south-1) | hour | $0.334 | Multi-AZ: a standby copy is ready to take over |
| AWS | RDS PostgreSQL db.m7g.large (2 vCPU, 8 GB), two zones | Mumbai (ap-south-1) | hour | $0.479 | Multi-AZ |
| AWS | RDS PostgreSQL db.m7g.xlarge (4 vCPU, 16 GB), two zones | Mumbai (ap-south-1) | hour | $0.958 | Multi-AZ |
| AWS | RDS gp3 storage, one zone | Mumbai (ap-south-1) | GB-month | $0.131 |  |
| AWS | RDS gp3 storage, two zones | Mumbai (ap-south-1) | GB-month | $0.262 |  |
| AWS | RDS backup storage beyond the free allocation | Mumbai (ap-south-1) | GB-month | $0.095 |  |
| AWS | Fargate, Linux x86, per vCPU | Mumbai (ap-south-1) | vCPU-hour | $0.04256 | Per second, one-minute minimum |
| AWS | Fargate, Linux x86, per GB of memory | Mumbai (ap-south-1) | GB-hour | $0.004655 |  |
| AWS | Fargate, Linux ARM, per vCPU | Mumbai (ap-south-1) | vCPU-hour | $0.02383 |  |
| AWS | Fargate, Linux ARM, per GB of memory | Mumbai (ap-south-1) | GB-hour | $0.00261 |  |
| AWS | EKS cluster control plane | Mumbai (ap-south-1) | hour | $0.1 | $0.50 an hour once the version is in extended support |
| AWS | CloudWatch Logs, data collected | Mumbai (ap-south-1) | GB | $0.67 |  |
| AWS | CloudWatch alarm | Mumbai (ap-south-1) | alarm-month | $0.1 |  |
| AWS | Cognito Essentials, per monthly user beyond 10,000 free | Mumbai (ap-south-1) | user | $0.015 |  |
| AWS | SES email | Mumbai (ap-south-1) | 1,000 emails | $0.1 |  |
| AWS | Secrets Manager, per secret | Mumbai (ap-south-1) | secret-month | $0.4 |  |
| AWS | Route 53 hosted zone | Global | zone-month | $0.5 | Included in CloudFront flat-rate plans |
| AWS | SQS requests (first million free) | Mumbai (ap-south-1) | million | $0.4 |  |
| AWS | ECR private image storage | Mumbai (ap-south-1) | GB-month | $0.1 |  |

## What we could not verify

| Item | What we did |
|---|---|
| Speed of Bunny Volume and Cloudflare R2 on Indian mobile networks | Not tested. Run a one-week trial |
| Whether AWS accepts a video-heavy LMS on the $15 or $200 CloudFront plan over time | The document allows it on paper. Ask AWS |
| Whether Hostinger allows deliberately vulnerable labs | No written confirmation found. Ask support |
| How GST applies to each foreign supplier | We added 18% to everything. Ask your accountant about reverse charge and input credit |
| How many labs fit on a server | Planning estimate. Measure your labs |
| Spot prices | A snapshot. They change through the day |
| Payment gateway fees | Not priced, because they depend on sales |
| Private infrastructure of TryHackMe and Hack The Box | Not public. We use only their help pages |

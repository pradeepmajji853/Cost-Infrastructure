# Keeping labs safely locked in

This page is about safe building design. It contains no attack instructions.

![Security architecture](diagrams/11-security-architecture.png)

[Open as SVG](diagrams/11-security-architecture.svg) · [Edit the Mermaid source](diagrams/11-security-architecture.mmd)

## Why every student on one open network is a bad idea

Imagine an exam where all students share one desk, one notebook and one key to the staff room.

- **Example 1.** Ravi changes the shared practice machine. Everyone else's lab breaks, or they see Ravi's answers.
- **Example 2.** A student scans "the network" as the lesson asks. On an open network, that includes other students' laptops, your database, and strangers on the internet. Now a lesson has become an incident.

## Protect six things

| Protect | How |
|---|---|
| Other participants | One private network per student or team. No path between them |
| Website and database | Different network, better a different cloud account. Labs cannot open a connection to them |
| Internal systems | No shared passwords, no VPN from labs to the office |
| Cloud metadata address (169.254.169.254) | A special address where cloud servers read their own details and sometimes access keys. Block it from every lab. Require IMDSv2 on servers. Give lab servers almost no permissions |
| The lab server itself | Sandbox, no administrator rights, no Docker control socket, frequent updates, weekly rebuild |
| Unrelated public addresses | Block outgoing traffic by default. Allow only listed targets |

## The controls, in plain words

| Control | What to do |
|---|---|
| Network isolation | Labs live in separate networks with default deny |
| Container isolation | Non-admin user, read-only system, no extra powers, gVisor or a similar sandbox |
| VM isolation | Use a VM when a student needs full administrator rights or Windows |
| Private networks | No lab has a public address. Entry only through the gateway |
| Egress restrictions | **Egress** is traffic going out. **Ingress** is traffic coming in. Example 1: a student downloading a tool is egress. Example 2: a student opening the lab page is ingress. Block egress; filter ingress |
| Firewall rules | Start with "nothing allowed". Add only what a lab needs |
| Resource quotas | Limits for CPU, memory, disk, processes, network speed, and labs per student |
| Abuse monitoring | Alert on full CPU for a long time, large outgoing traffic, many connection attempts |
| Automatic destruction | Every lab has an end time. A second cleaner, running separately, deletes anything the first one missed |
| Account separation | Website, labs and events in different cloud accounts. A mistake or huge bill in one does not touch the others |
| Secrets management | No real password in any lab image. Use made-up ones that work nowhere else |

## Good practice for universities

- Show rules of use before the first lab. Say clearly that skills may be used only inside the labs.
- Keep logs of who opened which lab and when. Decide how long to keep them.
- One university must never see another university's users, results or labs.
- AWS lets customers test their own resources within its [penetration testing policy](https://aws.amazon.com/security/penetration-testing/). Flooding tests are not allowed under it, and command-and-control exercises need approval first. Check your VPS company's rules too. **We did not find written confirmation that Hostinger allows deliberately vulnerable labs, so ask first.**

## Check before every launch

- [ ] From inside a lab, the website database cannot be reached
- [ ] From inside a lab, the metadata address cannot be reached
- [ ] From inside a lab, another student's lab cannot be reached
- [ ] From inside a lab, the internet cannot be reached unless the lab needs it
- [ ] A lab using too much memory stops without hurting its neighbour
- [ ] A lab past its end time disappears without a person acting
- [ ] The spending alarm works
- [ ] Someone has the "delete all labs" button and has tried it

## Sources

[Docker security](https://docs.docker.com/engine/security/) · [Docker limits](https://docs.docker.com/engine/containers/resource_constraints/) · [gVisor](https://gvisor.dev/docs/) · [Kubernetes multi-tenancy](https://kubernetes.io/docs/concepts/security/multi-tenancy/) · [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) · [Network policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/) · [EC2 metadata service](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html) · [Fargate security](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-security-considerations.html) · [Multiple AWS accounts](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/benefits-of-using-multiple-aws-accounts.html)

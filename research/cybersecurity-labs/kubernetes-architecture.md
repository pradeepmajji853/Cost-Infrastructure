# Option C: Kubernetes labs

> Prices are suppliers' published prices and can change. Rupees use $1 = ₹92.42. Totals are **before GST** unless the table says otherwise. Server sizes and usage are our planning assumptions; change them in the spreadsheets.

![Kubernetes labs](diagrams/06-kubernetes-labs.png)

[Open as SVG](diagrams/06-kubernetes-labs.svg) · [Edit the Mermaid source](diagrams/06-kubernetes-labs.mmd)

## 1. Simple overview

**Orchestration** means having a conductor for many musicians. Kubernetes is that conductor for containers. You say "keep this lab running with these limits", and it chooses a server, starts the lab and replaces it if it fails.

- **Example 1.** A server dies during class. Kubernetes starts its labs on another server.
- **Example 2.** 200 students arrive at once. The autoscaler adds servers, then removes them later.

## 2. What it is used for

Platforms with hundreds of labs that start and stop all day, run by people who already know Kubernetes.

## 3. How the parts talk to each other

1. The backend asks the lab controller for a lab.
2. The controller asks the Kubernetes **control plane**.
3. Kubernetes creates a private space (**namespace**) with limits and blocked networking, and starts the containers on a lab-only server.
4. **Ingress**, the front door for incoming traffic, connects the student after the login check.
5. A cleaner deletes spaces whose time has ended.

## 4. Every service in this design

| Choice | In plain words | Who looks after servers? | Good for labs? |
| --- | --- | --- | --- |
| EKS | Kubernetes run by AWS. You still choose and update the lab servers | You, mostly | Yes, at large size |
| ECS on EC2 | A simpler AWS manager for containers | You | Yes, good middle step |
| ECS Fargate | AWS runs each container group in its own isolated space. No servers to see | AWS | Good for short labs. It does not allow privileged containers, so some network labs will not work |
| Docker + your controller | Your own small program | You | **Best first step** |

Two terms: **stateless** means a program keeps nothing important in itself, so any copy can be replaced. **Ephemeral** means made to be thrown away, like a paper cup. Labs should be ephemeral. Example 1: a lab container is deleted after class, but the score is safe in the database. Example 2: a backend copy crashes and students notice nothing, because their logins are stored elsewhere.

## 5. Infrastructure requirements

- A cluster control plane (paid, always on)
- At least 2 system servers, plus lab servers
- A network plug-in that really enforces NetworkPolicy. Without one, the rules exist but do nothing
- At least one person who can repair it at night

## 6. Cost breakdown

The EKS control plane costs ₹6,747 a month before any lab runs. It costs five times more if the version becomes too old. With two system servers, the fixed extra over plain Docker is about ₹14,242 a month.

| Month, typical use, before GST | 100 | 300 | 500 | 1,000 | 2,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Docker on EC2 | ₹75,472 | ₹1,14,577 | ₹1,53,143 | ₹2,59,817 | ₹4,59,822 |
| ECS Fargate | ₹69,800 | ₹1,34,286 | ₹1,98,233 | ₹3,59,179 | ₹6,76,908 |
| Kubernetes (EKS) | ₹89,714 | ₹1,28,819 | ₹1,67,385 | ₹2,74,060 | ₹4,74,064 |

Kubernetes does not make the labs cheaper. It makes hundreds of them easier to manage. Fargate costs more for long labs, and can cost less for short ones because you pay per second.

## 7. How it grows

Add lab servers automatically, split the platform into two or more equal clusters, and mix On-Demand with Spot servers.

## 8. Security

- A namespace alone is **not** a strong wall. Kubernetes documentation recommends sandboxing when running untrusted code
- Use the Restricted Pod Security Standard and default-deny network rules
- Put labs on their own servers, never beside the website
- Do not give lab containers a Kubernetes access token
- Consider a separate cluster per big event

## 9. Advantages

- Heals itself
- Grows and shrinks automatically
- One standard way to describe every lab
- Large community and many tools

## 10. Disadvantages

- Hard to learn and easy to configure wrongly
- Fixed cost before the first student
- Regular version upgrades
- Takes time away from building lessons

## 11. When to use it

You regularly have more than about 500 labs open at once, or hundreds starting every hour, and you have an experienced person.

## 12. When not to use it

- For 60 students, one CTF or a first product
- Because it looks professional. A 300-person event needs only about 3 servers

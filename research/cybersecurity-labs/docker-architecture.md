# Option A: Docker labs

> Prices are suppliers' published prices and can change. Rupees use $1 = ₹92.42. Totals are **before GST** unless the table says otherwise. Server sizes and usage are our planning assumptions; change them in the spreadsheets.

![Docker labs](diagrams/04-docker-labs.png)

[Open as SVG](diagrams/04-docker-labs.svg) · [Edit the Mermaid source](diagrams/04-docker-labs.mmd)

## 1. Simple overview

A **container** is a sealed lunch box for a program. It holds the program and everything it needs. Many boxes can sit on one table (the server) without mixing.

A container shares the core of the server's operating system. This makes it light and fast. It also makes its walls thinner than those of a virtual machine.

## 2. What it is used for

Linux practice, vulnerable web apps, tools, short CTF challenges. It is the right first choice for most labs.

## 3. How the parts talk to each other

1. The student clicks **Start lab**. The backend checks permission and the daily limit.
2. The **lab controller** picks a lab server with free space and starts a fresh container from a saved **image**.
3. It creates a small private network that only this student's containers can use.
4. The database stores the owner and the end time.
5. The **gateway** shows the terminal or web page in the browser after checking the login.
6. **Reset** deletes the container and starts a clean one. **End**, or the time limit, deletes everything.

## 4. Every service in this design

| Part | In plain words |
| --- | --- |
| Docker image | The recipe and ingredients of a lab, saved once and copied many times |
| Docker container | One running copy for one student |
| Docker Compose | One file that starts several containers together, such as an app and its database. Good for one server |
| Container registry | The store room for images. Keep it private and scan images |
| Docker networking | Gives each student a private small network |
| Reverse proxy | A receptionist. Sends student 1 to lab 1 and nobody else |
| Persistent storage | Space that survives when a container is deleted. Keep it small: save the answers, not the container |
| Orchestration | The manager that decides which server runs which container and replaces broken ones. A small script is enough at first |
| Lab controller | Your own program that starts, resets and ends labs |
| Sandbox (gVisor) | An extra wall between a container and the server |

## 5. Infrastructure requirements

| Planning size | Small web or terminal lab | Fuller training lab |
|---|---|---|
| Memory | 0.5 GB | 1 GB |
| CPU set aside | 0.125 vCPU, limit 0.5 | 0.25 vCPU, limit 1 |
| Fit on 16 GB server | About 22 | About 11 |
| Fit on 32 GB server | About 44 | About 22 |
| Fit on 64 GB server | About 89 | About 44 |

We keep 2 to 8 GB for the system and fill only 80%. These are assumptions. Measure your own labs.

**Docker sets no memory or CPU limit unless you ask** ([Docker documentation](https://docs.docker.com/engine/containers/resource_constraints/)). One forgotten limit lets one student slow down a whole server.

## 6. Cost breakdown

**One container for one hour** on a full m6a.4xlarge costs about ₹0.46: ₹41.07 an hour divided by 89 labs. The expensive part is not the lab. It is the empty server.

| Learners at once | 100 | 300 | 500 | 1,000 | 2,000 |
| --- | ---: | ---: | ---: | ---: | ---: |
| DigitalOcean VPS, month, left on | ₹67,004 | ₹1,46,855 | ₹2,26,706 | ₹4,21,897 | ₹8,25,588 |
| AWS EC2, month, typical use | ₹75,472 | ₹1,14,577 | ₹1,53,143 | ₹2,59,817 | ₹4,59,822 |
| AWS EC2, month, always on | ₹1,42,932 | ₹2,27,010 | ₹3,10,549 | ₹5,52,144 | ₹9,99,501 |

**Rule of thumb:** a VPS is cheapest if labs are busy most of the day. Cloud servers that shrink are cheaper from about 300 learners if labs are quiet at night.

## 7. How it grows

1. One lab server, with the controller as a small script.
2. Several lab servers. The controller chooses the emptiest.
3. Add servers automatically before class or when 70% full.
4. Move to ECS or Kubernetes when managing servers takes more time than building labs.

## 8. Security

- No administrator rights inside or outside (no `--privileged`)
- Never give a lab access to the Docker control socket
- CPU, memory, process and time limits on every lab
- One private network per student, no internet by default
- Add gVisor for labs where students may try to break out
- Keep the lab server disposable: rebuild it weekly

Details are in [security-isolation.md](security-isolation.md).

## 9. Advantages

- Starts in seconds
- Lowest cost per student
- Same lab on a laptop and in the cloud
- Reset is simply delete and recreate

## 10. Disadvantages

- Thinner walls than a virtual machine
- No real Windows desktop or Active Directory
- Some network and kernel labs need rights you should not give
- You must build the controller, gateway and cleaner

## 11. When to use it

Nearly always for Linux and web labs, from the first 20 students to several thousand.

## 12. When not to use it

- Windows or Active Directory labs
- Labs that need kernel changes
- Labs with real malware. Those need separate VMs and expert review

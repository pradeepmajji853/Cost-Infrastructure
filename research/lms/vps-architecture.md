# Option 1: LMS on one VPS

> Prices are suppliers' published prices and can change. Rupees use $1 = ₹92.42. Totals are **before GST** unless the table says otherwise. Server sizes and usage are our planning assumptions; change them in the spreadsheets.

![LMS on one VPS](diagrams/01-vps-lms.png)

[Open as SVG](diagrams/01-vps-lms.svg) · [Edit the Mermaid source](diagrams/01-vps-lms.mmd)

## 1. Simple overview

A **VPS** is a rented computer that is always on. You get a fixed share of a bigger machine for a fixed monthly price. Here, that one computer runs the website, the backend, the database and the video files.

It is like running a shop from one room: the counter, the stock and the accounts are all in the same place. Cheap and easy to understand, until the room is full or the door jams.

## 2. What it is used for

A first LMS, a pilot with one college, or an internal training site of up to about 500 registered students.

## 3. How the parts talk to each other

1. The student opens the site. **Nginx** receives the visit and passes it to the website or the backend.
2. The **backend** checks the login and reads courses from **PostgreSQL**.
3. When a teacher uploads a video, **FFmpeg** makes smaller versions and saves them on the disk.
4. When a student presses play, Nginx sends the video pieces from the same disk. If you add a CDN, the CDN sends them instead.
5. Every night, the database is copied to a different company.

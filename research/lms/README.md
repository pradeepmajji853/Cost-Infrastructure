# Learning platform (LMS): start here

> Prices are suppliers' published prices and can change. Rupees use $1 = ₹92.42. Totals are **before GST** unless the table says otherwise. Server sizes and usage are our planning assumptions; change them in the spreadsheets.

## What an LMS has to do

| Feature | What sits behind it |
|---|---|
| Sign-up and login | A login library inside your app, or a ready-made login service such as Cognito or Supabase Auth |
| Admin dashboard, courses, modules, assignments, quizzes, certificates | Your **backend** (the program that makes decisions) and your **database** (the organised record of everything) |
| Video lessons | Storage, encoding and a delivery network. This is the only heavy part |
| Student progress | One small database update every 30 seconds while a student watches |
| Payments | A payment gateway. It takes a percentage of each sale, so it is a sales cost and is **not** in our tables |
| Access control | The backend checks "has this student paid or been enrolled?" before giving a video link |
| Analytics | Counting what is already in the database |
| Notifications | An email service |

## What happens to one video, from upload to "continue watching"

| Step | What happens | VPS version | AWS version | Bunny version |
|---|---|---|---|---|
| 1. Upload | The teacher sends a 2 GB file | Nginx and backend | Direct to S3 | Direct to Bunny Stream |
| 2. Keep the original | So it can be converted again later | Copied to Cloudflare R2 | S3, cheap tier | Cloudflare R2 |
| 3. Encode | Make 720p, 480p and 360p versions, cut into 6-second pieces | FFmpeg | MediaConvert | Bunny Stream, free standard encoding |
| 4. Open the lesson | Backend checks the student and returns a link that expires soon | Backend | Backend | Backend |
| 5. Deliver | Nearby servers send the small pieces | The VPS itself | CloudFront | Bunny network |
| 6. Save progress | The player reports "student is at 12:30" | PostgreSQL | RDS | Your database |
| 7. Resume | Next visit, the player starts at 12:30 | PostgreSQL | RDS | Your database |

Amazon S3 is where the video files are kept. CloudFront delivers them quickly. MediaConvert creates different qualities so students with slower internet can still watch.

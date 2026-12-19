# Patient’s Appointment & Record Management System (Vercel + PostgreSQL)

## What is inside
- `public/index.html` – the website (served by Vercel as static files)
- `api/index.js` + `app.js` – the API (runs as a Vercel serverless function)
- `db.js` – database layer (online PostgreSQL through `DATABASE_URL`)
- `server.js` – only for running on your laptop (`npm install`, `npm start`)
- `vercel.json` – tells Vercel where the website and the API are

## Accounts
There are no demo logins. The first account is the Owner, created from environment variables:
`OWNER_CNIC`, `OWNER_PASSWORD`, `OWNER_NAME`.
Then: Owner adds hospitals and one admin per hospital -> admin adds doctors and lab accounts -> patients register themselves and can log in at once (no approval).
Doctors, admins, owner and lab staff can also log in as "Patient" with the same ID card and password.

If an older version created demo accounts (owner123, admin123 ...), they are deleted automatically on the next start as soon as OWNER_CNIC and OWNER_PASSWORD are set.
Demo hospitals created by the old version stay: delete them in Owner -> Hospitals.

## Emails and accounts
- Every account needs an email address (used only to reset a forgotten password). Patients give it when they register; admins must enter it when they create doctors, lab accounts and hospital admins.
- An older account without an email is asked for one right after login (Account page) before it can use the system.
- There is no approval step anywhere: patients register and log in at once, and an admin created by the Owner can log in at once and set up his own hospital (doctors, lab accounts).
- If an ID card was already registered as a patient and the Owner makes it an admin (or an admin makes it a doctor/lab), the person keeps the password they already had and can still log in as Patient.

## Appointment slip
After booking, the patient gets a slip (PDF, A4) with the PARMS logo as a light watermark: project name, hospital, doctor and department, patient details, appointment date and time, token number, booking time, cancellation deadline and instructions.
It can be downloaded or printed right after booking and again any time from **My visits**. Files: `slip.js` (layout, built with pdf-lib), `slip-assets.js` (logo for the PDF), `public/logo.png` and `public/logo-mark.png` (login page, sidebar, browser tab icon).
Text in other scripts (for example Urdu letters) cannot be drawn by the standard PDF fonts and shows as "?" on the slip.

## Rules
- A patient can hold one active appointment at a time (Waiting or In room).
- A patient can cancel only until 2 hours before the appointment time. An appointment booked inside the last 2 hours cannot be cancelled. Times that have already passed cannot be booked.

## Forgotten password (OTP by email)
- Login page -> "Forgot password?" -> ID card number -> 6-digit code by email (valid 10 minutes, 5 tries, one request per minute) -> new password.
- Everybody can add or change their email under **Account**, which also has **Change password**.
- Patients give an email when they register. Admins can add an email when they create doctors, lab accounts and admins. Older accounts without an email: log in, open Account, add one.
- Set these variables so emails can be sent: `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM` (see `.env.example`; Gmail needs 2-Step Verification and an App password). Without them, online reset says email is not set up; on a laptop the code is printed in the console instead.

## Laptop
`npm install` then `npm start` -> http://localhost:3000. Without DATABASE_URL a local database folder (`data/pglite`) is used.
If OWNER_CNIC / OWNER_PASSWORD are not set, a local owner (ID 10000-0000000-1) is created and its random password is printed once in the console.

## Vercel
1. GitHub: upload these files (not node_modules, not data).
2. vercel.com -> Add New -> Project -> import the repo -> Application Preset "Other" -> Deploy.
3. Storage -> Create Database -> Neon -> connect it to the project (adds DATABASE_URL).
4. Settings -> Environment Variables -> add OWNER_CNIC, OWNER_PASSWORD, OWNER_NAME. Delete the old SEED_DEMO variable.
5. Deployments -> Redeploy.

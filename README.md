# Certificate Verification Portal

Responsive certificate creation and verification starter project.

## Stack
- HTML, CSS and browser JavaScript (ES modules)
- Supabase database
- QRCode.js for QR creation
- jsPDF for client-side PDF downloads

## Folder structure
```text
certificate-verification/
├── index.html
├── src/
│   ├── main.js
│   ├── styles.css
│   ├── config.js
│   ├── supabase.js
│   ├── certificate.js
│   ├── verification.js
│   └── assets/
│       ├── badge.svg
│       ├── icon.svg
│       ├── user.svg
│       ├── download.svg
│       ├── copy.svg
│       └── certificate-template.pdf
├── supabase-schema.sql
└── README.md
```

## Setup
1. Create a Supabase project.
2. Open Supabase Dashboard > SQL Editor and run `supabase-schema.sql`.
3. Open `src/config.js` and replace `SUPABASE_URL` and `SUPABASE_ANON_KEY` with the Project URL and anon/public key from Supabase > Project Settings > API.
4. Do not use the `service_role` key in frontend code.
5. Serve this folder using a local web server. For example, in VS Code install Live Server, right-click `index.html`, and choose **Open with Live Server**. ES modules and browser APIs should not be tested by opening the file as `file://`.
6. Deploy the folder to a static host such as Netlify, Vercel or Cloudflare Pages. Set the deployed domain as the production URL.

## How it works
- The first screen collects student name, student ID, course, issue date and issuer.
- The browser generates a unique certificate ID and UUID verification token.
- The record is inserted into Supabase.
- The certificate screen builds a unique URL containing the verification token.
- The QR code encodes that URL.
- Opening the URL calls the `verify_certificate` Supabase RPC and displays the public verification record.
- PDF is generated in the browser with jsPDF. Social buttons open the LinkedIn, Facebook and X share dialogs.

## Important production security notes
This is a functional starter, not a secure public credential-issuance service. The demo allows anonymous record creation, so anyone who can access the form can submit a record. Do not use it as an official credential issuer until you:
- Require issuer/admin authentication.
- Move certificate creation to a trusted server or Supabase Edge Function.
- Verify the issuer's permission and student/course completion before issuing.
- Add rate limiting, audit logs, revocation/status support and abuse monitoring.
- Consider a signed PDF or server-side PDF storage if the PDF itself must be tamper-evident.

The public verification RPC returns only the fields needed for verification. Direct table reads are not granted to anonymous users.

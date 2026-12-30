# Hood Boss KEC Recruiting Hub

**Live:** https://hood-boss-kec-recruiting-hub.netlify.app/

The live site is team-gated — you will be asked to log in before it opens. That gate is intentional; it is not a public link to hand to candidates without the team login.

A mobile\-first recruiting and role\-explainer microsite for a commercial **Kitchen Exhaust Cleaning &#40;KEC&#41;** operation\.

This project is designed for real\-world, fast recruiting conversations — including situations where you meet a promising candidate unexpectedly and need to explain the job clearly from your phone in under a minute\.

## What it does

- Presents a **30\-second recruiting pitch**
- Explains what commercial KEC work actually is
- Shows the overnight field\-service workflow
- Explains the manager’s role in hiring, training, QA, discipline and termination
- Explains the technician growth path
- Shows how work is documented and verified
- Includes the operational model:
  - FieldPulse
  - mytechpix
  - QA review
  - crew performance
  - training and coaching
- Includes a local candidate\-interest form
- Saves candidate entries in `localStorage` on this device only (no backend — nothing is sent to a server)
- Works as a static site on GitHub Pages, Netlify or any basic web host

## Why this exists

KEC can be hard to explain quickly because the job is much more than pressure washing\.

A modern KEC operation combines:

**Schedule → Execute → Document → Verify → Score → Coach → Correct → Improve**

Technicians perform the physical work\. Management handles crew assignments, quality, evidence, productivity, training, customer risk and personnel decisions\.

The purpose of this site is to make that entire system understandable in minutes without overwhelming a candidate\.

## Tech stack

- HTML5
- CSS3
- Vanilla JavaScript
- No build step
- No dependencies
- No framework

## Run locally

Just open `index.html` in a browser\.

For a local server:

```bash
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080
```

## GitHub Pages

1. Create a new GitHub repository\.
2. Upload the files from this project\.
3. Go to **Settings → Pages**\.
4. Under **Build and deployment**, choose **Deploy from a branch**\.
5. Select the `main` branch and `/root`\.
6. Save\.

GitHub will publish the recruiting site automatically\.

## Netlify

Drag the project folder into Netlify Drop or connect the GitHub repository\.

No build command is required\.

Publish directory:

```text
.
```

## Current candidate form behavior

The candidate form is intentionally backend\-free in this version\.

Entries are stored locally in the browser under:

```text
kecCandidates
```

This lets the static site work immediately without infrastructure\.

A production version can connect the form to:

- Supabase
- Firebase
- Netlify Forms
- Formspree
- Airtable
- Google Sheets
- A custom API
- The existing Team Lead / Hood Boss operations system

## Recommended next production upgrades

- QR code recruiting mode
- Real applicant database
- Admin login
- Candidate pipeline
- Interview scorecard
- Hire / reject / hold status
- Technician onboarding workflow
- Training readiness status
- Team Lead progression tracking
- SMS/email follow\-up
- Resume/photo upload
- Analytics
- Multi\-location support
- PWA / offline install

## Repository structure

```text
Ready4work/
├── index.html          (the recruiting hub page)
├── index 2.html        (legacy copy the page was built from — kept until removed by hand)
├── manifest.json
├── icons/              (favicon.ico, favicon-192.png, favicon-512.png, apple-touch-icon.png)
└── README.md
```

## License

MIT

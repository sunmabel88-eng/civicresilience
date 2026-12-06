# CivicResilience

A responsive, interactive static web app prototype for cross-agency emergency preparedness and coordination.

## Run locally
Open `index.html` in a browser, or run a local static server:

```bash
npx serve .
```

## Deploy to Vercel
1. Create a new GitHub repository and upload the contents of this folder.
2. In Vercel, choose **Add New → Project** and import the repository.
3. Framework preset: **Other**.
4. Build command: leave blank.
5. Output directory: `.` (or leave the default if Vercel detects the static site).
6. Click **Deploy**.

You can also use Vercel's CLI from this folder:

```bash
npx vercel
```

## Important limitations
This is a front-end demonstration. It does not connect to live infrastructure, real agencies, alerting systems, dispatch services, or authenticated databases. Data is held in browser memory and resets when the page is refreshed. Do not enter confidential or operationally sensitive information. Any real deployment needs secure authentication, access controls, server-side storage, audit logging, validated data integrations, and review by emergency-management professionals.

# NyayaPath AI

**Raise your grievance. Get it resolved.**

NyayaPath AI is a prototype platform for filing civic complaints, routing them to the right department and tracking them to resolution.

> **Note:** This is a demo project. It is not an official government service. Do not enter real passwords or personal data.

## Features

### Citizens
- Register, log in, and reset a password with a recovery code
- File a complaint by typing or by voice (in supported browsers)
- Attach up to 3 photos and a GPS location
- Get a suggested category, department and priority before submitting
- Track status, read the complaint history and rate resolved complaints

### Officers
- Review queue with status tabs, priority sorting and search
- Approve, reroute, merge duplicates and mark complaints resolved
- Reject false or invalid complaints with a reason the citizen can see, or reopen them
- Dashboard, activity feed, department summary and CSV report

### Admins
- Everything an officer can do
- Set the officer name and resolution target
- Load sample data or clear all data

The login page and main complaint prompts are available in English, Hindi and Odia. Some screens are in English only.

## How the "AI" works

Suggestions come from simple, explainable **keyword rules**, not a trained AI model:

| Category | Department |
|---|---|
| Water supply | PHEO (Water) |
| Roads | Works Department |
| Electricity | Energy / DISCOM |
| Sanitation | Urban Local Body |
| Health | Health Department |

Urgent words such as "danger", "fire" or "outbreak" raise the priority. Similar complaints from the same ward are flagged as possible duplicates. An officer makes the final decision.

## Run it

No installation or build step is needed.

1. Download `index.html`.
2. Open it in a modern browser.

To publish it with GitHub Pages, go to **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/ (root)`.

## Demo logins

| Role | Password |
|---|---|
| Officer | `officer123` |
| Admin | `admin123` |

Citizens create their own account from the login page.

**Try it:** register as a citizen and submit a complaint, then log out and sign in as an officer to review it in the same browser.

## Built with

HTML, CSS and JavaScript in a single file, with no external libraries. It uses browser storage, the Web Crypto, Geolocation and Web Speech APIs, and OpenStreetMap links.

## Limitations

- There is no server or database. Data stays in one browser and is not shared between devices.
- Staff passwords are visible in the source code, so role restrictions are not secure.
- Browser storage is limited (about 5 MB), which restricts the number of photos.
- Google and DigiLocker sign-in are placeholders and are not connected.
- Voice input may send audio to the browser provider's speech service.
- Location access needs user permission and works best over `https`.

## Roadmap

- [ ] Backend and database
- [ ] Secure authentication with OTP
- [ ] AI model for classification and routing
- [ ] SMS or email status updates
- [ ] Complete Hindi and Odia translation

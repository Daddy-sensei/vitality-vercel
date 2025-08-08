# Vitality HLTV → Live iCal on Vercel

Serves a live-updating `.ics` calendar at `/api/vitality.ics` with upcoming **Vitality** matches from HLTV.

- Default team: Vitality (ID `9565`)
- Override with env var: `TEAM_ID`
- Timezone set to `Europe/Paris` (clients still see local time automatically)
- Caches responses to reduce HLTV requests

## Deploy on Vercel

### 1 — Create a GitHub repo
1. Download this ZIP and unzip it.
2. On GitHub, create a new repository (any name).
3. Upload all files from the unzipped folder into that repo.

### 2 — Import to Vercel
1. Go to https://vercel.com → sign in (free, GitHub works).
2. Click **Add New → Project → Import Git Repository**, pick your new repo.
3. Framework preset: **Other**, Root directory: `/`.
4. Click **Deploy**.

### 3 — Get your calendar link
Your feed will be live at:
```
https://<your-project>.vercel.app/api/vitality.ics
```

### 4 — Subscribe in your calendar
- **Google Calendar:** Settings → Add calendar → From URL → paste the link.
- **Apple Calendar:** File → New Calendar Subscription → paste the link.
- **Outlook:** Add calendar → Subscribe from web → paste the link.

## Notes
- Default event length is 2 hours (edit in `lib/buildCalendar.js` if you want).
- HLTV times are UTC; your calendar will show them in your time zone.

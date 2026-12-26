# Career Garden

A standalone GitHub Pages opportunity tracker, adapted from the original botanical design. It has exactly three workspaces, with separate application, outreach, lab-form and source views.

## Run

Open the published GitHub Pages URL or serve the directory with a static HTTP server. No build process is required.

## Saving records

The app migrates the original browser-local records and saves subsequent changes in localStorage. Export a JSON backup regularly, particularly before clearing browser data. Private records, source spreadsheet identifiers, OAuth configuration, and access tokens are not committed to this repository.

## Private Google Sheets connection

1. Prepare a private spreadsheet with a tab named **Career Garden** and the 27-column header specified in `app.js` (HEADERS). Do not make it public.
2. In Google Cloud Console, enable Google Sheets API. Configure the Google Auth Platform consent screen. For a personal testing project, add your own Google account to test users.
3. Create an OAuth Web application client. Add your GitHub Pages **origin** (not the path) under Authorized JavaScript origins. No client secret is used by this static app.
4. Open Career Garden, then Settings & sync. Paste the client ID, spreadsheet URL/ID, and optionally a private PhD To-Do document URL. Authorize Google access.
5. The app pulls records and synchronizes dirty rows, with explicit handling for duplicate IDs and conflicting local/cloud edits. Google access tokens are held in memory, so reconnect after a reload or expiration. Browser cache remains available offline.
6. If OAuth is not set up yet, download the Career Garden tab as CSV and import it into the site.

The canonical row data is stored only in the Career Garden tab. Existing source tabs and Google Docs are not overwritten. The site does not send emails or LinkedIn messages, and it does not automatically scrape or verify job listings. Source pages and direct application URLs are stored separately; add missing direct links after checking the listing.

## Privacy

This public GitHub repository contains code and public discovery links, not personal records. Google Sheets access is governed by Google permissions. Browser-local records are accessible to anyone with access to that browser profile. Use a personal browser profile, export backups, and clear local records from a shared device if necessary.

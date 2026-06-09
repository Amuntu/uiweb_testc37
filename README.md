Setup and deploy

1) Create Google Cloud OAuth credentials
- Go to https://console.cloud.google.com/
- Create a project (or use existing)
- Enable the Google Sheets API for the project
- Create OAuth 2.0 Client ID (Application type: Web application)
  - Authorized JavaScript origins: https://<your-github-username>.github.io
  - No redirect URI needed for the token client, but origin must match
- Copy the Client ID

2) Create a Google Sheet
- Create a sheet and note its ID from the URL (between /d/ and /edit)
- Make sure the account you sign in with can edit the sheet

3) Configure the app
- Open script.js
- Replace CLIENT_ID and SPREADSHEET_ID with your values

4) Deploy
- Push these files to a GitHub repo and enable GitHub Pages from the repo settings
- Or host the files on any static host; set the Authorized JS origin accordingly

5) Usage
- Open the site, click "Sign in with Google" to grant Sheets scope
- Fill the multi-step form and Submit. Responses are appended to the sheet (column A) as a JSON string.

Notes and next steps
- Currently responses are stored as JSON in a single column for simplicity; columns can be expanded
- This initial version includes pages 1-5 (Year 1 sample). Can implement Years 2-5 by copying the pattern or generating them dynamically.
- For production consider server-side proxy, validation, and storing each field in separate columns for easier analysis.

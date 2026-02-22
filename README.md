# Cycle Sync — Apple Health → Google Calendar

A single-page app that reads your Apple Health **export.xml**, finds menstrual flow entries, computes your average cycle length, predicts the next 6 periods and fertile windows, and adds them as events to your **Google Calendar**.

## How to use

1. **Get a Google OAuth Client ID** (required for “Sign in with Google” and Calendar):
   - Go to [Google Cloud Console](https://console.cloud.google.com/) → create or select a project.
   - Enable **Google Calendar API**: APIs & Services → Library → search “Google Calendar API” → Enable.
   - Create OAuth credentials: APIs & Services → Credentials → Create Credentials → **OAuth client ID**.
   - Application type: **Web application**.
   - Under **Authorized JavaScript origins**, add the URL you use to open the app (e.g. `http://localhost:8080` or `https://yourdomain.com`).  
     (Google does not allow `file://`; you must serve the page over HTTP/HTTPS.)
   - Under **Authorized redirect URIs** you can add the same origin (e.g. `http://localhost:8080/`) if needed.
   - Copy the **Client ID** (looks like `xxxxx.apps.googleusercontent.com`).

2. **Set the Client ID in the app**  
   Open `index.html` in an editor, find this line near the top of the `<script>`:

   ```js
   const GOOGLE_CLIENT_ID = '966587614950-46sp094bmfnghbel8blmi6mm8vimk269.apps.googleusercontent.com';
   ```  
   Replace `'YOUR_CLIENT_ID.apps.googleusercontent.com'` with your actual Client ID.

3. **Serve the page over HTTP**  
   From the project folder, for example:
   - `npx serve .` then open `http://localhost:3000`
   - or `python3 -m http.server 8080` then open `http://localhost:8080`  
   Add that exact origin (e.g. `http://localhost:8080`) in the OAuth “Authorized JavaScript origins”.

4. **Export Apple Health data**  
   On iPhone: Health app → profile (top right) → **Export All Health Data**. Unzip the archive and locate **export.xml** (often inside the main folder).

5. **In the app**  
   - Click **Sign in with Google** and approve calendar access.
   - Choose your **export.xml** file.
   - Review the computed stats and the next 6 periods + fertile windows.
   - Click **Add to Google Calendar** to create the events on your primary calendar.

## What gets parsed and calculated

- **Data source:** `<Record type="HKCategoryTypeIdentifierMenstrualFlow" …>` in `export.xml`. Only the **start date** of each record is used; multiple records on the same calendar day count as one “period day.”
- **Cycle length:** Consecutive period start dates → differences in days → averaged (excluding gaps &gt; 90 days). Default average is 28 if there aren’t enough cycles.
- **Predictions:** Next 6 period start dates = last period start + 1×, 2×, … 6× average cycle length.
- **Fertile window:** For each predicted period, ovulation is assumed **14 days before the *next* period**. The fertile window is **5 days before ovulation through 1 day after** (6 days total).

## Events added to Google Calendar

- **Period** — all-day event on each predicted period start date.
- **Fertile window** — all-day event spanning the predicted fertile window for that cycle.

All events are created on your **primary** Google Calendar.

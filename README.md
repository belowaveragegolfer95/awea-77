## Breeze – setup (about 5 minutes)

Breeze is a lighter, simpler version of the Clubhouse dashboard: weather with "feels like" and what coat to wear,
the Central line (Debden and Stratford), gym and sleep tracking, and life admin (to-dos, key dates, bank holidays,
mortgage and renewals). There is no passcode.

### 1. Put it online (GitHub Pages, free)
- You can use the same GitHub account as Clubhouse. Click **+ → New repository**, give it a non-obvious name
  (e.g. br-4m9q), set it to **Public**, tick "Add a README", then **Create**.
- **Add file → Upload files** and drag in **all** files from this folder:
  index.html, sw.js, manifest.webmanifest, apple-touch-icon.png, icon-192.png, icon-512.png → **Commit changes**.
- **Settings → Pages** → "Deploy from a branch" → main / (root) → **Save**.
- After about a minute the URL appears: https://<username>.github.io/<repo-name>/

### 2. Put it on her iPhone
- Open the URL in **Safari** → **Share → Add to Home Screen → Add**.
- Always open it from the icon (home-screen apps keep their data; Safari tabs can clear it after ~7 days unused).

### 3. First-run checklist
- Enter her first name on the welcome card.
- Settings (⚙): set the usual leave and head-home times (these drive the coat advice, the "Going out / Coming home"
  forecast and when the tube card jumps to the top), plus walk times to Debden and Stratford for "Leave in X min".
- Life tab: add mortgage details, renewals and key dates.
- Settings → Backup: export a backup to Files/iCloud Drive every month or so.

### Notes
- **Separate from Clubhouse:** Breeze stores its data under its own key, so both dashboards can sit on the same
  GitHub account and the same phone without overwriting each other.
- **Tube:** before 12:00 it shows Debden (westbound, using the same Epping/Theydon Bois/Loughton estimates as Clubhouse);
  from 12:00 it shows Stratford eastbound, filtered to Epping, Loughton and Debden trains only. Tap to switch.
- **Coat advice** uses the "feels like" temperature, rain and gusts across her day out (leave time to an hour after
  heading home on workdays; 09:00–19:00 on weekends and bank holidays). After the evening it switches to tomorrow.
- **Data sources:** Open-Meteo (weather), TfL Unified API (Central line), GOV.UK (bank holidays).
- **TfL rate limits:** if tube data stops loading, register free at api-portal.tfl.gov.uk and paste the app key into Settings.
- The app icon was generated with Microsoft Copilot.

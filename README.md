# Training Day web app

A one-page web app for your phone. It shows today's plan and target zone, your checklist (Workout, Steps 7,000, Protein 90g+, Fiber 20g+), calories burned vs eaten, your streak, the week, and the last 4 weeks. After 7 pm, the streak spot shows what's still open.

Checks tick themselves from your Fitbit data through the Google Health API:

| Check | Ticks when |
|---|---|
| Workout | A workout (exercise session) is recorded that day |
| Steps | Steps reach 7,000 |
| Protein | Logged protein reaches 90 g |
| Fiber | Logged fiber reaches 20 g |

Tap any check to override it. Overrides show a **you** tag. Tap again to go back to the synced value.

Protein, fiber, sugar and calories eaten come from the food you log in the Google Health app. Zone minutes use Fitbit's zones: Moderate = fat burn, High = cardio, Intense = peak.

Until you add a Client ID, the page runs on **sample data** so you can try it.

Everything stays in your browser. Your data is never sent anywhere except between your phone and Google.

---

## Setup (about 15 minutes)

### 1. Put the page online

The page needs a web address so Google sign-in can work. The free option is **GitHub Pages**:

1. Create a GitHub repository (e.g. `training-day`) and upload `index.html`.
2. In the repo: **Settings → Pages → Branch: main → Save**.
3. Your address will be `https://<your-username>.github.io/training-day/`.

Claude Code can do this for you: open it in the folder with these files and ask it to "publish index.html to GitHub Pages".

### 2. Create a Google Cloud project and turn on the API

1. Go to <https://developers.google.com/health/setup> and click **Enable the API and get an OAuth 2.0 Client ID**. Create a new project when asked.
   - Or do it by hand: in the Google Cloud console, enable **Google Health API** (`health.googleapis.com`).
2. **OAuth consent screen → Audience:** keep **Publishing status: Testing** and **User type: External**. Under **Test users**, add the Google account you use with Fitbit / Google Health.
3. **Data Access → Add or remove scopes:** search "Google Health API" and add:
   - `.../auth/googlehealth.activity_and_fitness.readonly`
   - `.../auth/googlehealth.nutrition.readonly`

### 3. Create the OAuth Client ID

1. **APIs & Services → Credentials → Create credentials → OAuth client ID**.
2. Application type: **Web application**.
3. **Authorized JavaScript origins:** add your site's origin, e.g. `https://<your-username>.github.io` (no path, no trailing slash).
4. Create, then copy the **Client ID** (ends in `.apps.googleusercontent.com`). You don't need the client secret. This page never uses it.

### 4. Add the Client ID to the page

Open `index.html` and fill in this line near the top of the script:

```js
const CLIENT_ID = "1234567890-abc.apps.googleusercontent.com";
```

Upload the changed file. Open the page on your phone, tap **Sync with Fitbit**, and sign in with your test user account. Google will warn that the app isn't verified. That's expected for your own personal app: choose **Continue**.

### 5. Add it to your Home Screen

In Safari: **Share → Add to Home Screen**. It opens full screen like an app.

---

## Good to know

- **Signing in again:** Google's sign-in token lasts about an hour. When it runs out, tap **Sync** again. Usually that's one tap, with no password. Your data and ticks are saved on the phone either way.
- **No alerts:** a web page can't reliably notify you at 7 pm when it's closed. The nudge shows when you open the page. Real notifications would need the native-app route.
- **Restricted scopes:** Google classes all Google Health API scopes as restricted. In **Testing** mode, with yourself as a test user, you don't need Google's review. Publishing the app for other people would need it.
- **If a section shows an error after syncing:** the API is new and still changing. The status line names the part that failed (e.g. "Food log: …"). Paste that message to Claude Code to adjust the request.
- **Changing goals or the plan:** edit `PLAN` and `GOALS` near the top of the script.

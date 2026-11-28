# Deploy the web app on Heroku, step by step

This is the short checklist. The full details (every provider, the cloud bucket, the iPhone) are in
[README.md](README.md). Plan about 30 minutes the first time.

## What you need first

| Account | Why | Cost |
| --- | --- | --- |
| Heroku (heroku.com) | runs the web app | An **Eco** or **Basic** dyno, about $5–7 a month. Heroku has no free plan any more, so add a card under Account › Billing. |
| Google Cloud Console (console.cloud.google.com) | family sign-in with their own Google accounts | Free |
| GitHub (you have it) | Heroku deploys straight from `main` | Free |

Okta or Auth0 work too instead of Google (see README › Sign-in). Google is the easiest for the family, because
everyone already has an account and no new passwords are needed.

**Nothing to choose about folders.** Heroku deploys the whole repository, but the `package.json` at the top only
builds `web/`, and `.slugignore` leaves the Android code out. No subtree push or extra buildpack is needed.

## 1. Create the Heroku app

1. Heroku dashboard › **New › Create new app**. Name it, for example `myfinance-siva`. Region: Europe (closer to India
   than the US).
2. **Settings › Buildpacks › Add buildpack › nodejs › Save**. Set this yourself, because the repo also holds the
   Android project and Heroku might guess wrong.
3. **Resources**: pick the **Eco** (or Basic) dyno type.
4. **Settings › Domains**: copy your address, for example `https://myfinance-siva-1a2b3c4d5e6f.herokuapp.com`.
   Below it is called **APP**. Write it down without a `/` at the end.

Don't deploy yet: first set up sign-in, so the app is never open to everyone.

## 2. Create the Google sign-in

1. console.cloud.google.com › create a project, for example `myfinance-signin`.
2. **APIs & Services › OAuth consent screen** (or **Google Auth Platform**):
   - User type **External**, app name **MyFinance**, your email as the contact.
   - Scopes: only `openid`, `email`, `profile`.
   - Leave it in **Testing** and add each family member's Gmail under **Test users**.
3. **APIs & Services › Credentials › Create credentials › OAuth client ID**:
   - Type **Web application**, name MyFinance.
   - Authorized JavaScript origins: `APP`
   - Authorized redirect URIs: `APP/auth/callback`
4. Copy the **Client ID** and **Client secret**.

## 3. Set the Heroku config vars

Heroku › **Settings › Config Vars › Reveal Config Vars**, and add each row:

| Key | Value |
| --- | --- |
| `OIDC_ISSUER` | `https://accounts.google.com` |
| `OIDC_CLIENT_ID` | the Client ID from step 2 (ends in `.apps.googleusercontent.com`) |
| `OIDC_CLIENT_SECRET` | the Client secret from step 2 |
| `OIDC_PROMPT` | `select_account` (on a shared phone, each person picks their own Google account) |
| `ALLOWED_EMAILS` | the family's Gmail addresses, comma separated, no spaces needed |
| `SESSION_SECRET` | a random string of 32+ characters. Make one at a terminal with `openssl rand -hex 32`, or type 40 random letters and digits |
| `APP_URL` | APP, for example `https://myfinance-siva-1a2b3c4d5e6f.herokuapp.com` |
| `SESSION_DAYS` | optional, default `30` |

If `OIDC_ISSUER` is set but one of the others is missing, the app refuses to start rather than run without a login.
That is on purpose.

The **cloud bucket key is not a Heroku config var.** The read-only bucket key is typed into the app on each phone
(More › Statements from cloud). Heroku never sees it. See README › Statements in the cloud.

## 4. Deploy

1. Heroku › **Deploy › Deployment method › GitHub**, connect `gkgsiva/MyFinance`.
2. **Enable Automatic Deploys** from `main`, then press **Deploy Branch** once.
3. Wait for "Your app was successfully deployed". If it fails, the build log on that page says why.

Each merge to `main` now redeploys the app by itself.

## 5. Check that sign-in works

1. Open APP in a private browser window. You should land on Google's sign-in page, not the app.
2. Sign in with an email on `ALLOWED_EMAILS`. You should come back to the app's Home screen.
3. Open **More**: it shows "Signed in as …" and **Sign out**.
4. Open `APP/auth/me`: it shows your email.
5. Sign out, then try a Google account that is **not** on the list. It should be refused.
6. If something is wrong, Heroku › **More › View logs**. It logs the reason (for example a missing config var or an
   email not on the list), never the sign-in details.

Common fixes:

- Google says **redirect_uri_mismatch**: the redirect URI in step 2 must be exactly `APP/auth/callback`, with
  `https://`, and `APP_URL` must be the same address.
- Google says **access blocked / app not verified**: add that person under Test users (step 2).
- The app opens without asking for a login: `OIDC_ISSUER` isn't set. The log says "Sign-in is off".

## 6. Put it on the iPhones

On each iPhone: open APP in **Safari**, sign in, then **Share › Add to Home Screen**. Open it from the icon. The
Home Screen app keeps its own login, so it may ask once more the first time.

## 7. Cloud statements (optional)

If you use the S3 or Google Cloud bucket, put APP in the bucket's CORS rule (README › A1 or B1), written as
`https://` plus the host name, no path, no `/` at the end. Otherwise the phone can't read the bucket.

## Later

- Add a person: add their email to `ALLOWED_EMAILS` (and to Google's Test users).
- Lost a phone: change `SESSION_SECRET`. Every sign-in ends, and everyone signs in again.
- Turn sign-in off: delete `OIDC_ISSUER`. Then anyone with the address can open the app, so don't leave it off.

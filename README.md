# masUNO landing page

The landing page and optional mailing list for masUNO. It's plain HTML, CSS and JS with no build step. Run `npm run dev` for a local preview on port 7100 (no dependency installation needed).

- **Live site:** https://masuno-app.github.io/ (GitHub Pages, deployed from `main`)
- **Mailing list:** connected. Since open access (Dec 15, 2026) the old waitlist form is an optional mailing list. Signups still go to the **Waitlist** tab of the masUNO waitlist Google Sheet through the Apps Script in `apps-script/Code.gs`.

```
index.html          page content
privacy.html        app privacy and terms, linked from the app, App Store Connect and the footer
waitlist-privacy.html  mailing list privacy notice (kept at its old URL), linked under the form, in the FAQ and in the footer
support.html        support page (the App Store Connect Support URL), linked in the footer
whats-new.html      "What's new": what changed in each app release, newest first, linked in the footer
i18n.js             Spanish translations, browser-language detection and the language toggle
styles.css          tokens from the app's design language (v2.0: sport and esports colors, courts, Liquid Glass) and all animations
script.js           interactions and the mailing list form (set WAITLIST_ENDPOINT here)
apps-script/Code.gs Google Apps Script that writes signups to a Sheet
assets/screens/     English and Spanish app screenshots for the homepage
assets/people/      persona photos (not used by this design; people are colored initials, as in the app)
```

## 1. Screenshots and photos

The 1.1 screenshots use the app’s seeded fixtures on an iPhone 18 Pro simulator running iOS 27.2. The website uses 888 px-wide JPEGs in `assets/screens/en/` and `assets/screens/es/`. The language switcher selects the matching image and alt text. Replace both files together when updating a screenshot.

The page draws the existing Apple Design Resources iPhone frame over each image. Capture the app screen without an added device frame at 1206 × 2622 and resize proportionally.

| File | Seeded screen | Used in |
|---|---|---|
| `online-map.jpg` | `online` | Release preview: country bubbles and joinable lobby counts |
| `filter-campus.jpg` | `filter-campus` | Release preview: Only my campus |
| `detail-campus-only.jpg` | `detail-campus-only` | Release preview: an Illinois Tech-only online plan |
| `popup.jpg` | `popup` | Player walkthrough: map popup |
| `detail-open.jpg` | `detail-open` | Player walkthrough: open plan |
| `detail-in.jpg` | `detail-in` | Player walkthrough: joined plan |
| `add-filled.jpg` | `add-filled` | Host walkthrough: filled form |
| `add-campus-only.jpg` | `add-campus-only` | Host walkthrough: school-only switch |
| `chat.jpg` | `chat` | Host walkthrough: group chat |
| `repost.jpg` | `popup-bumped` | Host walkthrough: a spot just opened |

Use the iOS Debug simulator build and the capture setup from the iOS repo’s `scripts/screenshots.sh`. Use the screen names above with `-esports YES -liveAuth NO -mockLocation YES -appearance light -screenshots YES -appLanguage system`. Set AppleLanguages and AppleLocale to English (`en`, `en_US`) or Mexican Spanish (`es`, `es_MX`). Only commit images referenced by the website.

## 2. The waitlist (Google Sheets)

The Apps Script is deployed as a web app, and its `/exec` URL is set as `WAITLIST_ENDPOINT` at the top of `script.js`. Opening that URL in a browser should show `{"ok":true,"service":"masUNO waitlist"}`, which is a quick way to check it's still up.

**Changing `Code.gs`:** paste the new code into the Sheet's **Extensions → Apps Script**, save, then use **Deploy → Manage deployments → Edit (pencil) → Version: New version → Deploy**. Saving alone doesn't change the live site. Don't create a new deployment: that gives you a different URL, and the live site would keep posting to the old one.

**Working with the Sheet:**

- To remove a signup (a test entry, or someone asking to be deleted), right-click the row number → **Delete row**. Don't just clear the cells: the "You're #N on the list" number counts filled rows, so blank rows push everyone's number up.
- Keep totals, notes and charts on a separate tab. Anything typed below the signups also changes the numbers.
- Don't rename the **Waitlist** tab, reorder its columns, or edit the hidden **Token** column. The script depends on all three.
- To sort or filter, use **Data → Create a filter view** so the real row order stays the same.

**Testing:** test signups in a regular browser, not VS Code's built-in browser. VS Code's browser blocks Google's reply, so the popup says saving failed even though the row was written. Delete your test rows before sharing the link.

<details>
<summary>Setting it up again from scratch</summary>

1. Create a Google Sheet, then open **Extensions → Apps Script**. Delete the starter code, paste in `apps-script/Code.gs` and save.
2. In the function dropdown, choose `setup` and click **Run**. Approve the permissions. This creates the **Waitlist** tab with a header row.
3. Click **Deploy → New deployment**, choose **Web app**, and set Execute as **Me** and Who has access **Anyone**.
4. Copy the URL ending in `/exec` into `WAITLIST_ENDPOINT` in `script.js`, then push.

If `WAITLIST_ENDPOINT` still starts with `PASTE_`, the form doesn't send anything. It logs what it would have sent to the browser console instead, so you can test the page locally.

</details>

**How the mailing list works:** the App Store button is the main action everywhere. The only form is under it at the bottom of the page (`#updates`), and it doesn't create an app account. Entering an email adds a row right away and opens a popup with two optional questions: player or host and campus. The page never shows a place in line, even when the Apps Script returns `position`. Saving or skipping opens the share step, where they can share a personal `?ref=CODIGO` link to the site through WhatsApp, the native share sheet or the copy button. The private edit token and email are never included in shared links.

The **Get the app to host** button in the "I need players" tab links to the App Store. The role is only saved if people answer the popup, so someone who skips it shows up with a blank Role. People who select host or both also see a small email contact for founding-host onboarding.

**What gets saved:** join time, email, role, campus, source, when details were added, country, a public referral code and the referring code when the invite belongs to an existing signup. The existing **Sports** column stays in place so historical values and column positions are preserved, but the signup no longer collects or updates sports. Source comes from `?ref=` or `?utm_source=` in the link, so campaign tags still work. **Referred by** is only filled when `?ref=` matches an existing personal code. A hidden Token column stops anyone from editing someone else's row. Country (`Mexico`, `USA` or `Other`) is an estimate from the browser's time zone, so it shows where the device is at signup, not where someone is from; Campus is the better signal when they fill it in. It's blank for signups from before the column was added.

**Referral-code migration:** run `setup()` once after pasting the updated Apps Script. It adds **Referral code** and **Referred by** at the far right without moving Token. New signups receive an eight-character, non-secret unique code. If an existing email joins again, its row receives a code if it did not have one, but its private Token is never returned. Redeploy the existing web app as a new version after this change.

**One waitlist with the app:** the Sheet and the app's sign-up queue (Supabase) are kept in step both ways. When someone joins with a school email eligible for app signup, the script also calls Supabase's `waitlist_join`, so their place carries into the app, and the answer fills five columns at the far right: **App status** (Waiting, Approved, In the app, Not a school email), **App place** (a number while waiting), **Signed up in app**, **Invited by** and **Synced at**. If the email is waiting in the app, the page shows the app's place. If it's already approved or in the app, the page says they can get in through the app. When Supabase deletes a request (the person deleted their account, or the request was rejected), the push deletes every Sheet row with that email, website answers included. Other emails stay launch-news sign-ups and see the same success message plus a school-email hint. People who sign up in the app first are added as new rows with Source `app`, no token and no referral code. Supabase pushes changes to the `/exec` URL as they happen, and an hourly `reconcile()` pulls everything, heals any gaps and retries joins that never reached Supabase (blank **Synced at**). **App place** from the live push can be a little stale until the next hourly reconcile. If Supabase is down or the properties below aren't set, the website join works exactly as before. Reconciliation releases the Sheet lock during all Supabase requests, so a slow backend does not block new website signups.

**Turning the sync on:**

1. In the Apps Script editor: **Project Settings → Script Properties**, add `WAITLIST_SYNC_SECRET` (the same random 32+ character secret that's in Supabase Vault as `waitlist_sync_secret`), `SUPABASE_URL` and `SUPABASE_ANON_KEY` (the project's **publishable** key, `sb_publishable_…` from Supabase → Settings → API Keys; the legacy anon JWT stops working at the end of 2026). Never put the secret in the Sheet or in this repo.
2. Run `checkSync()` from the editor. It checks for missing properties, a secret shorter than 32 characters, or a rejected secret without creating a test signup. The report includes only configuration names, the public project URL, and trigger status. Confirm this is the production project for the live website.
3. Run `setupSync()` once and approve its permissions. It validates the configuration, adds the headers, installs the hourly `reconcile` trigger idempotently, and reconciles existing rows. A failed initial reconciliation can be retried by running `reconcile()`. `setup()` and `installSyncTrigger()` remain available separately.
4. Redeploy with **Deploy → Manage deployments → Edit → Version: New version → Deploy**. Don't make a new deployment: Supabase's Vault keeps this `/exec` URL as `waitlist_sync_url`, so it has to stay the same.

The database migrations must be applied first. With Supabase CLI v3, explicitly select the hosted project: `supabase migration list --remote=<project-ref>`, then `supabase db push --remote=<project-ref> --dry-run` before applying reviewed migrations. Vault needs `waitlist_sync_secret` (matching the Script Property) and `waitlist_sync_url` (the deployed `/exec` URL). Use separate credentials and a separate Sheet/deployment for dev; do not connect dev and prod to this same live Sheet.

The current script editor is https://script.google.com/home/projects/1_TpYX3ttjGG0xuV2ecy-tYOSByj2D2ArsZl-4vpo1OTzdQ6B-sVYrmUr/edit. When publishing with clasp, pull this existing project first and update the existing deployment ID so the public URL remains unchanged. A Git push alone does not update Apps Script.

Run the local regression suite with `node --test tests/code-gs.test.mjs tests/waitlist.test.mjs`.

Don't delete or move the new columns either. To remove someone, ask Supabase's owner to delete their request: the push then deletes their row here. If you only delete the row here, the next sync adds them back.

**Built-in protection:** duplicate emails are ignored, a hidden honeypot field filters out simple bots, and values starting with `=` aren't run as formulas in the Sheet.

## 3. Publishing changes

GitHub Pages publishes the root of `main` after the release PR merges. Merge the 1.1 website update when 1.1 is available on the App Store and the signup and campus-only migrations are active in production. The site uses the existing waitlist deployment, whose signup eligibility comes from Supabase.

## 4. Share the link with a `?ref=` tag

Whenever you share the waitlist, add `?ref=` and a short label to the end of the link, so the Sheet's **Source** column shows where each signup came from:

| Where you share it | Link to use |
|---|---|
| QR code at a club fair | `https://masuno-app.github.io/?ref=clubfair` |
| Instagram bio or story | `https://masuno-app.github.io/?ref=instagram` |
| A dorm or club group chat | `https://masuno-app.github.io/?ref=dorm-chat` |
| A flyer | `https://masuno-app.github.io/?ref=flyer` |

Labels can use lowercase letters, digits and hyphens, up to 32 characters (`?ref=iit-esports` for a club's Discord, for example); anything else is ignored. Reuse the same label for the same place so the counts add up. Personal invite codes (`?ref=ABCD2345`) keep working as before. Links without a tag show up as the referring website, or as `direct`. `?utm_source=` works too, if a tool adds that instead.

## Privacy pages

There are two notices, each in English and Spanish (the Spanish text is in `i18n.js`):

- **`privacy.html`** covers the app. It's the Privacy Policy URL in App Store Connect (`https://masuno-app.github.io/privacy`), and the app opens it from onboarding and Settings. Every claim on it has to match what the build under review does, and the App Privacy answers in App Store Connect have to match the page.
- **`waitlist-privacy.html`** covers this website's mailing list (formerly the waitlist). The form links to it, because the page collects emails and Mexican data-protection law (LFPDPPP) requires a notice.

When you change either page:

- Update the "Last updated" date, in the HTML and in `i18n.js`.
- Add a Spanish entry in `i18n.js` for every sentence you add or change. The translation matches on the exact English text, so a sentence without an entry stays in English.
- Work through `_drafts/privacy-check-before-publishing.md` before each App Store submission. It lists what to verify, the suggested App Privacy answers and the decisions still open.
- Have someone who knows Mexican data-protection law review both pages, especially the Spanish.

When someone asks to see, correct or delete their waitlist data, find their row in the Sheet and update or delete it.

## Writing copy for the page

- **Plans.** Use “plan” for what students join or host. The hero opens on Valorant and rotates through esports and sports using each activity’s color. The online view shows esports lobbies, and the in-person map shows plans at a place.
- **Every year, not just freshmen.** masUNO is for students in any year. Don't describe people as freshmen or first-years, in either language.
- **School access.** Verified students can see plans across schools, with campus-only joining available to hosts. Use open sign-up language: anyone with an eligible school email can sign up, with no invite code needed. Avoid implying school partnerships or endorsements.
- **Never frame people as lonely.** Don't lead with loneliness stats or "making friends is hard." The angle is the opposite: the plan is looking for *you*, and you're the one they need.
- **Only describe what the app does.** Full plans stay on the map. With auto-repost on, a full plan moves back to the top when a spot opens. The online map counts only joinable lobbies.
- **Both sides should be visible.** Players are the main audience, but the host's problem (refilling a no-show faster than the group chat) appears in the hero, the story section, the "I need players" tab and the FAQ. Keep it there when you change things.

## Language

The English source copy stays in the HTML and in the runtime messages at the top of `script.js`; Spanish translations live in `i18n.js`. Spanish-language browsers get Spanish automatically and all other browsers get English. The EN/ES header toggle overrides detection and stores the choice in this browser's `localStorage` (`masUNO-language`). When adding visible copy, keep the English source in the HTML and add its Spanish equivalent to `i18n.js`.

## Still to decide

These come from the open decisions in DESIGN.md and show up on the page:

- **Campus list** in the signup popup offers common choices plus Other campus. This optional answer never controls signup eligibility.
- **Wordmark:** written as `masUNO` in the nav and footer.
- **Example number:** "4 min walk" in the demo plan cards is illustrative. Swap in real examples from testing when available.

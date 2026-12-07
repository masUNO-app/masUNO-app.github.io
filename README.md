# masUNO landing page

The landing page and waitlist for masUNO. It's plain HTML, CSS and JS with no build step. Run `npm run dev` for a local preview on port 7100 (no dependency installation needed).

- **Live site:** https://masuno-app.github.io/ (GitHub Pages, deployed from `main`)
- **Waitlist:** connected. Signups go to the **Waitlist** tab of the masUNO waitlist Google Sheet through the Apps Script in `apps-script/Code.gs`.

```
index.html          page content
privacy.html        app privacy and terms, linked from the app, App Store Connect and the footer
waitlist-privacy.html  waitlist privacy notice, linked under each form and in the footer
support.html        support page (the App Store Connect Support URL), linked in the footer
whats-new.html      "What's new": what changed in each app release, newest first, linked in the footer
i18n.js             Spanish translations, browser-language detection and the language toggle
styles.css          tokens from the app's design language (v2.0: sport and esports colors, courts, Liquid Glass) and all animations
script.js           interactions, the open-access countdown (LAUNCH_AT) and the waitlist (set WAITLIST_ENDPOINT here)
apps-script/Code.gs Google Apps Script that writes signups to a Sheet
assets/screens/     app screenshots used on the page (only files index.html references)
assets/people/      persona photos (not used by this design; people are colored initials, as in the app)
```

## 1. Screenshots and photos

The page loads each image from a fixed file path. Until a file exists, its spot shows a placeholder with that path (persona photos show initials). Saving a file at the path replaces the placeholder automatically, and you don't need to edit any HTML.

**Screenshots.** App screenshots from the 1.0 build with plans copy (iPhone 18 Pro, from the `ios` repo's `scripts/screenshots.sh`), scaled to 888 px wide as JPEGs. Each step has an English file in `assets/screens/en/` and a Spanish one in `assets/screens/es/`; `i18n.js` swaps to the Spanish file (`data-src-es`) when the page is in Spanish. To update one, overwrite both files under the same name.

The phone around them is Apple's iPhone 18 Pro frame from Apple Design Resources (Product Bezels), at `assets/frames/iphone-18-pro.png`, scaled to 900 px wide. `styles.css` places the screenshot in the frame's 1206 × 2622 screen window, and the frame, Dynamic Island included, lies on top. Use it unaltered, per Apple's license.

| File | What it shows | Used in |
|---|---|---|
| `assets/screens/{en,es}/popup.jpg` | A plan popup on the map (`-screen popup`) | "I want to play" step 1 |
| `assets/screens/{en,es}/detail-open.jpg` | Plan details with the court, who's going and Count me in | "I want to play" step 2 |
| `assets/screens/{en,es}/detail-in.jpg` | You're in! with Open group chat | "I want to play" step 3 |
| `assets/screens/{en,es}/add-filled.jpg` | Make a plan form, filled in (`-screen add-filled`) | "I need players" step 1 |
| `assets/screens/{en,es}/chat.jpg` | Group chat with the pinned meet-up card | "I need players" step 2 |
| `assets/screens/{en,es}/repost.jpg` | A reposted plan's popup on the map, "A spot just opened" (`-screen popup-bumped`, taken separately: `screenshots.sh` doesn't include it) | "I need players" step 3 |

People on the page are colored initials (EG, RT and so on), the same as in the app, so `assets/people/` isn't loaded by this design.

**Still missing:**

| File | What it shows | Used in |
|---|---|---|
| `assets/og-image.png` | 1200×630 link preview | Social sharing |
| `favicon.png` + `apple-touch-icon.png` | The masUNO app icon (once we have one), 32×32 and 180×180 | Browser tab and iPhone home screen. Replace the favicon `TODO` comment in the `<head>` of `index.html`, `privacy.html` and `waitlist-privacy.html` with the links it shows |

Export screens at full iPhone resolution (1206×2622 from the iPhone 18 Pro simulator, or a Figma iPhone frame at 3x). Export the screen only, without a device frame, because the page draws its own navy phone frame.

- **Xcode:** run the app in the simulator, then press Cmd+S.
- **Figma:** select the frame, then Export → PNG at 3x.

Only commit the screenshots the page uses. Keep spare or work-in-progress exports outside the repo.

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

**How signup works:** people enter just their email, in the hero or at the bottom of the page. That adds a row right away and opens a founding-player popup showing their place in line with two optional questions: player or host and campus. Saving or skipping opens the invitation step, where they can share a personal `?ref=CODIGO` invite through WhatsApp, the native share sheet or the copy button. The private edit token and email are never included in shared links.

The **Get early access as a host** button in the "I need players" tab jumps to the bottom form and pre-selects "Fill my plans" in that popup. The role is only saved if they answer the popup, so a host who skips it shows up with a blank Role. People who select host or both also see a small email contact for founding-host onboarding.

**What gets saved:** join time, email, role, campus, source, when details were added, country, a public referral code and the referring code when the invite belongs to an existing signup. The existing **Sports** column stays in place so historical values and column positions are preserved, but the signup no longer collects or updates sports. Source comes from `?ref=` or `?utm_source=` in the link, so campaign tags still work. **Referred by** is only filled when `?ref=` matches an existing personal code. A hidden Token column stops anyone from editing someone else's row. Country (`Mexico`, `USA` or `Other`) is an estimate from the browser's time zone, so it shows where the device is at signup, not where someone is from; Campus is the better signal when they fill it in. It's blank for signups from before the column was added.

**Referral-code migration:** run `setup()` once after pasting the updated Apps Script. It adds **Referral code** and **Referred by** at the far right without moving Token. New signups receive an eight-character, non-secret unique code. If an existing email joins again, its row receives a code if it did not have one, but its private Token is never returned. Redeploy the existing web app as a new version after this change.

**One waitlist with the app:** the Sheet and the app's sign-up queue (Supabase) are kept in step both ways. When someone joins with a school email from an open campus, the script also calls Supabase's `waitlist_join`, so their place carries into the app, and the answer fills five columns at the far right: **App status** (Waiting, Approved, In the app, Not a school email), **App place** (a number while waiting), **Signed up in app**, **Invited by** and **Synced at**. If the email is waiting in the app, the page shows the app's place. If it's already approved or in the app, the page says they can get in through the app. When Supabase deletes a request (the person deleted their account, or the request was rejected), the push deletes every Sheet row with that email, website answers included. Other emails stay launch-news sign-ups and see the same success message plus a school-email hint. People who sign up in the app first are added as new rows with Source `app`, no token and no referral code. Supabase pushes changes to the `/exec` URL as they happen, and an hourly `reconcile()` pulls everything, heals any gaps and retries joins that never reached Supabase (blank **Synced at**). **App place** from the live push can be a little stale until the next hourly reconcile. If Supabase is down or the properties below aren't set, the website join works exactly as before. Reconciliation releases the Sheet lock during all Supabase requests, so a slow backend does not block new website signups.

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

The site is served by GitHub Pages from the root of `main`. Push to `main` and the live site updates within a minute or two. Hard-refresh (Cmd+Shift+R) if you still see the old version.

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
- **`waitlist-privacy.html`** covers this website's waitlist. Every form links to it, because the page collects emails and Mexican data-protection law (LFPDPPP) requires a notice.

When you change either page:

- Update the "Last updated" date, in the HTML and in `i18n.js`.
- Add a Spanish entry in `i18n.js` for every sentence you add or change. The translation matches on the exact English text, so a sentence without an entry stays in English.
- Work through `_drafts/privacy-check-before-publishing.md` before each App Store submission. It lists what to verify, the suggested App Privacy answers and the decisions still open.
- Have someone who knows Mexican data-protection law review both pages, especially the Spanish.

When someone asks to see, correct or delete their waitlist data, find their row in the Sheet and update or delete it.

## Writing copy for the page

- **Plans, not games.** masUNO is broadening from pickup sports to activities in general (sports and esports today, then things like hackathons). User-facing copy says "plan" (Spanish "plan"), never "game" or "reta". Sport-specific wording is fine only where the activity is known to be a sport, like Ricardo's 3v3 in the story section. The hero covers the app's whole catalog: 5 sports and 15 esports (Valorant through Marvel Rivals), each in its own color (`--valorant`, `--gta6` and so on) and each with a line in the host's speech bubble. Esports share the screen art (`#court-screen`) and are laid out by team size (`data-team` on the chip), not per game. The activity switcher has one segment per kind (`data-kind` on each chip): only the kind on the court shows its dots, and the other folds into a "Sports" or "Esports" label, as on the app's first onboarding screen. Esports lead: the hero loads on Valorant and plays the esports before the sports. They also show as the Valorant pin on the demo map and in the esports-first copy (the "What can I find on masUNO?" and "Isn't this just Discord?" FAQs, and the hero invite that names Chicago). 1.0 ships with esports, and `privacy.html` covers them: esports interests in the profile, and esports plans played online, which are pinned at the host's campus center as "Virtual".
- **Every year, not just freshmen.** masUNO is for students in any year. Don't describe people as freshmen or first-years, in either language.
- **Where masUNO is opening.** Signup is opening at Tec de Monterrey and in Chicago, starting with IIT, and copy can say so. Nothing is formal with any school: don't name contacts there or say a school has partnered with, endorsed or sponsored masUNO. Don't mention prizes, member counts or waitlist numbers, and don't promise online lobbies or Chicago sign-in before 1.0 ships.
- **Never frame people as lonely.** Don't lead with loneliness stats or "making friends is hard." The angle is the opposite: the plan is looking for *you*, and you're the one they need.
- **Only describe what the app does.** There's no skill-level setting, so don't mention casual vs. competitive. No-shows work like this: when someone drops out of a full plan, the app bumps the plan back to the top of the map on its own (the "Auto-repost" toggle in the Make a plan form, on by default). There's no Repost button for hosts to tap, and push notifications to nearby players or bookmarkers aren't in the first release, so don't mention pings or notifications.
- **Both sides should be visible.** Players are the main audience, but the host's problem (refilling a no-show faster than the group chat) appears in the hero, the story section, the "I need players" tab and the FAQ. Keep it there when you change things.

## Language

The English source copy stays in the HTML and in the runtime messages at the top of `script.js`; Spanish translations live in `i18n.js`. Spanish-language browsers get Spanish automatically and all other browsers get English. The EN/ES header toggle overrides detection and stores the choice in this browser's `localStorage` (`masUNO-language`). When adding visible copy, keep the English source in the HTML and add its Spanish equivalent to `i18n.js`.

## Still to decide

These come from the open decisions in DESIGN.md and show up on the page:

- **Campus list** in the signup popup (Tec de Monterrey, IIT, UIC, Princeton and DePaul for now). Marked with a `TODO` in `index.html`.
- **Wordmark:** written as `masUNO` in the nav and footer.
- **Example number:** "4 min walk" in the demo plan cards is illustrative. Swap in real examples from testing when available.

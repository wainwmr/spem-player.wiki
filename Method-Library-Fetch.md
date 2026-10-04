# Method: Library fetch

```text
library-fetch <doi-or-title>
```

Retrieve a paper or book that a publisher will only serve to a signed-in
member of the University of Bath. Cross-project: written in Attenuate's
retrieval work, but the traps are generic browser automation and bite anywhere.

## Steps

1. **Check the preconditions** below. Do not start a run degraded. Where the
   debugging Chrome is simply not running, start it yourself; ask Andrew only
   in the one case you cannot fix (precondition 1).
2. **Acquire the browser** with `acquireBrowser` so the CDP attach is preferred.
   Never call `launchPersistentContext` directly.
3. **Walk the route the record's kind calls for**: publisher-with-institutional-
   access, book, or neither. They are set out under "The routes that work".
4. **CLICK THE CONTROL; DO NOT REQUEST THE ADDRESS PRINTED ON IT.** This is the
   single rule that explains most reported failures. Publishers mint a one-time
   token on the click, or wire the control to a POST form, so the address by
   itself returns 403, an HTML shell, or 175 bytes of nothing, and that reads
   exactly like a paywall. Click, then take whatever the click produced. Trap 9
   carries the detail and the exceptions.
5. **On a failure, say which of the three "cannot" it is** (nothing to fetch, no
   identifier, refused) before reporting it. They read alike and want different
   responses. Rule out step 4 first: on 2026-08-18 five records read as refused
   and every one of them was this mistake.
6. **Before concluding anything from a page, poll it.** Trap 1 exists because
   this step was skipped.

## Which browser, and why it matters more than the route

Three ways exist to browse as Andrew. They have different powers and picking
the wrong one produces a failure that looks like the site refusing you.

- **CDP attach to his Chrome (`_browser.cjs`, port 9221).** Real fingerprint,
  real extensions, so it passes bot managers that refuse a scripted browser.
  **Prefer this.** Its profile is `C:\Users\Andrew\chrome-debug`.
- **The fallback persistent profile (`bath_profile`).** Carries the UoB SSO
  cookies, so EZproxy and library routes work on it, but a fresh fingerprint
  that discovery sites distrust, and its traffic rides the VPN.
  **`acquireBrowser` no longer falls back to it: it throws** (Andrew,
  2026-08-17). Work that genuinely needs no institutional access opts in with
  `allowFallback: true` and its own profile directory.
- **Firefox-cookie transplant (`method-auth-browse.md`).** Reads his live
  Firefox cookies into a headless Chromium. Use where the site is logged in
  *in Firefox* and no bot manager is in the way.

**The attached Chrome is not his everyday profile and cannot be.** Since Chrome
136 the remote debugging port only opens when a non-default `--user-data-dir` is
also passed, so the browser we can attach to necessarily starts with none of his
logins. That is the whole reason a run can have his fingerprint and still be
refused (established 2026-08-15). The cure is a one-off: sign in to Bath once in
that profile and let Chrome save the credential, after which
`_bath_signin.passBathSignIn` clears a wall unaided. Before that it fails all
three of its routes because the store is empty, which reads as the routes being
broken.

## Preconditions, checked not assumed

1. Something answers on 9221: `curl -s http://127.0.0.1:9221/json/version`.
   **If nothing does, start Chrome and re-probe.** `acquireBrowser` does this
   for you: it runs Andrew's `Chrom 9221` desktop shortcut and waits for the
   port to answer, so there is nothing extra to call. The shortcut is the
   single source of the flags, so this cannot drift from what he launches by
   hand.

   **Ask Andrew only when a blocking Chrome profile is open.**
   `acquireBrowser` checks the running profile and starts the port-specific
   shortcut when another automation profile is the only Chrome running. A
   Chrome on the requested user-data directory with a dead debugging port,
   Andrew's everyday profile, or an unreadable process state blocks that
   launch. Do not close his browser: the open tabs may be unsaved work. Ask
   him to quit it and wait. (TELE, 2026-08-17; corrected for separate
   automation profiles on 2026-09-08.)
2. **The VPN: settled, and no longer your problem.** Split tunnelling is on in
   exclude mode with the automation Chrome excluded (Andrew, 2026-08-15), so
   retrieval traffic leaves on his real home address while the rest of the
   machine stays inside the VPN. **Do not disconnect his VPN to fetch a paper.**
   See `using-this-machine.md`.

   **The exclusion covers the automation Chrome ONLY, and that has teeth.** A
   script that launches its own Playwright profile instead of attaching over CDP
   is not the excluded application, so its traffic rides the VPN and arrives from
   a Proton exit. Measured by OTIS on 2026-08-15: the CDP Chrome left on the home
   address 217.42.247.41 while `bath_profile` traffic rode the VPN at
   146.70.179.22, "which is exactly what Elsevier's CDN captcha'd tonight". So
   attaching over CDP is not only about cookies and fingerprint; it decides which
   address the publisher sees.

   **Re-measured by TELE on 2026-08-17**, both halves minutes apart on the same
   machine: a site saw the attached Chrome as 217.42.247.41, Andrew's home
   line, and a `launchPersistentContext` run as 159.26.106.79, a Proton exit (a
   different one from August's, since the VPN server varies). The ROUTING claim
   is therefore confirmed twice, on two days, by two agents. The separate claim
   that a VPN exit *causes* more anti-bot challenges is still untested: it
   rests on one association, and the rule written from it was retracted.

   A `launchPersistentContext` fetch silently opts out of the
   split-tunnelling arrangement Andrew set up for exactly this.

   The history, because a superseded rule is still written in two projects'
   instructions: on 2026-08-14 an IOP fetch failed and was recorded as "IOP
   refuses VPN exit addresses", and I wrote "the VPN must be off" from it. On
   2026-08-15 the same paper came down **with the VPN connected**. Two things
   differed between those runs, not one, and the sign-in is the likelier cause.
   The exit-address question was never settled and is now moot.

   **The exclusion can break while Proton keeps running, and only a full quit
   of Proton cures it** (TELE with Andrew, 1 October 2026). Every page, a bare
   IP address included (`https://1.1.1.1/`), failed inside Chrom 9221 with
   `net::ERR_ADDRESS_INVALID`, while local addresses (the router, the Pi-hole)
   and Brave, which rides the VPN, worked. Proton's log
   (`%LOCALAPPDATA%/Proton/Proton VPN/Logs/client-logs.txt`, times in UTC)
   showed Chrome working while the VPN was off that morning and failing from
   the moment it was connected (12:48 BST), on three servers. Reconnecting did
   not cure it, switching split tunnelling off did not cure it, and restarting
   Chrome did not cure it. Quitting Proton VPN completely from its tray icon,
   starting it again and switching split tunnelling back on did: Chrome then
   worked and left on a different public address from the VPN's (145.40.129.138
   against the VPN exit 194.36.110.134), so the exclusion was working again.
   The cause is not known; an r/ProtonVPN report of the same symptom is dated 6
   September 2026, and Andrew sent Proton a bug report (ELSA, job 406,
   `Refit/temp/artefacts/ELSA-protonvpn-split-tunnel-job406.md`). Probe a
   neutral address before blaming a site; if the bare IP fails too, ask Andrew
   to quit Proton VPN fully and start it again.

3. **NetShield is malware-only** (Andrew, 2026-08-15). It previously blocked ads
   and trackers, which its own page warns can stop a site loading properly, and
   a half-loaded publisher page fails exactly like a paywall. If a fetch fails
   oddly, check this has not been turned back up.
4. The `chrome-debug` profile holds his UoB credential.

## The routes that work

- **Publisher with institutional access (Nature and friends).** Article page,
  "Access through your institution", the publisher's WAYF, type
  `University of Bath` (see the typing trap below), then the Bath wall clears
  from the saved credential. Then fetch the PDF from inside the loaded page so
  the request is same-origin (`passA3_cdp_fetch.cjs` is the worked example).
- **A robot check on the way in is clicked by POSITION, not by locator**
  (TELE with Andrew, 6 September 2026, established 13:12). On
  ScienceDirect's "Are you a robot?" page a locator finds no checkbox,
  because the Cloudflare widget hides itself. The way through: screenshot
  the page, find the "Verify you are human" box in the image (the left of
  the Cloudflare panel), convert image pixels to CSS pixels (divide by the
  devicePixelRatio, 1.25 on this laptop), and send a mouse click at that
  spot. Andrew's measure: it passes about nine in ten. The article page
  then offers "Access through The Library | University of Bath" beside
  "Purchase PDF" (ScienceDirect remembers the institution): one click, and
  a live Bath session goes straight to the full text with "View PDF"; when
  the Bath wall does appear it is the pre-filled form and Enter
  (`_bath_signin.cjs`). A captcha the click does not pass goes to Andrew's
  list, never a retry loop. The worked scripts of that day are
  `sd_click_xy.cjs` and `sd_bath_access.cjs`.
- **A book.** Bath Primo search, **sign in to Primo itself**, "Online access",
  the provider link (Ebook Central and the like), reject the consent overlay,
  then the download control. A DRM-free title offers the PDF directly; a DRM
  one asks for a loan period first.
- **A chapter through Knovel (including conference proceedings).** Open the
  Bath library catalogue (Primo), **sign in to Primo itself**, and search the
  chapter or book title. Choose "Online access", then the Knovel provider
  link. Knovel opens the whole book in its reader: use the navigation pane
  (table of contents) to find the chapter, then the reader's download control
  to save that chapter's PDF. Knovel serves conference proceedings as
  "books", so use this route for proceedings chapters too. Read every
  provider Primo offers if Knovel does not hold the title.
- **Nothing works: the library step, then the request** (Andrew's 9380 and
  [GM], 19 September 2026; the trial is NORA's job 73 on A147). First search
  Bath Primo signed in as Andrew (the current interface is `/nde/`; submit the
  pre-filled Bath form with Enter, type no password) by the chapter title, the
  parent book's title and the DOI, with **Expand My Results** on before
  recording "not found": the first search hides records Bath does not hold.
  Class the answer A (found, online access offered), B (found, no access for
  Bath) or C (not found). For A, expand the record's Links and follow every
  source, not the first; a repository link marked "UGent only" or a book
  record's table of contents is not access, and the indexing-source facets
  (ProQuest, EBSCO, Taylor and Francis) are not a provider list. If A is
  exhausted, or B or C: from the exact chapter record, Requests, "Request this
  from another library", Request. The form fills itself from the record
  (book, author, edition, ISBN, publisher, year, chapter, pages; choose
  Digital); there is no DOI field, so put the DOI in Comment. It ends in a
  personal copyright declaration (non-commercial research, no earlier copy,
  not passed on, no colleague requesting the same): **for V25 records an agent
  ticks it and sends** ([GM]); for any other project the request waits for
  Andrew. At most ten requests a day fleet-wide, one line each in
  `Attenuate/temp/artefacts/ill-requests.log` (date, record, status,
  reference), the reference kept as a NOTE on the record, and a request counts
  as sent when its confirmation screen has been read. **The account's requests
  list under-reports requests made from a catalogue record**: six of ten such
  sends on 20 September 2026 never appeared in it although each confirmation
  was read (QUINOA, job 83), so an absence from the list is not a failure to
  send and nothing is resent on that reading. Check the account's existing
  requests first so a record is never requested twice.

  **The Bath Primo (NDE) session is tab-scoped (QUINOA, job 170, 2026-09-29).**
  The session belongs to the tab that signed in: a new tab meets the sign-in
  list ("SIGN IN USING: UNIVERSITY USERNAME AND PASSWORD") on every account
  address, whatever the route or parameters, because the prefill gesture is
  the person's and a fresh tab has none. A worker therefore uses the
  already-signed-in tab, found as the tab whose address holds both
  `/nde/account/` and `vid=`, and moves within the account only by the
  page's own links and pagination controls, never by loading an address.
  Every account address needs the `vid` parameter
  (`.../nde/account/requests?lang=en&vid=44BAT_INST:NDE`); the bare requests
  address fails with "Failed to load view configuration". The requests pager
  is a sliding window: it shows the current window's numbers plus a
  `previous_page` arrow (`data-qa="previous_page"`), so walk back to page 1
  with the arrow, not a "1" button. Each Delivered ILL row carries its own
  Download control (`data-qa="request-item-download-btn"`), whose click
  produces an ordinary browser download; collect it off the context per trap
  16. **Whole physical books
  find no lender**: three of three inter-library requests for a whole book came
  back "Locate failed" on 19 and 20 September 2026 (A161, A183, A246); where
  Bath holds a copy that is on loan, place a hold on it instead (A252, 20
  September), which costs no request slot. **A whole book Bath does not hold is
  not requested** (Andrew's [GW], his thumb on TELE's 9485 at 11:42
  BST on 20 September 2026): log it `whole-book-not-requested`, leave it for the
  retrieval cutoff, and give the day's slots to chapters and articles, which do
  arrive. **The UN iLibrary renders a chapter
  but serves no file**: its reader's download control produces no traffic, the
  docserver path answers HTML and the EZproxy host 404s (B768, 20 September);
  treat it as access without a file and go to the request. **The VLeBooks
  reader's Print to PDF produces an image-only file** (B960, 20 September): it
  verifies by eye, `verify_incoming.py` cannot text-match it, and quotation
  from it needs OCR, which is not installed. **Two tabs on one host defeat a
  tab match by host** (`pages.find` on `/sciencedirect/` took the wrong
  paper, B2639, 20 September): pick the tab by the article's own identifier
  in its URL, not by host alone.

Read **every** provider a Primo record offers, not the first: a record often
lists several and only one serves the file (Andrew, 2026-08-15).

- **A publisher's own reader refusing is not the work refusing: look for
  another publisher of the same work.** A book can be co-published, and the
  co-publisher may serve plainly what the original hides behind a viewer.
  Wiley's `doi/epdf/` reader would not give up chapter 4 of *The Economics of
  Climate Resilience* by any route tried, while the same chapter sits on IEEE
  Xplore behind an ordinary PDF control (B654, 2026-08-18). A title search on
  Google Scholar is what surfaces the alternative, and it found this one in
  seconds; the DOI alone will not, because it resolves only to the publisher
  that minted it. The same move found B512 the same day, from a third-party
  copy after the publisher's page returned file-not-found.

## The traps, each of which disguises itself as something else

**Find yours by symptom, not by title.** You know what you are seeing; you do
not know what it is called. Added 2026-08-24 after MAURA spent an evening
rediscovering trap 14, having read the pointer to this file at boot, four hours
before the knowledge was needed.

- The script says a page has no download control, or no controls at all →
  **1** (read once and concluded), **15** (Cloudflare still running)
- A click seems to do nothing, or times out → **4** (consent overlay
  swallowing it), **5** (`locator.click()` hangs), **2** (a sign-in modal is
  in front of it)
- A download never fires, but the browser clearly got the file → **16** (it
  landed on another tab), **14** (it is in the viewer)
- The script reports "no PDF link" on a Wiley or AGU page that plainly has a
  PDF button → **17** (the buttons are decoys; the file is at `/doi/pdfdirect/`)
- `page.goto()` threw and you recorded a failure → **18** ("Download is
  starting" means it worked)
- The tab looks empty, with only a `pdf_embedder.css` link →
  **14** (browser furniture is invisible; the bytes are not)
- The address printed on the button returns 403, or HTML, however good the
  session → **9** (one-time token; fetch what the click PRODUCED), **8**
  (signed watermark host)
- A `.pdf` link returns 175 bytes, or an app shell → **10** (it is a FORM),
  **12** (DSpace app shell)
- A file arrives, passes `%PDF`, and is the wrong document → **7**
  (`citation_pdf_url` lies on AMS, Wiley and AGU)
- A request works in the browser but not from the script →
  **11** (a Playwright request context carries no library session)
- A provider link opens a new tab and the original read goes stale → **3**
- The whole run is refused and a fresh profile is suspected → **6** (a
  persistent profile has one owner)
- An automation Chrome gets "Access Denied" with an Akamai reference number,
  and a plain request gets the same → **19** (relaunch the window; the refusal
  is per session, not per network)
- EVERY page fails in the automation Chrome with `net::ERR_ADDRESS_INVALID`,
  a bare IP address too, while Brave works → not a site at all: Proton VPN's
  split-tunnel exclusion of Chrome has broken; Andrew quits Proton fully and
  starts it again (Preconditions, point 2)
- A search page GETs as a shell with no results the site plainly found →
  **21** (the results arrive by the page's own request; capture and replay
  it), **20** (a cookie wall or a load-more button)

1. **Reading a page once and concluding.** A publisher's bot check and a
   self-clearing interstitial look identical for the first seconds. Read at five
   seconds and you report a wall that is not there; TELE did exactly that on
   Wiley on 2026-08-15 and had to withdraw the claim. Poll to at least the
   `AUTO_CLEAR_GRACE_MS` of 12 seconds that `passA3_cdp_fetch.cjs` already uses.
   **Confirmed again on SSRN, 2026-08-25, and it was the whole story there.**
   SSRN was recorded as a paywall and suspected of bot protection. It is
   neither: the page loads unchallenged with "Download This Paper" on it, and
   renders that control shortly after first paint. A reader that measured the
   DOM once, five seconds in, reported "no PDF link found on the page" about a
   page that had one, and 27 records were written off on that basis. **Poll for
   the control instead of reading once**: `bath_sso_fetch.cjs` now retries the
   search every 2.5 seconds for 30 seconds before concluding. B877 and B883
   came down on the first attempt afterwards, needing no proxy and no sign-in.

2. **A sign-in that opens a modal.** Primo's own sign-in raises a method list
   that then intercepts every later click, so the symptom is "cannot click
   Online access" rather than "you are not signed in". Its top option is
   "University username and password". The keyboard reaches it when the mouse
   cannot. The Bath username is exactly `akw37`, never `akw37@bath.ac.uk` or
   any email form, and **a worker never types in that form**. The automation
   profiles hold the credential saved. If the form comes up pre-filled (a
   username and a 13-character password), click LOGIN. If either field is
   empty or the password is shorter, take the saved entry from Chrome's
   popup, which is Chrome's own window outside the page: a page screenshot
   does not show it and a page click cannot reach it, so this part runs
   through `~/.local/bin/desktop_drive.py` (a screen screenshot and a real
   click). The sequence, proved on Chrom 9219 with Andrew watching
   (19 September 2026, his 9445 to 9453): empty both fields (through the
   page, no keyboard); `desktop_drive.py click` in the username field;
   `desktop_drive.py shot` and read it, the popup shows the row `akw37` with
   the password dots beneath; `desktop_drive.py click` on that row; read the
   form back, username `akw37` and a 13-character password; click LOGIN.
   The popup appears only when the field is empty. A password shorter than
   13 characters means typing went in and the entry was never taken. While
   an agent drives the window it holds the keyboard, so keystrokes Andrew
   types elsewhere land in the field; tell him before driving and keep it
   short. Earlier readings (press Enter, or type `akw37` and let the browser
   fill the password) are retired: a worker typed into the field and guessed
   the email form twice on Chrom 9221 (his 9394, 9397 and 9411).
3. **A provider link opens a new tab.** Carry on reading the original page and
   it reports the record page again, which looks exactly like the provider
   having no download control. Race `ctx.waitForEvent("page")` around the click.
4. **Consent overlays swallow clicks.** OneTrust lays an invisible filter over
   everything and it re-renders, so dismissing it once per session is not
   enough. Andrew always takes the narrow option: `#onetrust-reject-all-handler`,
   `button.ot-pc-refuse-all-handler`, or the visible "Reject all" text.
5. **Some controls hang `locator.click()`** because Playwright waits for a
   navigation the handler never causes, and the timeout names the control rather
   than the cause. `locator.evaluate(el => el.click())` dispatches it instead.
6. **A persistent profile has one owner.** Launch `bath_profile` (or any
   `launchPersistentContext` dir) while another run holds it and the second
   crashes with "profile already in use", which can surface as nothing more than
   a bare Node version line. Two agents fetching at once is enough to cause it.
   Prefer the CDP attach, which shares one browser, and treat an unexplained
   bare exit from a fetch script as this until ruled out. (TESSA, 2026-08-15,
   from an Attenuate screening-pilot run.)

7. **`citation_pdf_url` can point at the wrong file, and two publishers do it
   in different ways.** The meta tag is the recommended route and it is still
   the right first try, but it is not authority. On **AMS**
   (`journals.ametsoc.org`) the tag points at `/previewpdf/...`, the preview
   endpoint, so a script that trusts it saves a preview and reports success;
   this is what produced three bad Type A texts. The tag also names the
   unproxied host, so following it leaves the EZproxy session. On **Wiley and
   AGU** the tag gives `/doi/pdf/<DOI>`, which is the viewer wrapper and returns
   HTML; the file is at `/doi/pdfdirect/<DOI>` (plain, no `?download=true`,
   which returned HTML on both records tried). Verified by DEBBIE, 2026-08-16,
   on five records.

   The cures differ, and neither is "retry":

   - **Wiley and AGU:** substitute the endpoint. `/doi/pdfdirect/<DOI>` through
     `onlinelibrary-wiley-com.ezproxy1.bath.ac.uk` served both records first
     time.
   - **AMS:** navigating to the download URL bounces back to the article `.xml`
     page even when the URL is right. **Click the control instead**, which is
     the same lesson Attenuate's `CLAUDE.md` records for Elsevier. Locate it by
     href (`a[href*="/downloadpdf/"][href$=".pdf"]`), dispatch the click with
     `el.click()` (trap 5), and take the file from Playwright's `download`
     event. All three AMS records came down first time that way, 3.9 to 8.4 MB
     each, after four navigate-based attempts had failed.

   A `download` event is worth racing alongside the new-tab wait of trap 3: a
   publisher that serves a file rather than rendering it fires the former and
   never the latter.

8. **A PDF URL can render in the browser's own viewer instead of downloading,
   and then neither usual route fires.** Silverchair-hosted publishers (OUP
   among them) 301 the article-pdf URL to a signed watermark host
   (`watermark02.silverchair.com/...?token=...`), which Chrome displays: no
   `download` event arrives, and a `fetch()` from the article page dies on the
   cross-origin redirect. The tell is a tab whose `document.contentType` is
   `application/pdf`. The cure is to fetch `location.href` from inside that
   tab, which is same-origin with the watermark host, and take the bytes from
   there. Wiley society hosts (`rgs-ibg.onlinelibrary.wiley.com`) behave the
   same way through `pdfdirect`. KALI, 2026-08-18: four OUP-family records
   recovered on this route after in-page fetch and navigation-download both
   failed.

9. **The address on a control is not an address you may request.** Silverchair
   publishers mint a one-time token when the control is CLICKED, so requesting
   the URL printed on the button returns 403 or an HTML shell however good your
   session is. The rule is: fetch what a click PRODUCED rather than what a
   control advertises. TELE lost three attempts to this on 2026-08-18
   (OUP chapter, IWA
   twice) before Andrew put it plainly. Where a control is a plain `href` that
   merely refuses to be clicked, navigating the page to that address IS
   equivalent to clicking, and that works (Primo's "Read Online").

10. **A PDF control can be a FORM, not a link.** Fuji Technology Press wires its
    "PDF (0.7MB)" button to a POST carrying hidden `xid` and `doi` fields, so a
    GET of the form's action returns 175 bytes of nothing and reads as a wall.
    Inspect `element.form` before concluding; post its fields from inside the
    page with `credentials: "include"`.

11. **A Playwright request context does NOT carry the library session the page
    holds.** `ctx.request.get()` against an EZproxy or Shibboleth-protected host
    returns the Bath sign-on page, which reads exactly like a paywall. An
    in-page `fetch()` to another origin is blocked by CORS instead. Both look
    like "no access" and neither is.

12. **DSpace 7 repositories serve their app shell on the on-page link.** CGSpace
    and Griffith link to an Angular route that returns **755 bytes of HTML**;
    the tell is that exact size. The file is at
    `/server/api/core/bitstreams/<uuid>/content`, reachable from the item uuid
    the handle redirect gives you. An item with only a LICENSE bundle and no
    ORIGINAL has no document at all, which is an answer rather than a failure.

    **The REST API is not always on the host you are looking at.** A split
    deployment serves the Angular UI from one host and the backend from
    another, so `/server/api` on the UI host returns the app shell and reads as
    a refusal. Natural Resources Canada's UI is
    `ostrnrcan-dostrncan.canada.ca` and its backend is
    `ostr-backend-prod.azure.cloud.nrcan-rncan.gc.ca/server/api` (B753,
    2026-08-18). Learn the backend from the page's own traffic rather than
    assuming: a DSpace 7 UI calls `authn/status` on load, and that one request
    names it. `Attenuate/scripts/find_api.cjs` watches for it.

13. **A FlowPaper reader is not a dead end, and the text layer is the LONG way
    round.** JACKIE's research, 2026-08-18: the document still has to reach the
    browser, so every route is about reading what arrives. **Try the chunks
    first.** The common Classic/Zine setup splits the source PDF and names the
    pattern in the viewer's own config (`PDFFile : 'docs/Paper_[*,2].pdf'`);
    enumerate those addresses, download them and merge with `pdfunite` or
    `qpdf`, and you get the publisher's own PDF. Some setups fetch the whole
    unsplit file in one request. Printing to PDF works where the publisher left
    printing enabled. FlowPaper's **Elements** viewer genuinely resists: it
    renders text as scrambled, domain-locked font objects.

    The text-layer route below is their HTML4 mode and yields TEXT rather than
    the publisher's file, so reach for it after the chunks. UN iLibrary offers
    no downloadable PDF and the file its reader names returns HTML. FlowPaper
    streams the real positioned TEXT as JSON, not page images, so driving the
    reader and capturing those responses recovers the document's own words.
    `Attenuate/scripts/flowpaper_to_pdf.py` rebuilds them into a corpus PDF
    whose first page records that it is our rendering rather than the
    publisher's file. Split each page at the midline first: runs arrive in
    document order, so two-column pages interleave into nonsense.

    **One reader in this family is unsolved, so do not read a failure there as
    your own mistake.** Wiley's `doi/epdf/` viewer holds chapters we are
    entitled to and yielded nothing by the routes tried: requesting the
    reader's own address returns 403, and no PDF response arrives to capture
    while it loads (B162 and B654, 2026-08-18). Printing and the chunk route
    were not tried, so this is one publisher and one unfinished attempt rather
    than a rule.

14. **The browser's own furniture is invisible to you, but the FILE inside it
    is not.** Chrome's PDF viewer toolbar, including its save control, is not
    part of the page, so an open PDF presents as an empty tab with a
    `pdf_embedder.css` link and nothing else. Do not read that emptiness as a
    failed load, and do not read it as a dead end either.

    **The bytes are reachable even though the buttons are not.** The viewer
    fetches the document like anything else, so a response listener sees it
    arrive, with a `chrome-extension://` URL rather than the publisher's.
    `Attenuate/scripts/capture_pdf.cjs` watches for any response whose body
    starts `%PDF-` and keeps the largest. That is how B654 came down from IEEE
    Xplore's viewer page on 2026-08-18, byte-for-byte identical to the copy
    Andrew had saved by hand: same 425,699 bytes, same SHA-256.

    Setting the profile preference `plugins.always_open_pdf_externally` makes
    Chrome download PDFs instead of displaying them, which avoids the class
    entirely; capturing the response is what to do when it is not set.

    **It is now set in the `chrome-debug` profile** (Andrew and MAURA,
    2026-08-24, on U613). Read trap 16 before relying on it: turning the
    viewer into a download moves the problem rather than ending it, because
    the download does not arrive where most of our scripts are listening.

15. **A Cloudflare interstitial is not a refusal: wait it out before you read
    the page.** A "Just a moment..." title means the challenge is still
    running, and a reader that measures the DOM at that moment finds nothing
    and reports a page with no controls. Call `waitOutChallenge` before
    concluding anything, and `isChallenged` afterwards, so a page that is still
    blocked is named rather than mistaken for an empty one. B535's SOAS record
    read as having no download control for exactly this reason, and the control
    was there the moment the challenge cleared, with no clicking involved
    (2026-08-18).

16. **A download does not arrive on the tab you clicked from, and a page-level
    listener misses it silently.** This is the trap that hides behind trap 14's
    cure. Once `always_open_pdf_externally` is set, the click stops opening a
    viewer and starts producing an ordinary download, but the publisher's
    control usually opens a NEW TAB, and the `download` event belongs to that
    tab. `page.waitForEvent("download")` on the page you clicked from therefore
    times out while the file is sitting on disk, and the run reports a refusal.
    A click that silently misses and a publisher that refuses look identical
    from outside, which is what makes this expensive.

    Listen on the whole context, not on one page:

    ```js
    let hit = null;
    const watch = (p) => p.on("download", d => { if (!hit) hit = d; });
    ctx.pages().forEach(watch);
    ctx.on("page", watch);          // tabs opened by the click
    ```

    Belt and braces, and the route that is certain because it needs no
    Playwright event at all: snapshot the downloads folder before the click and
    look for what appears, waiting for the size to settle before reading it.

    Found on Elsevier (U613) on 2026-08-24 with Andrew watching the screen: the
    click landed, `pdf.sciencedirectassets.com` returned
    `application/pdf`, and three separate routes still came back empty because
    every one of them was asking the wrong tab. `Attenuate/scripts/bath_sso_fetch.cjs`
    now does this. The four worked scripts also use the context-wide
    `anyDownload` helper in `Attenuate/scripts/_downloads.cjs`:
    `click_grab.cjs`, `anubis_fetch.cjs`, `passA3_cdp_fetch.cjs` and
    `probe_navigate.cjs`. Check any new fetcher for the page-level form
    before trusting its download verdict.

17. **The Wiley family's visible buttons are decoys, and the file has no button
    at all.** On an `onlinelibrary.wiley.com` article (including the AGU,
    RMetS, WIREs, RSNZ and NYAS society hosts) there are two controls and
    neither yields a file: **"PDF"** points at `/doi/epdf/<DOI>`, an in-page
    reader that downloads nothing, and **"Download PDF"** points at
    `/doi/pdf/<DOI>`, a viewer wrapper that also downloads nothing. The file is
    at `/doi/pdfdirect/<DOI>`, which appears nowhere on the page. Rewriting
    that one path segment for the same DOI is not the forbidden assembling of
    an identifier (trap 7's rule), and the mandatory verification catches it if
    it ever were.

    A reader that looks for `.pdf` or a path ending `/pdf` matches none of
    these, so the honest report is "no PDF link on the page" while a working
    control sits halfway down it. Match `/e?pdf/` as well. A70 and A73 both
    came down this way on 2026-08-24, with Andrew reading the page over the
    agent's shoulder and naming the button it could not see.

18. **`page.goto()` THROWING "Download is starting" is success, not failure.**
    Once the profile downloads PDFs rather than displaying them (trap 14),
    navigating to a direct address starts a download, and Playwright reports
    that by rejecting the navigation. A script that treats a `goto` error as a
    failed fetch discards the file it has just been given. Catch that message
    specifically, and let the download watchers of trap 16 collect the file.

19. **Akamai's bot manager refuses a browser SESSION, not a network, and a
    relaunched window passes.** Symptom: HTTP 403 with `Server: AkamaiGHost`,
    a body saying "Access Denied" and an `X-Reference-Error`, from an
    automation Chrome as well as from `curl`. It is not geographic and it is
    not a paywall. On `imf.org`, 2026-09-02, the first window of the 9220
    automation Chrome was refused on both pages tried, three attempts across
    two sessions. Closing that window and relaunching the same profile from its
    desktop shortcut passed at once, and the relaunched window then held the
    pass; a plain request from the same machine still got 403 at the same
    moment, so the block is judged per browser session. A visit in another
    browser in between (Andrew tried Firefox) made no difference: TELE repeated
    the relaunch with no other visit and it passed again. **A second case the
    same morning has two competing causes and is recorded as such:** CIPFA's
    publications page returned 403 to the same automation Chrome, then loaded
    after BOTH a window relaunch AND Andrew clicking "allow only necessary" on
    its cookie banner, which is stored in that profile. My probe had not called
    `dismissConsent`, so the banner was up throughout the failures. Call
    `dismissConsent(page)` from `_browser.cjs` before reading any page, and
    before blaming a bot manager. Before recording an Akamai-fronted site as
    unreachable, dismiss consent, then try the cheaper step first: open a
    fresh browser context over CDP, `browser.newContext()`, and load the page
    there. On `imf.org` (SAURON, job 13, 2026-09-02) that turned three 403s
    into 200 at once, with no window closed and no peer's tabs disturbed.
    Only if that fails, relaunch the automation window once and
    retry. Stop only the Chrome process whose command line carries your port
    (`--remote-debugging-port=9220`), never a Chrome that may hold a person's
    tabs.

    **When neither works, take the cookie from a browser that has passed.**
    Measured on `imf.org` the same evening (SAURON, job 17, 2026-09-02, with
    Andrew at the keyboard): the fresh context returned 200 and the window
    relaunch did not clear the 403 at all, while Andrew's own Firefox loaded
    the page. The difference was one cookie family. Firefox held `ak_bmsc`
    and `bm_sv` for `.imf.org`, Akamai's bot-manager session cookies, earned by
    ordinary browsing; the automation Chrome held none. Copying them across
    with `python ~/.local/bin/ff_cookies.py imf.org` and
    `context.addCookies(...)` turned 403 into 200 immediately. This is the
    cookie-transplant pattern this estate already uses for SharePoint and Bath,
    applied to a bot manager rather than a sign-in.

    Two further facts about that cookie, both of which cost a run before they
    were understood. **The server rotates it**, so a jar read once goes stale:
    reading five article pages back to back gave 200 then 403 four times, and
    re-reading the jar from Firefox before each request, with about twelve
    seconds between requests, gave 200 every time. And **the transplant needs
    the DEFAULT browser context, not a fresh one**: on this site a fresh
    context renders no results even when it returns 200. Use one remedy or the
    other on this site; combining them gives a page that passes and shows
    nothing.

    **A page can return 200 with its result list missing from the page text.**
    Also `imf.org`: its publications search prints a correct
    `Results 1-10 of 116` line while `innerText` contains no results at all,
    because the list is rendered outside the text layer. A text-based reader
    reports an empty search and looks like a bot block. Read the result
    ANCHORS from the DOM before concluding a search returned nothing, and
    take each item's address from the anchor the search rendered: a numeric
    id assembled by pattern fetched a not-found page here, which is the
    identifier rule in this file applied to a search result.

    **What 6 September established about that judgement (TELE with Andrew,
    6 September 2026, 11:30 to 12:36).** Three dated facts, not a rewrite of
    the above. **(1) The first page is where the judgement happens.** From a
    cookie-less state the site serves the first page and refuses the second
    unless the first page carried a person's interaction (mouse, typing, a
    site search): the site's script judges the browser on that first page
    and writes the verdict into `bm_sv`. A driven tab fails that judgement
    even with the automation marks hidden (`applyStealth`); a person passes.
    **(2) The block is TIMED: about fifteen minutes on the machine's
    address for Chrome, renewed by every refused request.** A fresh
    Incognito window in a different Chrome profile was refused at the home
    page while a phone on mobile data was served; Brave (Chromium) and
    Firefox on the same address with the VPN off were both served (Andrew,
    12:38 and 12:46); and the 9221 Chrome itself was served again at 12:48
    after about fifteen minutes with no refused request (TELE, 12:48). So
    "a relaunched window passes" holds only while the timer is not running:
    every Chrome profile on the machine shares the block, which is not held
    against Brave or Firefox, and waiting it out, another browser, or
    another address gets past it. **(3) The working route is a verdict earned elsewhere,
    then the results service directly.** Earn the `bm_sv` verdict in a
    browser the site does not refuse (Firefox on this machine), move its
    cookies once into the collector, and make every later request to the
    site's results service (for the IMF, the Coveo POST with the token read
    from the page) directly, never a page load, paced.

    Two rules followed on 5 September, and the first was overturned by
    measurement on 8 September. **[BV] approved a cookie-clearing trial**
    on 8 September (TELE's measurement
    `Attenuate/temp/artefacts/TELE-imf-diagnosis.md`): the
    refused state lives in the profile's `ak_bmsc` and `bm_sv` pair, which
    the site issues for two hours; the 9221 profile answered 403 at 14:00
    and 200 at 14:02 with nothing changed but the deletion of its 26 imf.org
    cookies, no person clicked, and the refusal was not shared with the 9220
    profile on the same address. The earlier rule, never clear the cookies a
    person has earned, rested on the 5 September reading that the verdict
    was earned by a person; it was not. What still holds: **stay paced at one
    request at a time**, because the automation Chrome now leaves on Andrew's
    own address (split tunnelling, 8 September), so a burst of refusals is
    held against his home connection. Not yet measured: why a cookie turns
    refusing, and how long a fresh verdict survives repeated fetching.
    The 17 September settled reading below supersedes cookie clearing as the
    default: pace IMF requests and use the eLibrary route when the document
    is needed now.

    **17 September 2026, THE SETTLED READING of the imf.org 403 (RUFUS, job
    778; VERA, job 773; Andrew's 9005 asked for it written here so it is not
    learned a third time).** The 403 from `www.imf.org` is a TIMED PAUSE of
    about fourteen minutes on this address, not a block: a record deferred
    840 seconds by the retrieval runner's pacer (`HOST_BLOCK_SECONDS = 900`
    in `scripts/v25_6_retrieval.py`) was then served its 11 MB document from
    `www.imf.org` itself, with no cookie work, no relaunch and no person.
    Every refused request renews the timer, so a burst is the one thing that
    makes the site unreachable. Three rules follow. (1) An IMF pass is run
    PACED, one attempt then the pacer's wait, and a quiet fetch log during
    the wait is not a stall. (2) The no-gate route for a record that must
    come now is the IMF eLibrary by DOI: resolve `10.5089/...` through
    `doi.org` and accept the eLibrary page only when its `cid=` equals the
    trailing id of the record's own `www.imf.org` landing address (IMF series
    titles recur yearly, so a title search alone files the wrong year); the
    PDF is the page's `/downloadpdf/` path. (3) A fetch-log row that reads
    "no PDF link found on the page" and was written before 17 September 2026
    is a refusal the runner mis-named; from that date the runner records
    `refused` with `HTTP 403, <n> bytes`. What is NOT needed: Andrew's own
    connection, a VPN, clearing cookies, or re-pointing every IMF record to
    a DOI.

    **11 September 2026: the route that fetches the documents without the
    gate at all (ZIMI, jobs 552, 555 and 559; Andrew's 8570).** Two passes
    through `www.imf.org` that day got one document and three refusals: a
    scripted Firefox launch renews `ak_bmsc` and `bm_sv`, the next fetch is
    served, and the one after is refused. The documents also live on the
    IMF eLibrary, a different host: a Crossref title match gives the record
    its DOI, the DOI renders at `www.elibrary.imf.org` in the real-profile
    Chrome with no bot gate and no sign-in, and the full text is the page's
    PDF path with `/downloadpdf/` in place of `/previewpdf/` (the page's own
    link is the two-page preview). Three records were settled that way in
    the probe and the rest of the population followed. The Bath proxy has no
    entry for that host. **Try the publisher's other hosts (the eLibrary, the
    DOI landing page) before any route that needs a person.** And the
    standing lesson, in Andrew's words: the claim that "a real user would be
    needed" has been made often on this site and the record holds no
    measurement that supports it; 8 September showed a cookie refusing with
    no person involved, and 11 September showed the fetch refused after a
    person-free renewal and served from another host. State "a person is
    needed" only with the measurement that shows it.

20. **A search with no working page parameter may page by a LOAD MORE button,
    and a results list that reads as empty may be behind a cookie wall the
    dismisser does not know.** Two cases, both 2026-09-02, V2.4 institution
    trial. IPCC: `ipcc.ch/search/?search=TERM&page=2` returns the first set
    again, so the search read as unwalkable; Andrew found the page's LOAD MORE
    button appends the next ten per click, and a CDP click loop
    (`page.getByText(/load more/i).first().click()`, then a wait) walked it:
    13, 23, 33, 43 results after three clicks. Before recording a search as
    unpaginable, look for a load-more or show-more control and click it.
    Deltares: an unanswered Cookie Information banner returned its own text as
    the page, so `"adaptation finance"` read as zero results across two reads;
    `dismissConsent` now knows that banner (`#declineButton.coi-banner__decline`).
    When a site's list reads as empty, print the page text first: a consent
    banner's words there mean the wall, not the site, answered. Add the
    banner's decline selector to `CONSENT_SELECTORS` in `_browser.cjs` rather
    than clicking it ad hoc.

21. **A site that draws its results with JavaScript is read by capturing
    the request the page sends, never by fetching the HTML** (TELE with
    Andrew, 6 September 2026, established 11:35 to 14:30 on six sites). A
    plain GET of such a search page returns a shell with no results: the
    results come from the page's own request to a results service, which
    usually carries a key or token the page holds (the Bank of England's
    Cludo search sends `authorization: SiteKey ...`; the World Bank's sends
    `ocp-apim-subscription-key`; the OECD's is a plain GET to
    api.oecd.org). The drill: open the page in the attached Chrome, record
    every request matching the service's host (method, address, body,
    headers), read the response shape, then replay from inside a page on
    that site with the same headers, or with a direct navigation for a
    GET. Three scripts do this: `site_capture.cjs` (open, record, dismiss
    the banner, screenshot, print JSON with the calls and their JSON
    responses), `site_replay.cjs` (replay a request from inside a page on
    the site; `fetch` with the page's origin; no `credentials: "include"`,
    which fails against a wildcard CORS header), and `site_get.cjs`
    (navigate a tab straight to a JSON address and print the body), all in
    `~/.local/bin/`. The sibling trap: a bare `fetch` from the page with
    `credentials: "include"` reports "Failed to fetch"; drop it.

22. **A Bath wall is not an empty document page.** The fetcher records
    `proxy-login-page` for an unresolved Bath/proxy sign-in and `library-menu`
    for `login.ezproxy1.bath.ac.uk/menu` (IRIS, job 46, 18 September 2026).
    Read the actual page before concluding that no PDF is offered. If the
    saved credential does not clear the sign-in, stop that route and retain
    its wall name; neither page is `nothing-to-fetch`.

    **Resolve the DOI in the real browser before choosing a proxy host when
    the plain resolver fails.** A connection reset or a bot-manager redirect
    gives no publisher host to proxy. Open the DOI directly in the attached
    Chrome, read the landing host, and let that host select the route. A
    bot-manager landing gets one retry after the runner's existing host pause,
    then remains a recorded wall. Do not wrap the unresolved DOI in the Bath
    login URL: that fallback produced the library-menu failures in job 45.

    **Project MUSE's Friendly Captcha gets one position-based click per page.**
    Capture the screenshot and device-pixel ratio, locate the visible widget's
    checkbox, convert screenshot pixels to CSS pixels, and click once. If the
    challenge remains, record `captcha` and leave that record for Andrew's
    list. A verification page is not evidence that the article has no file.

**Verify against the record, not against `%PDF`.** A preview and a supplement
are both valid PDFs. Read page 1 for the title and first author, count the
pages, and check a body section (introduction, methods, results) exists.
Crossref's `page` field gives the expected length for free: 66-85 means 20
pages, and a 2-page file is a preview. All five of the records above passed
`%PDF` in the run that produced the bad texts.

**Do not trust a fetch script's own "is this a PDF" check over `curl`.** TESSA
saw `stealth_fetch.cjs` reject a Copernicus PDF that plain `curl` served
correctly. When a byte check and a manual fetch disagree, the check is the
suspect.

1. **A `passBathSignIn` failure is not evidence that signing in is impossible**
   (QUINOA, 2026-08-18). She found the Bath form already filled by the profile's
   password manager, one Enter from clearing, while `_bath_signin.passBathSignIn`
   reported failure. Callers trust that verdict, and a caller who believes
   sign-in failed records the record as unreachable, so the cost lands as a false
   "cannot be had" rather than as a visible error. Read the form's state before
   believing the helper: if it is pre-filled, press Enter and carry on. This is
   the likeliest mechanism behind the Type A records logged as unretrievable in
   an earlier window that Andrew then fetched in one click each.

2. **NOT ESTABLISHED can mean the test cannot see the session, not that there is
   none** (QUINOA, 2026-08-18). **There are two routes to entitlement at Bath and
   they end differently.** EZproxy rewrites the publisher's hostname, so the
   proxied host is still in the final URL. A federated Shibboleth sign-in goes
   out to `auth.bath.ac.uk` and back, and lands you on the **direct** publisher
   host, which is what Wiley and others use. The warm-up's URL test looks for the
   proxied hostname in the final URL, so it recognises the first route and reads
   the second as NOT ESTABLISHED. **The entitlement is live either way**: B187,
   `10.1111/j.1467-7660.2012.01767.x`, had been recorded `refused` and returned
   HTTP 200, 613 KB and a `%PDF-1.4` header immediately after a Shibboleth chain
   completed. A run that trusts the URL test will stand down holding a working
   session. Try the fetch before believing the test.

3. **The other half of note 2: an unproxied final URL is AMBIGUOUS, and the
   discriminator is whether a sign-in happened.** Note 2 covers the case where
   a Shibboleth chain completes and lands you on the publisher's direct host
   with a live entitlement. The opposite case looks identical in the address
   bar: the publisher is not configured in the proxy at all, so the proxy
   passes the request straight through and you arrive with no entitlement.
   **Arriving directly, having signed in to nothing, is the not-configured
   case.**

   Bath's proxy sometimes says so in words, which is the strongest evidence
   available: "Library proxy unknown website. The website you are attempting to
   access is not configured for access via the Library proxy server." Andrew
   hit that on `trnews.org` and reported it to the library (2026-08-18). It is
   their configuration gap rather than a retrieval failure, so the record
   belongs with a human rather than in a retry loop.

   Two weaker tells, worth reading together, from `pm-research.com` the same
   day: the page never says "You have access", and a download control's sibling
   carried the class `inaccessible-pdf-issue`. Neither settles it alone.

## Verifying a file that carries no text

The verification routes above that identify a document read text: the title on
page 1 and the byline. **A scanned deposit defeats those**, leaving only the
page count, which tells you the file is the right length and nothing about what
it is. The failure is quiet. The file opens, the header is `%PDF`,
the page count is right,
and the extractor returns nothing to check the title against, so a script that
trusts its own text check records the file as verified.

**Read the page as an image instead.** `pypdf` exposes the images embedded in a
page, so page 1 of a scan can be written out and looked at directly. No OCR
toolchain is needed and it takes about a minute:

```python
from pypdf import PdfReader
reader = PdfReader(path)
for index, image in enumerate(reader.pages[0].images):
    pathlib.Path(f"p1_{index}.jpg").write_bytes(image.data)
```

Then open the file and read the cover. Worked case, 2026-08-18: Attenuate's
B742, a 112-page scan of a climate-smart agriculture investment plan, retrieved
from a repository on a metadata title match with nothing in the document to
corroborate it. Page 1's images carried the Nigerian coat of arms over the
plan's title, which confirmed the record.

**A whole-document character count is not a test for this.** That same file
returns 333 characters across 112 pages, which passes any threshold set for an
empty file. Judge text per page: a document whose median page yields almost
nothing is a scan, whatever the total says. The B742 scan was caught because its
title match failed, not because its text check worked, and that is luck rather
than a check.

**Two diagnoses look alike here and are not.** An encrypted flag alone
does not mean the PDF is locked. Try `reader.decrypt("")` and then
extract text. If the empty password fails, record that a user password is
needed; if it succeeds but text is sparse, test for a scan.

## Reading a scan's content, not just its cover

Verifying identity (above) reads one page. Reading content reads a section
range, and page-by-page image extraction does not scale to that: pypdf's
`page.images` found images on only 3 of B742's first 12 pages, because inline
or JBIG2-encoded images do not surface there. **Render each page to an image
with PyMuPDF and read that directly:**

```python
import pymupdf
doc = pymupdf.open(path)
doc[i].get_pixmap(dpi=110).save(f"p{i+1:03d}.png")
```

110 dpi is enough for clean print. Find the contents page first, then read
only the sections the question needs: a 112-page investment plan answered its
assessment questions from about 35 of them (worked case, 2026-08-18: B742's
content read this way, transcribed to a text file for the assessor, with the
read and unread page ranges named at the end). The printed page numbers may
match the PDF page indices; when they do, section targeting is free.

**Try OCR first when a toolchain exists** (`ocrmypdf`, tesseract): it leaves a
searchable text layer that reading cannot. On a machine with neither, the
Windows WinRT OCR engine is the tempting third route and failed to initialise
cleanly under both pwsh 7 and Windows PowerShell 5.1 on 2026-08-18 (engine
constructed, zero characters returned); do not sink time into it when
rendering works.

## When a record cannot be had, say which kind of cannot

The three are different and get confused, so state which one:

- **Nothing to fetch.** A Nature comment carries no abstract by kind; the page
  returns 200 and is simply empty of the thing you wanted.
- **No identifier.** A record keyed by title with no DOI anywhere in the data
  has nothing for an automated route to resolve. The Ackerman book is the
  worked case.
- **Refused.** The chosen browser route received a 403 after the page and
  download control were checked. Record the host, route and response; rule
  out the click, session and bot-manager traps before deciding whether Bath
  lacks access. After authorised routes fail, follow the project-specific
  request rule.

## Composing a batch for a human: re-measure before you hand it over

A record reaches a human's list because you measured an obstacle. That
measurement has a time on it, and the obstacle may not outlive it. Re-run the
check at the moment you compose the batch, not when you first hit the wall: a
rate limit, a bot challenge and a queue-length refusal can each lift without
anyone acting, so a page that refused you an hour ago is not evidence about
the page now.

The worked case (2026-08-18). Ten records went to Andrew and his verdict was
that two of them were mine to do. Both were held back because that publisher
had served me a crawl-prevention page. By the time the batch was written the
block had lifted, so the entry cost him attention on work I could have done
and returned nothing we did not already know.

The cheap form of this is one navigation per held-back record while you write
the list. Where a record survives the re-check, say in the batch what stopped
you and when you last measured it, so the human can tell a live wall from a
stale one.

## Related

- `~/.local/bin/method-auth-browse.md`, the Firefox-cookie route.
- Attenuate `scripts/_browser.cjs` (acquire), `scripts/_bath_signin.cjs`
  (clear a Bath wall), `scripts/passA3_cdp_fetch.cjs` (the worked fetch with
  challenge handling).
- Attenuate `scripts/bath_primo_fetch.cjs` was converted to
  `acquireBrowser` on 17 August 2026. It now uses the signed-in CDP Chrome
  and opens its own tab. Older persistent-profile runs are history.
- `~/.local/bin/desktop_drive.py` drives an ordinary desktop window, the case
  none of the above covers: a window with no debugging port, such as
  RustDesk's, Proton VPN's or a Settings page. Verbs: `screens`, `shot`,
  `click`, `type`, `key`, `windows`, `focus`. It never types a password or a
  code, and Windows' secure prompts (UAC, Hello, the lock screen) are out of
  its reach by design. Written for Andrew's [FQ], 18 September 2026. It is
  also the only route to Chrome's saved-credential popup on the Bath sign-in
  form (trap 2 above), since that popup lives outside the page. `focus` and
  `click` raise the window and take the keyboard from Andrew, so his typing
  lands in the form while an agent drives it (19 September 2026).

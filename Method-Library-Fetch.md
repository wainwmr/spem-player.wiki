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
4. **On a failure, say which of the three "cannot" it is** (nothing to fetch, no
   identifier, refused) before reporting it. They read alike and want different
   responses.
5. **Before concluding anything from a page, poll it.** Trap 1 exists because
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

   **Ask him in one case only: a Chrome is already running.** Chrome ignores
   `--remote-debugging-port` while any Chrome is up, so the shortcut then
   opens a tab in the existing process and nothing ever listens on the port,
   with no error anywhere. The only cure is quitting his browser. **Do not
   quit it for him**, and the reason is not politeness: his open tabs are
   unsaved work you cannot see or restore. Ask, and wait. (TELE, 2026-08-17,
   after Andrew asked why this needed him at all.)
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
- **A book.** Bath Primo search, **sign in to Primo itself**, "Online access",
  the provider link (Ebook Central and the like), reject the consent overlay,
  then the download control. A DRM-free title offers the PDF directly; a DRM
  one asks for a loan period first.
- **Nothing works.** Primo's record page carries "Request this from another
  library". That is an inter-library loan, it takes a day or two by email, and
  **sending one is Andrew's call, not the script's.** Walk to it and stop.

Read **every** provider a Primo record offers, not the first: a record often
lists several and only one serves the file (Andrew, 2026-08-15).

## The traps, each of which disguises itself as something else

1. **Reading a page once and concluding.** A publisher's bot check and a
   self-clearing interstitial look identical for the first seconds. Read at five
   seconds and you report a wall that is not there; TELE did exactly that on
   Wiley on 2026-08-15 and had to withdraw the claim. Poll to at least the
   `AUTO_CLEAR_GRACE_MS` of 12 seconds that `passA3_cdp_fetch.cjs` already uses.
2. **A sign-in that opens a modal.** Primo's own sign-in raises a method list
   that then intercepts every later click, so the symptom is "cannot click
   Online access" rather than "you are not signed in". Its top option is
   "University username and password". The keyboard reaches it when the mouse
   cannot.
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

## Verifying a file that carries no text

The verification routes above that identify a document read text: the title on
page 1 and the byline. **A scanned deposit defeats those**, leaving only the
page count, which tells you the file is the right length and nothing about what
it is. The failure is quiet. The file opens, the header is `%PDF`, the page count is right,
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

**Two diagnoses look alike here and are not.** A reader that reports the file as
password-protected may be wrong: check `PdfReader(path).is_encrypted` before
believing it. An encrypted file cannot be read; a scan can be read, just not as
text.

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
- **Refused.** Signed in, article page reached, and the PDF still returns 403.
  Bath does not hold it. Inter-library loan, and it needs Andrew.

## Related

- `~/.local/bin/method-auth-browse.md`, the Firefox-cookie route.
- Attenuate `scripts/_browser.cjs` (acquire), `scripts/_bath_signin.cjs`
  (clear a Bath wall), `scripts/passA3_cdp_fetch.cjs` (the worked fetch with
  challenge handling).
- Attenuate `scripts/bath_primo_fetch.cjs` predates `_browser.cjs` and calls
  `launchPersistentContext` directly, so it never attaches to the signed-in
  Chrome and it is one source of windows appearing in front of Andrew. Prefer
  `acquireBrowser`.

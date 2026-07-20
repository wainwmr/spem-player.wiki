# Method: Authenticated browse

```text
auth-browse <url>
```

Drive a website as Andrew's already-logged-in session — for example, to read
his GitHub account settings — by transplanting the live browser session's
cookies into a fresh, headless Playwright Chromium. No profile lock, no
closing the user's browser.

## When to use

When automation must act as the logged-in user and a fresh (anonymous) browser
would hit a login wall. Read-only navigation by default; do not perform
destructive actions in someone's live account without explicit instruction.

## Prerequisites

- The target site must be **currently logged in in Firefox**. Firefox stores
  cookies unencrypted, so they are readable read-only even while it runs.
  Chrome/Edge are not used: their cookies are DPAPI-encrypted and their real
  profile will not launch cleanly under Playwright.
- Playwright (node) must be resolvable. `auth_browse.cjs` finds it in the cwd,
  a sibling worktree's `node_modules`, or the npx cache; otherwise install it.

## Steps

1. **Extract the cookies** for the site's host:

   ```console
   python ~/.local/bin/ff_cookies.py github.com --out temp/cookies.json
   ```

2. **Browse with them injected:**

   ```console
   node ~/.local/bin/auth_browse.cjs "https://github.com/settings/profile" temp/cookies.json --screenshot temp/page.png
   ```

3. **Read the result.** The script prints `FINAL_URL`, `TITLE`, and
   `LOGGED_IN_AS` (GitHub's `meta[name="user-login"]`, when present). A
   redirect to `/login` means the borrowed session is not authenticated — see
   the caveat.

4. **Delete the cookies file** when the run is done (`rm temp/cookies.json`).
   It carries live session credentials in plaintext and should not outlive
   the task it was extracted for.

## Caveat — it borrows a live session

The transplant is only as good as the source session. If Firefox is logged
**out** of the site (e.g. github.com's `logged_in` cookie reads `no`), the
injected cookies land logged-out — correct behaviour, not a bug. Log back in
in Firefox, then re-extract. Sessions also rotate/expire, so extract fresh
each run rather than reusing an old cookies file.

## Notes

`ff_cookies.py` normalises two Firefox quirks (cookie `expiry` is in
milliseconds → Playwright wants seconds; `SameSite=None` requires `Secure`)
and is unit-tested (`test_ff_cookies.py`). The two scripts are deliberately
split: a tested Python extractor owns the fragile cookie mechanics, and a thin
Node script does the browser drive.

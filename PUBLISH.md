# Publishing this book anonymously, free

Package contents: `index.html`, `read/` (30 chapter pages), `book.pdf` (213 pp, no author name),
`cover.jpg`, `style.css`, `sitemap.xml`, `robots.txt`, `favicon.svg`.

## Route: GitHub Pages (recommended)

Free, no card, no domain, works from Israel, and the whole book is readable in any browser
plus downloadable as a PDF. Anonymity comes from the account, not the content: the username is
public, the email can stay private, and nothing carries a real name.

1. Create a free GitHub account.
   - Username: this becomes the public web address, so pick something neutral, e.g. `rootsinstonelaw`.
   - Email: any address that can receive the verification mail. GitHub does not show it publicly
     (Settings > Emails > "Keep my email addresses private"), and commits can use the noreply alias.
   - No card, no payment step.
2. Create one public repository named `rootsinstonelaw.github.io` (must match `<username>.github.io`).
3. Upload the contents of this folder to the repository root (drag and drop on the repo page).
4. Settings > Pages > Source: "Deploy from a branch" > Branch: `main` / `(root)` > Save.
   The site goes live at `https://rootsinstonelaw.github.io/` in about a minute.
5. Regenerate `sitemap.xml` and `robots.txt` with the real URL (the build script does this),
   then submit the site to Google Search Console:
   - Add property `https://rootsinstonelaw.github.io/`
   - Verify by HTML file (drop Google's verification file into the repo root) or by the
     `<meta>` tag in `index.html`
   - Submit `https://rootsinstonelaw.github.io/sitemap.xml`
6. Optional: Bing Webmaster Tools accepts the same sitemap.

## What it costs, and what it takes to undo

- Cost: zero. No card, no domain, no hosting fee.
- Stays up: as long as the account and repo exist. Deleting the repo removes the site; Google can
  keep showing cached snippets for a while after that.
- Findability: the title is unique, so an exact-title search should land on it once indexed
  (typically days to a few weeks). "Roots in Stone" alone is already a Scottish history book, so
  the bare title will be contested; the full title and the subtitle will not be.

## Optional second home: Internet Archive (archive.org)

Gives a library listing, a built-in flip-book reader and a second copy Google indexes.

Caveat: archive.org publishes the uploading account's **email address** in each item's metadata
(`uploader` field, visible at `https://archive.org/metadata/<identifier>`). Upload it only from a
throwaway address, never a personal one. Items can be removed by the uploader from
"My uploads > Remove items".

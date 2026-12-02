# WrittenWord — Public Pages

Public-facing legal and support pages for **WrittenWord**, a Bible study app for iPad (NASB 1995 text, interlinear Greek/Hebrew/Aramaic word lookup, Apple Pencil annotations, typed text boxes, highlights, verse tags, bookmarks, notes, cross-references, concordance search, a Home Screen verse widget, and a large-print Simple Mode).

These pages are static HTML served by **Netlify** (project `writtenword`, deployed from this repo's `main` branch) and are the URLs referenced in the app's App Store Connect listing and its About screen.

## Live pages

| Page | File | URL |
| --- | --- | --- |
| Privacy Policy | `index.html` | https://writtenword.netlify.app/ |
| Support | `support.html` | https://writtenword.netlify.app/support.html |

The privacy policy was last updated **November 2, 2026**: automatic diagnostics reports are described as linked to the reader (CloudKit attaches an anonymous iCloud identifier to each), and may note failed saves.

## Updating

1. Edit the relevant HTML file (`index.html` or `support.html`).
2. When changing the privacy policy, also update the **"Last updated"** date near the top of `index.html`.
3. Commit and push to the `main` branch — Netlify redeploys automatically within a minute or two.
4. If a change affects what data the app collects or stores, make sure the App Store Connect **App Privacy** answers and the app's bundled `PrivacyInfo.xcprivacy` stay consistent with the policy.
5. Keep the app repo's copy in step: `PRIVACY_POLICY.md` in [drewsjarrett95/WrittenWord](https://github.com/drewsjarrett95/WrittenWord) holds the same policy text in Markdown. Change both together, with the same "Last updated" date.
6. When a release adds a feature readers will ask about, add it to the feature summary at the top of `support.html` and, if it needs steps, to the FAQ (as with the verse widget).

Both pages are hand-authored HTML with inline CSS (no build step, no dependencies), so they can be edited directly.

## Contact

Questions about the app: [writtenwordsupport@gmail.com](mailto:writtenwordsupport@gmail.com)

---

Bible text: New American Standard Bible, 1995 edition (NASB® 1995), © 1960, 1971, 1977, 1995 by The Lockman Foundation. Used by permission. [www.lockman.org](https://www.lockman.org)

© 2026 WrittenWord

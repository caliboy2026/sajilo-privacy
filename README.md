# Sajilo · Roman to Nepali — Privacy Policy

The single canonical privacy-policy document for two applications that
share an engine and an authorship team:

| Platform | App name | Identifier |
|---|---|---|
| Android | Sajilo | `com.sajilo.keyboard` |
| iOS | Roman to Nepali | `com.romantonepali.app` (host) + `com.romantonepali.core` (keyboard extension) |

Both applications run entirely on-device, collect no personal data,
and require no internet connection. The policy lives in `index.md` and
is published via GitHub Pages at:

**<https://caliboy2026.github.io/sajilo-privacy/>**

The Pages URL is what is submitted to the Google Play Console and the
Apple App Store Connect listings.

## Updating the policy

```bash
# edit the policy
$EDITOR index.md

# update the "Last updated" date in the front matter

git add index.md
git commit -m "policy: <one-line summary of the change>"
git push
```

GitHub Pages re-deploys in ~30 seconds. The URL stays the same so
neither store listing needs to be updated.

Material changes (i.e. anything that changes what the applications
actually do with data) should also be flagged via the in-app "Privacy
policy" view in the next app release.

## Why a dedicated repo

App stores require a public, stable privacy-policy URL on a domain
unrelated to dynamic application content. A small, focused repo with
exactly one document is the lowest-overhead way to satisfy that:

- It is public without exposing source code.
- It is stable across application code changes — the URL never moves.
- It is plain Markdown, so legal review is straightforward.
- It is hosted free of charge by GitHub Pages.

If the policy ever needs to move to a custom domain (e.g.
`privacy.sajilo.app`), the move is a single `CNAME` entry plus a one-
line update in `_config.yml`; the document itself does not change.

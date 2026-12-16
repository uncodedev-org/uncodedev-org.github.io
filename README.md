# UncodeDev free study guides

A plain static website (no framework, no build step on GitHub, no trackers, no cookies): one page per video, each with the guide to read online and the PDF to download.

```
index.html              the list of guides (one card per episode)
ep02/index.html         Episode 02 guide as a web page + download button
ep02/consistent-hashing-guide.pdf
assets/                 logo, fonts (Source Sans 3, JetBrains Mono), site.css
guides.json             one entry per episode (generated)
.nojekyll               tells GitHub Pages to serve the files as they are
```

**Live:** https://uncodedev-org.github.io/ (episode pages: `https://uncodedev-org.github.io/epNN/`, e.g. https://uncodedev-org.github.io/ep02/).
Repo: https://github.com/uncodedev-org/uncodedev-org.github.io (public, GitHub Pages from `main` / root). All links are relative.

## Pushing from this PC

- This folder pushes as the personal account `AsiriZenith`: the remote URL carries the username
  (`https://AsiriZenith@github.com/uncodedev-org/uncodedev-org.github.io.git`) and commits use
  `AsiriZenith@users.noreply.github.com` (set only in this folder's git config, so no work email in a public repo).
- If a push fails with 403: check `AsiriZenith` still has access to the repo, and that the org's OAuth app policy
  (org Settings → Third-party access) is not blocking Git Credential Manager. Then clear the saved login and push again:
  `"protocol=https`nhost=github.com`nusername=AsiriZenith`n" | git credential reject`

## Add the next episode's guide

In `explainer-studio`, after writing `companion/<slug>-guide.md` in Claude chat:

```text
python tools/studio.py guide ep03-xxx            # build the PDF/HTML only
python tools/studio.py publish-guide ep03-xxx    # build + copy into this folder + regenerate index.html
```

Then in this folder: `git add -A`, `git commit -m "Episode 03 guide"`, `git push`. The site updates in about a minute.

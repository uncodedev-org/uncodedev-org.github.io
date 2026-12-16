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

All links are relative, so the site works at `https://uncodedev.github.io/` and at `https://<username>.github.io/uncodedev-guides/`.

## Put it online (once)

1. **Pick the account.** Best: a free GitHub **organization named `uncodedev`** (GitHub → your profile picture → *Your organizations* → *New organization* → *Free*). Then the site is `https://uncodedev.github.io/`. With a personal account instead, the site is `https://<username>.github.io/uncodedev-guides/`.
2. **Create the repository** (it must be **public** for free GitHub Pages):
   - organization route: name it exactly `uncodedev.github.io`
   - personal-account route: name it `uncodedev-guides`
   Leave "Add a README" and ".gitignore" unchecked (this folder already has its own).
3. **Push this folder** (from `D:\my-works\video-lab\uncodedev-guides`):
   ```text
   git remote add origin https://github.com/<account>/<repository>.git
   git branch -M main
   git push -u origin main
   ```
4. **Turn on Pages:** repository → *Settings* → *Pages* → *Build and deployment* → *Source: Deploy from a branch* → branch `main`, folder `/ (root)` → *Save*. After about a minute the site is live at the address from step 1.
5. **Tell the studio the URL** (the per-episode link for video descriptions is `<site>/ep02/`, e.g. `https://uncodedev.github.io/ep02/`).

## Add the next episode's guide

In `explainer-studio`, after writing `companion/<slug>-guide.md` in Claude chat:

```text
python tools/studio.py guide ep03-xxx            # build the PDF/HTML only
python tools/studio.py publish-guide ep03-xxx    # build + copy into this folder + regenerate index.html
```

Then in this folder: `git add -A`, `git commit -m "Episode 03 guide"`, `git push`. The site updates in about a minute.

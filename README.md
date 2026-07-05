# Rupa Sri Desai — Portfolio (static, no build step)

This is a single self-contained `index.html` — no npm, no build tool, no
GitHub Actions. It only reaches out to the internet for two things: Google
Fonts and the Three.js library (both loaded from public CDNs), so an internet
connection is needed to view it, but nothing needs to be installed or built.

## View it locally

Just double-click `index.html`, or open it in a browser.

## Deploy on GitHub Pages (2 minutes, no workflow needed)

1. Create a new repo on GitHub (or use your existing one).
2. Upload these two files to the **root** of the repo:
   - `index.html`
   - `Rupa_Sri_Desai_Resume.pdf`
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **"Deploy from a branch"**
   (not GitHub Actions this time — there's nothing to build).
5. Set **Branch** to `main` and folder to `/ (root)`, then **Save**.
6. Wait ~30–60 seconds, refresh the Pages settings screen, and your live URL
   will appear at the top — something like:
   `https://rupasridesai.github.io/your-repo-name/`

That's it. There is no `npm install`, no dependency versions to conflict,
and no build step that can fail.

## Editing content

All the text (projects, skills, timeline, certifications, AI assistant
responses) lives near the top of the `<script>` tag in `index.html`, in a
few JavaScript arrays/objects: `PROJECTS`, `HIGHLIGHTS`, `SKILLS`,
`TIMELINE`, `CERTS`, `AI_RESPONSES`. Edit those directly and refresh the
page — no rebuild required, since there's nothing to build.

To swap the resume, replace `Rupa_Sri_Desai_Resume.pdf` with your updated
file, keeping the same filename (or update the `href`/`download` links in
`index.html` if you rename it).

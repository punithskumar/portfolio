# Punith Kumar — Portfolio Site

A single-page portfolio site built from your CV. No build step, no dependencies — just `index.html`.

## Before you publish it

Your real experience, engagements, education and contact details are already filled in from
`Punith_Kumar_-Senior_Sales_Engineer.docx`. One thing left to do:

1. **CV download button** — the "Download CV ↓" button links to `cv.pdf`. Export your CV as a PDF,
   name it `cv.pdf`, and put it in this same folder so the button works.

Optional touches:
- The "Selected Engagements" section lists client names without the specific product used on each
  deal (kept general on purpose). Add or remove entries there if you want to feature different wins.
- Certifications are grouped by category rather than listed by vendor name — edit the `Education &
  credentials` section directly in `index.html` if you'd rather show exact certification titles.

## How to host it for free

Any of these work well and cost nothing:

### Option A — Netlify Drop (easiest, no account needed to start)
1. Go to https://app.netlify.com/drop
2. Drag this whole folder onto the page
3. You get a live URL immediately (you can create a free account to keep it permanently and
   set a custom subdomain like `punith-kumar.netlify.app`)

### Option B — GitHub Pages (good if you want a GitHub portfolio too)
1. Create a free GitHub account and a new repository, e.g. `portfolio`
2. Upload `index.html`, `cv.pdf` and this `README.md` to the repository
3. Go to the repo's **Settings → Pages**, set source to the `main` branch, root folder
4. Your site publishes at `https://<your-username>.github.io/portfolio/`

### Option C — Cloudflare Pages / Vercel
Both offer free static hosting with a similar drag-and-drop or GitHub-connect flow, and let you
attach a custom domain for free later if you buy one.

## Making changes later

It's plain HTML/CSS/JS in one file — open it in any editor, change the text between the tags,
save, and re-upload (or just push to GitHub if you used Pages, and it updates automatically).


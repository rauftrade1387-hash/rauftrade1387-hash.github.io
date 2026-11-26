# Resume site — deploy & index checklist
Repository: https://github.com/rauftrade1387-hash/rauftrade1387-hash.github.io
Target URL: https://rauftrade1387-hash.github.io/

## 1) Create the repo on GitHub
- Go to https://github.com/new
- Repository name: **rauftrade1387-hash.github.io** (exactly this, public, no README)
- Create.

## 2) Push the prepared commit
From this folder:
```
git remote add origin https://github.com/rauftrade1387-hash/rauftrade1387-hash.github.io.git
git push -u origin main
```
(login with the GitHub account / PAT when asked)

## 3) Enable Pages
- Repo → Settings → Pages
- Source: Deploy from a branch → Branch: `main` → folder `/ (root)` → Save
- Wait 1–3 minutes → https://rauftrade1387-hash.github.io/

## 4) Google Search Console
- https://search.google.com/search-console → Add property → URL prefix → `https://rauftrade1387-hash.github.io/`
- Verify with HTML tag, OR upload the given `googlexxxxxxxx.html` file to this folder, commit, push, then click Verify
- URL Inspection → paste the URL → Request Indexing

## 5) Bing Webmaster Tools
- https://www.bing.com/webmasters → Add site → verify (import from Google is fastest)
- Submit sitemap: `https://rauftrade1387-hash.github.io/sitemap.xml`

## 6) Signal boost
- GitHub profile → Settings → Public profile → Website = https://rauftrade1387-hash.github.io/
- LinkedIn → Contact info → Website = same URL, name spelled exactly "Mohammad Rauf Hosseindost"
- Pin this repo on the GitHub profile

## Editing
- Edit `index.html` (all content + styles in one file)
- Regenerate PDF after edits:
```
/root/.hermes/tools/python-3.14.9+20261021-linux-x64/bin/python3 -c "from weasyprint import HTML; HTML('index.html').write_pdf('resume.pdf')"
```
- Then: `git add -A && git commit -m "update" && git push`

## Optional: custom domain (stronger SEO)
- Buy e.g. raufhosseindost.com, add a file named `CNAME` containing the domain,
  and point DNS A records to 185.199.108.153 / .109.153 / .110.153 / .111.153

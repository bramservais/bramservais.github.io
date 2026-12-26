# Bram Servais — Academic Website & Paper Companion Pages

Live site: **https://bramservais.github.io/**

Featuring the full open-access text (CC-BY 4.0) and structured companion page for:

> **Servais, B., Collins, D. J., & Nisbet, D. R. (2026).** *Physiological Relevance of Engineered Brain Models.* Organoids, 5(3), 25. https://doi.org/10.3390/organoids5030025

---

## Uploading Updates on GitHub (No Terminal Needed)

1. Open your repository: `https://github.com/bramservais/bramservais.github.io`
2. Click **Add file → Upload files** (or **"uploading an existing file"** on an empty repo).
3. Drag and drop the files/folders inside `academic-site/` onto the browser window and click **Commit changes**.
4. Wait ~60 seconds, then open:
   - Homepage: `https://bramservais.github.io/`
   - *Organoids* (2026) Full Text & Companion Page: `https://bramservais.github.io/physiological-relevance-brain-models/`

---

## Adding Your CC-BY Figures Later (Optional)

Because *Organoids* (MDPI) is published under **CC-BY 4.0**, you can legally include your own published figures directly on the companion page:
1. Create an `images/` folder inside `physiological-relevance-brain-models/` and save e.g. `figure1.png`.
2. Add a `<figure>` block in `physiological-relevance-brain-models/index.html` with a clear `alt="..."` description and `<figcaption>` citing `Servais et al., Organoids 2026 (CC-BY 4.0)`.

---

## Turning On Free Traffic Monitoring (Optional)

Both `index.html` and `physiological-relevance-brain-models/index.html` already contain a commented-out `TRAFFIC MONITORING` block inside `<head>`:

- **GoatCounter** (recommended for academics — free, privacy-first, no cookie popup, shows `chatgpt.com`, `perplexity.ai`, `scholar.google.com` referrers):
  1. Sign up free at https://www.goatcounter.com (pick a short code like `bramservais`).
  2. Uncomment the GoatCounter `<script>` line in both HTML files and replace `YOUR_SITE` with your code.
- **Google Search Console** (https://search.google.com/search-console) & **Bing Webmaster Tools** (https://www.bing.com/webmasters):
  - Add `https://bramservais.github.io/` and submit `sitemap.xml`. Bing directly feeds ChatGPT Search!

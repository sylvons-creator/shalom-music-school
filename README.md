# Shalom Music School

A responsive website for Shalom Music School in Ayanavaram, Chennai. Established in 2000, the school offers piano, violin and guitar lessons with structured training and a strong emphasis on Western notation.

The site includes course details, the teaching approach, the 2025 Silver Jubilee, student achievements, class timings, frequently asked questions, and contact information. It uses plain HTML, CSS and JavaScript, with original SVG instrument artwork and no build dependencies.

## Preview locally

From this repository's root, run:

```sh
python3 -m http.server --directory dist
```

Open [localhost:8000](http://localhost:8000). Serve the `dist/` directory as the web root so the asset paths resolve correctly.

## Files

- `dist/index.html` — page content and structured data
- `dist/styles.css` — responsive layout and visual styling
- `dist/app.js` — mobile navigation and footer year
- `dist/assets/` — original SVG artwork and favicon
- `.github/workflows/pages.yml` — uploads `dist/` and deploys it to GitHub Pages without a build step

## School contact

**Boaz Solomon**  
Phone: +91 99628 20720

Flat A-1, R.C. Heritage  
No. 22, Anderson Road, Ayanavaram  
Chennai – 23, Tamil Nadu, India

Classes meet once a week for one hour, Monday to Saturday, during 5:00–9:30 PM Chennai local time. There are no Sunday classes.

## Publication status

**Public publication has been authorized.** The domain `shalommusicschool.in` has been purchased through Namecheap with PremiumDNS. The target website address is `https://www.shalommusicschool.in/`. Deployment and domain connection still require verification; this source export does not establish that the website is live.

## GitHub Pages deployment

In repository **Settings → Pages**, select **GitHub Actions** as the publishing source. The workflow runs when site files or the workflow change on `main`, and it can also be started manually from the Actions tab. It uploads only `dist/`, then deploys that artifact to the `github-pages` environment.

Set the custom domain to `www.shalommusicschool.in` in **Settings → Pages** before updating the domain's DNS records. A `CNAME` file is not included because GitHub ignores that file for custom Actions deployments; the domain must be configured through repository settings. Enable **Enforce HTTPS** when GitHub has issued the certificate.

Check the successful workflow run and load the custom HTTPS address before treating deployment as complete. See GitHub's [custom workflow documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages) and [custom domain instructions](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

Credentials, unrelated hosting metadata and local Git history are excluded from this source export.

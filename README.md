# Su Sengupta

Personal site for Su Sengupta (Suranjana Sengupta). This first version is the About page only: a short bio, an experience timeline, and contact links.

The page shell is a shared layout and header, so later pages can be added without rebuilding the frame. There is no blog and no projects section yet.

## Run locally

```bash
npm install
npm run dev
```

Open [http://localhost:4321](http://localhost:4321).

To check the production build:

```bash
npm run build
npm run preview
```

## Publishing

Nothing deploys when you merge to `main`. The workflow at `.github/workflows/deploy.yml` runs only when you start it by hand: **Actions → Deploy to GitHub Pages → Run workflow**.

Before the first deploy:

1. Make this repository public when you are ready for the site to be seen. On GitHub Free, Pages serves a user site from a public repository.
2. In the repository, go to **Settings → Pages → Build and deployment** and set **Source** to **GitHub Actions**. You only need to do this once.

The site address, once published, is [https://susmaow.github.io](https://susmaow.github.io).

### Deploy on every push later

In `.github/workflows/deploy.yml`, add a `push` trigger next to `workflow_dispatch`:

```yaml
on:
  push:
    branches: [main]
  workflow_dispatch:
```

After that, a push to `main` builds the site and publishes it. Running the workflow by hand still works.

## Adding a page later

Create the page under `src/pages/`, then add it to the `links` list in `src/components/SiteHeader.astro`. The header renders that list as the top nav. Leave the list empty for any page that does not exist yet.

## Still to fill in

Visible notes on the About page:

- Replace the photo placeholder at the top of `src/pages/index.astro` (the `.portrait` block). Use a real photo, for example `public/portrait.jpg`, and give it alt text.
- Pick a GitHub link. The page currently links to [github.com/susmaow](https://github.com/susmaow). Your resume lists [github.com/sura1128](https://github.com/sura1128).

The bio, role dates, and highlight bullets are taken from the reviewed Product and User Ops resume. Edit them in `src/pages/index.astro` if you want the public wording to differ. The page does not include a phone number or visa and relocation lines.

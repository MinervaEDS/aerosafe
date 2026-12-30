# Host AeroSafe at aerosafe.minervaeds.com

Two packages are supplied:

- `aerosafe-github-pages.zip`: the ready-to-host website. Use this for GitHub Pages; no installation or build is needed.
- `aerosafe-source.zip`: editable React + TypeScript source, dependencies manifest and lockfile, plus the static export configuration. Keep this for future edits. Do not upload this source package in place of the ready-to-host website.

Nothing has been uploaded, published, or connected to your domain on your behalf.

## 1. Upload the ready-to-host website

1. Create a GitHub repository, for example `aerosafe-website`. Prefer a new repository separate from the repository connected to Lovable, so compiled files do not replace the editable project.
2. Extract `aerosafe-github-pages.zip` on your computer.
3. In the repository, choose **Add file → Upload files**. Upload the extracted files and folders, not the ZIP itself and not an enclosing folder. At the repository root, you should see `index.html`, `assets`, the six page folders, `CNAME`, and `.nojekyll`.
4. Commit the upload to `main`.
5. Ensure the empty file `.nojekyll` is present. Some file browsers hide dotfiles; if it was omitted, use **Add file → Create new file**, name it `.nojekyll`, leave it empty, and commit it.
6. Go to **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**, choose **main** and **/ (root)**, then **Save**.

GitHub Pages is available for public repositories on GitHub Free. Hosting from private repositories requires an eligible paid GitHub plan. A private repository does not ordinarily make the Pages website private; this handoff is for a publicly accessible website when you choose to enable Pages.

## 2. Set the custom domain before changing DNS

1. GitHub recommends verifying the custom domain first. In your GitHub account or organization settings, open **Pages**, add the domain you control, and follow GitHub's TXT-record verification instructions. See the official verification guide below.
2. In the repository's **Settings → Pages → Custom domain**, enter `aerosafe.minervaeds.com` and save it.
3. The supplied `CNAME` file contains exactly `aerosafe.minervaeds.com`. Preserve it whenever you replace the website files.

## 3. Connect the subdomain

The person who manages DNS for `minervaeds.com` must add this record:

| Field | Value |
| --- | --- |
| Type | CNAME |
| Name / Host | aerosafe |
| Target / Value | Your actual GitHub username or organization name followed by `.github.io` |
| TTL | Provider default |

For example, if the GitHub repository belongs to the account `minervaeds`, the target would be `minervaeds.github.io`. This is only an example: use the account or organization that actually owns your repository. Your GitHub account name was not provided, so the final DNS target cannot be filled in here.

Do not include `https://`, the repository name, or `/aerosafe-website` in the DNS target. Do not point this record to the existing Lovable URL or to `minervaeds.com`. If the DNS provider asks for a complete host name rather than a relative name, use `aerosafe.minervaeds.com`.

Do not alter the root domain's website, email, MX records, or unrelated subdomains. If an `aerosafe` record already exists, the DNS owner must review it before replacing it. Avoid wildcard DNS records.

## 4. Enable HTTPS and check the site

DNS changes and HTTPS availability can take up to 24 hours. Once GitHub's domain check passes and a certificate is ready, enable **Enforce HTTPS** in **Settings → Pages**.

Open `https://aerosafe.minervaeds.com` and check:

- Home, Simulation, 3D prototype, Progress, Market, Team, Contact.
- Open `https://aerosafe.minervaeds.com/simulation/` directly and refresh it.
- Open `https://aerosafe.minervaeds.com/prototype/` directly and refresh it.
- Play the flight simulation, run the paired-flight results, and use **Look inside** on the prototype.
- Switch between light and dark modes.

All seven pages are exported as directory `index.html` files. The router accepts directory URLs with trailing slashes, as served by GitHub Pages. This package is intended for the custom domain at the site root; do not expect its absolute `/assets/...` links to work at `username.github.io/repository/` before the custom domain is connected.

## Updating the website later

The source package preserves the supplied page content, styles, and simulation logic. Only its export configuration and router's trailing-slash setting differ from the current Lovable project.

Install Bun on your computer, extract the source package, and run from that folder:

```sh
bun install --frozen-lockfile
bun run build
```

The static website is written to `dist/client/`. Confirm these files exist before uploading:

```text
index.html
simulation/index.html
prototype/index.html
progress/index.html
market/index.html
team/index.html
contact/index.html
CNAME
.nojekyll
assets/
```

Upload the contents of `dist/client/`, excluding `_headers` if present; it is hosting-specific metadata not needed by GitHub Pages. Do not upload `dist/server/`, `node_modules/`, `.wrangler/`, or `.git/`. Remove obsolete files from the hosting repository when replacing an old build, while preserving `CNAME` and `.nojekyll`.

To preview the built static files locally without a server framework, run `python3 -m http.server 8000 --directory dist/client` and open `http://localhost:8000`. Do not double-click `index.html`; browser file URLs do not behave like hosting.

## Existing content and limitations

- No database, sign-in, server hosting, added analytics, generated images, or credentials are required by the exported website.
- The contact page prepares a message; it does not send or store submissions. The team email is still unfilled in the supplied content.
- Missing team photos, logo, video, and other team-to-add content remain unchanged. Add real files/details to the source and rebuild when available.
- The original `noindex` page tags remain unchanged. This keeps search engines from indexing these pages; it does not make the site private. Public search visibility would require a separate intentional content/configuration update.
- Existing Google Fonts links require an internet connection. The interactive 3D viewer requires browser WebGL support.
- The GitHub repository, account permissions, real DNS settings, HTTPS certificate, and the site on the final domain have not been checked or changed.

## Official GitHub instructions

- Publishing from a branch: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- Custom domain and subdomain CNAME setup: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
- Verifying domain ownership: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages
- Custom-domain troubleshooting: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/troubleshooting-custom-domains-and-github-pages

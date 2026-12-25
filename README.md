# msidev.pk

This site is built using [Zola](https://www.getzola.org/) with the [Caret theme](https://github.com/recluzegeek/zola-caret) and hosted on Cloudflare Pages.

## Notes / Gotchas

Some issues were encountered during setup and deployment. Documenting them here for reference:

- See the [discussion on Zola support for Cloudflare Pages](https://github.com/cloudflare/pages-build-image/issues/3#issuecomment-1646873666).
- Zola is preinstalled in the Cloudflare Pages build image; the `ZOLA_VERSION` variable pins it ([Cloudflare docs](https://developers.cloudflare.com/pages/framework-guides/deploy-a-zola-site/)). Set it in **both** the Production and Preview environments. caret v1.2+ needs **0.23.6 or newer**, so bump it there when the theme needs a newer Zola. No pre-build script is needed.
- **Disable preview deployments for PRs** and keep builds only for the `main`/production branch. ~~`$CF_PAGES_URL` may be empty in some builds, causing errors with `--base-url`.~~

## Running Locally

1. Install [Zola](https://www.getzola.org/documentation/getting-started/installation/) 0.23.6 or newer, and fetch the theme: `git submodule update --init`.

2. Start a development server:

   ```bash
   zola serve
   ```

   Visit your site at [http://localhost:1111](http://localhost:1111).

3. Generate a production build:

   ```bash
   zola build
   ```

   The output will be in the `public` directory.

# msidev.pk

This site is built using [Zola](https://www.getzola.org/) with the [Caret theme](https://github.com/recluzegeek/zola-caret) and hosted on Cloudflare Pages.

## Notes / Gotchas

Some issues were encountered during setup and deployment. Documenting them here for reference:

- See the [discussion on Zola support for Cloudflare Pages](https://github.com/cloudflare/pages-build-image/issues/3#issuecomment-1646873666).
- Zola is preinstalled in the Cloudflare Pages build image; the `ZOLA_VERSION` variable pins it ([Cloudflare docs](https://developers.cloudflare.com/pages/framework-guides/deploy-a-zola-site/)). Set it in **both** the Production and Preview environments. caret v1.2+ needs **0.23.6 or newer**, so bump it there when the theme needs a newer Zola. No pre-build script is needed.
- **Build command.** Previews have to build with their own URL, or every link, stylesheet and script points at msidev.pk and a preview shows production's assets. Production keeps `base_url` from `config.toml`, because there `$CF_PAGES_URL` is the deployment's `*.pages.dev` address, not msidev.pk. The `-n` check falls back to `config.toml` when `$CF_PAGES_URL` is empty.

  ```sh
  if [ "$CF_PAGES_BRANCH" != main ] && [ -n "$CF_PAGES_URL" ]; then zola build --base-url "$CF_PAGES_URL"; else zola build; fi
  ```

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

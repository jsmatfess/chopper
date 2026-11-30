# Operator documentation release

The [user guide](../user/README.md) is the entry point for the operator site.
VitePress reads the explicit source allowlist in [the site builder](../../docs-site/build.mjs).
Quickstart and browser guidance come from designated sections of the existing
Markdown. Links outside the site point to the matching release tag in GitHub.
The generated [CLI reference](../cli-reference.md) still has its native drift
check. The native binary exports the structured flag descriptions and accepted
values used by the docs tables and the hosted selectors. The site retains the
original terminal output under each command. Regenerate both files with
`python3 scripts/cli-reference.py PATH_TO_CHOPPER` after CLI changes. The site build needs Node.js 22, Git and
Chromium for smoke tests.

## Qualify the candidate

From a clean, frozen release candidate checkout, use its committed revision.
The site build checks local links and anchors and emits `dist/versions.json`
with the commit that supplied each release version. The browser smoke test
checks the landing page, version navigation, an export-recovery deep link,
and search within each version. Versions with the formula reference also get a
sidebar, CLI cross-link, and function search check for that page.

The [library guide](../user/libraries.md) supplies the Libraries index and
the `libraries-rust` and `libraries-python` pages. The
`<!-- chopper-docs:language-pages -->` marker selects the layout for that
release. Keep the consecutive Rust and Python quickstart headings. Put
language-prose markers and fenced `rust` or `python` examples at the top
level of the Markdown, outside lists and block quotes. Wrap language-specific
prose outside the quickstarts in `<!-- docs:rust -->` or `<!-- docs:python -->`
and close it with `<!-- docs:end -->`. Keep common headings and explanations
outside those blocks. The source guide reads as ordinary Markdown in Cargo
package metadata.

In source Markdown, link to the shared guide with `?lang=rust` or
`?lang=python` before the section fragment. For example, the source link
`../user/libraries.md?lang=rust#add-calculated-columns` opens that section in
the combined Markdown guide. The site builder links it directly to
`libraries-rust#add-calculated-columns` in the same release. Use the language
page URL and section anchor when linking from outside the repository.
Existing `libraries?lang=rust` and `libraries?lang=python` site links forward
to the selected guide with their section anchors. The smoke test checks
language-scoped prose, navigation, direct links, search, and reading and
navigating the guides without JavaScript.

The `<!-- chopper-docs:formula-syntax -->` marker adds a selector for the
`formula`, `rust`, and `python` panels. Each panel uses `data-formula-syntax`
with its corresponding value and starts with a level-three Markdown heading.
Use `?lang=rust#rust-syntax` or `?lang=python#python-syntax` to link to the
SDK notes. The heading anchors also work without JavaScript.

Keep the reference tables in formula text in the source Markdown. The
`<!-- chopper-docs:formula-tables -->` marker enables the Rust and Python
table syntax from `docs/formula-reference-syntax.json` at the selected
release revision. Run `python scripts/generate-formula-bindings.py` after
editing the signatures or examples. The site switches the table syntax
and examples while keeping the behavior and result descriptions available.
Readers without JavaScript see the formula text tables and all syntax notes.

```sh
npm --prefix docs-site ci
npm --prefix docs-site test
npm --prefix docs-site exec -- playwright install chromium
v=$(node -p "require('./ui/package.json').version")
npm --prefix docs-site run build -- 0.5.0 0.6.0 0.6.1 0.6.2 0.6.3 0.6.4 0.6.5 "${v}=HEAD"
npm --prefix docs-site run smoke
```

Record the candidate commit and the smoke result. Browser app packaging uses
the same version from `ui/package.json`. After building the default WASI
engine and installing UI dependencies, build and serve the release app in one
terminal. In PowerShell set `$env:CHOPPER_DOCS_ORIGIN` before invoking npm.

```sh
CHOPPER_DOCS_ORIGIN=https://chopper-docs.josh-343.workers.dev npm --prefix ui run build:hosted
npm --prefix ui run serve:hosted
```

In another terminal, check the app's docs links, **Try a sample** button,
and seven-file build inventory.

```sh
node scripts/test-hosted-docs-link.mjs http://127.0.0.1:8421 https://chopper-docs.josh-343.workers.dev
```

Development builds link to the repository guides when `CHOPPER_DOCS_ORIGIN`
is unset. For a private preview, set it to the docs preview's HTTPS origin
including its port, if any. The release build must set the public origin
explicitly. Retain existing
source, platform, package and publication approvals. The docs candidate smoke
is part of pre-tag qualification. The live site and app link are part of
post-publication acceptance.

## Publish after approval and public release

The docs ship separately to the `chopper-docs` Cloudflare Worker. A version lands at
`https://chopper-docs.josh-343.workers.dev/versions/VERSION/`. The homepage lists all
published docs versions and `/latest` points to the highest stable version.

GitHub Actions is disabled at the repository level. Use the local publication
path. Log in to Wrangler for the account that owns the Worker
or supply an account-scoped Workers Scripts Edit token through the environment.
From the approved publishing checkout with the Workers configuration, fetch the
public tags and run the following.
`build:published` verifies the requested release against GitHub, then bundles
every published stable release at v0.5.0 or later and validates it before upload.
Use the qualified publishing checkout and toolchain. For a retry, use the same
commands with the intended release tag. The build reads the operator content
from the published tags.
Keep only one local docs deployment in progress at a time.

```sh
tag=v0.6.6
git fetch --tags origin &&
npm --prefix docs-site run build:published -- "$tag" &&
npm --prefix docs-site run smoke &&
(cd docs-site && npm exec -- wrangler deploy)
```

Keep the previous Worker version ID and the new deployment output with the
qualified build's `docs-site/dist/versions.json`. Verify the live manifest bytes,
version landing page, deep link, search and release app link before marking
the release complete.

```sh
curl --fail --silent --show-error https://chopper-docs.josh-343.workers.dev/versions.json -o /tmp/chopper-docs-live.json
cmp docs-site/dist/versions.json /tmp/chopper-docs-live.json
npm --prefix docs-site run smoke -- https://chopper-docs.josh-343.workers.dev
node scripts/test-hosted-docs-link.mjs https://chopper.josh-343.workers.dev/ https://chopper-docs.josh-343.workers.dev
```

If a build fails, leave the current deployment in place. If a new deployment
fails its live checks and needs immediate rollback, restore the previous
version from the Worker's Deployments tab in Cloudflare. Verify
the restored manifest and deep links, then retry from the approved public tags.
A rollback temporarily restores the set of versions in the selected deployment.

The original `chopper-docs.pages.dev` origin redirects to the Worker.
For an existing app bundle that embeds the original origin, pass both docs
origins to the link smoke test.

```sh
node scripts/test-hosted-docs-link.mjs https://chopper.josh-343.workers.dev/ https://chopper-docs.pages.dev https://chopper-docs.josh-343.workers.dev
```

## Automatic publication

The [docs publish workflow](../../.github/workflows/docs-publish.yml) runs on
published stable GitHub releases when Actions is enabled. Its manual retry runs
from `main` with an existing public stable tag. It serializes deployments and
rebuilds the full live version set each time, so retrying an older tag keeps
newer versions and the latest pointer. The [docs check workflow](../../.github/workflows/docs-check.yml)
builds the candidate without a browser engine or deployment credentials.

The repository uses the `CLOUDFLARE_DOCS_ACCOUNT_ID` Actions variable and
the `CLOUDFLARE_DOCS_WORKERS_API_TOKEN` Actions secret. Scope the token
to the owning account and grant Workers Scripts Edit.
[Cloudflare Workers deployment with GitHub Actions](https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/)

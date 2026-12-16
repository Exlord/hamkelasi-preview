# همکلاسی — Public web preview

This repository publishes an **interactive, sample-data-only** Persian prototype of the Hamkelasi discovery product.

- Source application (private): [Exlord/hamkelasi](https://github.com/Exlord/hamkelasi).
- Preview (when GitHub Pages is enabled): https://exlord.github.io/hamkelasi-preview/
- No real login, accounts, databases, phone numbers, emails, or personal data are processed.
- Changes made in the preview are temporary and reset on refresh.
- The current preview is a self-contained HTML prototype, **not** the production Expo export.
- CI workflow: [Publish Hamkelasi preview](https://github.com/Exlord/hamkelasi-preview/actions/workflows/pages.yml).

## First-time GitHub Pages setup

GitHub's Actions token cannot automatically initialize Pages for this repository. Open [Settings → Pages](https://github.com/Exlord/hamkelasi-preview/settings/pages), set **Build and deployment → Source = GitHub Actions**, and save. Then rerun the [Publish Hamkelasi preview](https://github.com/Exlord/hamkelasi-preview/actions/workflows/pages.yml) workflow.

Only published, non-sensitive build assets should be committed to this public repository. Do not copy private source, user data, credentials, or deployment secrets here.

Future goal: safely automate deployment of the **compiled Expo web output** from the private source repository to this public preview repository using a narrowly-scoped repository secret or another approved deployment mechanism.

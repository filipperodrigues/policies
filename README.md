# policies

Privacy policies and terms of service for micro apps shipped by [Filippe Rodrigues](mailto:filippeor@gmail.com), served as a tiny GitHub Pages site.

## Live pages

- AlignMe
  - [Privacy](./alignme/privacy.html)
  - [Terms](./alignme/terms.html)

## How to add a new app

1. Create a folder named after the app (kebab-case): `mkdir <app-slug>`
2. Copy `alignme/privacy.html` and `alignme/terms.html` into it.
3. Adjust the copy (data flows, third parties, jurisdiction-specific bits).
4. Add an entry to `index.html`.
5. Commit + push — GitHub Pages picks it up automatically.

## Why a separate public repo

The main `app-maker` monorepo is private. GitHub Pages free-tier only hosts public repos, and the App Store / Google Play / RevenueCat all need a public HTTPS URL for the Privacy Policy. Keeping these pages in a dedicated, minimal repo:

- Avoids exposing the rest of the codebase.
- Makes diff/audit of legal copy trivial via git history.
- Will migrate cleanly to a custom domain (e.g. `policies.example.com`) when one is registered — just flip the CNAME, no code changes.

## Updating

Treat updates with care: every change should be reflected in the app via the “Last updated” date at the top of each page, and material changes warrant an in-app notice on next launch.

# Mini Panel documentation

Public source of truth for the Mini Panel user guides in 14 languages. The NodeBB documentation module in [nodebb-theme-harbor](https://github.com/marixdev/nodebb-theme-harbor) builds these files into the community documentation section.

- `src/content/docs/`: English guides and language folders for the other 13 languages.
- `src/assets/screenshots/`: screenshots referenced by the guides.
- Changelog pages use the matching changelog from [mini-panel](https://github.com/marixdev/mini-panel), so there is no duplicate changelog source.

The initial import is pinned to mpn-web revision `f597b7060e67d1f2f16871644e856d19468bd540` and excludes the 14 landing pages, unused screenshots, site source, deployment configuration, and Git history. No access to mpn-web is needed to build docs after this import. Make future documentation edits here. The legacy website remains intact until migration is verified.

The initial import is complete. The import workflow has been removed; `import-screenshots.json` records the original screenshot selection. Every documentation push or PR runs validation and generates a staging snapshot using the pinned NodeBB documentation builder and Mini Panel changelogs. This does not deploy production.

The landing page gallery reuses the same verified snapshots. Its extra 28 screenshots were imported from the same legacy revision; `landing-screenshots.json` lists the 168 gallery images shared across the 14 landings. The original website repository is no longer contacted by any build workflow.

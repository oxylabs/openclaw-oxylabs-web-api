# Changelog

## 0.1.3

- Wording in the README, the package description and the fetch provider's hint, following Oxylabs' external communication guidelines. No code changes.

## 0.1.2

- Published on ClawHub under the `oxylabs` publisher, with an icon (`assets/icon.png`).
- README: use cases, FAQ and Oxylabs sections; explains that OpenClaw uses the fetch provider as a fallback unless `tools.web.fetch.readability` is `false`.
- No code changes; checked with OpenClaw 2026.12.4.

## 0.1.1

- README: installing from npm needs `--force` (OpenClaw asks for it on any plugin from outside ClawHub).
- First release published through the GitHub Actions workflow with npm provenance.

## 0.1.0

- First release: `oxylabs` web_search provider (`POST /v1/search`, optional country targeting) and web_fetch provider (`POST /v1/scrape` as Markdown, optional JavaScript rendering, falls back to the asynchronous endpoint when a page is slow).

# Oxylabs Web API for OpenClaw

[![Web API](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/165-openclaw-web-api.png)](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=openclaw-oxylabs-web-api&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=openclaw-oxylabs-web-api&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=openclaw-oxylabs-web-api&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=openclaw-oxylabs-web-api&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

An [OpenClaw](https://openclaw.ai) plugin that adds the [Oxylabs Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=openclaw-oxylabs-web-api&groupid=877) as a provider for OpenClaw's built-in `web_search` and `web_fetch` tools.

- **web_search**: Google results with titles, URLs and a short outline of each page. Pass a country (`location: "DE"`) to see results as users in that country do.
- **web_fetch**: any page as Markdown or plain text, including JavaScript-heavy pages (turn on `renderJs`) and pages that plain HTTP clients can't load reliably.

It plugs into the tools OpenClaw already has, so agents keep calling `web_search` and `web_fetch`; you choose Oxylabs with one setting.

- [What does this plugin do?](#what-does-this-plugin-do)
- [Requirements](#requirements)
- [Install](#install)
- [Configure](#configure)
  - [Options](#options)
- [Where your data goes](#where-your-data-goes)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)
- [Development](#development)
- [License](#license)

## What does this plugin do?

OpenClaw ships with `web_search` and `web_fetch`, and lets you choose which service sits behind
them. This plugin registers Oxylabs as that provider.

Nothing in your agents or prompts changes: they keep calling the same two tools. What changes is
where the request goes. Instead of a direct HTTP call from the machine running OpenClaw, each
search and each page fetch is made by the Oxylabs Web API, from a residential proxy in the country
you pick, with CAPTCHAs and JavaScript rendering handled. Pages that used to come back empty or
incomplete come back as Markdown.

## Requirements

- OpenClaw 2026.11.3 or later (Node 24.16+).
- An Oxylabs Web API key. Get one in the [Oxylabs dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=openclaw-oxylabs-web-api&groupid=877).

## Install

```bash
openclaw plugins install clawhub:openclaw-oxylabs-web-api
```

The plugin is published on [ClawHub](https://clawhub.ai/oxylabs) by Oxylabs. OpenClaw asks you to accept the plugin's capabilities (it makes network requests to `webapi.oxylabs.io`). In scripts, add `--accept-capabilities`.

It is also on npm. OpenClaw asks for `--force` on any plugin installed straight from npm, after warning that the source is outside ClawHub review:

```bash
openclaw plugins install npm:openclaw-oxylabs-web-api --force
```

## Configure

1. Give the plugin your key, either as an environment variable for the Gateway:

   ```bash
   export OXYLABS_WEB_API_KEY="your-web-api-key"
   ```

   or in OpenClaw's config (also available in the Control UI under Settings → Search):

   ```bash
   openclaw config set plugins.entries.oxylabs.config.webSearch.apiKey "your-web-api-key"
   ```

   The fetch provider uses the same key unless you set `webFetch.apiKey` separately.

2. Select Oxylabs for search, fetch, or both:

   ```bash
   openclaw config set tools.web.search.provider oxylabs
   openclaw config set tools.web.fetch.provider oxylabs
   ```

   `openclaw configure --section web` does the same interactively.

   By default OpenClaw's `web_fetch` first loads the page itself and hands it to Oxylabs only when
   it can't extract the content (for example when the page comes back empty or incomplete). To send
   every fetch through Oxylabs, also turn off OpenClaw's own extraction:

   ```bash
   openclaw config set tools.web.fetch.readability false
   ```

3. Check it:

   ```bash
   openclaw infer web providers --json
   openclaw infer web search --query "best espresso grinder" --json
   openclaw infer web fetch --url https://example.com --json
   ```

### Options

All under `plugins.entries.oxylabs.config`:

| Key | Default | What it does |
|---|---|---|
| `webSearch.apiKey` | `OXYLABS_WEB_API_KEY` | Web API key (string or SecretRef). |
| `webSearch.location` | none | Default two-letter country code for searches, e.g. `US`. A `location` given in the call wins. |
| `webFetch.apiKey` | `webSearch.apiKey`, then `OXYLABS_WEB_API_KEY` | Separate key for fetching. |
| `webFetch.renderJs` | `false` | Render pages in a browser before extracting them. Slower and uses more credits; turn it on if pages come back nearly empty. |
| `webFetch.timeoutSeconds` | `120` | How long a fetch may take. Slow pages are queued on the asynchronous API and polled within this time. |

The search result count follows `tools.web.search.maxResults` (1-20) unless the call gives `count`.

## Where your data goes

Search queries and the URLs you fetch are sent to the Oxylabs Web API (`https://webapi.oxylabs.io`), which runs the search or loads the page and returns the result. Requests are billed to your Oxylabs account. The plugin refuses to send private or internal addresses (localhost, private IP ranges), since Oxylabs cannot reach them. Requests carry an `x-oxylabs-sdk: oxylabs-web-api-openclaw/<version>` header so Oxylabs can count usage per integration; it contains no personal data.

Everything the tools return is marked as untrusted external content for the agent, like OpenClaw's other web providers do.

## Practical use cases

| Use case | How the tools are used |
| --- | --- |
| Research agents with citations | `web_search` finds sources, `web_fetch` reads them, and the agent answers with the URLs it used |
| Reading complex pages | `web_fetch` returns Markdown from pages that plain HTTP clients can't load reliably |
| JavaScript-heavy apps and docs | `webFetch.renderJs` loads the page in a browser first, so single-page sites return content |
| Localized market research | `location` makes the search return what users in that country see, not what your server sees |
| Price and availability checks | Product pages fetched from the target market, with the prices shown there |
| Competitor and brand monitoring | A scheduled agent searches a brand or category and reads the pages that changed |
| Lead enrichment | The agent searches for a company, then fetches its site for the details your CRM is missing |

## Why choose Oxylabs?

- **Improves web access reliability:** CAPTCHA handling, JavaScript rendering and browser
  parameter configuration included, so `web_fetch` returns the page's content.
- **Built-in proxy management:** a 177M+ rotating proxy pool across 195 countries, with no IPs for
  you to rotate or retire.
- **Agent-ready output:** Markdown or plain text, marked as untrusted external content, ready for
  the model to read.
- **No change to your agents:** OpenClaw's own `web_search` and `web_fetch` keep working as they
  are; only the provider behind them changes.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see
  [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=openclaw-oxylabs-web-api&groupid=877).
- **One key, many frameworks:** the same Web API key works in OpenClaw, MCP clients, LangChain, the
  Vercel AI SDK and plain HTTP.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry.
Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Do I have to change my agents or prompts?

No. The plugin sits behind OpenClaw's built-in `web_search` and `web_fetch`, so agents call the same
tools. You switch providers with `openclaw config set tools.web.search.provider oxylabs`.

### Can I use Oxylabs for search only, or for fetch only?

Yes. The two settings are separate: set `tools.web.search.provider` or `tools.web.fetch.provider`,
or both. You can also give fetching its own key with `webFetch.apiKey`.

### Does every `web_fetch` go through Oxylabs?

Not by default. OpenClaw fetches the page directly first and uses the fetch provider as a fallback
when its own extraction fails, so easy pages cost no credits. Set
`tools.web.fetch.readability false` to send every fetch through Oxylabs. Sandboxed agents don't use
third-party fetch providers at all; there `web_fetch` always fetches directly.

### Why does OpenClaw ask for `--force` when installing?

Only for the npm install: a plugin installed straight from npm is outside ClawHub's review. Install
from ClawHub (`clawhub:openclaw-oxylabs-web-api`) instead. Either way, OpenClaw asks you to accept
the plugin's one capability: network requests to `webapi.oxylabs.io`. In scripts, add
`--accept-capabilities`.

### A page comes back nearly empty — what should I change?

Turn on `webFetch.renderJs`. The page is then loaded in a browser before it is extracted. It is
slower and uses more credits, so leave it off for pages that do not need it.

### Can the plugin reach my internal network?

No. It refuses localhost and private IP ranges, because the request is made by Oxylabs and cannot
reach addresses inside your network.

### Where is the API key stored?

Wherever you put it: an environment variable for the Gateway, or OpenClaw's config (a string or a
SecretRef). It is sent only to the Oxylabs Web API and never appears in tool output.

### Is web scraping legal?

Scraping publicly available data is generally allowed, but the answer depends on your jurisdiction,
the type of data you collect and how you use it. Respect each site's terms, avoid personal data and
get legal advice for your specific project.

## Learn more

- [Oxylabs Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=openclaw-oxylabs-web-api&groupid=877) — all endpoints, parameters and request samples.
- [Web API pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=openclaw-oxylabs-web-api&groupid=877)
- [openclaw-oxylabs-web-api on npm](https://www.npmjs.com/package/openclaw-oxylabs-web-api)
- [All Oxylabs integrations](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=openclaw-oxylabs-web-api&groupid=877)

Other AI agent integrations: [Oxylabs MCP server](https://github.com/oxylabs/oxylabs-mcp), [Web API MCP server](https://github.com/oxylabs/web-api-mcp), [Oxylabs Web API for Hermes Agent](https://github.com/oxylabs/hermes-oxylabs-web-api), [Oxylabs Web API for Dify](https://github.com/oxylabs/dify-oxylabs-web-api), [Oxylabs tools for the Vercel AI SDK](https://github.com/oxylabs/oxylabs-ai-sdk), [Oxylabs for LangChain](https://github.com/oxylabs/langchain-oxylabs), [Oxylabs Agent Skills](https://github.com/oxylabs/agent-skills)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io),
through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=openclaw-oxylabs-web-api&groupid=877),
or join our [Discord community](https://discord.gg/Pds3gBmKMH). Bugs and feature requests for this
plugin belong in [GitHub issues](https://github.com/oxylabs/openclaw-oxylabs-web-api/issues). You
can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on
[GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account
manager.

## Development

```bash
npm ci --ignore-scripts
npm run check      # type check
npm test           # unit tests
npm run build
OXYLABS_WEB_API_KEY=... npm run test:live   # calls the real API
```

To try a local build in OpenClaw:

```bash
npm pack --pack-destination /tmp
openclaw plugins install npm-pack:/tmp/openclaw-oxylabs-web-api-0.1.3.tgz --force --accept-capabilities
openclaw plugins inspect oxylabs --runtime --json
```

Releases: bump `version` in `package.json` and `src/constants.ts`, add a `CHANGELOG.md` entry, then push a `v<version>` tag. The `Publish` workflow publishes to npm with provenance. Then run the `ClawHub publish` workflow by hand on that tag ("Use workflow from": the tag); it publishes to ClawHub with trusted publishing.

## License

MIT

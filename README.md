# Browserless Extension for Gemini CLI

A Gemini CLI extension that connects Gemini to [Browserless](https://www.browserless.io/?utm_source=github&utm_medium=referral&utm_campaign=gemini-extension&utm_content=intro) through the hosted **Browserless MCP server**. It gives Gemini an interactive web agent plus scraping, web search, crawling, site mapping, custom Puppeteer, Lighthouse audits, and export — all from natural language, with no local browser infrastructure to manage.

Part of **[Browserless](https://www.browserless.io/?utm_source=github&utm_medium=referral&utm_campaign=gemini-extension&utm_content=top-banner)**: real browsers for AI agents and automation, in our cloud or yours.

[Get a free API key](https://www.browserless.io/signup/email?plan=free&utm_source=github&utm_medium=referral&utm_campaign=gemini-extension&utm_content=cta-api-key) · [Docs](https://docs.browserless.io/mcp/clients/gemini-cli?utm_source=github&utm_medium=referral&utm_campaign=gemini-extension&utm_content=cta-docs) · [Install](#installation)

## Installation

Install the extension from GitHub:

```bash
gemini extensions install https://github.com/browserless/gemini-extension
```

To work on the extension locally, clone the repo and link it instead:

```bash
git clone https://github.com/browserless/gemini-extension.git
cd gemini-extension
gemini extensions link .
```

## Setup

### 1. Get a Browserless API token

[Sign up for free](https://www.browserless.io/signup/email?plan=free&utm_source=github&utm_medium=referral&utm_campaign=gemini-extension&utm_content=setup) and grab your API token.

### 2. Configure the token

When you enable the extension, Gemini CLI prompts for the **API Token** setting and stores it as `BROWSERLESS_TOKEN`. Alternatively, set it in your shell before launching:

```bash
export BROWSERLESS_TOKEN=your-token-here
```

The token is sent as a `Bearer` header to `https://mcp.browserless.io/mcp`. That's the whole setup — the browser tools are served over MCP and appear automatically.

### 3. Start using it

Just ask. Gemini picks the right tool:

```
Go to news.ycombinator.com, open the top story, and summarize the linked article.
Take a screenshot of https://example.com.
Find recent AI news from the last week.
Crawl https://browserless.io and list every page.
```

## Tools

These are exposed by the Browserless MCP server (the live set is loaded from the server at runtime):

| Tool | Description |
|------|-------------|
| `browserless_agent` | Interactive web agent — drives a persistent browser session through a multi-step ReAct loop (navigate, click, type, snapshot). Handles multi-tab workflows, captcha solving, residential proxies, and file upload/download. |
| `browserless_skill` | On-demand recipes for tricky page mechanics (cookie banners, modals, shadow DOM, dynamic content). Companion to the agent. |
| `browserless_smartscraper` | Scrape a page with cascading strategies (HTTP fetch → proxy → headless browser → captcha solving). Returns markdown, HTML, or links. |
| `browserless_search` | Structured web, news, and image search. |
| `browserless_crawl` | Follow links from a seed URL to a configurable depth, scraping each page. |
| `browserless_map` | Discover every URL on a site (sitemaps, pages, subdomains). |
| `browserless_function` | Run custom Puppeteer JavaScript in a cloud browser. |
| `browserless_performance` | Lighthouse audit (performance, accessibility, best practices, SEO). |
| `browserless_export` | Export a page in its native format, optionally bundling assets into a ZIP. |

## Extension Structure

```
gemini-extension/
  gemini-extension.json     # Manifest — MCP server pointer + token setting
  GEMINI.md                 # Context loaded at session start
```

## More from Browserless

- [`browserless`](https://github.com/browserless/browserless): headless browsers for Puppeteer and Playwright, in Docker or our cloud.
- [`browserless-mcp`](https://github.com/browserless/browserless-mcp): give any AI agent a real browser through the Model Context Protocol.
- [`browserless-cli`](https://github.com/browserless/browserless-cli): turn logins from your local browser into reusable cloud profiles, from your terminal.
- [`bap-py`](https://github.com/browserless/bap-py): Python client for the Browser Automation Protocol (BAP).
- Other plugins: [Claude Code](https://github.com/browserless/claude-plugin), [Cursor](https://github.com/browserless/cursor-mcp-plugin), [n8n](https://github.com/browserless/n8n-nodes-browserless-api), [Dify](https://github.com/browserless/dify-plugin).
- Framework examples: [LangChain](https://github.com/browserless/browserless-langchain), [LlamaIndex](https://github.com/browserless/browserless-llamaindex), [Agno](https://github.com/browserless/browserless-agno), [Mastra](https://github.com/browserless/mastra-cookbook).
- [All repositories](https://github.com/browserless)

[YouTube](https://www.youtube.com/@browserless) · [Blog](https://www.browserless.io/blog?utm_source=github&utm_medium=referral&utm_campaign=gemini-extension&utm_content=footer) · [Changelog](https://www.browserless.io/changelog?utm_source=github&utm_medium=referral&utm_campaign=gemini-extension&utm_content=footer) · [Status](https://status.browserless.io/) · [X](https://x.com/browserless) · [LinkedIn](https://www.linkedin.com/company/browserless)

## License

SSPL-1.0

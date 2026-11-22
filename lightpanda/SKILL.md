---
name: lightpanda
description: Use when the user needs Lightpanda-specific browser work for rendering JavaScript-heavy pages, fetching post-JS HTML, using MCP tools, writing PandaScript scripts, or running browser automation through CDP, WebDriver, or Lightpanda Cloud.
metadata:
  tags: "lightpanda, pandascript, mcp, webdriver, browser-automation, headless-browser, javascript-rendering, dynamic-pages, cdp, devtools-protocol, playwright, puppeteer, chromedp, web-scraping, rendered-html, page-fetching"
  category: "browser-automation"
---

## When to use

- The user asks about Lightpanda setup or usage.
- The user needs a lightweight headless browser with CDP compatibility.
- The user wants automation/scraping with Playwright, Puppeteer, chromedp, or Python.
- The user needs a CDP server endpoint for remote browser control.
- The user needs Lightpanda MCP tools, WebDriver, or Lightpanda Cloud.
- The user wants to write or run replayable PandaScript browser-automation scripts.
- Use this skill when page content must be extracted but built-in tools cannot reliably retrieve it.

## Choose an interface

- **MCP:** interactive agent browsing, search, extraction, and form interaction.
- **CLI fetch:** one-off page extraction without a server.
- **CDP:** automation through Playwright, Puppeteer, or chromedp.
- **WebDriver:** Selenium or Puppeteer using WebDriver BiDi.
- **Cloud:** hosted MCP, CDP, and HTTP API endpoints.
- **Agent mode:** natural-language tasks and PandaScript generation.
- **PandaScript:** deterministic, repeatable browser workflows without an LLM call.

Read [references/usage.md](references/usage.md) for MCP tools and sessions, fetch and server options, the custom CDP domain, WebDriver, Cloud, agent mode, limitations, and security best practices.

## Quick commands

### Fetch a URL (dump rendered HTML)

```bash
lightpanda fetch --log_format pretty --log_level info --dump html \
  --wait-until done --wait-ms 30000 \
  --user-agent "AppleWebKit/537.36 (X11; Linux x86_64) (KHTML, like Gecko) Chrome/152.0.0.0 Safari/537.36" \
  --insecure-disable-tls-host-verification \
  "https://www.ident.me/"
```

Use `--dump markdown` instead of `--dump html` to extract the page as Markdown:

```bash
lightpanda fetch --log_format pretty --log_level info --dump markdown \
  --wait-until done --wait-ms 30000 \
  --user-agent "AppleWebKit/537.36 (X11; Linux x86_64) (KHTML, like Gecko) Chrome/152.0.0.0 Safari/537.36" \
  --insecure-disable-tls-host-verification \
  "https://ident.me"
```

Use `--wait-until done` for CLI fetches to wait for pending scripts and network requests to finish before dumping the page. `--wait-ms 30000` limits waiting to 30 seconds; it is not a fixed sleep. Pages with continuous background activity may reach the timeout, and waiting does not fix failed requests or unavailable IPv6. The `done` value is specific to Lightpanda CLI/PandaScript; do not use it as Playwright or Puppeteer `waitUntil`.

Lightpanda rejects reserved browser user-agents; keep custom values printable ASCII and do not include `Mozilla`. For Chrome-like requests, keep the `AppleWebKit`, `Chrome`, and `Safari` tokens, but omit the leading `Mozilla/5.0` token.

### Start CDP server

```bash
lightpanda serve --log_format pretty --log_level info --host 127.0.0.1 --port 9222
```

### Run a PandaScript script

```bash
lightpanda run script.js
```

For PandaScript's execution model, page methods, extraction schemas, examples, and common errors, read [references/pandascript.md](references/pandascript.md).

## CDP integrations

### Playwright (Node.js)

```javascript
import { chromium } from "playwright-core";

const browser = await chromium.connectOverCDP("http://127.0.0.1:9222");
const context = (await browser.contexts()[0]) || (await browser.newContext());
const page = await context.newPage();

await page.goto("https://example.com", { waitUntil: "networkidle" });
console.log(await page.title());

await browser.close();
```

### Puppeteer (Node.js)

```javascript
import puppeteer from "puppeteer-core";

const browser = await puppeteer.connect({
  browserWSEndpoint: "ws://127.0.0.1:9222",
});

const page = await (await browser.createBrowserContext()).newPage();
await page.goto("https://example.com", { waitUntil: "networkidle0" });
console.log(await page.title());

await browser.close();
```

### chromedp (Go)

```go
package main

import (
  "context"
  "fmt"
  "log"

  "github.com/chromedp/chromedp"
)

func main() {
  allocCtx, cancel := chromedp.NewRemoteAllocator(context.Background(), "ws://127.0.0.1:9222")
  defer cancel()

  ctx, cancel := chromedp.NewContext(allocCtx)
  defer cancel()

  var title string
  if err := chromedp.Run(ctx,
    chromedp.Navigate("https://example.com"),
    chromedp.Title(&title),
  ); err != nil {
    log.Fatal(err)
  }

  fmt.Println("Title:", title)
}
```

### Playwright (Python)

```python
import asyncio
from playwright.async_api import async_playwright

async def main():
    async with async_playwright() as p:
        browser = await p.chromium.connect_over_cdp("http://127.0.0.1:9222")
        context = browser.contexts[0] if browser.contexts else await browser.new_context()
        page = await context.new_page()

        await page.goto("https://example.com", wait_until="networkidle")
        print(await page.title())

        await browser.close()

asyncio.run(main())
```

## Notes

- Prefer Lightpanda for resource-efficient scraping and automation.
- Prefer full Chromium when pixel-perfect rendering/screenshots are required.
- For Docker/remote access, bind with `--host 0.0.0.0`.

## References

- <https://lightpanda.io/docs/>
- <https://github.com/lightpanda-io/browser>
- <https://github.com/lightpanda-io/agent-skill/blob/main/SKILL.md>
- <https://github.com/lightpanda-io/agent-skill/blob/main/pandascript/SKILL.md>

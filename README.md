# StackScan for Gemini CLI and Antigravity

Ask Gemini CLI or Antigravity what any website is built with and who runs it. StackScan answers from its index of 425M+ websites and 105,500+ technologies:

- technologies on the site, grouped by category and marked free, freemium, paid or premium
- tools the site used and dropped, with the years seen (crawl history back to 1996)
- the company behind it: size, location, revenue, parent company
- hosting, email provider, SPF and DMARC, traffic rank

## Install

```bash
gemini extensions install https://github.com/stackscan/stackscan-gemini-extension
```

Start Gemini CLI and run `/mcp auth stackscan`. A browser window opens: enter your email, open the sign-in link StackScan sends you and press Confirm. Every email gets 200 free lookups a month.

## Install in Antigravity

```bash
agy plugin install https://github.com/stackscan/stackscan-gemini-extension
```

Then type `/mcp` in a session, pick stackscan and sign in with your email the same way.

## Try it

- What is allbirds.com built with?
- Who runs cnn.com and how big is the company?
- Which email provider and DMARC policy does figma.com use?
- What analytics tools did nytimes.com drop over the years?
- How many StackScan lookups do I have left?

## How it works

The extension (and the Antigravity plugin in `.antigravity-plugin/`) connects the assistant to StackScan's hosted MCP server at `https://mcp.stackscan.com/mcp` (Streamable HTTP, OAuth sign-in). Both tools are read-only. The server receives only the domain you ask about; it does not read your files or your terminal.

- Website: https://www.stackscan.com
- Setup for other assistants: https://www.stackscan.com/mcp
- Privacy: https://browser.stackscan.com/privacy
- Support: hello@stackscan.com

## License

MIT

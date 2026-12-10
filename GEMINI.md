# StackScan

Use the StackScan tools when the user asks what a website is built with, which tools or platforms a site uses or stopped using, who runs a website, how big that company is, or where a site is hosted and which email provider it uses.

- `lookup_website` takes a domain (for example `allbirds.com`) and returns the technologies detected on the site by category and price tier, technologies it used and dropped with the years seen, the company behind it (size, location, revenue, parent company), hosting, email provider, SPF and DMARC, and traffic rank.
- `check_allowance` returns how many of the user's monthly lookups are used and left.

Pass a bare domain, not a full URL. To compare sites, look each one up separately. Each lookup of a site StackScan has data for uses one of the user's 200 monthly lookups; repeating the same site within 10 minutes is free.

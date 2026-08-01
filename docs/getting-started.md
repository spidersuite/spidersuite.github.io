---
title: 'Getting Started'
description: 'Quick start guide to begin using SpiderSuite'
---

# Getting Started

Welcome to SpiderSuite! This guide will help you get up and running quickly.

## Quick Start

<Steps>
<Step number={1}>

### Install SpiderSuite

Download and install SpiderSuite from [https://spidersuite.io/](https://spidersuite.io/)

<Callout type="info">
SpiderSuite is available for Windows and Linux (64-bit only).
</Callout>

</Step>

<Step number={2}>

### Launch the Application

Start SpiderSuite from your applications menu or desktop shortcut.

</Step>

<Step number={3}>

### Enter Target URL

In the main window, enter your target URL:

```
https://example.com
```

</Step>

<Step number={4}>

### Select Crawler Type

Choose the appropriate crawler for your target:

- **Static Crawler** - For traditional websites
- **Dynamic Crawler** - For JavaScript-heavy sites
- **API Crawler** - For API endpoints

</Step>

<Step number={5}>

### Start Crawling

Click the **[Start]** button and watch as SpiderSuite discovers pages.

</Step>

<Step number={6}>

### Analyze Results

Click on any page in the sitemap to view:
- Request and response data
- Forms and input fields
- Links and assets
- Technologies used

</Step>
</Steps>

## Your First Crawl

Let's walk through a complete example:

### Example: Crawling a Blog

<Tabs>
<Tab title="Setup">
**Target**: `https://example-blog.com`

**Configuration**:
- Crawler: Static Crawler
- Depth: 3 levels
- Page limit: 100 pages
- Delay: 200ms between requests
</Tab>

<Tab title="Execution">
1. Enter URL: `https://example-blog.com`
2. Select "Static Crawler"
3. Click **[Configure]** to adjust settings
4. Set depth to 3, page limit to 100
5. Click **[Start]**
6. Monitor progress in bottom-right corner
</Tab>

<Tab title="Analysis">
**What to look for**:
- Blog post URLs and structure
- Categories and tags
- Author pages
- RSS feeds
- API endpoints (if any)
- Search functionality

**Use filters** to find specific content:
```httpql
req.path contains "category"
req.path contains "author"
res.header["content-type"] contains "xml"
```
</Tab>

<Tab title="Export">
Export results for further analysis:

1. Click **Actions** → **Export**
2. Choose format (JSON, HTML, Sitemap)
3. Save to file
4. Use in other tools or documentation
</Tab>
</Tabs>

## Common Workflows

### Web Application Testing

<Steps>
<Step number={1}>

**Reconnaissance**
- Start with static crawler for initial mapping
- Use graph view to understand structure
- Identify interesting endpoints

</Step>

<Step number={2}>

**Deep Analysis**
- Switch to dynamic crawler for JavaScript content
- Test authentication flows
- Analyze API calls

</Step>

<Step number={3}>

**Testing**
- Use Request tool for manual testing
- Use Fuzzer for parameter testing
- Use Proxy to intercept and modify

</Step>

<Step number={4}>

**Documentation**
- Export sitemap
- Generate reports
- Save findings

</Step>
</Steps>

### Bug Bounty Hunting

<Card title="Recon Workflow">
1. **Enumerate subdomains** - crawl all in-scope domains
2. **Find hidden paths** - use brute-force crawler
3. **Map APIs** - use API crawler on discovered endpoints
4. **Analyze structure** - use graph view to find interesting patterns
5. **Test endpoints** - use Request and Fuzzer tools
6. **Export results** - save findings for reporting
</Card>

### API Testing

1. **Discover endpoints** - use API crawler
2. **Map structure** - analyze request/response patterns
3. **Test authentication** - check API key handling
4. **Fuzz parameters** - test with various inputs
5. **Compare versions** - if multiple API versions exist

## Essential Features

### Filtering with HTTPQL

Find exactly what you need:

```httpql
# Find all API endpoints
req.path contains "/api/"

# Find POST requests
req.method == "POST"

# Find errors
res.status >= 400

# Find large responses
res.body.length > 10000
```

### Graph Visualization

Understand site structure:

1. Click **Actions** → **Show Graph**
2. Use Tree View for hierarchy
3. Use Dot View for relationships
4. Double-click nodes to explore

### Request Testing

Test individual endpoints:

1. Right-click page in sitemap
2. Select **Send to Request**
3. Modify headers, body, parameters
4. Send and analyze response

### Comparing Pages

Find differences:

1. Right-click first page → **To Compare**
2. Right-click second page → **To Compare**
3. Open Compare Tool
4. Select pages and algorithm
5. Click **[Compare]**

## Tips for Success

<Callout type="success">
**Start with conservative settings** - low depth, moderate page limits, and request delays. You can always crawl again with more aggressive settings.
</Callout>

<Callout type="warning">
**Respect target servers** - use appropriate delays and concurrency to avoid overwhelming servers or triggering rate limits.
</Callout>

<Callout type="info">
**Save your work** - enable auto-save in preferences and manually save important sessions regularly.
</Callout>

## Next Steps

Now that you understand the basics:

1. **Explore the User Interface** - familiarize yourself with all views and panels
2. **Learn HTTPQL** - master advanced filtering techniques
3. **Try Different Crawlers** - experiment with static, dynamic, and API crawlers
4. **Use the Tools** - practice with Decoder and Compare tools
5. **Customize Settings** - configure SpiderSuite for your specific needs

<Card title="Learn More">
- [User Interface](/user-interface) - Detailed guide to all interface components
- [Crawler Configuration](/crawler-configuration) - Advanced configuration options
- [HTTPQL](/httpql) - Complete query language reference
- [Analysis](/analysis) - In-depth analysis techniques
</Card>

## Getting Help

<Callout type="info">
Visit [https://spidersuite.io/](https://spidersuite.io/) for additional resources, documentation, and community support.
</Callout>

**Contact Options**:
- Email: contact@spidersuite.io
- Twitter: [@spider_suite](https://twitter.com/spider_suite)
- Discord: [Join Server](https://discord.gg/7Gw4n7M2PG)

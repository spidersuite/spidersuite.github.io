import { Callout, Card, Tabs, Tab } from '@/components/MDXComponents'

# Standard Crawler

The Standard Crawler is optimized for traditional static websites with HTML-based navigation.

<Callout type="info">
The Standard Crawler is SpiderSuite's fastest and most efficient crawler, perfect for traditional websites.
</Callout>

## Overview

The Standard Crawler is designed for traditional websites that rely primarily on HTML links and server-side rendering. It's perfect for crawling documentation sites, blogs, and traditional web applications.

## When to Use

<div className="grid grid-cols-1 md:grid-cols-2 gap-6 my-8">

<Card title="✓ Best For">

- Static HTML websites
- Server-side rendered sites
- Traditional web applications
- Documentation sites
- Blogs and content sites

</Card>

<Card title="✗ Not Suitable For">

- Single Page Applications (SPAs)
- Heavy JavaScript sites
- AJAX-loaded content
- Dynamic web apps
- WebSocket applications

</Card>

</div>

## Basic Usage

Start a standard crawl with minimal configuration:
```bash
# Basic crawl
spidersuite crawl --url https://example.com

# Crawl with depth limit
spidersuite crawl --url https://example.com --depth 3

# Crawl specific domain only
spidersuite crawl --url https://example.com --domain-only
```

## Configuration Options

### Depth Control

Control how deep the crawler goes:

<Tabs>
<Tab title="Shallow Crawl">
```bash
# Homepage + one level
spidersuite crawl --url https://example.com --depth 1
```

Best for: Quick scans, testing

</Tab>

<Tab title="Medium Crawl">
```bash
# Recommended depth
spidersuite crawl --url https://example.com --depth 3
```

Best for: Most websites, comprehensive scans

</Tab>

<Tab title="Deep Crawl">
```bash
# Deep exploration
spidersuite crawl --url https://example.com --depth 5
```

Best for: Large sites, complete coverage

</Tab>
</Tabs>

### Threading and Performance

Optimize performance with threading options:
```bash
# Single threaded (slowest, safest)
spidersuite crawl --url https://example.com --threads 1

# Multi-threaded (recommended: 5-15)
spidersuite crawl --url https://example.com --threads 10

# High performance (may trigger rate limiting)
spidersuite crawl --url https://example.com --threads 50
```

<Callout type="warning">
**Rate Limiting Warning**: Using too many threads may trigger rate limiting. Start with 10 threads and adjust based on the target server's response.
</Callout>

### Rate Limiting

Respect server resources with rate limiting:
```bash
# Add delay between requests (milliseconds)
spidersuite crawl --url https://example.com --delay 1000

# Requests per second limit
spidersuite crawl --url https://example.com --rate-limit 5

# Respect robots.txt
spidersuite crawl --url https://example.com --respect-robots
```

## Advanced Features

### URL Filtering

Filter which URLs to crawl:
```bash
# Crawl only specific paths
spidersuite crawl --url https://example.com --include-path "/blog/*"

# Exclude certain paths
spidersuite crawl --url https://example.com --exclude-path "/admin/*"

# Multiple filters
spidersuite crawl --url https://example.com \
  --include-path "/docs/*" \
  --exclude-path "*/archive/*"
```

### Authentication

Crawl authenticated areas:

<Tabs>
<Tab title="Basic Auth">
```bash
spidersuite crawl --url https://example.com \
  --auth-type basic \
  --username admin \
  --password secret
```

</Tab>

<Tab title="Cookie Auth">
```bash
spidersuite crawl --url https://example.com \
  --cookie "session=abc123; token=xyz789"
```

</Tab>

<Tab title="Header Auth">
```bash
spidersuite crawl --url https://example.com \
  --header "Authorization: Bearer TOKEN"
```

</Tab>
</Tabs>

### Data Extraction

Extract specific data during crawling:
```bash
# Extract all links
spidersuite crawl --url https://example.com --extract-links

# Extract emails
spidersuite crawl --url https://example.com --extract-emails

# Extract phone numbers
spidersuite crawl --url https://example.com --extract-phones

# Custom regex extraction
spidersuite crawl --url https://example.com \
  --extract-pattern "\bAPI-KEY-[A-Z0-9]{32}\b"
```

## Configuration File

Use a configuration file for complex setups:
```yaml
# config.yaml
crawler:
  type: standard
  url: https://example.com
  depth: 3
  threads: 10
  
settings:
  timeout: 30
  user_agent: "SpiderSuite/2.1.4"
  respect_robots: true
  delay: 500
  
filters:
  include_paths:
    - "/docs/*"
    - "/api/*"
  exclude_paths:
    - "*/admin/*"
    
extraction:
  links: true
  emails: true
  patterns:
    - "\bAPI-KEY-[A-Z0-9]{32}\b"
    
output:
  format: json
  filename: scan-results.json
```

Then run with:
```bash
spidersuite crawl --config config.yaml
```

## Real-World Examples

### Example 1: Documentation Site Crawl
```bash
spidersuite crawl \
  --url https://docs.example.com \
  --depth 5 \
  --domain-only \
  --threads 15 \
  --extract-links \
  --output docs-crawl.json
```

### Example 2: E-commerce Product Crawl
```bash
spidersuite crawl \
  --url https://shop.example.com \
  --include-path "/products/*" \
  --exclude-path "*/cart/*" \
  --depth 4 \
  --delay 1000 \
  --extract-pattern "\$\d+\.\d{2}" \
  --output products.csv
```

### Example 3: News Site Archive
```bash
spidersuite crawl \
  --url https://news.example.com \
  --include-path "*/2024/*" \
  --depth 3 \
  --threads 20 \
  --extract-emails \
  --extract-links \
  --output news-archive.json
```

## Performance Tuning

<Card title="Optimization Tips">

### For Large Sites (10,000+ pages)

- Use 20-30 threads
- Set timeout to 15-20 seconds
- Enable domain-only filtering
- Use SQLite output for better performance

### For Small Sites (< 1,000 pages)

- Use 5-10 threads
- Set timeout to 30 seconds
- Add 500ms delay to be respectful
- Use JSON output for easy analysis

### For Rate-Limited Sites

- Use 2-3 threads maximum
- Add 2-5 second delays
- Rotate user agents
- Use `--respect-robots` flag

</Card>

## Troubleshooting

### Crawler Getting Blocked
```bash
# Rotate user agents
spidersuite crawl --url https://example.com --rotate-user-agent

# Add random delays
spidersuite crawl --url https://example.com --delay-random 1000-5000

# Use proxy
spidersuite crawl --url https://example.com --proxy http://proxy:8080
```

### Incomplete Crawl Results
```bash
# Increase timeout
spidersuite crawl --url https://example.com --timeout 60

# Increase depth
spidersuite crawl --url https://example.com --depth 5

# Check filters with verbose mode
spidersuite crawl --url https://example.com --verbose
```

<Callout type="success">
**Pro Tip**: Always test with a small depth (1-2) first, then increase once you've confirmed the crawler is working as expected.
</Callout>
```

### 8. Create More MDX Documentation Files

You can create as many MDX files as needed. Here are the file names you should create in `app/docs/`:
```
app/docs/
├── page.mdx (Introduction)
├── installation/
│   └── page.mdx
├── quick-start/
│   └── page.mdx
├── configuration/
│   └── page.mdx
├── standard-crawler/
│   └── page.mdx
├── headless-crawler/
│   └── page.mdx
├── bruteforce-crawler/
│   └── page.mdx
├── tor-crawler/
│   └── page.mdx
├── links-crawler/
│   └── page.mdx
├── intercept-tool/
│   └── page.mdx
├── request-tool/
│   └── page.mdx
├── fuzzer-tool/
│   └── page.mdx
├── import-export/
│   └── page.mdx
└── api-integration/
    └── page.mdx
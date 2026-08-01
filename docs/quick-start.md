import { Callout, Card, Steps, Step } from '@/components/MDXComponents'

# Quick Start Guide

Get up and running with SpiderSuite in under 5 minutes.

<Callout type="info">
This guide assumes you have already installed SpiderSuite. If not, check out the [Installation Guide](/docs/installation).
</Callout>

## Prerequisites

Before you begin, ensure you have:

- **Operating System**: Windows 10+, Ubuntu 20.04+, or macOS 11+
- **RAM**: 4GB minimum (8GB recommended)
- **Internet Connection**: For downloading and updates

## Your First Crawl

<Steps>
<Step number={1}>

### Verify Installation

First, verify that SpiderSuite is installed correctly:
```bash
spidersuite --version
```

You should see output like:
```
SpiderSuite v2.1.4
```

</Step>

<Step number={2}>

### Run a Basic Crawl

Let's crawl a simple website:
```bash
spidersuite crawl --url https://example.com --depth 2
```

<Callout type="success">
**Crawl Started!** SpiderSuite is now crawling the target website. Results will be saved to `./output/example.com/results.json`
</Callout>

</Step>

<Step number={3}>

### View Results

View the results of your crawl:
```bash
spidersuite view ./output/example.com/results.json
```

This will display:
- Total pages crawled
- Links discovered
- Response codes
- Potential issues

</Step>
</Steps>

## Understanding the Command

Let's break down the crawl command:

<Card title="Command Options">

- `crawl` - The main crawling command
- `--url` - Target website to crawl
- `--depth 2` - Crawl up to 2 levels deep from the starting URL

</Card>

## Advanced Example

Now let's try a more advanced crawl with custom options:
```bash
spidersuite crawl \
  --url https://testsite.com \
  --depth 3 \
  --threads 10 \
  --timeout 30 \
  --user-agent "SpiderSuite/2.1.4" \
  --output custom-scan.json
```

### Configuration Options Explained

| Option | Description | Default |
|--------|-------------|---------|
| `--depth` | Maximum crawl depth | 3 |
| `--threads` | Number of concurrent threads | 5 |
| `--timeout` | Request timeout in seconds | 30 |
| `--user-agent` | Custom user agent string | "SpiderSuite/2.1.4" |
| `--output` | Output filename | results.json |

## Using Different Crawler Types

<Callout type="info">
SpiderSuite offers 5 different crawler types for different use cases.
</Callout>

### Standard Crawler (Default)

Best for traditional static websites:
```bash
spidersuite crawl --url https://example.com --type standard
```

### Headless Crawler

For JavaScript-heavy websites:
```bash
spidersuite crawl --url https://spa-app.com --type headless
```

<Callout type="warning">
Headless crawler is slower but necessary for Single Page Applications (SPAs).
</Callout>

### TOR Crawler

For .onion domains:
```bash
spidersuite crawl --url http://example.onion --type tor
```

## Exporting Results

Export your results to different formats:
```bash
# Export to CSV
spidersuite export --input results.json --format csv --output results.csv

# Export to XML
spidersuite export --input results.json --format xml --output results.xml

# Export to XLSX
spidersuite export --input results.json --format xlsx --output results.xlsx
```

## Next Steps

<Card>

Congratulations! You've completed your first SpiderSuite scan. Here's what to explore next:

- **[Configuration](/docs/configuration)** - Learn advanced configuration options
- **[Intercept Tool](/docs/intercept-tool)** - Intercept and modify HTTP(S) traffic
- **[Fuzzer Tool](/docs/fuzzer-tool)** - Automated vulnerability testing

</Card>

## Troubleshooting

### Command Not Found

If you get a "command not found" error:
```bash
# Add SpiderSuite to your PATH
export PATH=$PATH:/usr/local/bin/spidersuite
```

### Connection Timeout

If requests are timing out:
```bash
# Increase timeout value
spidersuite crawl --url https://example.com --timeout 60

# Reduce thread count
spidersuite crawl --url https://example.com --threads 5
```

<Callout type="success">
Need more help? Join our [Discord community](https://discord.gg/spidersuite) or check the [FAQ](/docs/faq).
</Callout>
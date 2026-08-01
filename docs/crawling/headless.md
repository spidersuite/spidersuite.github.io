# Headless Crawler

This guide walks you through the process of crawling a website using Headless crawler.

## Why and when to use headless crawler

**Best for:** Modern JavaScript-heavy applications.

Uses a headless browser to render pages and execute JavaScript. Captures content generated dynamically by client-side code.

**Use when:**
- Target is a Single Page Application (SPA)
- Content loads via AJAX/Fetch
- JavaScript frameworks (React, Vue, Angular)

## Configurations
![Headless crawler configurations](/documentation/headless_config.png)

### Ignore query parameters
Configures the crawler to ignore crawling same paths with different query parameter values.
e.g. `https://example.com?param1=1&param2=2` == `https://example.com`

### Allow POST and PUT requests
Configures the crawler to allow the browser to send `POST` and `PUT` requests which can potentially modify server-side items.

### Crawl Resource Links from external domains:
Configures the spider to crawl resources (images, css, js, json, xml & fonts) hosted from a different host.
Most webpages use resources hosted from different hosts. If this feature is selected external resources will are crawled if this feature not selected only resources from the target host will be crawled.

### Follow `robots.txt` Exclusions:
Configures the crawler to follow the “/robots.txt” exclusions if available. The robots.txt exclusion is highly dependent on the user-agent used hence the crawler will follow the exclusions according to the user-agents you’ve chosen.

The robot’s exclusion standard, also known as the robot’s exclusion protocol or simply robots.txt, is a standard used by websites to communicate with web crawlers and other web robots.

### Scroll the page 
Configures the headless crawler to scroll to the bottom and back after the page is fully loaded.

<Callout type="info">
For sites with infinite scrolling, the crawler only scrolls until the second content load then scrolls back to the top.
</Callout>

### Fill html forms and inputs
Configures the headless crawler to fill all available html forms and inputs after the page is fully loaded.

<Callout type="info">
This option only allows for filling of forms and inputs without submision.
</Callout>

### Submit filled html forms and inputs
Configures the headless crawler to submit all filled html forms and inputs after the page is fully loaded.

<Callout type="info">
Only if all the required fields of the form or input are filled will the form be submitted.
</Callout>

### Show failed requests (4XX and 5XX)
Configures the crawler not to discard 4XX and 5XX error responses and instead, add them to database and send them to sitemap.
Connection, SSL and other system errors will not be added to sitemap only error responses with 4XX and 5XX.

## Crawling

<Steps>
<Step number={1}>
**Select Crawler Type**

Choose the `Headless Crawler` option from the dropdown menu.
</Step>

<Step number={2}>
**Enter Target URL**

 - Enter the target URL in the URL field
 - Ensure the URL includes the protocol (`http://` or `https://`)
 - Verify the URL is accessible

**Examples:**
 - `https://example.com`
 - `https://api.example.com/v1`
 - `http://localhost:3000`

</Step>

<Step number={3}>
**Configure the crawler**

Click the configuration icon to access and configure crawler settings.
</Step>

<Step number={4}>
**Configure Scope**

Define what URLs should be crawled:

- Include patterns
- Exclude patterns
</Step>

<Step number={5}>
**Start Crawling**

Click the `[Start]` button to begin the crawl. The crawler will immediately start processing the target.
</Step>

<Step number={6}>
**Monitor Progress**

Watch the progress indicator in the right corner:

**Progress:** `<pages_crawled>` / `<total_pages>`
</Step>

<Step number={7}>
**Control Crawling**

While crawling, you have several control options:

**Pause Crawler**
- Click `[Pause]` to temporarily stop crawling
- Already-sent requests will complete
- Pages in queue remain for resume

**Resume Crawler**
- Click `[Resume]` to continue from where you paused
- The crawler picks up immediately

**Stop Crawler**
- Click `[Stop]` to terminate the crawl completely
- Waits for in-flight requests to complete
- Cannot be resumed - must start fresh
</Step>
</Steps>

### Crawler Behavior

<Callout type="info">
The sitemap updates in real-time as pages are discovered.
</Callout>

<Card title="Understanding Crawler Actions">
**When you Pause:**
- Stops sending new requests
- Processes responses already received
- You may see a few more pages added to sitemap
- Can resume at any time

**When you Stop:**
- Terminates crawler threads
- Waits for pending responses
- Cleans up resources
- Cannot resume - state is lost
</Card>

<Callout type="warning">
After clicking Stop or Pause, you may see pages still being added to the sitemap. This is normal - the crawler is processing responses that were already in flight.
</Callout>

### Completion

When the crawler finishes:

1. An alert notification appears
2. The progress shows 100%
3. The sitemap contains all discovered pages
4. You can begin analysis

## Crawling Best Practices

### Start Small

Begin with conservative settings:

- Low depth limit (2-3 levels)
- Moderate page limit (100-500 pages)

Increase limits as you understand the target better.

### Respect Target Servers

- Honor robots.txt (if appropriate)
- Avoid overwhelming small servers

### Monitor Resource Usage

<Callout type="info">
For large sites, consider crawling in stages - start with a shallow crawl to understand the structure, then do targeted deep crawls on specific sections.
</Callout>

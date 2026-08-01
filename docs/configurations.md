# Crawler Configuration

SpiderSuite provides extensive configuration options to customize crawler behavior for different scenarios.


## Crawler Limits Configuration

Control the scope and intensity of crawling operations.

### Depth Limit

Set the maximum crawl depth from the starting URL.

- **Unlimited** - Crawl all reachable pages (use with caution)
- **Custom depth** - Specify maximum depth (e.g., 5 levels)

<Callout type="warning">
Setting unlimited depth on large sites can result in very long crawl times and excessive resource usage.
</Callout>

### Page Limit

Limit the total number of pages to crawl.

- **Unlimited** - No page limit
- **Custom limit** - Stop after crawling N pages

### Time Limit

Set a maximum duration for the crawl session.

- **No limit** - Continue until completion
- **Custom duration** - Stop after specified time (minutes/hours)

### Concurrent Requests

Configure how many simultaneous requests the crawler can make.

- **Low (1-5)** - Conservative, suitable for small servers
- **Medium (5-10)** - Balanced approach
- **High (10-20)** - Fast crawling for robust servers

<Callout type="danger">
High concurrency can overwhelm small servers or trigger rate limiting. Start with lower values and increase if needed.
</Callout>

## Crawler General Configuration

### Request Delay

Add delays between requests to avoid overwhelming the target server.

```
Minimum delay: 0ms
Maximum delay: 10000ms (10 seconds)
Recommended: 100-500ms
```

### Timeout Settings

Configure request timeout values:

- **Connection timeout** - Time to establish connection
- **Read timeout** - Time to receive response
- **Default**: 30 seconds for both

### User Agent

Set the User-Agent header sent with requests:

- **Default** - SpiderSuite default User-Agent
- **Browser** - Mimic popular browsers (Chrome, Firefox, Safari)
- **Custom** - Specify your own User-Agent string

### Redirect Handling

Configure how the crawler handles HTTP redirects:

- **Follow redirects** - Automatically follow 301/302 redirects
- **Maximum redirects** - Limit redirect chain length
- **Store redirect chain** - Keep track of all redirects

### Scope Configuration

Define what URLs the crawler should follow:

#### In-Scope Rules

- **Same domain only** - Only crawl pages on the same domain
- **Include subdomains** - Crawl all subdomains of target
- **Custom regex** - Define custom URL patterns to include

#### Out-of-Scope Rules

- **External links** - How to handle links to other domains
- **File types** - Exclude specific file extensions
- **URL patterns** - Exclude URLs matching patterns

<Card title="Example Scope Configuration">
Target: `https://example.com`

In-scope:
- `https://example.com/*`
- `https://api.example.com/*`
- `https://*.example.com/*`

Out-of-scope:
- `https://example.com/logout`
- `*.pdf`
- `*.zip`
</Card>

## Crawler Headers Configuration

Customize HTTP headers sent with each request.

### Default Headers

SpiderSuite includes standard headers by default:

- `User-Agent`
- `Accept`
- `Accept-Language`
- `Accept-Encoding`

### Custom Headers

Add custom headers for specific requirements:

1. Click **Add Header**
2. Enter header name
3. Enter header value
4. Headers apply to all requests

### Common Use Cases

<Tabs>
<Tab title="API Authentication">
```
Authorization: Bearer your-token-here
API-Key: your-api-key
```
</Tab>

<Tab title="Custom Cookies">
```
Cookie: session=abc123; user_id=456
```
</Tab>

<Tab title="Content Negotiation">
```
Accept: application/json
Content-Type: application/json
```
</Tab>
</Tabs>

## Crawler Input-Fields Configuration

Configure how the crawler handles form inputs and parameters.

### Form Handling

- **Auto-fill forms** - Automatically populate form fields
- **Submit forms** - Submit discovered forms
- **Default values** - Set default values for common input types

### Input Types

Configure values for different input types:

- **Text fields** - Default text value
- **Email fields** - Default email address
- **Number fields** - Default number
- **Date fields** - Default date
- **Checkboxes** - Default checked state
- **Radio buttons** - Default selection

<Callout type="info">
Smart defaults help the crawler explore authenticated sections and dynamic content.
</Callout>

## Crawler Exclusion Configuration

Specify resources and patterns to exclude from crawling.

### File Type Exclusions

Exclude specific file types:

- Images: `.jpg`, `.png`, `.gif`, `.svg`
- Documents: `.pdf`, `.doc`, `.xls`
- Media: `.mp4`, `.mp3`, `.avi`
- Archives: `.zip`, `.tar`, `.gz`

### URL Pattern Exclusions

Use regex patterns to exclude URLs:

```
/logout$
/signout
/admin/delete
.*\.(jpg|png|gif)$
```

### Directory Exclusions

Exclude entire directories:

- `/admin/`
- `/private/`
- `/internal/`

## Crawler Authentication Configuration

Configure authentication for accessing protected resources.

### HTTP Basic Authentication

For sites using HTTP Basic Auth:

1. Enable Basic Authentication
2. Enter username
3. Enter password

### Form-Based Authentication

For traditional login forms:

1. Select "Form-Based" authentication
2. Provide login URL
3. Specify username field name
4. Specify password field name
5. Enter credentials
6. Optional: Add logout detection pattern

### Session Management

- **Cookie persistence** - Maintain session cookies
- **Re-authentication** - Auto re-login on session expiry
- **Session validation** - Check if session is still valid

<Card title="Authentication Example">
Login URL: `https://example.com/login`
Username field: `email`
Password field: `password`
Logout pattern: `/logout` or "Sign Out" text
</Card>

## Crawler Proxy Configuration

Route crawler traffic through a proxy server.

### Proxy Settings

Configure proxy server details:

- **Proxy type** - HTTP, HTTPS, SOCKS4, SOCKS5
- **Host** - Proxy server address
- **Port** - Proxy server port
- **Authentication** - Username/password if required

### Upstream Proxy

Use SpiderSuite's built-in proxy or external proxy:

- **None** - Direct connection
- **SpiderSuite Proxy** - Use built-in proxy
- **External Proxy** - Use third-party proxy

### SSL/TLS Configuration

- **Verify SSL certificates** - Enable/disable certificate validation
- **Custom CA certificates** - Add trusted certificates

<Callout type="warning">
Disabling SSL verification can expose you to security risks. Only use this option in controlled testing environments.
</Callout>

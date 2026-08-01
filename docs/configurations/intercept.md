# INTERCEPT CONFIG

![Intercept](/documentation/intercept_config.png)

Configurations for the interceptor.

<Callout type="info">
For Standard Edition, Intercept uses chrome devtool protocal to intercept http(s) requests. 
So no need for CA Certificate installation.
</Callout>

## Filter

Configure the filter for deciding which requests should be intercepted and filtered.

### Intercept In-Scope Only

Once set, only the requests that match the scope will be intercepted / logged to history.

<Callout type="info">
You should use wildcards (* $) for comprehensive matching.
</Callout>

### Requests to intercept

This configures which requests (depending on origin) to intercept. These include:

`Document`, `Stylesheet`, `Image`, `Media`, `Font`, `Script`, `TextTrack`, `XHR`, `Fetch`, `Prefetch`, 
`EventSource`, `WebSocket`, `Manifest`, `SignedExchange`, `Ping`, `CSPViolationReport`, `Preflight`, `FedCM`, `Other`

## Match and Replace

Match and replace rules allow for the automated modification of HTTP messages as they transit through the proxy. 

These rules are ideal for real-time tasks such as updating headers and rewriting body content..

<Callout type="info">
Match and replace rules are only applied to items that are in scope.
</Callout>

---
title: "Expanding Your Attack Surface in Caido with Spider Suite"
date: "2026-03-06"
author: "3nock"
tags: ["tutorial"]
excerpt: "A brief guide on how to populate caido's sitemap using spidersuite crawlers."
---

import { Callout, Card, Tabs, Tab } from '@/components/MDXComponents'

When performing web penetration testing, having a comprehensive target sitemap can make or break your assessment. In this post, I'll show you how to supercharge [Caido's](https://caido.io/) sitemap by pairing it with [Spider Suite](https://spidersuite.io/) crawlers.


## What is Caido?

[Caido](https://caido.io/) is a lightweight, modern web security auditing tool designed for security professionals. Built as a fast and developer-friendly alternative for testing web applications, Caido allows you to intercept, replay, and analyze HTTP traffic with ease. It has quickly become a go-to tool for web penetration testers looking for a clean, performant proxy experience.


## What is Spider Suite?

[Spider Suite](https://spidersuite.io/) is an advanced web security crawler, developed to help security researchers when performing web security assessments. It crawls and maps a target's full attack surface automatically.


## The Problem

When using Caido for web penetration testing, I often find that manually navigating through a target site only produces a very limited attack surface. I always can't help but wonder whether the bug or security issue I'm looking for is hiding on a page I never successfully mapped.


## The Solution

Since Caido operates as a proxy and Spider Suite supports proxy connections, you can redirect all of Spider Suite's crawler traffic through Caido's proxy. This allows every crawled page to be mapped directly into Caido's target sitemap giving you a far more complete picture of the attack surface with minimal manual effort.


## Step-by-Step Guide

### 1. Configure Caido

![caido](/blog/populating-caido/caido.png)

1. Open Caido and choose your instance.
2. Note the **Host** and **Port** Caido is listening on (default is usually `127.0.0.1:8080`).
3. Ensure the **Proxy Listener** is active.
4. Turn off **Intercept** so traffic flows through automatically without requiring manual forwarding.
5. Set up your **Target Scope** to focus Caido's logging on the relevant domain(s).

<Callout type="info">
You can configure the scope under **Scope** settings to avoid capturing unwanted third-party traffic.
</Callout>

### 2. Configure Spider Suite's Crawler and Proxy Connection

1. Open your **Spider Suite** application.
2. Choose the crawler type you are going to use. (in this case i'm using `Standard Crawler`).
3. Open the choosen crawler config by clicking on config.
4. Navigate to the **Proxy** tab.
5. Enable **Use Proxy** and enter the **Host** and **Port** matching your Caido listener (e.g., `127.0.0.1:8080`).
6. Set Caido's CA certificate if not installed in the system you are using.

<Callout type="info">
To intercept http(s) traffic from spidersuite using caido requires either;

 - Caido CA Certificate be installed in your system OR.
 - Provide path to downloaded caido's CA Certificate.

see caido's documentation on its [CA Certificates](https://docs.caido.io/app/guides/ca_certificate_importing.html).

</Callout>

5. Save the configuration.

![spidersuite config](/blog/populating-caido/config.png)

<Callout type="info">
You can also fine-tune other crawler settings — such as crawl depth, request limits, and thread count — to suit your testing needs before saving.
</Callout>

<Callout type="warning">
To intercept crawler http(s) traffic with caido's proxy smoothly you have to disable `Use HTTP2` and `Use HTTP pipelining` configurations on spidersuite.
</Callout>


### 3. Start Crawling

1. In Spider Suite, configure your **target URL:** `https://crawler-test.com/` and any additional crawl options.
2. `Start` the crawl.
3. As Spider Suite navigates the target, all HTTP requests will be routed through Caido's proxy.
4. Watch as both **Spider Suite's sitemap** and **Caido's HTTP history/sitemap** are populated in real time with the crawl results.


## Results

Once the crawl completes, you'll have a significantly expanded attack surface logged inside Caido including endpoints, parameters, and paths that would have been missed through manual browsing alone. From here, you can use Caido's built-in tools to replay requests, fuzz parameters, and dig deeper into any interesting findings.

### Caido Results
![caido results](/blog/populating-caido/caido_results.png)

### SpiderSuite Results
![spidersuite results](/blog/populating-caido/spidersuite_results.png)

## Why This Combination Works

<table>
  <thead>
    <tr>
      <th>Tool</th>
      <th>Role</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://spidersuite.io/">Spider Suite</a></td>
      <td>Automated crawler, discovers pages and endpoints</td>
    </tr>
    <tr>
      <td><a href="https://caido.io/">Caido</a></td>
      <td>Proxy + analysis, logs, replays and audits traffic</td>
    </tr>
  </tbody>
</table>

Together, they cover each other's gaps: Spider Suite handles breadth of discovery, while Caido handles depth of analysis.

Thank you for taking the time to read this post! If you found it useful, please share it with your peers and fellow security researchers. Happy hunting!

---
title: "First time crawling with SpiderSuite"
date: "2026-02-02"
author: "3nock"
tags: ["tutorial"]
excerpt: "A brief guide on how to crawl a target site using SpiderSuite."
---

import { Callout, Card, Tabs, Tab } from '@/components/MDXComponents'

This guide is intended to serve as a basic introduction for using SpiderSuite to perform target site **crawling**. This guide is especially useful if you are new to crawling with SpiderSuite. On that note, this document is not intended to be a comprehensive guide for using SpiderSuite.

## Target

The target for this guide is [https://crawler-test.com/](https://crawler-test.com/), a website for testing the capabilities and reach of web security crawlers.

## Launching

Start SpiderSuite application in your system. For this guide I am using windows portable version of SpiderSuite.

Open the SpiderSuite folder and start SpiderSuite.

## Crawling

<Steps>
<Step number={1}>
**Select Crawler Type**

Choose a crawler to use depending on your need. For this tutorial we'll use the `Standard Crawler`.
![crawler type](/blog/beginer-guide/crawler_type.png)
</Step>

<Step number={2}>
**Enter Target**

Enter target url in this case `https://crawler-test.com/`.

![crawler type](/blog/beginer-guide/target.png)

<Callout type="info">
The crawler will only crawl paths that are after the provided target path.
e.g. 
If Target is: `https://crawler-test.com/`, The crawler will crawl all paths of `crawler-test.com`
If Target is: `https://crawler-test.com/tutorials`, The crawler will crawll only paths after `/tutotials/*` and ignore all other paths.
</Callout>

<Callout type="warning">
You should always provide a valid target URL with valid scheme (`http`,`https`,`ftp`) and valid hostname.
If the target URL is invalid the crawler will fail.
</Callout>
</Step>

<Step number={3}>
**Configure the crawler**

Click the configuration icon to access and configure crawler settings.

<Callout type="warning">
Make sure you `uncheck(unset)` the proxy if you are not using proxy for the current crawl as all request will be directed towards the proxy if you have set one and it is very easy to forget that you previously set to use a proxy.
</Callout>
</Step>

<Step number={4}>
**Start Crawling**

Click the `[Start]` button to begin the crawl. The crawler will immediately start processing the target.
</Step>

<Step number={5}>
**Monitor Progress**

Watch the progress indicator in the right corner:

**Progress:** `<pages_crawled>` / `<total_pages>`
</Step>

<Step number={6}>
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

## Results

Display and analysis of crawled pages.

### Sitemap

All the results from `Crawling` will be displayed on SpiderSuite's Sitemap.

![image](/blog/beginer-guide/sitemap1.png)

The actual pages are already saved on SpiderSuite's current project database (.sspd) file.

<Callout type="info">
To view content of any page on the sitemap simply click on it and all its content will be displayed on the structure and source tab
</Callout>

You can perform desired actions on a page on sitemap by right clicking on it and choosing the action you want to perform.
![image](/blog/beginer-guide/sitemap_click_actions.png)

Or You can perform desired actions on the entire list on sitemap by clicking on the `Actions` button. Please note that the Actions button is only activated if there are links on the sitemap.
![image](/blog/beginer-guide/sitemap4.png)

### Structure

You can browse the structure and source tab to view all the content extracted from the particular page you clicked on.

![image](/blog/beginer-guide/structure.png)

### Source

![image](/blog/beginer-guide/source.png)

### Graph

SpiderSuite has the capabilities of visualizing the links on the sitemap using a graph and also ability to manipulate the graph to your liking.

- Visualize the Entire sitemap's on a graph.

Simply click on the `Actions` button and click on `Show Graph` action to visualize the graph.
![image](/blog/beginer-guide/show_Graph2.png)

- Visualize a sitemap branch on a graph.

First change the Sitemap's view to `Tree` view.

Then Simply `right click` on the branch you want to visualize and click on `Show Graph`. This will only show the graph for that particular choosen branch.
![image](/blog/beginer-guide/show_graph1.png)

**The Graph**
![image](/blog/beginer-guide/graph.png)

You can manipulate the graph to you linking by simply clicking on the action icons on graph menu bar and set your desired configurations.

## Conclusion

This is just a brief guide on how to get starting with crawling using SpiderSuite. As I know getting started with a new software can sometimes be hard to do but i have tried to design SpiderSuite to be easy to use and I will continue to write many articles and blog posts on the use cases of SpiderSuite.

This article will be modified as days go on, so please revisit this post to see if there are any updates.

Thank you for your time.

# Intercepting

<Callout type="info">
Only http(s) traffic from the in-built SpiderSuite's chrome can be intercepted.
</Callout>

<Steps>
<Step number={1}>
**Configure Interceptor**

Configure the interceptor to your liking,by choosing what to intercept, Scope of interception and also automatoc match and replace rules.
</Step>

<Step number={2}>
**Open Browser**

Open the chrome browser by clicking the chrome button ![chrome](/documentation/chrome.png)
</Step>

<Step number={3}>
**Start Interceptor**

To begin intercepting proxied traffic, click on the button ![intercept off](/documentation/intercept_off.png) to ![intercept on](/documentation/intercept_on.png)

This will result to http(s) requests being intercepted.
</Step>
</Steps>

## Interception

**Intercepted Request**
![intercepted Request](/documentation/intercepted_req.png)

**To intercept response of a request**;
 - **Right click** on request to open **context menu**.
 - CLick on the `Intercept Response`.
 ![intercept Response](/documentation/intercept_resp.png)

**Intercepted Response**
![intercepted Response](/documentation/intercepted_resp.png)

### Modifying Intercepted Traffic
To make modifications to an intercepted HTTP requests and responses, 
click inside the intercept Editor then make the modification and proceed with `Fowarding` the request or response.

<Callout type="info">
Click on the  undo button to restore traffic to its original state.
</Callout>

### Forwarding Intercepted Traffic
Clicking on the `[Forward]` button will send the traffic to its target recipient.

<Callout type="info">
Any forwarded traffic that was modified from its original state will be marked as Edited within the State column of traffic tables.
</Callout>

### Dropping Intercepted Traffic
Clicking on the `[Drop]` button will stop the traffic from being sent to its target recipient.

### Sending Traffic to Other Interfaces
To send intercepted traffic to other interfaces, right-click within the editor to open the context menu, and select a Send to...
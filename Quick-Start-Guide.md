## The Basics <a href="https://www.tudelft.nl"><img align="right" width="100" src="./.img/logui.svg" /></a>

Welcome to the LogUI client quick start guide! This page should provide you with all of the basic information that you need to get a bare-bones version of LogUI client up and running with one of your applications.

> **Bear in mind that at the moment, LogUI is specifically suited to a single page. You can of course expand on telling what LogUI to log (via the configuration object) to cover multiple pages, but support for this is still somewhat limited and will be improved upon over time.** *By a single page, we mean something like a results page from a search engine, where we wish to track interactions in a fine-grained manner.*

Setting everything up depends heavily on your application, and how you have implemented. Since we cannot possibly provide detailed instructions for every application, we are going to a simple, example webpage as the basis for our application to show you what you need to do to integrate the LogUI client into it. The page is called *Sample Search*, and mimics a simple *Search Engine Results Page (SERP)*, like what you would see after typing a query into *Google*, for example.

We'll walk you through all of the necessary steps to get *Simple Search* up and running with LogUI. Once you have an idea of what you can do (and how), you can then take more time reading the more in-depth documentation on how to configure the LogUI client.

For now though, this quick start guide is split up into six main steps.

1. The first involves downloading the compiled library.
2. We then include the library in your application's static files and template(s).
3. Next, we configure the basic *configuration object* that tells LogUI what to log.
4. We then setup the LogUI server for your application.
5. We obtain the authentication token and include it in the configuration object.
6. We then write a small amount of JavaScript to start the LogUI client on a page load.

### **1. Download the Compiled Library**

First, you need to acquire a copy of the LogUI client. You can do find out how to do this by reading the *[[Acquiring the LogUI client|Acquiring]]* Wiki page.

### **2. Include it in your Application's Static Files and Template**

You then need to take the `logui.bundle.js` module you have downloaded/compliled, and place it in the `static` directory for your application.

> The `static` directory is the location from which your application's server serves static files (such as CSS, JavaScript, and images). It may not be a simple directory; you may need to place it on some kind of [CDN](https://en.wikipedia.org/wiki/Content_delivery_network), if you have a complex setup!

![Placing the `logui.bundle.js` file in the correct location.](./.img/quickstart-js.png)

From the screenshot above, we can see that the `logui.bundle.js` file has been placed into the `js` directory of our `static` directory for the `sample-search` app. While this 'application' is a simple webpage to demonstrate how the LogUI client works, the message is still served: *place this file in a location that your web server will be able to host to any clients that request it.*

You then need to open the basic *HTML template* for your application, and append a `<script>` tag to the bottom of the markup. Again, this will vary wildly depending on your environment, setup, and application &mdash; for a [*Django*](https://www.djangoproject.com/) or other server-side implementation, for example, place this in the template(s) that will hold content you wish to track user interactions on.

Include the following snippet just after the `</body>` has been closed.

```javascript
<script src="<PATH-TO-STATIC>/logui.bundle.js">
```

Replace `<PATH-TO-STATIC>` with the necessary path to your static directory when it is being hosted by your webserver. This could be as simple as `/static/`, or may require something more extravagant, like a Django template tag &mdash; `{% static 'logui.bundle.js' %}`.

In the screenshot below, you can see the inclusion of the preceding markup snippet in the Sample Search template on line 73 of the presented file.

![Adding the necessary `<script>` tag to the application's template.](./.img/quickstart-template.png)

### **3. Create the Configuration Object**

Next, you need to create what we call the *configuration object.* This is a JavaScript object `{}` that provides all of the necessary details for the LogUI client to start tracking information on your application. You can read the *[[Configuration Object|Configuration-Object]]* Wiki page for detailed information on what you need to supply.

For now, we're going to include the following simple configuration object in our template.

```javascript
let configurationObject = {
    logUIConfiguration: {
        endpoint: 'ws://path-to-server:8000/ws/endpoint',
        authorisationToken: 'TO-BE-FILLED-LATER',
        verbose: true,
    },
    applicationSpecificData: {
        userID: 123,
    },
    trackingConfiguration: {
        'querybox-focus': {
            selector: '#input-box',
            event: 'focus',
            name: 'QUERYBOX_FOCUS',
        },
        'querybox-losefocus': {
            selector: '#input-box',
            event: 'blur',
            name: 'QUERYBOX_BLUR',
        },
        'querybox-change': {
            selector: '#input-box',
            event: 'keyup',
            name: 'QUERYBOX_CHANGE',
            metadata: [
                {
                    nameForLog: 'value',
                    sourcer: 'elementProperty',
                    lookFor: 'value',
                }
            ],
        },
        'left-rail-item-mousemovements': {
            selector: '#left-rail-results li',
            event: 'mouseHover',
            properties: {
                mouseenter: {
                    name: 'LEFT_RAIL_RESULT_HOVER_IN',
                },
                mouseleave: {
                    name: 'LEFT_RAIL_RESULT_HOVER_OUT',
                }
            },
        },
    },
}
```

Let's digest what is being done here. We'll split the explanation up into three main sections: one one `logUIConfiguration`; one on `applicationSpecificData`, and one on the `trackingConfiguration`.

> Again, refer to the [[*Configuration Object* Wiki page|Configuration-Object]] for more detailed information.

#### The `logUIConfiguration` Component

This component of the configuration object requires three settings.



        endpoint: 'ws://path-to-server:8000/ws/endpoint',
        authorisationToken: 'TO-BE-FILLED-LATER',
        verbose: true,


#### The `applicationSpecificData` Component

Blah

#### The `trackingConfiguration` Component

Blah





### **4. Setup your LogUI Server Instance**

### **5. Include the Authentication Token**

### **6. Drive the LogUI Client**

Add code telling LogUI client to start
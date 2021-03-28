## What is the Configuration Object? <a href="https://www.tudelft.nl"><img align="right" width="100" src="./.img/logui.svg" /></a>

The *configuration object* is a JavaScript object `{}` that is passed to the LogUI client when it is started/initialised. This object is hugely important. It tells the LogUI client some key information, including:

* what the corresponding LogUI server endpoint URL is;
* what the *authentication token* is to enable communication with the server;
* details on what **[[browser wide|Browser-Events]]** events should be tracked; and
* details on what *element level* events should be tracked.

### What does it Look Like?

We provide a complete example of a configuration object below for your reference. We'll provide subsections below, providing detailed information on each of the different components of the configuration object.

> **Providing a badly-formed configuration object &mdash; or providing a configuration object with missing *required* settings &mdash; will result in an `Error` being raised by the LogUI client.**

```javascript
let configurationObject = {
    logUIConfiguration: {
        endpoint: 'ws://path-to-server:8000/ws/endpoint/',
        authorisationToken: 'AUTHTOKEN',  // The authentication token.
        verbose: true,
        browserEvents: {
            // See the Browser Events Wiki page.
        }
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
            metadata: [
                {
                    nameForLog: 'resultRank',
                    sourcer: 'elementAttribute',
                    lookFor: 'data-rank',
                }
            ]
        },
    },
}
```


#### **`logUIConfiguration`**

The **`logUIConfiguration`** object provides details and settings global to the instance of the LogUI client that you are initialising. Two settings are required; two are optional. These are listed and detailed below.

* **`endpoint` (Required)** The `endpoint` setting expects a string; this string represents the full URL of the WebSocket endpoint for the LogUI Server you will connect to. The path is always set to `/ws/endpoint/`. Join the full hostname (and port, if not running on port 80) to the path. If you are running LogUI server at `someserver.tudelft.nl` on port 80, you would enter `ws://someserver.tudelft.nl/ws/endpoint/` for the `endpoint` setting. **If an incorrect value is supplied, the LogUI client will fail to connect, nothing will be logged!**

* **`authorisationToken` (Required)** The `authorisationToken` setting expects a string; it is the authorisation token that you can obtain from the LogUI server control application for the flight you want to track interactions for. [Refer to the LogUI server documentation](https://github.com/logui-framework/server/wiki/Control-Application-(Managing-Applications)#the-authorisation-token) for more information on how to obtain this token.

* **`verbose` (Optional; default `false`)** This setting is a boolean; it denotes whether the LogUI client should output to the browser's console information about what is happening internally within the client at any given time. This is a useful option for debugging. Set this setting to `true` to see detailed output from the LogUI client (especially when events are captured and logged); set it to `false` in a production environment. `Error` messages when `verbose` is set to `false` will still be visible in the browser's console.

* **`browserEvents` (Optional; if not supplied, default settings applied)** The `browserEvents` setting expects a nested JavaScript object; the settings provided here vary depending on the browser event handlers present. Refer to the [[Browser Events Wiki page|Browser-Events]] for more information on what can be provided here.

#### **`applicationSpecificData`**

`applicationSpecificData` is a setting that allows you to provide additional information about your application that is stored with each captured event by the LogUI client. This information could, for example, include information on the `userID` that a participant is assigned; it could also provide the experimental `condition` they have been assigned to. The idea here is that by attaching this information to each logged event, you'll then be able to filter events by, say, the `condition` to obtain average summary statistics for a given experimental condition.

The information you provide `applicationSpecificData` is appended to *every logged interaction by the LogUI client.* You can alter the application specific data while the client is running by using the [[LogUI client API|API]] &mdash; refer to functions `deleteApplicationSpecificDataKey()` and `updateApplicationSpecificData()` for more information.

Application specific data is provided in a nested JavaScript application, such as shown in the example below.

```javascript
...
applicationSpecificData: {
    userID: 123,
    condition: 2,
}
...
```

You can even nest JavaScript objects, too, like so.

```javascript
...
applicationSpecificData: {
    userID: 123,
    condition: 2,
    loginDetails: {
        loggedInTimestamp: 1616942617,
        completedDemographics: true,
    }
}
...
```

Whatever information you need to provide here, the LogUI client will support it. The only caveat is that any objects placed here **must be serialisable!**

If you do not require to provide application specific data, simply provide an empty JavaScript object, as shown below.

```javascript
...
applicationSpecificData: {}
...
```

#### **`trackingConfiguration`**

The third component of the configuration obejct is the `trackingConfiguration`. This component houses all of the details required for determing *what elements to track*, and *what events to track on those elements.* In addition, you can specify here additional information to be captured when an event takes place on a specified element &mdash; we call this *metadata.*

The *trackingConfiguration* is an array of JavaScript objects; each object represents the **mapping between an element and an event.** Note that `metadata` and `properties` are optional. We list an example `trackingConfiguration` mapping object below for reference. This example makes use of all four settings.

```javascript
'left-rail-item-mousemovements': {  // Mapping name (between element(s) and event)
    selector: '#left-rail-results li',  // Selector
    event: 'mouseover',  // Event
    name: 'LEFT_RAIN_ITEM_MOUSEOVER',  // Log event name
    metadata: [  // Metadata (optional)
        {
            nameForLog: 'resultRank',
            sourcer: 'elementAttribute',
            lookFor: 'data-rank',
        }
    ]
},
```

* **Mapping Name**

name

selector

event 

name

properties -- refer to [[event handlers|Event-Handlers]] -- this one only works when you specify an event covered by LogUI, not a generic one.

metadata -- refer to [[metadata sourcers|Metadata-Sourcers]]


### Example Configuration Object

Provide an example configuration object.
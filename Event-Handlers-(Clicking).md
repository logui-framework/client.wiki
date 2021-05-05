## `mouseClick`: Clicking the Mouse on an Element <a href="https://www.tudelft.nl"><img align="right" width="100" src="./.img/logui.svg" /></a>

The **`mouseClick`** LogUI event handler provides enhanced handling of mouse click events that take place on the element(s) that you specify. **This custom event handler is supported as of LogUI Client version 0.5.3e.**

The `mouseClick` event handler supports the ability to detect clicks on an element with either the *primary*, *secondary*, or *auxiliary* mouse buttons. This is opposed to the standard `click` event, which works only with the *primary* mouse button. While support for detecting click events on auxiliary buttons is possible with contemporary browsers, support is still not widespread &mdash; Safari, for example, does not support it. The `mouseClick` events implements detection of a click event across all these buttons, and works on all contemporary web browsers.

To be explicit, the following buttons are supported. Note that the operating system decides what buttons are which, and is customisable by the user of the system. This is why we don't use *left*, *middle*, or *right* to name mouse buttons.

* The `primary` button. This is by default the left button on the mouse, or a tap/click on the trackpad.
* The `secondary` button. This is usually the right button on the mouse, or two fingers tapping on a trackpad.
* The `auxiliary` button. This is usually a click of the scrollwheel in the middle of the mouse, or the middle button (if no scrollwheel is present). Typically, this event is not captured on a trackpad.

LogUI also supports the ability to track clicks from two further, seldom found buttons. These are often found on higher-end mice.

* The `auxiliary2` button. This is usually mapped to the browser's back navigation button.
* The `auxiliary3` button. This is usually mapped to the browser's forward navigation button.

We don't recommend that you track for `auxiliary2` or `auxiliary3` events; you'll probably be disappointed unless you know your users will have these buttons available to them (and actually use them!).

> **Be careful tracking `secondary` click events.** If you have context menus appear when the user clicks the secondary button (as is what happens by default on a web browser), the event can be missed. LogUI does not alter the behaviour of your application; if you wish to guarantee this behaviour be recorded, you must suppress context menus appearing when the user clicks the secondary button on their mouse/trackpad.

A click event constitutes two native events on an element: a `mousedown` event, which is triggered when the mouse button/trackpad is pushed down, and a `mouseup` event, which is triggered when the button/trackpad is released. The duration of the click is recorded (from `mousedown` to `mouseup`), as well as which button was used on the mouse to initiate the `mouseClick`.

## Example Usage

Specify the following configuration to use the `mouseClick` event. Note that `metadata` can be recorded for the element(s) in question in the [[normal way|Metadata-Sourcers]].

                'clickBox-left': {
                    selector: '#left-click-box',
                    event: 'mouseClick',
                    properties: {
                        primary: {
                            name: 'CLICK_LEFT',
                        },
                    },
                    metadata: [
                        {
                            nameForLog: 'SAMPLE',
                            sourcer: 'elementAttribute',
                            lookFor: 'data-sample',
                        },
                    ]
                },

## Returned Event Object

The following JSON output provides an example event that is called using the `mouseClick` event handler. In the example below, the ???????? event is used.

Pay particular attention to the `eventDetails` object.

* The `eventType` is an `interactionEvent` as usual for a user interaction.
* The `type` of the event is a `mouseClick`.
* `button` yields the button that was used for the `mouseClick` event.
    * `primary` denotes the *primary* mouse button (by default, the left button).
    * `secondary` denotes the *secondary* mouse button (by default, the right button).
    * `auxiliary` denotes the *auxiliary* mouse button (by default, the scrollwheel button, or a middle button).
    * `auxiliary2` denotes the *second auxiliary* button, usually found on high-end gaming mice. This is usually tied to the *back navigation button* on the mouse (by default).
    * `auxiliary3` denotes the *third auxiliary* button, usually found on high-end gaming mice. This is usually tied to the *forward navigation button* on the mouse (by default).
* `clickDuration` reports the time, in milliseonds, of the click duration.

Metadata and application specific data is reported in the usual way.

```json
{
    "applicationSpecificData": {
        ...
    },
    "eventDetails": {
        "clickDuration": 115.9849999967264,
        "type": "mouseClick",
        "button": "primary",
        "name": "CLICK_LEFT"
    },
    "eventType": "interactionEvent",
    "metadata": [
    	...
    ],
    "sessionID": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
    "timestamps": {
        "eventTimestamp": "Wed May 05 2021 22:16:59 GMT+0100 (British Summer Time)",
        "sinceSessionStartMillis": 4701037,
        "sinceLogUILoadMillis": 1774
    }
}
```
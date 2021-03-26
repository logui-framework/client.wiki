## Capturing Events <a href="https://www.tudelft.nl"><img align="right" width="100" src="./.img/logui.svg" /></a>

what events are there?

- then specific ones

fallback to...

- global events

global events are covered in the MDN documentation. simple capture. for example, keyup captures the event when a keypress ends in an input field.

### LogUI Specific Event Handlers

we have these to bunch together event (such as mouseentry and mouseleave for hovers) into a single event.

added bonus: can add additional logic to handle the event and determine if it should be captured or not.
further added bonus: the use of additional properties to control the event capture!
    - for example, can specify when we submit a form to submit a value from the element with the submission event!

### List of Event Handlers

- Hovering

- Form submission

(more will be added over time).
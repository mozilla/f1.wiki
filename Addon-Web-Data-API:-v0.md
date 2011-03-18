The share addon and share web app communicate with each other via [postMessage](https://developer.mozilla.org/en/DOM/window.postMessage).

Currently (as of March 3/18/2011), the addon initializes the web app by changing the URL of the browser element that contains the web UI. It uses a fragment ID (the #part of an URL) to communicate the page options to the web app, in normal URL-encoded format (name=value&name=value). The web app then converts the name value pairs into a JS object and use it to initialize the page contents: display of the share thumbnail, the URL and description of the page being shared.

However, that fragment ID communication will be part of v1 of the data API, see **Action Items** at the end.

## Message Structure

The messages passed between the addon and web are JSON messages with the following properties:

* **topic**: string with the message topic name.
* **data**: JS Object that contains the data relevant to the topic.

So a topic publication can only have one item of data passed to it. However, that data can be an object with an arbitrary set of named properties, or it could be an array, string, any valid JSON value.

## Initialization

### Addon

The Addon observes "content-document-global-created", then creates a <browser> element to hold the web UI.

When the observer fires, the addon tests the event to see if it was for the URL that matches the share web UI URL. If the URL matches, then browser.contentWindow.wrappedJSObject.addEventListener("message", function (evt) {}) to register a message listener for the web content.

The Addon will only process message events if the event.origin URL starts with the URL of the share page. It uses a "startswith" check because the URL may have had querystring arguments on it. Although, querystring arguments are not used to initialize the panel, so this check may be able to be changed to an exact string match.

## Web

The web app loads the "dispatch" module from scripts/dispatch.js, and calls dispatch.sub() to listen to specific messages. dispatch attaches listeners to postMessage that are unique to each call to dispatch.sub. This is done to avoid errors any any other subscription from stopping code execution flow of other subscriptions, and still have get reasonable error tracebacks.

dispatch.sub will only process message events that come from the exact domain of the page that loaded dispatch, or from "chrome://browser". There is an optional targetOrigin argument to dispatch.sub() that can be passed, which is useful for listening to the OAUTH window results, but the main point is that a message event.origin check is always done.




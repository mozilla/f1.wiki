The share addon and share web app communicate with each other via [postMessage](https://developer.mozilla.org/en/DOM/window.postMessage).

Currently (as of March 3/18/2011), the addon initializes the web app by changing the URL of the browser element that contains the web UI. It uses a fragment ID (the #part of an URL) to communicate the page options to the web app, in normal URL-encoded format (name=value&name=value). The web app then converts the name value pairs into a JS object and use it to initialize the page contents: display of the share thumbnail, the URL and description of the page being shared.

However, that fragment ID communication will be converted to the postMessage API in v1 of the data API, see **Action Items** at the end.

## Message Structure

The messages passed via postMessage between the addon and web are JSON messages with the following properties:

* **topic**: string with the message topic name.
* **data**: JS Object that contains the data relevant to the topic.

So a topic publication can only have one item of data passed to it. However, that data can be an object with an arbitrary set of named properties, or it could be an array, string, any valid JSON value.

## Initialization

### Addon

The Addon observes "content-document-global-created", then creates a <browser> element to hold the web UI.

When the observer fires, the addon tests the event to see if it was for the URL that matches the share web UI URL. If the URL matches, then browser.contentWindow.wrappedJSObject.addEventListener("message", function (evt) {}) to register a message listener for the web content.

The Addon will only process message events if the event.origin matches the start of the share URL.

Since the addon is listening to any message event in the web app, and the web app uses postMessage to communicate amongst its components and windows (like the OAUTH window), the addon will only process messages where the **topic** matches a property name on the **sharePanel** object. There are some properties though on sharePanel that it does not make sense for the web app to be able to call, so in v1 of the API, a white list of allowed **topic** messages should be used.

### Web

The web app loads the "dispatch" module from scripts/dispatch.js, and calls dispatch.sub() to listen to specific messages. dispatch attaches listeners to postMessage that are unique to each call to dispatch.sub. This is done to avoid errors any any other subscription from stopping code execution flow of other subscriptions, and still have get reasonable error tracebacks.

dispatch.sub will only process message events that come from the exact domain of the page that loaded dispatch, or from "chrome://browser". There is an optional targetOrigin argument to dispatch.sub() that can be passed, which is useful for listening to the OAUTH window results, but the main point is that a message event.origin check is always done.

## Messages

This is the list of messages that can be passed today. They can be found by looking for **dispatch.pub** in the web/dev directory. Some of the dispatch.pub messages are used just for web app communication, so the name of the topic in the dispatch.pub needs to be matched against the addon's **sharePanel** properties.

### sizeToContent

From: **web**
Data: none

### prefChanged

From: **web**
Data:
* **name**: String. The preference ID. Just the last dot-part of the preference name. The addon will prepend **"extensions." + FFSHARE_EXT_ID + "."** to the name before calling Application.prefs.setValue().
* **value**: variable. The value for the pref.





## Action Items

* Convert fragment ID initialization to postMessage (part of v1 of the data API work).
* Communicate the version of the data API in the postMessage, and then try to take actions to get them to be equal:
    * The web app can try to refresh itself to make sure it is at the right version (an older cached version may be in play).
    * The addon can try to trigger an update of itself.
* The addon should create a whitelist of messages it accepts instead of using a property name check on the sharePanel itself.





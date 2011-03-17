The share addon and share web UI communicate with each other via [postMessage](https://developer.mozilla.org/en/DOM/window.postMessage).

The messages passed between the addon and web are JSON messages with the following properties:

* **topic**: string with the message topic name.
* **data**: JS Object that contains the data relevant to the topic.


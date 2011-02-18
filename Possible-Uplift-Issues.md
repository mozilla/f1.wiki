These are issues that may be issues for Firefox uplift. Discussion of possible solutions should be included.

## Use of server-sent HTML for the UI

The UI inside the panel uses HTML content served from a web server. This allows easier transparent updates to the UI without needing the user to confirm or take action to upgrade. Some possible issues with this approach:

### Speed of display

The UI should show up very quickly. It has been said that there should be a 50ms response time for anything in the UI.

**Solutions**

The current panel UI is only created once per browser session, per browser window, then reused on subsequent panel opens. The end result is that it appears very quickly. Each time the panel is updated with information about the page being shared, the UI checks a timer and if it has been a day, then it will reload the UI, to make sure to get updates.

The only hit then is the first time load of the UI. This could be mitigated by the use of Application Cache (appcache) and triggering a behind-the scenes call to the app on first install that will prime the appcache, similar to how the F1 extension's "first run" logic works. It would also allow some UI to show up when Firefox is in offline mode. Some resources:
* [Offline resources in Firefox](https://developer.mozilla.org/En/Offline_resources_in_Firefox)
* [A beginner's Guide to Using the Application Cache](A Beginner's Guide to Using the Application Cache)

There is a feature/appcache branch that explores the use of appcache. Right now it just generates the application manifest on a "make web" call, no need for any developer changes, just a deployment option.

### Use of localStorage


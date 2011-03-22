# F1 Web App Structure

This document describes how the web app's files and JS objects are put together.

The web app is responsible for showing the following pieces:

* **The home page**: where users can get info about F1 and watch a video.
There is a link to install the F1 add-on from this page.
* **The share panel UI**: shows the content inside the XUL panel that is created
by the F1 add-on. This UI allows the user to select which service to use for
the share and type the message and recipients.
* **The settings page**: a web page loaded in a new tab that allows the user to
configure the services and set preferences.

All three pages use a general approach to their construction.

## General Layout

The code lives in the F1 repository in the
[web](https://github.com/mozilla/f1/tree/develop/web) directory.

The development code is in the [web/dev](https://github.com/mozilla/f1/tree/develop/web/dev) directory.
Each production release that is deployed creates a versioned directory in the
**web** directory, web/0.3.2, for example. This allows deploying the UI to new server
boxes without having to run a "build" step.

The production boxes are set up to have a symlink alias for web/current to point to
the current release, so pointing to web/0.3.2 if that is the current release.

Then, the add-on refers to links that do not have any server build on them,
**f1.mozillamessaging.com/share/panel/**. The web server will load any non-versioned
path request from the "current" location, so **/0.3.2/share/panel/index.html**.

During development, index.html will have paths to its resources that start with **/dev/**,
but during a build step done before deployment, those paths are converted to the
current server release version.

For example, web/dev/share/panel/index.html will have a link tag like so:

    <link rel="stylesheet" type="text/css" href="/dev/share/panel/style.css">

Once the deployment build is run, the file in web/0.3.2/share/panel/index.html will have the following link:

    <link rel="stylesheet" type="text/css" href="/0.3.2/share/panel/style.css">

The build deployment is handled by the [Makefile](https://github.com/mozilla/f1/blob/develop/Makefile), and it is run via **make web**. That target will create the web/0.3.2 directory in this example.

The pages do not require a specialized server for processing, just a regular
web server is used to serve the static files that make up the pages. Each page
just consists of HTML/JavaScript/CSS files.

The pages use a Python-implemented API server to do the actual sending and
OAuth work, but the API server does not serve any UI, except in development:
for the developer working on F1, the API server will serve the UI as a convenience.

## Page Construction

The source for the three pages can be found at:

* [web/dev](https://github.com/mozilla/f1/tree/develop/web/dev): the homepage.
* [web/dev/share/panel](https://github.com/mozilla/f1/tree/develop/web/dev/share/panel): the share panel.
* [web/dev/settings](https://github.com/mozilla/f1/tree/develop/web/dev/settings): the settings page.

There are some auxillary static pages used for privacy policy and "server down"
messages in [web/dev/service](https://github.com/mozilla/f1/tree/develop/web/dev/service).

Scripts that could be common to any UI page are stored in [web/dev/scripts](https://github.com/mozilla/f1/tree/develop/web/dev/scripts).

Each page consists of the following:

* **index.html**: the HTML page.
* **style.css**: the top level stylesheet for the page. It may include @import calls
that are inlined as part of the web deployment.
* **index.js**: the top level JS file. It will include other JS files that are combined
as part of "make web" target.

There is usually an "i" directory as a sibling to index.html to hold images.

The following JavaScript tools are used on each page:

* [RequireJS](http://requirejs.org/): allows building the JavaScript logic from
discrete modules that are then combined together during the "make web" task. The RequireJS
optimizer is run as part of "make web".
* [jQuery](http://jquery.com): The pages were designed to work in any modern browser,
not just Firefox, and the jQuery DOM API and plugins made it easier to develop the UI.
* [Blade](https://github.com/jrburke/blade). James' small JS lib art project, only fn.js
(function helpers), object.js (simple object inheritance), jig.js (HTML templating),
and Widget.js (simple UI widget framework) are actively used.

The JavaScript files should conform to [JSLint](http://jslint.com/).
[Komodo Edit](http://www.activestate.com/komodo-edit) (free) has a nice extension that allows
easy running of JSLint from within the IDE.

The home page and settings pages are very simple in structure, so they will not
be discussed further. They each load a couple of support modules, but mostly do
light DOM manipulation of the HTML already in the index.html.

The share panel is more complex, so it will be described further.

## Share Panel

### [index.html](https://github.com/mozilla/f1/blob/develop/web/dev/share/panel/index.html)

There are three sections to this file:

* The main share UI is held in the div with id="shareui".
* There are a series of divs after shareui that hold different kinds of
status messages.
* There is one blade/jig HTML template used to construct the success status message.

### [style.css](https://github.com/mozilla/f1/blob/develop/web/dev/share/panel/style.css)

Holds all the styles for the page, even for modular components like the AccountPanel (see JS section).

### [index.js](https://github.com/mozilla/f1/blob/develop/web/dev/share/panel/index.js)

* Loads modules to help assemble the page.
* Sets up some methods to deal with displaying and sending status both from web actions and from the add-on.
* Triggers a call to the accounts module to fetch the current accounts.
* Creates a DOM ready listener via $(function () {}) near the bottom of the page to wire up some
event listeners, and to create a PageInfo widget to show the page's thumbnail and URL info.
* Finally listens to "hashchange" events to update the UI when the URL/tab changes. The add-on will
update the page's fragment ID (#part of the URL) when the UI is opened for another URL. The UI will
then just update itself inline. This will likely change in the near future to use a postMessage type of
communication, but the end result will be the same: listen to an event to do the UI update.

The main modules in play:

#### accounts

[accounts](https://github.com/mozilla/f1/blob/develop/web/dev/scripts/accounts.js) fetches accounts. This is an async call, but right now since the data is stored in localStorage, it calls the callback right away.

Once the accounts are returned to the callback, an instance of the AccountPanel
widget is created for each account.

#### AccountPanel and blade/Widget

[AccountPanel](https://github.com/mozilla/f1/blob/develop/web/dev/share/panel/scripts/widgets/AccountPanel.html)
is a [blade/Widget](https://github.com/mozilla/f1/blob/develop/web/dev/scripts/blade/Widget.js) "subclass".
The "subclassing" is done via [blade/object](https://github.com/mozilla/f1/blob/develop/web/dev/scripts/blade/object.js).

blade/Widget-based widgets can have templates that are external text files that are
parsed with the blade/jig template engine. [Some notes on the template syntax](https://github.com/jrburke/blade/blob/master/docs/jig.md).

Widgets can override some widget lifecycle methods from blade/Widget, like onRender
(called after template render and injection into the DOM), to do their work. The
widget approach is similar to [Dojo widgets](http://dojotoolkit.org/reference-guide/dijit/_Widget.html),
but much more limited and does not depend on Dojo.

AccountPanel uses instances of [Contacts](https://github.com/mozilla/f1/blob/develop/web/dev/scripts/Contacts.js)
and [AutoComplete](https://github.com/mozilla/f1/blob/develop/web/dev/scripts/Contacts.js) to handle retrieving contacts and then showing
an HTML autocomplete based on that data. Contacts is responsible for calling the server API to retrieve and
update contacts. It uses the accounts.getData() and accounts.setData() calls to fetch/store the contacts
associated with an account.

#### dispatch

[dispatch](https://github.com/mozilla/f1/blob/develop/web/dev/scripts/dispatch.js)
is used to dispatch events via a topic publish/subscribe metaphor. It uses postMessage to do
the topic publication. The add-on registers a "message" event listener in the content space of the UI.
This allows the add-on to listen to events it may be interested in. The web app code will always use
dispatch.pub() to talk to the add-on, and to other components in the web app, and listen for messages
via dispatch.sub().

For instance, whenever the options change for a page (because the user is looking at a new URL),
there is a dispatch.pub("optionsChanged", data) call done by index.js. AccountPanel subscribes to "optionsChanged" topic events, so it will know to update its form with correct page data.

AccountPanel then does a dispatch.pub('sendMessage', data) call when the user has
clicked the **share** button. index.js has subscribed to that topic, and it will take the data object
and pass it to the rdapi module to do the actual API call to the server.

#### services

The [services](https://github.com/mozilla/f1/blob/develop/web/dev/scripts/services.js) module
holds a list of all the services that can be used with F1, as well as metadata
about each service.

#### Overlays

There is an object "override" or overlay mechanism that allows some modules to be overlaid on top of
the default module. This is used right now for AccountPanel and Contacts.

In the [services](https://github.com/mozilla/f1/blob/develop/web/dev/scripts/dispatch.js)
module, some services have an **overlays** property, mapping the default module name
to service-specific module name.

index.js users the overlays in services to build up a **panelOverlayMap** and uses that to determine the correct module to use for an AccountPanel instance,
and AccountPanel.js uses **this.svc.overlays** to find the right module to use for a Contacts instance.

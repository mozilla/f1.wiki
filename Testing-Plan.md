We want F1 to gain, over time, as complete a test coverage as possible.

This document outlines the various kinds of testing we want to focus on in a first phase.

# Manual test plan

Before we do a release, especially one with significant code changes, we need to do a full end-to-end test run, including testing of the new server with users of the new add-on, old add-on, etc.

The current test plan is at [[Manual-Test-Plan]] but it needs much filling out. (James to do this).

# Heartbeat for external services

F1 requires third-party servers for its operation (in a default config, servers at Bit.ly, Facebook, Twitter, Google, Yahoo, Linkedin).  We want monitors in place to frequently test that these servers are a) responding, b) responding in ways that match our code.  Thus we need to run hourly or more frequent tests of our backend server against these services, on the production server.

These tests are intended to detect outages from third-party sites as well as API breakages on their part.

### Tasks
* Uptime detector - Gozer to write 1-line HTTP GET checks against each third party service, and incorporate that in general IT uptime monitors, with escalation path to Shane/Mark
* API checking code - Shane to write longer API checker that pretends to be an F1 server and tests the APIs end-to-end
* Gozer to incorporate those longer checkers into uptime monitors.


# Back-end server unit testing

We need continuous integration (CI) testing of our server, so that, assuming no changes to the web or chrome code, we can make changes to the back-end server and prevent regressions in the server code.

This is mostly fairly straightforward Python unit testing code.  There is one tricky bit here which is that the APIs can't be tested without going through an OAuth flow, so the testing code will have to "pretend to be a user with a web browser".

### Shane to write the framework bits for this and initial tests.

Q: seems to me may want to run the backend tests in two configurations -- one against real servers, and another against mock facebook/twitter/facebook servers.  No?

# Web page testing

Much of the F1 UI is done by web pages which can operate in a regular content page.  It should be easier and faster to test the web pages using a standard webapp unit test framework like qUnit.  

We should test the web page code against a mock F1 server which does not talk to the third party services, in a CI model (buildbot, etc.).

This kind of testing should allow us to detect bugs due to unplanned deviations between what the web pages think and what the mock server thinks, as well as regressions in the web page code itself.

We should be able run the web page tests against a real F1 server as well, to detect deviations between what the web pages think and what the backend server thinks.

### Tasks
* Mark to write F1 mock server?
* James to see about using qUnit to test current web pages

# Chrome testing

Some of the functionality of F1 is in chrome code (currently in the add-on).  We should unit-test those features, likely using the [Mochitest](https://developer.mozilla.org/en/Mochitest) framework.  

An example Mochitest would be: "ensure that F1 keyboard shortcut brings up the F1 dialog, even if F1 button is moved off toolbar".

### Tasks
* James & Shane to learn about Mochitest
* James & Shane to write some mochitests

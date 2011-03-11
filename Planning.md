## Broader Goals

* Really large number of users or outsized influence: have impact.
    * FF uptake is an effective path for that goal.
* Focus less on things that just work in add-on case.
  * So don't need to get more people to get to the f1 download page.
* How to address long tail of sharing, and get web sites to use it.
* Does it make sense in fennec/android service?

## Possible metrics to track:

* number average daily users (ADU): unique sharers per day, week, month.
* number active users: twice today, week, month.
* number of the people who shared, what is the average number of things shared per day, week, month.
* number of people became f1 users from what sources?
* number of lost accounts? What is a lost account? No share in 30 days.
* number of session resets? Only if we do not switch local storage of OAuth. At least look at changing the 30 day limit.
* number links shared by F1 as total of links shared on service per day, week, month? Need to read tweets for this one.

## Next release

### Release Notes

### Tasks



## Task bucket

* Work on F1 identity - Andy
* Target getting F1 on FF4beta upgrade page instead of higher profile entry points - Bryan
  * Logging data
  * remove session and old oauth server storage, or at least make sure FF4 paths are session-less.
  * gunicorn?
* Posting to a friends wall on Facebook (needs AC work)
* Autocomplete: add timeout and error handler to close down the spinner if there is a problem - James
* Make sure new profile does not get mixed content warning on ssl urls: - James
* Autocomplete: Try capturing the Escape to not close the panel if escaping out of autocomplete: need event capture phase probably - does not work on bubble phase - James
* Autocomplete: highlight first selection in the dropdown so that tab action is indicated.
* Autocomplete: allow @ completion in the text area for public twitter sends.
* Settings page: confusing on how to leave the page: done button above the fold?
* Other extensibility?
  * generic oauth
  * tumblr?
  * Google Reader?
* Write up manual test plan - James
* Write up bugzilla bug for linux selectbox issue: https://github.com/mozilla/f1/issues/#issue/53 - James
* Put longer expiration times on /version resources - Gozer
* Make progress on the [Test Plan](https://github.com/mozilla/f1/wiki/Testing-Plan) - James/Shane
  * Mock replay server - Mark
* Making restartless add-on.
  * From addon review: change ffshare and FFSHARE_EXT_ID to be more F1-specific names, the existing names are seen as too general.
* Create a table of errors, translate to a custom error, or pass through if its a localized message. - Mark
  * May have custom UI actions too: for instance, if bad email address, highlight the email field, don't do a full status div.
  * Services that only allow direct messages to a certain set, should not allow sending to arbitrary others: twitter, linked in, others?
* If show "server not available" message, make sure it is cleared while in that tab on each panel open, make sure it does not "get stuck".
* Implement preload, but delay until after xul startup - James
* Make pass at how present the metrics - Andy/Bryan
* Better feedback mechanism? Single text field UI? - Andy
  * use log api?
* Start A/B testing, perhaps email text link?
  * How to track the A and B?
  * How to collect and summarize the result?
* Bug fixes/cleanup
  * F1 shortcut requires the button to be in the window DOM: https://github.com/mozilla/f1/issues/54
  * Focus in text area after doorhanger opens
* Sharing same message across services?
* Make it seem faster by closing the panel on send, communicate errors via notification bar?
* Figure out how to communicate changes & important info with F1 users.  downtime, upgrades, etc.
* Better connecting dialog, see https://github.com/mozilla/f1/issues/32

## Improving the user experience

* Track user funnel
  * Track time to load home page, how many click
* A/B Testing
  * Email link text
  * Others?
* Get feedback from users: "tell us what you think", something easy.
* Figure out metrics to collect and start tracking.
* Restartless addon
* Appcache - James
  * Need to move away from versioned directories, just stamp appcache.manifest with version, since old versioned appcache.manifest would never change. Or at least only do that for URLs used in panel UI.
  * set expiration on non-versioned files to be fairly low, so that appcache CACHE fetches get the latest version? Hmm, just need to put version number for resources in the appcache file directly.
* Deprecate old UI in /share, give an upgrade note.
* User testing requested MySpace, Hotmail and AOL as services.
* Make sure Settings page can show oauth errors to the user, or a user-facing message. Is there a specific metric ping we can do to notice the problem/collect the stats on the server side?


## Firefox uptake

* People work. Talk to:
    * Services folks: Set up meeting. - David
    * Establish horizontal relationships with ops: shane/mark/gozer
    * FF Product - David/Bryan
    * Need to get clear definitions of ownership roles. - David
    * Get security review done - Shane/Gozer
    * How would i18n work?
        * The UI can be localized with some JS localization bundles, but it is not clear how that would operate with the FF localization tool, particularly since the UI is served from a server.
* What to do with link shortening? Need a bitly contract, run our own?
* Likely tech work -- make sure we have answers for:
    * Store OAuth tokens in localStorage/send in API calls.
    * Appcache
    * Async server stuff. What does this *mean*?
    * Better logging?
* API work?
    * What do web sites and sharing services want?
    * Support OExchange type services.
        * What does the UI look like?
    * API evangelism?

## Labs/services integration

* Mark's thoughts
* Identity server stuff
* Use localStorage on identity server domain for OAuth tokens?

## Other product ideas

* Look at browser history, and allow easy way to check items to share.

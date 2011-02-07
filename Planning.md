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

## Immediate Panel UI

Wed: user testing, Monday: release

* Set up shadow prod server.
  * LinkedIn production key
* Put longer expiration times on /version resources - Gozer
* Bug fixes
  * Move to vertical sidebar-type of UI for 3.6 users. - Shane
  * Share, panel closes. Switch tabs come back to tab, and the share panel shows up - James
  * Orange down page still shows up when it does not need to? - James
  * Change video used on prod back to the old one - Andy
  * User testing video where there were send errors with Gmail. Was it account unverified message, Google Apps for domains issue? Check production server logs - Shane
  * Show the autocomplete dropdown on text area focus to indicate there is autocomplete available? - James

## Shadow Prod

* make release
* bump version number
* run make file
* check in versioned dir
* finish git flow release
* Push to shadow, and test.
* Log into admin box, push production
* Staging runs make web and make xpi, prod does not.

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

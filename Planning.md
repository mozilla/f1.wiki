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

* User testing - Andy
  * Basic sharing
  * New dropdown stuff.
  * Give instructions to uninstall the plugin.
* Set up shadow prod server.
  * LinkedIn production key
* Put longer expiration times on /version resources - Gozer
* Bug fixes
  * F1 button on Windows 3.6 does not look like a button? - Andy
  * Inform user testers that the test will restart FF so either install the addon before starting the recording or use another browser for the recording - Andy
  * Tell the users to uninstall the addon when done - Andy
  * Do another user test with the people in the video (or at least Tom) to try the old extension, give comparative differences - Andy
  * Glow the F1 button on first install, then turn off the glowing after first click. - Andy icon, James behavior
  * Tell users the user testing controls will be blocking the F1 button so move it down? Does this go away if button is on the left of the URL bar? Probably still useful to tell the user. - Andy
  * No black border around panel in Windows but odd whitespace. FF 3.6 styling issues? - Shane/James
  * Settings page did not work first time for one user. Seems like OAuth jump worked, but the account association in F1 backend did not happen? May not be able to fix this, may help to look at staging logs. - Shane
  * Windows 7, FF 3.6: first install, then show the F1 home page. The F1 button is disabled. If go to another tab and come back, then enabled. Likely a problem with the first run logic and the button enable/disable logic. - James/Shane
  * Put F1 button to the left of the URL bar. - James/Shane
  * Windows 7, FF 3.6.13: cannot type in text boxes? If focus out of FF then back it works? - James
  * One tester focused in to: area for Gmail, and got an autcomplete for "to" and could not type - James
  * Auto-play the video when it is shown - James
  * Add in META tag for dns fetch on settings page to make finding those services faster - James
  * Try to stop multiple Settings tabs from showing up. - James
  * Show the autocomplete dropdown on text area focus to indicate there is autocomplete available? - James
  * Makefile needs to update current symlink in web.
  * Share button on focus needs highlight. - James
  * Panel with 4 accounts configured, last accordion is not fully visible. - James
  * The "server down" message shows up periodically then refreshes with the real thing later. - James
  * Test linkedin to my contacts, but did not see it show up? Ask Shane about it... - James
  * storage events not always triggering? Beta10 with test profile, on settings page. Hmm, seems intermittent. - James
  * Related to above: sometimes on dev, panel shows, but the account data is expired. Closing and reopening shows old data.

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

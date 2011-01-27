## Broader Goals

### Strategic

* Make sharing easier, in line with Mozilla values.
* Show how Mozilla can provide a web service, not just a client software company.
* Basic UI should be usable by web sites.
* Browsers should be able to provide better integration/upgrade the experience.
    * Web site integration has fragile UI.
    * Depends on web site integration.
* Figure out a long tail strategy for share sites (important for FF uplift).

### Tactical

* Hone the UI in the add-on.
* Evangelize the add-on.
    * Set a target for the add-on.
    * Metrics to track:
        * number average daily users (ADU): unique sharers per day, week, month.
        * number active users: twice today, week, month.
        * number of the people who shared, what is the average # of things shared per day, week, month.
        * number of people became f1 users from what sources?
        * number of lost accounts? What is a lost account? No share in 30 days.
        * number of session resets? Only if we do not switch local storage of OAuth. At least look at changing the 30 day limit.
        * number links shared by F1 as total of links shared on service per day, week, month? Need to read tweets for this one.
* Uptake into FF.next as competitive feature, allow Mozilla to adjust to more services.
* Push into other browsers via addons.
* Push websites to integrate, push on APIs.
* Use as a real world integration for other Mozilla services.


## Immediate Panel UI

* Set up shadow prod server. - Gozer
* Test new version directory deployment, LinkedIn production key - Gozer/Shane/James
* Bug fixes
  * Panel resizing - Shane
  * No server message - James
  * Sending to groups for all - James
  * Confirm autocomplete works - James
  * base64 processing/sending in email - James
* F1 homepage update - Andy
* New video - Andy
* User testing - Andy
* Start generating the the new stats now to compare. - Shane/Gozer
  * Emails need specialized URLs
  * Look at referrers
  * Update /stats page to show the new metrics.

## Envangelize/Marketing

* Track user funnel
    * Track time to load home page, how many click
* Get featured on AMO

## Firefox uptake

* People work
    * Ops folks: Set up meeting. - David
    * FF Product
    * Any lessons to learn from Account Manager, how to work better with FF?
* Likely tech work
    * l11n story - how the code manages localizations, how the localizers provide the localizations...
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

# Tasks

# Better settings/choice release

* Figure out prod oauth problems for Google Apps/Yahoo - Shane
* Do a small round of user testing of existing deployed code - Andy
* Tee up the blog post(s) - Andy
* Possible fixes due to user testing, consider adding in another provider?
* Shoot for a mid-week release next week.

# Process Improvements

* Shadow production server - Gozer
  * Set up with same config and oauth keys as prod
  * Dev can switch to use it via hosts file change
* Set up g.momo Google Apps account - Gozer
  * Give all the devs an email with that account to do testing
  * Maybe specify an account to use for oauth key setup
    * Consider changing prod oauth keys at that point, but has user impact.

* Set up Next Release wiki page - James
  * Use it to store checklist, and any steps like oauth key generation that needs to be done for production
  * Schedule the release with everyone. It can be informal, but need to be sure everyone will be available. Give a two hour block of time.

* Scripts that deal with branching and pulling:  - Gozer
  * Consider a process where release driver sshs to box, and pulls code vs. push now.
  * Private keys kept in separate repo/area, and are merged in with code from public git.

* Set up wiki page that lists owners for oauth keys, where to do key configuration on different sites. - Shane

* Set up a QA checklist/test cases - James to start
  * List of all scenarios that should be tested, particularly on shadow prod before qualifying release.
  * Include perf tests like using YSlow and pagespeed: firebug. Incorporate feedback into dev cycle, like file versioning, separate domain for static files, all images with widths/heights.

*  How can we know when oauth keys/validation is bad? How to get notification when they fail on prod?

* NEVER PUSH AFTER A HOLIDAY PARTY :)

# API work
* Look at LinkedIn API - Shane
* Flesh out APIs, target Dec 2nd.
  * Figure out basic iframe API: oexchange with https, sizings and a callback when done?
  * server-to-server API - Shane
    * How does F1 know about new sites?

## optional settings release work

* Put in logging to try to catch problems with Yahoo oauth failures? Saw weird things on staging - Shane
* Figure out stats gathering for third party calls. - Mark
* If type a message in one service, if switch tabs, carry the message over to next tab. - James

* Disable autocomplete for Yahoo? Or figure out how to do it. Also, make sure Google Apps for domains uses a separate autocomplete than Gmail - James
* Mixed secure/insecure warning on first click of share button after install (on staging) - James
* autocomplete for twitter names?
* typing d name in twitter does a direct message, we should do the same?
* FE perf - James
  * appcache
* Build xpi on staging box - Gozer
* For staging box, reference staging xpi for the install button. - James
* HTML5 autocomplete - James
  * May need to talk to satchel owner for FF4 if does not work out, to
    make autocomplete provider more robust and officially supported.
  * >> Contacts Addon messes up HTML5 autocomplete!
    * ignore the contacts issue for now, once we have a mechanism for doing this
      using html5, I'll make contacts do the same thing.
* HTML5/FF friendly option for the video - Bryan
* aTab is null in minefied - James
  * notificationBox.insertBefore(iframeNode, notificationBox.firstChild); seems to cause it, at least in FF4 beta 6
* Privacy policy update? - David
  * Make the policy and link clear it is F1 privacy policy, put link under install button?
* Make youtube videos playable in Facebook
  https://github.com/mozilla/f1/issues#issue/17
* Share option on the facebook page that shows the share? It is not showing up,
  dmandelin's family advice.




# Work out common share icon

* Andy
* add F1 logo in the share frame so users know where the feature came from/what
  to tell others.
* Update f1 home page image -- the top one shows twitter with the link
  under the title, but we have since then removed showing the link in that area,
  and Accounts is now on the far left.

# Analytics release

* blog post, but after settings in place for opt out
* Set up page with analytics - Shane
* Set up dedicated analytics box? - Gozer/Shane

# Backlog

* iframe embedding for web sites
  * Aggregate analytics per domain.
    * opt out metrics pref.
* Statistics blog post

* server improvements: async server.
* server improvements: own url shortener?
* server improvements: better tests with real oauth calls?
* server improvements: no mysql?

* Automated tests

* Jen: how would she do it: When configuring Gmail account, it says that F1 is looking for four things from my Google account.
  The fourth is "Gmail". What does that mean? Does it mean "Gmail address (if different from Google account")

* What if bitly breaks? reaches API limits? Make sure error mentions bitly api thing. - shane/James
  This page: http://code.google.com/p/bitly-api/wiki/ApiBestPractices#HTTP_Response_Status_Codes
  seems to indicate we will get a status 200, but the json response's status_code
  will be 403 for api limit reached?

* Alerts for server having problems, tracebacks in error logs. - Gozer

* Add support for google app domains (#5) - Shane BE work

* JS error tracebacks/server pings. - James

* If redo video:
  * make it clear do not have to login in every time
  * user test the video

* automated xpi build for AMO that increments version number.

* How to handle the icon on dark themes?

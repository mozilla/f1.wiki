Here are the steps for manual testing of [[Mozilla F1|https://github.com/mozilla/f1]]

# Staging

 
## Create a new Firefox profile.


### Mac:
```console
  /Applications/Firefox.app/Contents/MacOS/firefox-bin -P f1
```

  * Choose ( Create Profile ) in the Profile Manager prompt
  * When prompted, enter <code>f1</code> for the profile name
  * Choose ( Exit ) when back at the Profile Manager

Start the new Firefox profile from the command line (this prevents the new profile from becoming the default)

```console
  /Applications/Firefox.app/Contents/MacOS/firefox-bin -P f1
```

## Go to the F1 Staging server

[[https://f1-staging.mozillamessaging.com/]]

## Install the F1 add-on

There may be a development version to install, otherwise you can just use the Install button provided

## Change your settings to the staging server

In your Firefox about:config you'll need to change the following setting from `prod` to `staging`

`extensions.ffshare@mozilla.org.system = staging`

## Try setting up your accounts

Go through each account available in the [[settings page|https://f1-staging.mozillamessaging.com/settings/]] and add it to your system

## Try sharing on each account

With each (test) account try sharing a page.

*Note*: for email systems try sharing with one person and then also with multiple people

## Delete testing profile

When you are done you can delete the test profile.  Close down the Firefox profile and then go back to the command line.

### Mac:

```console
  /Applications/Firefox.app/Contents/MacOS/firefox-bin -P f2
```

When the profile manager opens choose the f1 profile and then click the ( Delete Profile... ) button and then also *delete all files* when prompted.
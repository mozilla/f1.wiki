This is a behavior map for a panel-based F1 UI.

## First time use

* User clicks F1 button
* Panel opens to "need to configure" UI
* User clicks "configure"
* New tab opens with /settings
* Panel closes

## Configure link pressed inside panel

* New tab opens with /settings
* Panel closes

## Configuration done

* User closes tab (or presses done button, which closes tab)
* Panel reopens on the tab that gains focus after config tab closes.

## User needs to configure while trying to share

The user tries to do a share, but the oauth info expired/was revoked.

* User sees message "need to configure, but share data saved"
* Panel remembers state of the message share (description, to, etc...)
* User clicks "configure"
* New tab opens with /settings
* Panel closes

## User clicks somewhere outside the panel

* Panel should close
* Panel remembers any half-formed data, as per the "Panel form data" rules below.

The state of a panel being opened or close will not be remembered between tab selections. However, since form data will be remembered, the user will be able to click the F1 button and get right back to the share flow.

## Panel form data

Any time a panel is opened and the URL matches saved data from a previously opened panel, which did not complete a share, restore the form data for that URL. Restoration should happen only if the following are true:

* URL match
* Share service match
* User ID on share service matches

Cached form data should be deleted when:

* If the URL matches, but the share service or user ID differ
* On browser shutdown, or should it be a time limit?
* If the user ID is removed from F1.

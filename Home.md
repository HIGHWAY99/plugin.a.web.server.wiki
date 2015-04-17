# A Web Server

## What is this addon for?

This addon is, in part, a simple little web server for files like:  .htm, .html, .js, .css, ....

It can also serve .zip files, images (.png, .gif, .jpg, ...), .swf, and other files.

Along with serving as a small scale web server over your local network, it can be used to interact with the XBMC / Kodi client that is running it.

This includes features such as:
* Showing web-user the current container listings on the screen from the XBMC / Kodi client.
* Giving a way to browse some (not all) of such things on screen things.
* Sever remote-control like pages, both bigger and mini versions. These make it easy to browse up/down and such lists on the XBMC / Kodi client via the web interface, but does not give a propper view of the screen at this time.  The "/current_list" page method can be used to better navigate some of the stuff.
* Allowing both a full-sized PC version and mini-version for mobile users and the such to make use of it.
* Show folder listings of a given path(s).
* Hosts files for download by the web-user.
* Shows current weather.
* Shows whats currently playing in the XBMC / Kodi client.
* Allows the web-user to catch a link to whats currently playing to either download, or eventually I hope it'll allow the web-user to play via the link.  This can be done via different custom pages for different file type needs. This is very limited atm, and needs more flash players to make use of.  You can also click the link on a pc and open with application to play via VLC, Media Player Classic, or another player application.
* Tell the XBMC / Kodi client to take a screenshot.
* View the likely-last taken screenshot.  This will probably need an F5 or Control+F5 due to caching by the user's browser.
* Allows the web user the ability to stop the simple web server remotely.
* Allows the XBMC / Kodi client-user to start / stop the simple web server via a simple addon menu.  This addon can be found in the Programs Add-ons list.
* Allows the user to adjust the port number used by the addon.  Best to do this while it's stopped or before starting it.
* Allows the user to have slight control over what ip is used in starting this simple web server.  This might mess up when using something other than a blank value.  This needs more testing.
* Much more...

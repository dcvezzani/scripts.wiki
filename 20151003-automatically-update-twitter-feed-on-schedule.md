Automatically Update Twitter Feed on Schedule
---------------------------------------------

Recently, I attended some sessions of General Conference for the Church of Jesus Christ of Latter Day Saints.  I watched conference via the streaming tool on `lds.org`.  During the conference, the LDS Conference Twitter account is updated with quotes from the conference talks, real time.

I love how my mobile app shows the new quotes as they come in, without my needing to refresh anything.  Lately, I've been having fun with AppleScript and thought I might be able to concoct an AppleScript that could be run by cron on my laptop.  I could show the streamed conference in my web browser window and then the Twitter feed right next to it.

First, the AppleScript.

[AppleScript](https://github.com/dcvezzani/scripts/blob/master/refresh-twitter.scpt)

    (* refresh-twitter.scpt *)
    tell application "System Events"
    	set UI_enabled to UI elements enabled
    end tell
    if UI_enabled is false then
    	tell application "System Preferences"
    		activate
    		set current pane to pane id "com.apple.preference.universalaccess"
    		display dialog "This script utilizes the built-in Graphic User Interface Scripting architecture of Mac OS x which is currently disabled." & return & return & "You can activate GUI Scripting by selecting the checkbox \"Enable access for assistive devices\" in the Universal Access preference pane." with icon 1 buttons {"Cancel"} default button 1
    	end tell
    else
    	activate application "Twitter"
    	tell application "System Events" to tell process "Twitter"
    		click menu item "Refresh" of menu 1 of menu bar item "File" of menu bar 1
    		delay 1
    		click menu item "Scroll to Top" of menu 1 of menu bar item "Window" of menu bar 1
    	end tell
    end if

It's important to `activate` the application, otherwise, the following commands fall on deaf ears.  The `delay` command seems to be required in order to successfully scroll to the top.  Refreshing alone doesn't scroll to the top.

The first part of the AppleScript is to help remind folks to open up permissions when running the AppleScript.

Open up Script Editor and create a new script using the above content.

![](images/20151003-automatically-update-twitter-feed-on-schedule-003.png)

Run the script and a warning should appear.

![](images/20151003-automatically-update-twitter-feed-on-schedule-002.png)

Unlock the padlock, select 'Accessibility' and make sure the 'Script Editor' is checked.  Run the script again and the warning should not appear.  More importantly, focus should be changed to Twitter, refresh the current view and scroll to the top.  If you want to view tweets for a particular Twitter account, navigate to it through your Twitter app (not browser-based, by the way) before running the script.

![](images/20151003-automatically-update-twitter-feed-on-schedule-001.png)

We're halfway there.  Unless you want to be running the script manually every minute, we should probably hook up a call in crontab to automate this.

First, open terminal and run the script from the console.

    osascript /Users/davidvezzani/Documents/journal/10-oct-2015/refresh-twitter-copy.scpt

You will likely get another warning popup regarding permissions.  Find the entry for your console (Terminal or, in my case, iTerm) and make sure it's checked.

![](images/)

Run the script again and verify that it works.

Last step, let's hook it up to crontab.  Open your terminal application and open crontab.

    crontab -e

    * * * * * osascript /Users/davidvezzani/Documents/journal/10-oct-2015/refresh-twitter-copy.scpt

I will not go into the details of how to schedule crontab tasks here.  Here is a [checker](http://www.cronchecker.net) that might come in handy.

Unless there are permissions that you need to set on the script, you should just wait when your computer's clock advances to the next minute and Twitter should automatically update.

If execute needs to be added to the permissions on the script file, something like this should work:

    chmod 755 /Users/davidvezzani/Documents/journal/10-oct-2015/refresh-twitter-copy.scpt

That should do it.


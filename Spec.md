# Purpose
We have a [list of audio messages](http://www.cellall.org/) on our church website that anyone can listen to or download. The current state is not very user-friendly.  We'd like to update this part of the site to make it easier to listen, download and share these audio messages.

# Current State
Right now the 'audio message player' is really just two iframes on the church website homepage.  You can see in the screenshot below that we have one iframe to show the list of messages ([source](http://www.cellall.org/mp3player/mp3player.php)), and the iframe below that is the target of the message links.  This means that when a user clicks on one of the message links, the browser automatically opens the message in the bottom iframe, and in most modern browsers the message will start to play.

![](http://s33.postimg.org/990bzktwf/2016_06_11_15_10_17_www_cellall_org.png)

# Future State
The new design will be responsive and mobile-friendly.  The UI will make a JSON call to the API and get a list of all the media assets available, and then build a list based on the response.

Users can click a message to get more information related to that message, and take some actions on the message.  The info will be displayed in the media player box (upper right corner for the desktop size, bottom for the mobile size). 

Using the media player box, users can
* Play the message
* Download the message
* View info related to the message (date, speaker, message name)


We'll post some more details designs in the future.  For now, these wire frames will have to do:

![](http://s33.postimg.org/j0ft5dn33/New_Mockup_1.png)
![](http://s33.postimg.org/wjiv5uwwv/New_Mockup_1_Mobile.png)

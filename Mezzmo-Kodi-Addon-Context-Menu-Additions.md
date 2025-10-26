Last updated October 26, 2025

### Mezzmo Kodi Addon Context Menu Additions

The Mezzmo Kodi Addon creates additional context menu items for playlists, folders and individual items to add functionality and improve the user experience. <br> <br>

### Folder and Playlist Context Menu Additions

![folder_context1](https://github.com/user-attachments/assets/892ddb8b-8da1-415b-9978-10c04d4c7018)

**Refresh** - Refreshes the contents of the currently displayed playlist of folder. <br>
**Go Up** - Goes back / up one level in your Mezzmo library <br>
**Search** - Opens search dialog or search history (if enabled in [settings](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#search)) to allow [searching](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Searching-Your-Library) of any content in your Mezzmo library. <br>
**Mezzmo Logs & Stats** - Opens the Mezzmo Kodi addon [logs & statistics](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Logs-&-Statistics) feature . <br>

### Mezzmo Autostart 
The Mezzmo Kodi Addon has the built-in capability to automatically start the addon on your favorite playlist / folder. Folder level context menu options are available to set or clear this setting.

**Mezzmo Clear Autostart** - Will be displayed when the autostart feature has been enabled on a playlist or folder. <br>
**Mezzmo Set Autostart** - Will be displayed when the autostart feature hasn't been enabled.  Enabling autostart on a playlist or folder tells the Mezzmo Kodi Addon to immediately go to the selected folder / playlist upon starting.  When you enable autostart, it will bring up a confirmation box like this.   <br> 

![folder_context4](https://github.com/user-attachments/assets/7a1091e1-dd39-4692-a499-4136fb893a85)


After clicking on Mezzmo Set Autostart you will be given a confirmation dialog box displaying the playlist / folder name.  
**Note** - If you have a problem selecting the proper playlist / folder for autostart, try doing a refresh first of your current folder / playlist and then try Mezzmo Set Autostart again.

![folder_context2](https://github.com/user-attachments/assets/0bed3fd7-c44b-42a4-a723-1415616a3922)


### Individual Item Context Menu Additions


![item_context7](https://github.com/user-attachments/assets/839f79a6-9333-4dec-98e1-0762f28bcba9)


**Refresh** - Refreshes the contents of the currently displayed playlist of folder. <br>
**Go Up** - Goes back / up one level in your Mezzmo library <br>
**Mezzmo** - Bring up a context submenu to choose additional actions <br>

All other Kodi context menu items remain and operate normally except for Mark as Watched/Unwatched (handled by Mezzmo mark watched) and Reset Resume Position (Handled by Mezzmo Clear Bookmark below).  Another option for resetting the resume position with Mezzmo is to start the video and go to where you want in the file.  Mezzmo automatically picks up the correct resume position when you stop / pause a file or saves it every 30 seconds to Mezzmo while a video or music file is playing.

**Movies and Videos** 


![item_context16](https://github.com/user-attachments/assets/9d73b0cd-ee0c-4a13-99d7-82c2bf1d10f2)



This Mezzmo context submenu will populate based upon certain conditions of the selected movie.  The watched status will be detected, along with trailers, moviesets and bookmarks. Depending on whether these exist will determine if the associated menu option is displayed.

**Last Played** - Accesses the [Last Played Media](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Last-Played-Media) feature <br>
**Mezzmo Mark Watched** - Sets Mezzmo and Kodi play counters to 1 for the selected item.  <br>
**Mezzmo Mark Unwatched**  -   Sets Mezzmo and Kodi play counters to 0 and clears the last played time and bookmark / resume position for the selected item.   <br>
**Mezzmo Play Trailers**  - Selects which [movie trailer](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Movie-Trailers) to view, if enabled in the Mezzmo Kodi [Addon settings](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#view). <br> 
**Mezzmo Movie Set** - If the selected item is a member of a movieset this will access the [Movieset Quick Access](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#movieset-quick-access) feature <br>
**Mezzmo Movie Collection** - If the selected item is a member of a collection this will access the [Mezzmo Movie Collection](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#mezzmo-movie-collection) feature <br>
**Mezzmo Keywords** - Allows quick access to library [content with keywords](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#mezzmo-keywords) without the need for smart playlists. <br> 
**Mezzmo Clear Bookmark** - Clears Mezzmo and Kodi bookmark <br>
**Mezzmo Logs & Stats** - Opens the Mezzmo Kodi addon [logs & statistics](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Logs-&-Statistics) feature . <br>
**Clear Kodi Cache** - Clears Kodi cache for Mezzmo Thumbnails.  Needs to be enabled in the addon [Content Control settings](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#content-control). <br> 
**Playlist Bookmarks & Playcounts** - Setting / clearing bookmarks and playcounts for [an entire video playlist or folder](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#bookmarks-and-playcounts). Needs to be enabled in the addon [Bookmark & Playcounts settings](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#bookmark--playcounts)            <br>


**Episodes**

![item_context15](https://github.com/user-attachments/assets/a53e3497-9c9c-4d4e-9ead-84bcd438bd2b)



In addition to the standard Movies & Videos contact menu items, TV episodes add an additional item to allow quickly viewing all episodes in a TV series.

**Mezzmo Show TV Episodes** - Performs a quick search on the Mezzmo server for all episodes in a TV series.  <br>

![tv_series1](https://github.com/user-attachments/assets/b3daa1e8-3b52-4b6f-8442-0008a30f812c)

<br>


### Music Item Context Menu Additions

For music files there is an extra resume playback capability not currently available in native Kodi.  The addon with Mezzmo brings you this additional feature.  Great when listening to long tracks like audiobooks and similar.

![item_context2](https://github.com/user-attachments/assets/a3ad0f80-15b8-4623-a0fe-5735a3b04fd3)

### Photo Item Context Menu Additions

The Mezzmo Kodi addon has a slideshow capability that can be invoked automatically or manually, depending upon the [setting](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#view).  Additionally a context menu item named Mezzmo Slideshow Viewer is added to allow manually starting the slideshow for the pictures.

![item_context3](https://github.com/user-attachments/assets/7db19983-69ab-415b-8627-0855ecbed4fb)


 

 

<br> <br> <br>
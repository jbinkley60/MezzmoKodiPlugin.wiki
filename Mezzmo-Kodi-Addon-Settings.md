The Mezzmo Kodi addon has a rich set of controls to maximize your viewing and ease of use experience. <br>

Last updated September 8, 2026



### Timers & Servers

![addon_settings46](https://github.com/user-attachments/assets/858f5a81-1485-4b99-9f21-a6b4d5a10d53)


<br>

**Picture Slideshow Pause** - Adjust slideshow pause between photos / images 2-20 secs.  Default is 3 seconds.<br>
**Mezzmo Server Timeout** - Mezzmo server response timeout value.  Default is 60 seconds. <br>
**Other UPnP Server Timeout** - non-Mezzmo UPnP server response timeout value.  Default is 60 seconds. <br>
**Server Search Time** - Mezzmo addon new UPnP server discovery timeout value.  Default is 5 seconds. <br>
**Pause Autostop** - Automatically stop paused video / music in minutes.  0 = never automatically stop paused playback.  <br>
**Only Discover Mezzmo Servers** - When enabled only Mezzmo severs are discovered by UPnP.  Otherwise all UPnP servers are found.  Default is disabled. **Note** - A server discovery Refresh is required after changing the setting to discover the new server setting. <br>
**Only Show Mezzmo Servers** - The Mezzmo addon works with many other UPnP servers.  Disabling this will display all UPnP servers found.  Default is enabled. <br>
**Server No Response Dialog Box** - Display dialog box for server not responding.  Enable displays a dialog box.  Disable displays a notification.  Default is enabled. <br>
**Select Mezzmo Sync Server** - Select and view Mezzmo server to sync with Kodi.  If only one Mezzmo server is found it will be selected automatically. <br>
<br>
### Content Control

![addon_settings48](https://github.com/user-attachments/assets/0526fd6a-c09c-4f6c-9bdc-90d03bb9a992)

<br> 

**PIN to unlock all content** - Entering Mezzmo assigned PIN will override parental controls for this Kodi client <br>
**Cache Mezzmo images** - Set Kodi thumbnail caching options for Mezzmo artwork.  On enables caching.  off disables caching and clears the cache as you browse the Mezzmo server.  On demand adds a context menu item to allow you to clear the cache at any time.   Default is On.  Even if off the background cache process sets recently used artwork to be refetched every 30 minutes.<br>
**Kodi DB actor information copy** - Add Mezzmo actor information to Kodi database during playlist browsing.  Automatically disabled by background sync option when enabled and sync is achieved. <br>
**Add TV Episodes to Kodi DB** - Adds Mezzmo TV episodes to the Kodi database.  By Season checks for a valid season and episode number.  By category checks for the category being TV Show.  Video items which don't match the setting will be added to the Kodi movies folder.  Default is Season. <br>
**Kodi DB Change detection** - Detect Mezzmo metadata changes during playlist browsing.  Automatically disabled by background sync option when enabled and sync is achieved. <br>
**Mezzmo Background Sync** - Background sync process to keep Mezzmo and Kodi databases in sync.  Automatically disables real time updates when sync is achieved.  Default is normal. <br>
- Off - Disables background sync process
- Daily - Just performs once a day full sync between midnight and 6AM  
- Normal - Hourly sync of 1/6th of the Mezzmo database.  Cycles through all Mezzmo records every 6 hours and checks newest records every hour.  Also performs daily sync.
- Newest - Checks newest 400 Mezzmo records every hour and performs daily sync. 

**Automatic background Sync** - Kodi automatically manages the Mezzmo Background Sync setting based upon the sync state with Mezzmo.  Default is enabled. Disable for more manual control. <br>
**Mezzmo Duplicate Logging** -  Logs duplicate entries in the Mezzmo database to the Kodi logfile during daily sync process (Midnight to 6AM). A handy feature to keep your Mezzmo database clean.  A duplicate entry is two or more video titles with the exact same name.  <br>
**UPnP Dynamic Music Playlists** - When enabled will create dynamic music playlists for UPnP servers and add a context menu item to play them.  Default is disabled. <br>
**Enhanced Descriptions** - Prepends additional information such as Last Played Date / Time and Play Count to media item description. Default is Off. <br>
**Kodi Additional Artwork** - Adds additional Kodi artwork entries such as Clearlogo, Clearart, Banner and more which can leverage the UserPoster feature for additional artwork.  Default is disabled. <br> 
**Kodi DB clear Mezzmo data on startup** - Clears and/or resync the Mezzmo entries in your Kodi database upon Mezzmo addon startup.  Clear: Just clears Mezzmo data in the Kodi DB.  Full sync: Clears and rebuilds all Mezzmo data in the Kodi DB.  Option will be set to Off when complete. A regular database clear is part of the daily sync process.  This option is for one time clearing.
<br> <br>

### Native  Mode

The Mezzmo Kodi addon has a number of native mode settings to allow tailoring of your Kodi native mode experience.

<img width="859" height="480" alt="addon_settings55" src="https://github.com/user-attachments/assets/4869f4b1-851c-4e3f-afa0-da008d983a8c" />


<img width="855" height="480" alt="addon_settings56" src="https://github.com/user-attachments/assets/e16746e6-27a0-47ef-9e23-054e1f9cbee7" />

**Kodi Native Mode Sync** - Enable for native Kodi Mezzmo data sync.  This is needed to display cast metadata, movie sets and similar in native mode operation.  Default is disabled.  With Mezzmo Kodi addon version 2.1.6.4 and higher along with Kodi 20 (Nexus) or higher this setting also enables the Mezzmo [context menu](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Native-Kodi-Access#context-menu) in native mode.  With Kodi 19 and lower the context menu is always enabled. (See note 1) <br>
**Kodi Database Selection Mode** - Selects how the Kodi video, music and textures databases are discovered.  **Auto** uses Kodi API calls available in Kodi 22 and higher.  **Default** uses the Mezzmo Kodi addon internal settings.  **Manual** allows user enter database numbers.  Default is Auto. <br>
**Kodi Video Database number** - When the Kodi Database Selection Mode is set to Manual this option becomes available.  This option provides the ability to override the standard Kodi Video Database number.  This can be useful for Kodi Alpha and Beta code testing.  An error will occur if the database selected does not exist and this setting will revert to default.  [See here](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Native-Kodi-Access#kodi-video-database-number) for more details on manually setting the Kodi Video Database number.  Default is 0. <br>
**Kodi Music Database number** - When the Kodi Database Selection Mode is set to Manual this option becomes available.  This option provides the ability to override the standard Kodi Music Database number.  This can be useful for Kodi Alpha and Beta code testing.  An error will occur if the database selected does not exist and this setting will revert to default.  [See here](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Native-Kodi-Access#kodi-video-database-number) for more details on manually setting the Kodi Video Database number.  Default is 0. **Note that the Mezzmo Kodi addon currently does not access the Kodi music database.  This is more for future use.**<br>
**Mezzmo Selective Sync Tag** -  Allows [selectively synchronizing](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Native-Kodi-Access#mezzmo-selective-sync) all or part of your Mezzmo library with Kodi. Default is All.<br>
**Mezzmo Fast Sync Time** - [Fast Sync](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Native-Kodi-Access#mezzmo-fast-sync) speeds up sync time between Mezzmo and Kodi when opperting in native mode.  )-5 minutes.  Default is 0, which is disabled <br>
**Kodi Bookmark Sync** - Syncs Mezzmo bookmarks to the Kodi DB.  This is valuable if you access Mezzmo via the native Kodi skin.  Default is disabled.  (See note 1)  <br>
**Native Mode TV Show Actors** - Enables listing of all TV Show actors in native skin mode.   Default is disabled. (See note 1) <br>
**Sync Kodi Tags From Mezzmo** - Enable for native Kodi mode to sync Mezzmo keywords to Kodi tags.  Default is disabled. (See note 1 and note 2) <br>
**Kodi Music Video Sync** - Enable to sync Mezzmo category music video as Kodi music videos otherwise they will sync as movies.  Default is disabled.  (See note 1 and note 3)  <br>
**Kodi Director / Writer Sync** - Enabled to sync Kodi director_link and writer_link tables to Mezzmo for Kodi skins which leverage this feature.  Enabling this may cause movies and TV episodes to appear in actor searchers where the selected actor is the director when using the Kodi information window actor search. This is skin dependent.  Default is disabled (See note 1) <br>
**Kodi Single Studio Sync** - When enabled only syncs and displays one studio with Kodi. This is to address certain Kodi skins which can only handle a single studio.   Default is disabled. (See note 4) <br>
**Kodi Native Skin Updates** - Reloads the Kodi skin, to show changes, after direct Kodi DB updates like the sync process and similar.  Default is disabled.  (See note 5) <br>

**Note 1** - When enabling these settings a full sync cycle is needed for the Kodi database to update for additional native mode capabilities. <br>
**Note 2** - When synchronizing TV show Keywords to Kodi Tags all episodes in Mezzmo must have the keyword which is mapped to the tag.  This is due to Mezzmo not having an exact equivalent to a TV Show in Kodi.  You can use the [multi-select](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#multi-selecting--bulk-changes) feature to bulk update the keyword all episodes in a TV series. <br>
**Note 3** - Not all Kodi skins support native music videos.  Keep option disabled for those skins <br>
**Note 4** - Only available on Kodi 19+ and higher version of the Mezzmo Kodi Addon beginning with 2.2.0.0 <br>
**Note 5** - Do not enable if you only use GUI mode.  Enabling can interfere with GUI mode searches by the background refresh causing the search history dialog box to appear while searching. <br> 

<br>

### View

The Mezzmo Kodi addon provides an easy way to manage your Kodi viewing experience.  The addon will detect media types as you browse your library and match the view mode to the settings below.  No more playlist or folder level managing of your views.

<img width="857" height="480" alt="addon_settings54" src="https://github.com/user-attachments/assets/778e8a33-54f2-4a16-9721-0ac06cab746e" />

![addon_settings27](https://github.com/Conceiva/MezzmoKodiPlugin/assets/63779136/f76f5c77-e785-4ec4-bcee-3f4b21fcfca0)


**Last Played** - Enables the [Last Played Media](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Last-Played-Media) feature.  0 disables the feature. The default is 10 and 30 is the maximum. <br>
**Playlist / Folder Backdrop** - Selects backdrop when browsing playlists.  Choices are standard [Mezzmo addon backdrop](https://github.com/jbinkley60/MezzmoKodiPlugin/assets/63779136/3ab31d59-d977-4663-afdb-4b5f0a521de3) , [Mezzmo playlist / folder backdrop](https://github.com/jbinkley60/MezzmoKodiPlugin/assets/63779136/b49a1dee-de8f-4de9-992e-3a862d96534a) or None.  Default is Mezzmo. <br>
**Mezzmo View Mapping** - Allow Mezzmo to manage Kodi views based upon the media type and view settings.  Default is enabled. <br>
**Automatic Slideshow Viewer** - Enable slideshow viewer when browsing pictures.  When enabled [a prompt](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Library-Views#kodi-picture-view) will be displayed asking if the pictures should be shown using a slideshow viewer.  Default is enabled. <br>
**Kodi UPnP Pictures / Photos** - Playing of pictures / photos via UPnP with Kodi doesn't always work.  You can enable this setting to try with a UPnP server.  Default is disabled.  When disabled you will see a popup saying UPnP photos aren't supported, if you browse a UPnP server which leverages UPnP vs. HTTP(s) for pictures.  This option is only available on the Kodi 19+ version of the addon. <br>
**Automatic Next Play Position** - This option will have Kodi position on the next item to play in a movieset, collection or TV Episode listing.  This is skin independent and carries across Kodi restarts. Default is disabled.  New for Version 2.2.2.8 <br>
**View settings** - You can set your view preferences by skin (Estuary, Confluence, Aeon Nox 5).  If you don't see your skin use Confluence, which is also the default mapping.  The Mezzmo Kodi addon will detect the various media types and present them with the view mapping selected for each type.  If a playlist has mixed media types then the view will be based upon the last item in the list. <br> <br>


### Trailers

The Mezzmo Kodi addon provides a set of capabilities for managing trailers and providing a unique experience with [Mezzmo Movie Previews](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Movie-Trailers#mezzmo-movie-previews).  

![addon_settings50](https://github.com/user-attachments/assets/52ddae64-e8a1-4deb-ab9d-f9acd02bc3b7)


![addon_settings49](https://github.com/user-attachments/assets/450789e9-f03e-4921-b891-d78364298c5e)

**Multiple Trailer Count** - Sets the number of trailers to display when accessed via the [context menu](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Movie-Trailers#multiple-movie-trailers).  0 is disabled, 10 is default and 20 is maximum. <br>
**Mezzmo Movie Preview Count** - [Mezzmo Movie Previews](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Movie-Trailers) feature number of trailers to play before the main movie 0-6. 0 = disabled. Default is 3. <br>
**Mezzmo Preview Trailer Volume Adjust %** - Adjusts Mezzmo Preview trailer playback volume.  This can be used when the Mezzmo Preview trailer volume is different than the main movie.  Default is 100 percent.  **See note below.**<br>
**Mezzmo Preview Movie Volume Adjust %**- Adjusts Mezzmo Preview movie playback volume.  This can be used when the Mezzmo Preview movie volume is different than the trailer volume.  Default is 100 percent. **See note below.**<br>
**Prefer Local Trailers** - When enabled will only sync local trailers to Kodi when found otherwise You Tube trailers will sync.  Also the Mezzmo Movie Preview feature will only play local trailers.  Default is enabled. See [here](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Movie-Trailers#prefer-local-trailers) for more information. <br>
**Release Year Trailers** - When enabled the Mezzmo Movie Preview trailers will be from the year the movie was released to recreate a theater like experience.  If disabled they will be from the current year.  Default is enabled. <br>
**Refresh Screen After Preview Playback** - When enabled will refresh the Kodi screen after playback of the main movie completes.  Not all Kodi skins (such as Confluence) refresh properly after playing a playlist.  Enabling this resolves the issue.  Default is disabled. <br>
**Enhanced Trailer Information** - Provide additional local trailer information regarding trailer type and enables color settings by type.  Default is disabled. <br>
**Player Trailer Color** - Selects trailer information color for trailers which have been played. <br>
**Local Custom Trailer Color** - Selects trailer information color for local custom trailers, clips, featurettes etc. <br>
**Local IMDB Trailer Color** - Selects trailer information color for local IMDB trailers. <br>
**Local YouTube Trailer Color** - Selects trailer information color for local YouTube trailers. <br>

**Note** - Mezzmo Preview Trailer and Movie volume adjustments will not work when Kodi is in audio passthrough mode since Kodi does not manage the volume, it just passes the audio streams through.

<br>

### Search

Mezzmo offers a wide range of search capabilities from the Kodi addon.  These settings help you customize your searches.  

![addon_settings39](https://github.com/user-attachments/assets/3d11eb82-4b55-4eda-bc62-70feb45abfad)


**Maximum Mezzmo Search Results 25-500** - Limits the number of search results from Mezzmo to 25-500. Default is 100. <br>
**Search History 0-30 (searches)** - Number of prior search histories to retain for quick repeat searching.  Default is 10. <br>
**Search Default Sort Order** - Selects the sort order for Mezzmo search results.  The default setting is Default.  Default means that Kodi manages the sort order based upon the last time the specific search was run.<br>
**Search Default Content Type** - Selects the default content type for Mezzmo search results.  The default setting is None which will use the search results content type. <br>

The remaining settings allow selecting which media types and metadata elements will be included in searches.  <br>
Searches can be initiated from the [context menu](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Context-Menu-Additions) in  any folder or playlist in GUI mode and from the [native mode context menu](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Native-Kodi-Access#context-menu) on any Kodi library item. 
<br> <br> 

### Bookmark & Playcounts

The Mezzmo Kodi addon offers a rich set of tools to manage your Mezzmo and Kodi bookmarks / resume pointers and play counters for your library.

![addon_settings51](https://github.com/user-attachments/assets/5f7b69f2-015a-4c8f-9e5b-ac113b07e3c1)


**Stop Playback Rewind** - Set bookmark delay 0-60 secs behind current playback position when stopping playback before the end of a video. This is an automatic rewind function to keep from missing the last few seconds of something which you have stopped playback.  Default is 0 seconds. <br>
**Resume Playback Rewind** - Automatically rewind playback 0-60 secs behind the current paused playback position when resuming playback.  This can be handy when you get interrupted and want playback to backup a specific amount of time when resuming playback to ensure you didn't miss anything. Default is 0 seconds. <br>
**End of Video Playcount Increment** - When enabled the playcoount of a video file will be incremented by the Mezzmo Kodi addon when the end of file is reached.  Normally this function is handled by the Mezzmo server.  Default is Off. <br>
**Enable Playlist Bookmarks and Playcounts** - For GUI mode use only.  When enabled this setting will add a context menu option for setting / clearing bookmarks and playcounts [for an entire video playlist or folder](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#bookmarks-and-playcounts).  Default is Off. <br>
**Context Menu Confirmations** - Enable to provide context menu confirmation dialogs for bookmark clearing and watch status updates to protect against accidental changes.  Default is enabled. <br>
**Autoclear Kodi Bookmarks** - For GUI mode use only.  When enabled this setting will automatically clear all Mezzmo bookmarks in Kodi when video playback is stopped or ended.  Default is Off. <br>
**Mezzmo Maximum Playcount** - Option to limit the maximum value of playcounts for video items in your Mezzmo library.  See [Mezzmo Maximum Playcount](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#mezzmo-maximum-playcount) feature Wiki page for complete option setting details <br>

<br>

### Diagnostics

Beginning with the Mezzmo Kodi addon versions 1.1.6.2 / 2.1.6.2 this diagnostics category of settings is available to assist with troubleshooting metadata responses from Mezzmo and UPnP servers.  This avoids putting Kodi into debug mode to gather this information.

![addon_settings44](https://github.com/user-attachments/assets/544bec69-fd0d-41ee-a7d0-d9dfa5613884)


**Mezzmo Server Response Logging** - Enables logging a specific number of Mezzmo server responses before automatically disabling.  Default is disabled. Maximum is 25.<br>
**UPnP Server Response Logging** - Enables logging a specific number of UPnP server responses before automatically disabling.  Default is disabled. Maximum is 25. <br>
**Mezzmo Reduced General Logging** - When enabled fewer general information log messages will be written to the Kodi.log file. Errors and exceptions will still be written and all log messages will continue to be available in the Mezzmo Kodi addon log viewer. <br>
**Mezzmo Reduced Sync Logging** - When enabled fewer background sync process information log messages will be written to the Kodi.log file. Errors and exceptions will still be written and all log messages will continue to be available in the Mezzmo Kodi [addon log viewer](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Logs-&-Statistics). <br>
**Performance Logging Enabled** - Logs performance Mezzmo and Kodi addon statistics to the Kodi logfile.  Default is enabled. <br>
**Mezzmo XML Response Parse Logging** - Enables additional logging for troubleshooting Mezzmo server response XML parsing issues. Default is Off. <br>
**Disable Empty Folder Checking** - When enabled no checking for emtpy folders from Mezzmo will occur.  Instead emtpy folders will be displayed vs. the popup message. Enabling can help troubleshoot empty folders.  Default is Off. <br>
**Hide Watched Monitoring** - Monitors Hide Watched setting druing hourly background sync process.  Options are log to general logs or log and notify via GUI.  Default is Off. <br>
**Export Data From Database** - Select Kodi DB or Mezzmo addon table(s) for export to CSV format for external use. <br> 

<br>
<br>
<br>  



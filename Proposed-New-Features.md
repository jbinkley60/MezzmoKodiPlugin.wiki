Last updated February 11, 2025

### Mezzmo Kodi addon proposed new features

This Wiki page is to present new feature proposals for users to comment and provide feedback.  Features that are adopted will be removed.  Please use either the [Kodi forum](https://forum.kodi.tv/showthread.php?tid=366906) or the [Kodi Addon GitHub site](https://github.com/jbinkley60/MezzmoKodiPlugin/issues)  to provide feedback on the proposed features or to recommend others.  Your feedback will guide the development.

Thanks,

Jeff

<br>


### Mezzmo Auto Skip

Added February 11, 2025 <br>
Status - Planned for March, 2025 release

There's been [a bit of discussion](https://forum.kodi.tv/showthread.php?tid=356919) around Kodi being able to autoskip introductions to movies and TV episodes.  To do this two things are typically involved.  First detecting the introduction period which has been done with some advanced detection of music, blank video periods, volume changes and similar.  This is not an exact science, requires processing the video files and typically doesn't provide the user easy manual controls.  The second piece is a way to tell thye playback device to skip this detected introduction period.  Often EDL files, API calls and similar are used, each with their own challenges. 

For the Mezzmo autoskip feature, I am not looking to solve the automatic intro detection issue.  Instead, using keywords you can use a keyword like: startskip:20 where the number is the amount of seconds to automatically skip when playback starts.  

![start_skip1](https://github.com/user-attachments/assets/1f8e1b2b-d840-453f-9e0a-69953b8e2185)

You would be able to enter any value up to 3599 seconds.  It would require manually entering the values but I often find TV episodes have a fixed intro period, as do some movies from a common source.  This feature would work whether playback is initiated from Mezzmo in the GUI or native playback modes.  For TV series you can use the [Mezzmo multi-select feature](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#multi-selecting--bulk-changes) to set the keyword on all episodes in a season or series, depending upon your playlist / folder structure setup.  I am researching a way to automatically add the keyword value when [autodiscovery is enabled](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#automatic-discovery), for things like PVR usage.

An additional feature here could be skipping the ending credits by using another keyword like stopksip:120 which, in this case, would skip the last 120 seconds of the video.  I am open to suggestions here.  I find the ending credits less deterministic that beginning introductions.  

<br>

### Mezzmo Volume Manager

Added November 2, 2024 <br>
Status - Being researched

If your library is like mine, you have tried to standardize the video quality and volume for items in your library.  However, there are times where I have items where the volume level is lower or higher than I want and reripping the item seems like extra unnecessary work.  Kodi offers the ability on adjust the volume but this is limited to each Kodi instance vs. centrally managing this across all Kodi clients.  This proposal would not work for non-Kodi clients and would not work if Kodi audio is in passthrough mode, similar to [Mezzmo Movie Previews](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Movie-Trailers#mezzmo-movie-previews).

The proposal for Mezzmo Volume Manager is to manage this centrally leveraging Mezzmo keywords / Kodi tag similarly to how [Mezzmo Movie Collections](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#mezzmo-movie-collection) and [Mezzmo Keywords](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#mezzmo-keywords) operate.  The difference with Mezzmo Volume Manager is that you would add a specific keyword the library items you wish to adjust the volume.  Leveraging Mezzmo's [multi-select / bulk change](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#multi-selecting--bulk-changes) capability could be used for handling an entire TV series or similar in one change.  Keyword changes with the volume adjustments would be sent to the Kodi clients via the sync process.  I'd prefer they were live on-the-fly but Kodi currently does not have this functionality.

In this example I am proposing using a keyword structure like:

**vol+20** - Adjusts the volume up 20% or 20db <br>
**vol-10** - Adjusts the volume down 10% or 10db  <br>

![proposal13](https://github.com/user-attachments/assets/d9cdee05-0ee0-4357-afda-74d912489cca)

The Mezzmo Kodi addon would sync the keyword to the Kodi library settings table which tells Kodi to adjust the volume when played.  The keywords could be seen by Kodi as tags, in case you wanted to see a centralized vs. local volume adjustment.  Note that not all Kodi skins display tags so this may or may not be useful / desirable.  

This feature could be helpful for scenarios where you might have things being automatically placed into your Mezzmo library (i.e. OTA / PVR recordings) which you may not want to rerip to adjust the volume.  Also being able to centrally manage and easily manage a set of items seems interesting.  I am thinking primarily TV series and similar.  However, the limitations of not using passthrough mode for audio and leveraging the sync process make this feature slightly less attractive.   A setting would be added to the Mezzmo Kodi addon where you could disable Mezzmo Volume Manager if you wanted to disable it for a specific Kodi client but have other Kodi clients still leverage the feature.

<br>

### Kodi Additional Artwork

Added July 27, 2024 <br>
Updated August 4, 2024 - **New feature Added to v2.2.0.7.  Not added to Kodi 18 addon version**

When the Mezzmo Kodi Addon was first developed years ago Kodi only had a few artwork types including posters, icons, thumbnails and fanart / backdrops.  Since then Kodi has added a number of [new artwork types](https://kodi.wiki/view/Artwork_types) including banner, clearart, clearlogo and more.  This feature would add those artwork types, including support for both the current JPG type artwork and adding support for PNG artwork. This feature would be made available by extending the [UserPoster](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#userposter) feature to support the artwork in a named artwork approach similar to Kodi except you could do it on the fly without rescraping the items in your library.  

The naming structure would be the movie title in Mezzmo followed by the artwork type in this example:

Avengers avengers-clearlogo.png <br>
Avengers avengers-banner.jpg <br>
Avengers avenegrs-keyart.jpg <br>

Here's an example of what the artwork choices look like today:

![proposal11](https://github.com/user-attachments/assets/e55cf780-08c2-4d40-a45b-ad2b07ac0083)

And where is the new proposed feature showing some of the new artwork types:
 
![proposal12](https://github.com/user-attachments/assets/c1d50751-3c27-497d-afa0-a3eb6e7aeca2)

This feature would be enabled via an addon setting and have an option for GUI, Native or both.  A Mezzmo update to 6.0.7.25 ([available here](https://github.com/jbinkley60/MezzmoKodiPlugin/releases/tag/msp_6_0_7_25)) is needed to add support for PNG artwork.  You would need to add the artwork to the UserPoster folder from a scraper or method of your choosing.  Scraping of this additional artwork would not be added to the Mezzmo scraper itself.  There is the potential to add additional artwork scraping to the [Mezzmo Artwork Checker](https://github.com/jbinkley60/MezzmoArtworkChecker/wiki) in the future. If this proposal is enacted an additional section will be added to the Wiki to detail out how to fully manage your library artwork. 

<br>

### Enhanced Media Descriptions

Added July 27, 2024 <br>
Updated August 4, 2024 - **New feature Added to v2.2.0.7.  Not added to Kodi 18 addon version**

One of Kodi's best features is the widely available set of skins to allow you to tailor your user interface how you would like.  even with that and all of its other features there are times where you might want some additional information to be displayed which would require either modifying a skin yourself or working with the skin developer.  This proposed feature allows enabling the addition of some additional information by prepending the description for a movie or episode.  Initially it would just add the Last Played time and play counter, since most skins don't expose that information.

Here's an example of what it looks like today:

![proposal9](https://github.com/user-attachments/assets/4140c2f7-354c-4cc4-9748-43d85f4d6c4d)

And what it could look like with this feature:

![proposal10](https://github.com/user-attachments/assets/bf5deca3-46d3-469a-a7b3-84d26ca4a076)

This feature would be enabled via an addon setting and have an option for GUI, Native or both.

<br>

### Kodi Movie Versions Integration

Added January 13, 2024 <br>
Updated March 2, 2024 - **Basic feature integration added to v2.2.0.1.**

Kodi is introducing a new capability called [Movie Versions](https://forum.kodi.tv/showthread.php?tid=337992) beginning with Kodi 21, Omega.  This feature will become native to Kodi and very useful for stand-alone Kodi instances but does require management of the versions on a Kodi client-by-client basis across multiple Kodi instandes.  The Mezzmo Kodi addon already has this capability called [Mezzmo Movie Collections](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#mezzmo-movie-collection) which is far more flexible in that it doesn't require any special media naming standards, is centrally managed and supports a broader set of media types.  

What this proposal would do is sync and integrate the Mezzmo Movie Collections into the Kodi Movie Versions which would allow you to leverage the additional Kodi screens / organizational structures and centrally manage the Kodi Movie Versions across Kodi clients via the Mezzmo GUI and the add Movie Collections feature.  It would not allow managing Mezzmo Movie Collections and Kodi's Movie Versions from a Kodi client.  If implemented this sync feature would be an an option setting to enable / disable. 

<br>

### Automatic Playcount Reset

Added January 13, 2024 <br>
Updated March 2, 2024 **New feature added to v2.2.0.1 as [Mezzmo Maximum Playcount](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#mezzmo-maximum-playcount). Not added to Kodi 18 addon version**

In versions 1.1.9.9 / 2.1.9.9 of the Mezzmo Kodi Addon a safety feature was added which would fix instances where the play count in Mezzmo was negative for some reason and then reset it to 0.  This check is done during the [background sync process](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/How-it-works-%3F#mezzmo-background-sync).  This proposal would add an option setting where you could set the maximum value of the Mezzmo play count value and when it is reached the Mezzmo Kodi addon would reset it to 0. This would be a global setting and not for individual library media items or media types.  The main value for this could be a sanity check against a runaway play counter.  

<br>

### Local Trailer Volume Adjust

Added January 13, 2024 <br>
Updated February 16, 2024 - **New feature Added to v2.2.0.0.  Not added to Kodi 18 addon version**

The Mezzmo Kodi addon has a rich set of [movie trailer features](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Movie-Trailers) not found natively in Kodi including support for multiple trailers, high quality local trailers, Mezzmo Movie Previews and more.  If you leverage the [Mezzmo Trailer Checker](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki) tool to download high quality trailers you have the ability upon download to adjust the volume of the trailers via the [configuration file](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Configuration-File).  This is a nice feature but is a one time thing and if you don't get the configuration option right you still need to adjust the volume manually during trailer playback.  

This feature is being proposed to provide and on-the-fly ability to adjust the volume on local trailer playback.  I am finding that You Tube trailers often have a higher volume that normal media, especially when using Kodi's stereo upmix to playback the 2 channel trailer audio into a multichannel output.  This can be a bit annoying when using the [Mezzmo Movie Previews](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Movie-Trailers#mezzmo-movie-previews) feature to get a theater-like experience and you have to change  the volume when trailers are playing vs. the main movie.  The current proposal would allow a +/- 10db adjustment of the playback volume.  This could easily be wider, if needed.  It would be a global setting for all local trailers.

Here's a screenshot of the proposed setting.


![local_trailer_volume1](https://github.com/user-attachments/assets/1f624f36-4c75-47b6-b97e-08d116aef702)


<br>

### Trailer Playback Counters

Added October 28, 2023 <br>
Status - Being researched

The [Mezzmo Movie Previews feature](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Movie-Trailers#mezzmo-movie-previews) is a great way to have a theater-like experience from your movie library.  With the [trailer addon settings](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#trailers) you can select up to 6 movie trailers to watch prior to starting the main movie.  This feature tracks whether you have already seen a specific trailer for the current day and will not present the same trailer twice in a single day.  However, the trailer playcount is reset each night during the daily maintenance process.

What this proposal would do is add an additional setting to the [trailer addon settings](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#trailers) which would allow retaining the playcounts for multiple days, based upon the setting.  An option might be for 1 day, 1 week or 1 month afterwards the playcounts get reset to 0.  Note that this would be on a Kodi client-by-client basis and trailer playcounts (or last time played) values are not shared amongst clients.    

<br>

### Only Discover Mezzmo Servers

Added September 9, 2023 <br>
Updated September 17, 2023 - **New feature Added to v1.1.9.4 and v2.1.9.4**

The Mezzmo Kodi Addon currently attempts to find all UPnP servers on your network but you can limit displaying only Mezzmo servers in the [View Settings](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#view).  This proposal would add an additional option in the [Timers & Servers Settings](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#timers--servers) to only discover Mezzmo servers and ignore other UPnP servers on your network.  This would allow the addon to start faster and not be bothered by other UPnP servers going up / down.   

<br>


### Add full controls to slideshow viewer

Added September 9, 2023 <br>
Updated September 25, 2023 - **New feature Added to v1.1.9.5 and v2.1.9.5**

The Mezzmo Kodi Addon has a built-in picture / image slide show viewer with [settings](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Library-Views#kodi-picture-view) to control playback.  The slide show viewer can handle up to 1,000 images.  The current controls though are limited to Stop, Pause and Resume.  This proposal would add controls to go forward and backwards in the slideshow.  See [Library Picture Views](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Library-Views#kodi-picture-view) for complete details on the implemented feature updates. 

<br>


### Full Season Bookmark and Playcount setting

Added September 9, 2023 <br>
Status: Being researched

Current [context menu](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Context-Menu-Additions#individual-item-context-menu-additions) controls exist to set / clear the play count indicator and to clear bookmarks.  It works on the item you are positioned on or have selected.  This proposal would add the ability, when positioned on a TV series episode, to perform the selected action for the individual item or the entire season it is a part of.  This could be expanded to the entire TV series too.  Another option is to add this at the folder level [context menu](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Context-Menu-Additions#folder-and-playlist-context-menu-additions) and perform the action on the selected folder.  This could be risky and have unwanted side effects depending upon your library folder structure.

<br>


### Mezzmo Movie Previews

Added April 8, 2022 <br>
Updated April 30, 2023 - **New feature [Mezzmo Movie Previews](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Movie-Trailers#mezzmo-movie-previews) added to v1.1.8.7 and v2.1.8.7**

Mezzmo movie previews is a feature which would give you a movie theater like experience where you can play up to a selected number of movie previews / trailers before playing the main movie.  It would leverage the Mezzmo Kodi Addon [Local Movie Trailers](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Movie-Trailers#local-movie-trailers) feature, be launched by the context menu and have a few option settings.
  
![movie_previews1](https://github.com/user-attachments/assets/70fcd29c-34b8-4563-af61-4aaba1291f48)


**Potential settings options:**
* Number of previews to play (1-6)
* Previews from the year the movie was released to recreate the original movie experience
* Previews from the current year with a playcount of 0 in your library for a modern previews experience of unwatched movies
   
<br>



### Fast Sync Proposal

Added December 31, 2022 <br>
Updated May 24, 2023 - **New feature [Mezzmo Fast Sync](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Native-Kodi-Access#mezzmo-fast-sync) added to v1.1.8.9 and v2.1.8.9**

The Mezzmo Kodi addon was originally designed for GUI mode operation with syncing to Kodi added later to take advantage of Kodi's ability to display actor information and perform quick searches.  Improvements for native mode support for Kodi, was added in 2022 beginning with versions 1.1.5.5 and 2.1.5.5 .  However, due to the current [sync design](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/How-it-works-%3F#mezzmo-background-sync) the sync process runs hourly which means that native mode users can see a delay syncing new Mezzmo content and bookmark / resume pointer changes of up to an hour in Kodi.  GUI mode users see it all real time because GUI mode reads from the Mezzmo server directly whereas native mode reads from the Kodi database.  

The fast sync proposal would reduce the new content and bookmark / resume pointer sync time for native mode to 60 seconds or less.  The fast sync option will check the Mezzmo server once a minute for new library content or bookmark / resume pointer changes and sync them to the Kodi database.  The hourly and daily sync processes would continue to operate as normal but this fast sync feature would get Kodi sync for native mode to near real time.  **Mezzmo has added support for this with a patch to version 6.0.7.14 and higher.  Addon development for this feature has begun, including the ability to detect the version of the Mezzmo server the addon is syncing with.**

<br>

### Quick Play Proposal Overview

Added August 4, 2022 <br>
Updated February 5 2023 - **Functionality added as a subset of new feature, [Mezzmo Keywords](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#mezzmo-keywords). Added to v1.1.7.6 and v2.1.7.6**

The concept of Quick Play is similar to other addons like Super Favorites and similar where you can play your most favorite videos (movies, TV episodes, home videos etc..) by opening the context menu from anywhere without the need for managing yet another addon.  It would be built into the Mezzmo Kodi addon as another feature.  I am initially thinking it would be driven by Mezzmo keywords (aka tags for Kodi) but with a special naming and via the Mezzmo Kodi Sync process it would sync to all Kodi clients.  The feature could be enabled or disabled via the [addon settings](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#native--mode).  No manual syncing / copying of data for each Kodi client like with other solutions. A stretch option would be, in addition to the centrally driven Mezzmo keyword lists, to allow clients to also manage their own local Quick Play lists but they would be local to a client.  I am less inclined for this since it breaks the overall simplicity of the feature.

Here's an example of how the Quick Play feature might look like with a few movies where I added the keywords "QPLAY My Favs 1 and QPLAY My Favs 2" in the Mezzmo library:

When you open the context menu the Mezzmo menu item is there as it is already.


![qplay1](https://github.com/user-attachments/assets/dd6be87e-31ea-41fe-8017-dffa65360c1c)


Next in the context menu you will see a new menu item called Mezzmo Quick Play.  It could be anywhere in the menu.  In this case I just put it at the bottom for this quick mock up.  


![qplay2](https://github.com/user-attachments/assets/24721f55-0227-4302-b0b2-c8296cc75c89)


Clicking on the Mezzmo quick Play menu item will provide a listing of different Quick Play groups, in this case My Favs 1 and My Favs 2.  The Mezzmo Kodi addon would strip QPLAY from name.  QPLAY or similar is needed to differentiate Quick Play tags from normal movie tags which get added to Kodi's tags.  Otherwise all tags would show up as a Quick Play group.  With Quick Play we are only wanting your favorites.


![qplay3](https://github.com/user-attachments/assets/37327312-d41c-4d76-b571-3e9cde68527a)


Lastly, when you click on a group you will see all the movies you have tagged as Quick Play (i.e. your favorites).  There are two possible options at this point, a simple list or a standard Kodi video listing with all the metadata.  The simple list is much easier to code vs. the full Kodi listing and I am wondering since these are your most favorite movies, is all of the metadata really necessary.  I am open to suggestions here but I am thinking most people know their favorites pretty well already.

**Simple list option**


![qplay4](https://github.com/user-attachments/assets/879336e7-d228-4982-9507-850db8d0e13d)



**Full Kodi List option**

![qplay5](https://github.com/user-attachments/assets/b3fa8758-0ca2-4538-93e9-154b2f6164c9)



<br>

### Mezzmo Movie Set

Added August 28, 2022 <br>
Updated January 26, 2023 - **[New feature](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#movie-sets) Added to v1.1.7.3 and v2.1.7.3**

Mezzmo and the Mezzmo Kodi addon fully support [movie sets](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#movie-sets) automatically and if enabled in the [addons settings](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#native--mode) they are synchronized to the Kodi database.  However accessing movie sets is different between GUI and native modes and can require multiple menu moves to get to displaying movie sets.  

This movie set proposal adds a content menu item for movie sets (if the current movie you select the context menu is part of a movie set) and then if you click on Mezzmo Movie Set all of the movies in the set will be quickly displayed.

**Current native mode context menu**

![proposal1](https://github.com/user-attachments/assets/2553d8fb-308b-4169-91cb-155b22653111)


**Proposed native mode context menu**

![proposal2](https://github.com/user-attachments/assets/2be9c094-6660-405d-bc6a-ede9a4775145)


**Movie set displayed (in this case in order of release date in ascending order)**

![proposal3](https://github.com/user-attachments/assets/78382205-7d10-4ec0-a45e-92fe4a9022e7)


<br>

### Mezzmo Movie Versions

Added August 28, 2022 <br>
Updated January 29, 2023 - **New feature [Mezzmo Movie Collection](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#mezzmo-movie-collection) added to v1.1.7.4 and v2.1.7.4**

Movie versions are where you want to have multiple versions of the same movie but the versions are unique but grouped.  Examples could be different formats (i.e. 1090P, 4K, etc), different cuts (i.e. theatrical, director's etc..) or different years / versions of the same movie.  Other UPnP solutions often require complicated naming or file layout structures.  The Mezzmo proposed solution would simply need a Mezzmo keyword like ##version or similar added to the movies.  Using keywords would avoid having to rename files, create special file structure layouts or similar.  The Mezzmo keyword would not be synchronized to Kodi tags and would be used only by the Mezzmo Kodi addon to find multiple versions of the same movie.  Like with the movie set proposal there would be an additional context menu item if multiple versions of the selected movie exists.


![proposal5](https://github.com/user-attachments/assets/83b94cf9-d2dc-4d08-8217-4cc5a64dc9a4)


**Example versions with different format**

![proposal4](https://github.com/user-attachments/assets/b3d8ccef-63b1-4661-b615-4035e9405397)


    
### Immediate Full Sync

Updated August 30, 2022 - **New feature Added to v1.1.6.5 and v2.1.6.5**

Currently the Mezzmo Kodi addon allows clearing of the Mezzmo data in the Kodi database via the [addon settings](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#content-control) option Kodi DB clear Mezzmo data on startup.  The rebuilding of the Mezzmo data in the Kodi database is controlled by the Mezzmo Background Sync settings.  As long as it isn't disabled it will detect the out of sync condition and begin the rebuild process.  This can take up to 6 hours since the sync process does 1/6th of the Mezzmo database each hour, to avoid bogging down Kodi.   

This Immediate Full Sync proposal would modify the Kodi DB clear Mezzmo data on startup option to have three conditions:  Off, Clear and Full Resync.  Off and clear would operate like off and on do today.  Full resync would do a clear but then also do a full sync and provide a progress dialog box so you can see the progress of the sync process.  Immediate Full Resync would allow you to speed up the process and not have to wait 6 hours or till the daily sync process runs between midnight and 6AM.

The downside of this option is that while the progress bar is up you wouldn't be able to use Kodi to play media.  However, if you hit cancel the sync process would stop wherever it is at and the normal hourly sync process would finish synchronization between Mezzo and Kodi in the background.  


![proposal6](https://github.com/user-attachments/assets/a3770c6b-c223-4126-a958-3faa905dada5)


### Kodi Selective Sync

Updated September 21, 2022 - **New feature Added to v1.1.6.6 and v2.1.6.6**

The Mezzmo Kodi addon, like a number of other synchronization solutions which sync Kodi data to an external source, is an all or nothing solution except for [parental controls](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/How-it-works-%3F#parental-controls). Even with parental controls it becomes an all or nothing per device so if you wanted to run multiple profiles in Kodi, each with a different view of your Mezzmo library in Kodi, that currently isn't supported by the addon or many other external sync solutions. 

What this proposal may provide is up to 4 different user selectable, fully customizable, sync profiles for your Kodi instances.  These can be shared across Kodi instances and tied to your Kodi profiles.  

[Click here for more Kodi Selective Sync feature details](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library/_edit#kodi-selective-sync)


<br>
<br>
<br>


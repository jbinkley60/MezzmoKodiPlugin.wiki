# Welcome to the Mezzmo Kodi Addon Wiki!  

## The easy and best way to experience Kodi and share your media libraries. 

### Overview

[Mezzmo Windows](http://www.conceiva.com/products/mezzmo/default.asp) is a powerful and flexible media server that lets you stream all your media (videos, music and photos) to your devices and web browsers inside your home and outside your home. Install it onto your PC or laptops and start streaming all your files in minutes!  

With Mezzmo and Kodi together, Mezzmo is a centralized DLNA / UPnP server which maintains your media libraries in one location but provides a powerful set of tools for metadata scraping, full customization of what each client sees, custom playlists with advanced query tools, full sharing of play counters, bookmarks (resume pointers) and similar with a full set of [GUI based tools](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library) and powerful features for easily maintaining your libraries.  Unlike many other DLNA / UPnP solutions Mezzmo has full metadata support with Kodi.  This is one of many features which sets it apart from the others.  Additional features include full subtitle support, preferred audio stream settings, trailers, web based access, support for live streaming, integrated radio station addons, H.265/HEVC 4K support and more.  These features are all part of Mezzmo.  For additional information, [click here](http://www.conceiva.com/products/mezzmo/features.asp).

With the Mezzmo Kodi addon there is full integration into Kodi and [its skins](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Native-Kodi-Access), database and features.  The addon will automatically sync Kodi's database to Mezzmo in the background.  You no longer need to worry about messing with the Kodi database.  It's all taken care of for you.  If you need to build a new client or start over with an existing client, just install Kodi, then the Mezzmo addon and everything else is automatic.  Discovery of new media is automatic in Mezzmo with a full set of customization features for managing the metadata in your library.  
<br> 
***

### Update announcement January 10, 2025 

**Note that with the [recent announcement](http://forum.conceiva.com/forumdisplay.php/18-Mezzmo-News-amp-Announcements) from Mezzmo to stop the sale and support of Mezzmo at the end of February 2025, this Wiki and the Mezzmo Kodi addon repository are moving.  The Mezzmo Kodi addon will continue to be supported.  New releases of the addon were published today to repoint the existing Mezzmo Kodi addon clients to the new repository.**

Here are useful links to help with continuing support for the Mezzmo Kodi addon, channels and such which are supported by jbinkley60. 

[New Mezzmo Kodi Addon Wiki](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki)  <br>

[New Mezzmo Kodi Addon GitHub Code Repository](https://github.com/jbinkley60/MezzmoKodiPlugin)    <br>

The Kodi 18 version of the Mezzmo Kodi Addon which supports the new repository is [v1.2.0.7](https://github.com/jbinkley60/MezzmoKodiPlugin/releases/tag/Kodi-18-v1.2.0.7) <br>

The Kodi 19+ (currently 19-22) version of the Mezzmo Kodi Addon which supports the new repository is [v2.2.1.3](https://github.com/jbinkley60/MezzmoKodiPlugin/releases/tag/Kodi-19-v2.2.1.3) <br>

If you have been taking regular Mezzmo Kodi addon updates via the repository these new releases will automatically be updated in your Kodi clients and you need to do nothing.  

Over the next week or so I'll be moving the remaining repos, updating some links in the Wiki pages and more.  Support will still be available via the [Kodi forum](https://forum.kodi.tv/showthread.php?tid=366906) or via [GitHub](https://github.com/jbinkley60/MezzmoKodiPlugin/issues). 


***

### What's New ?

Updated July 5, 2025

The Mezzmo Kodi addon maintains a continuous development stream regularly deploying new fixes and features.  The release notes can be found [here.](https://github.com/jbinkley60/MezzmoKodiPlugin/blob/Kodi-19%2B/README.txt).  The most recent releases have continued focusing on tightening the integration with Kodi for folks using the Mezzmo Kodi addon in [native mode](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Native-Kodi-Access) and adding full support for Kodi v20 Nexus.  

Additional Wiki updates were added which discuss how to [manage Kodi upgrades](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/How-it-works-%3F#managing-upgrades) and [managing your storage](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/How-it-works-%3F#managing-storage) with Mezzmo and the Mezzmo Kodi addon.  The managing storage updates include easily [adding capacity](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/How-it-works-%3F#adding-capacity) and [moving your library media](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/How-it-works-%3F#moving-media-locations) without rescraping your library or SQL tools. 


<br>

**Upcoming New Features**

The [Proposed New Features](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Proposed-New-Features) page highlights current suggestions and ideas for upcoming Mezzmo Kodi addon enhancements.  <br>


**February 11, 2025 -** new feature proposal was added for [Mezzmo Autoskip](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Proposed-New-Features#mezzmo-autoskip).  This feature would allow uses to set a keyword value with the number of seconds to automatically skip the introduction of a TV episode of movie.  It will work in both GUI and native playback mode.  It is planed for the March release.  feedback is welcomed. 
**This feature, Mezzmo Autoskip, was delivered with version 2.2.1.4 of the Mezzmo Koid addon.**

**July 27, 2024 -** new feature proposals were added for [Kodi Additional Artwork](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Proposed-New-Features#kodi-additional-artwork) and [Enhanced Media Descriptions](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Proposed-New-Features#enhanced-media-descriptions).  Both are being targeted for the August release.  Please review these new feature proposals, provide feedback and feel free to suggest others.  **Both of these features were delivered with the August 2.2.0.7 release.**

**November 2, 2024 -** A new feature proposal was added for [Mezzmo Volume Manager](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Proposed-New-Features#mezzmo-volume-manager) to allow centrally managing volume adjustments for video items in your Mezzmo library across all Kodi endpoints vs. on a client-by-client basis.  You would not need to rerip your media and it would leverage certain keywords to signal the Mezzmo Kodi addon to adjust the Kodi volume accordingly.   You could leverage Mezzmo's [multi-select / bulk change](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#multi-selecting--bulk-changes) capability if you wanted to adjust a set of items like an entire TV series. 

<br>

**Major New Features and Fixes**

**July 5, 2025** - Version 2.2.1.7 is a bug fix release to improve stability, reduce potential addon database contention issues and additional logging and settings for diagnostic troubleshooting.  

**April 10, 2025** - Version 2.2.1.6 adds support for managing the textures database freshness for Kodi 22.  Previous versions only supported up to Kodi 21.

**February 25, 2025** - Version 2.2.1.5 is a bug fix release to address issue introduced in version 2.2.1.4 which could cause the sync process to end prematurely due to a metadata change in a recent video file.  This had to do with attempting to parse keywords for the startskip feature when there were no keywords. My apologies for missing this in testing for version 2.2.1.4.

**February 23, 2025** - Version 2.2.1.4 adds a cool new feature called [Mezzmo Autoskip](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#mezzmo-autoskip) which allows instructing Kodi to skip X number of seconds when beginning video playback to get around advertisements, splash screens open credits and more. 

**January 10, 2025** - Version 2.2.12 / 2.2.13 versions adds a new feature to monitor the [Kodi Hide Watched](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#diagnostics) status, a bug fix and moving the Mezzmo Kodi addon repository location.

**New [Mezzmo Ecosystem wiki page](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Ecosystem) providing a one stop place to find all of the available Mezzmo channels, tools and utilities.**

**December 10, 2024** - Version 2.2.1.1 version a major feature enhancement called 
[Last Played Media](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Last-Played-Media) which allows quickly switching between recently viewed video media without leveraging smart playlists and similar. Now you can quickly see or
switch to what you watched recently with just 2 remote clicks.

**November 15, 2024** - Version 2.2.1.0 version is heavily focused on improving the look and feel of the Mezzmo search capabilities. It has 2 new addon options to allow setting a default search sort order and content type, since (depending upon your search criteria) Mezzmo can return movies, TV episodes, music videos, songs and more. This release also adds a new feature to help better manage automatically discovered PVR recordings playcount values that you may be watching as they are being added to your Mezzmo / Kodi library. 

**October 1, 2024** - Version 2.2.0.9 updates the global search context menus to they provide the same functionality as when browsing your Mezzmo library within Kodi.  Additionally you can now mark music files watched and unwatched when browsing search results. Previously this was only available when browsing via GUI.  This will also clear the music bookmarks when marking unwatched.  Music bookmarks and the ability to resume music tracks is generally not available with native Kodi.  It is fully supported with the Mezzmo Kodi addon, regardless of the music track length.  An additional bug fix is included to improve context menu behavior and avoid dropping out of GUI mode when performing some search item context menu actions.

**September 12, 2004** - Version 2.2.0.8 adds support for Kodi 22 Piers interim development builds and improves actor / actress artwork support between Mezzmo and Kodi.  A new feature provides automatic generation of actor thumb records in the Kodi art table from Mezzmo so now all Kodi actors with Mezzmo artwork will display the actor image in the Kodi actor browse view. Previously the actor images only displayed in the Video Information cast view for Kodi library items.  This feature allows centrally managing all Kodi actor artwork across multiple Kodi instances and / or Kodi versions leveraging Mezzmo flat actor artwork structure (i.e. multiple images not required for the same actor in different movies, episodes etc..).  These are vast improvements over standalone Kodi instances and other Kodi sharing solutions.

**August 4, 2004** - Version 2.2.0.7 adds the [Kodi Additional Artwork](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Artwork#kodi-additional-artwork) and [Enhanced Media Descriptions](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#enhanced-media-descriptions) features and some other minor enhancements. **Note that Mezzmo version 6.0.7.25 is required to take advantage of the Kodi Additional Artwork feature since it requires PNG file support in the UserPoster folder.**


<br>

***
### Mezzmo addon features

- [Kodi 18](https://github.com/jbinkley60/MezzmoKodiPlugin), [19, 20, 21 and 22](https://github.com/jbinkley60/MezzmoKodiPlugin/tree/Kodi-19+) versions with almost 100% major feature parity and [seamless upgrades / downgrades](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/How-it-works-%3F#managing-kodi-upgrades)
- Kodi clients **do not** need to be on the same version.  You can mix versions 18,19, 20, 21 and 22, while still sharing all features like play counters, resume pointers. artwork and other metadata 
- Play and resume videos with 0-30 sec rewind / [lookback option](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#timers--servers)
- [Last Played Media feature](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Last-Played-Media) for quick access to recently played media
- Share [resume points](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/How-it-works-%3F#resume-point-sharing) / Watched statuses between other devices through the Mezzmo server
- Automatic backup of resume points every 30 seconds while media is playing
- Full [data exporting](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Data-Export) of Kodi video database tables and Mezzmo addon data
- Shows media in the sort order from the server
- More metadata than standard UPnP view with support for most [UPnP servers](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/UPnP-Server-Support)
- Automatic Mezzmo and Kodi database synchronization using a background process with up to 5 [custom views](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Native-Kodi-Access#mezzmo-selective-sync)
- Comprehensive [artwork management](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Artwork) tools including automatic identification of [missing artwork](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Artwork#finding-missing-artwork).
- [Automatic discovery](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#automatic-discovery) of new library content with a powerful built-in metadata and artwork scraper
- Simplified [deletion](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#deleting-content) of Kodi library content
- Automatic detection of [duplicate](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library/#duplicate-library-content) library content
- Movie [trailer previews](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Movie-Trailers) with up to 20 trailers and support for [local trailers](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Movie-Trailers#local-movie-trailers)
- [Mezzmo Movie Previews](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Movie-Trailers#mezzmo-movie-previews) to create a movie theater like experience from your movie library 
- Automatic support for [Movie Sets](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#movie-sets) with [Quick Access](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#movieset-quick-access) context menus
- Flexible user definable [movie collections](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#mezzmo-movie-collection) with quick context menu access
- Automatically stop paused playback [user selectable](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#timers--servers) timer
- Performance [statistics](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Logs-&-Statistics) and log viewing
- Flexible [automatic skipping](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#mezzmo-autoskip) of the opening introduction when playing videos
- [Option](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#content-control) for managing Kodi artwork caching for Mezzmo
- Modify video [watched status](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Context-Menu-Additions#individual-item-context-menu-additions) in Mezzmo from the Kodi GUI
- [Automatically start](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Context-Menu-Additions#mezzmo-autostart) on your favorite playlist  
- Full metadata library [Search](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Searching-Your-Library) capability with adjustable prior search history
- Default [view modes](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#view) for Movies, TV Shows and others
- [Native](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Native-Kodi-Access) Kodi and addon [GUI](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Library-Views) viewing modes 
- Play music with a [resume playback](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Context-Menu-Additions#music-item-context-menu-additions) capability (including audiobooks)
- View Photos manually or with the built-in [slideshow](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Library-Views#kodi-picture-view) viewer including continuous loop option
- Comprehensive [parental controls](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/How-it-works-%3F#parental-controls)
- [User selection](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#native--mode) for syncing music videos as Kodi movies or [music videos](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Library-Views#kodi-music-video-view) 
- Automatic software updates
- Automatic Kodi database rebuild / restore

***

### Why Mezzmo ?

Kodi, with its huge addon community,  has a ton of functionality and there are a number of other popular media sharing solutions, so why Mezzmo and the Mezzmo Kodi addon ?<br>

While both statements are true they highlight the challenges today for many Kodi users.  Many users start out enjoying the capabilities of Kodi and sometimes other sharing solutions only to find themselves spending more and more time managing the complexities that have built up over time.  These complexities are often the many Kodi addons, metadata scraping challenges, software upgrade driven issues, media / file sharing challenges and limitations of various SMB, SMB mapping issues with certain operating systems, network performance issues and managing complex cache settings, time consuming NFO file structures and difficult XML file configurations, complex SQL / database setups and other complexities.  Other popular Kodi library sharing solutions often cause their own set of complexities or force their users to sacrifice certain functionality. Other UPnP/DLNA sharing solutions have multiple addons that you must choose from depending upon whether you want their interface or Kodi native.  With the Mezzmo Kodi addon you get both simultaneously in a single addon.   

The Mezzmo Kodi addon was designed to simplify the Kodi experience,  eliminate all of these complexities, maximize the features available, give you your time back to enjoy watching your media and automate as much as possible.  Kodi is a great media client and a goal of the Mezzmo Kodi addon is to make it even better.  Many Mezzmo users often find themselves no longer spending nearly so much of their time maintaining Kodi, Kodi addons or their Kodi databases.  The challenges of dealing with Kodi's various scrapers, trying to rescrape or change individual metadata items and more can be very frustrating.  Kodi instances leveraging Mezzmo are typically far more stable as many of the administrative functions are moved to and managed by Mezzmo, leaving the Kodi clients to be more efficient and much less complex. In Kodi environments where multiple clients are involved the value is even greater since, with Mezzmo, you can [centrally manage](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/How-it-works-%3F#managing-sharing) what your clients see and not spend time trying to manage each client.  The Mezzmo Kodi addon works with all Kodi skins and has some features which may help overcome limitations with some skins.   

Mezzmo will also grow with you as your needs increase.  Whether you want superior [library management](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library) tools, share your library across multiple Kodi and non-Kodi clients,  host all forms of media, add parental controls and more, Mezzmo has the solution for you.  See [here](http://www.conceiva.com/products/mezzmo/features.asp) for a complete set of Mezzmo features. 

If you are ready to fully enjoy Kodi the easy way, then Mezzmo is probably the solution for you.

***       

### Sample Mezzmo Kodi addon screenshots

![kodi_video](https://github.com/user-attachments/assets/d46a89f4-3af1-47c8-8cfc-b46be414157d)

![kodi_properties3](https://github.com/user-attachments/assets/9ea87b12-c46c-41ab-8b81-2cd110f53ac6)


### Native Kodi Mode  
Click here to ([see more](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Native-Kodi-Access)).

![native_kodi1](https://github.com/user-attachments/assets/893f35be-1fd4-4d7e-983e-635c212d0b2c)

***

### GUI Based Library Editor

Mezzmo provides a powerful GUI driven library editor which gives you full control and easier ways to update your library without writing SQL code or struggling through file naming standards, complicated metadata scrapers, complex path statements, NFO files and similar.  [Click here](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library) to see a better way to manage your library across all clients. <br> <br>


![mezzmo_properties_combined](https://github.com/user-attachments/assets/c6c8952d-b0fb-48fe-b088-85fdf6848182)



<br>
<br>
<br>


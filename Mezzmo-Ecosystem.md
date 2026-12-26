**Last updated December 28, 2026**


Mezzmo offers a variety of ways to extend functionality for things like managing your library, managing your artwork, adding media content and more.  Some of these additional capabilities are Kodi specific but most extend to all Mezzmo clients, Kodi and non-Kodi.  This wiki page is an attempt to provide a place where you can get an up-to-date listing of Mezzmo tools and channels to improve your Mezzmo experience.

### What's new ?

I would recommend bookmarking this section of the Wiki page.  It is the one place now where all Mezzmo updates across the ecosystem will be published.  You can visit here to see what is new with any Mezzmo tool, channel or the Mezzmo Kodi addon itself over the past 3-6 months.


|      Ecosystem software    |         Date       |             Update                       |
|----------------------------|--------------------|------------------------------------------|
| [Mezzmo Trailer Checker](https://github.com/jbinkley60/MezzmoTrailerChecker/releases)     |December 26, 2026  | Version 0.0.32 updates the version of FFMPEG which provides additional hardware encoding support for AMD and Intel GPUs to the previous Nvidia GPU encoding capabilitiy| 
| [Mezzmo Trailer Checker](https://github.com/jbinkley60/MezzmoTrailerChecker/releases)     |November 3, 2026  | Version 0.0.31 contains a significant rewrite of the You Tube formats parser to handle additional trailer formats including different languages.  Without this update some trailers would not be downloaded even though they were available.   | 
| [Mezzmo Kodi addon](https://github.com/jbinkley60/MezzmoKodiPlugin/releases)          | October 25, 2026 | Version 2.2.3.0 Removes some error messages in Kodi logfile introduced by Kodi 22 Piers and some stricter variable checking coming in the near future.  It also fixes a few  minor bugs and improves some metadata parsing from various UPnP servers.   |
| [Mezzmo Artwork Checker](https://github.com/jbinkley60/MezzmoArtworkChecker/releases)     | October 20, 2026      | v1.0.25 released-  A significant number of improvements for the recent direct updating of Mezzmo for TV Shows, introduced in v1.0.24. Added a [Maintenance Menu](https://github.com/jbinkley60/MezzmoArtworkChecker/wiki/Metadata-Tools/_edit#mezzmo-database-maintenance-utilities) feature menu to allow better control and support of your Mezzmo database. This includes reindexing, backups, table exports and more.  |
| [Mezzmo Kodi addon](https://github.com/jbinkley60/MezzmoKodiPlugin/releases)          | September 9, 2026 | Version 2.2.2.9 Provides new feature to separately [view daily sync stats](https://github.com/user-attachments/assets/67a014fa-b232-4166-ae78-0439f8d2b6bf).  It updated the Kodi database to support Kodi 22 beta 2 and adds a feature to automatically discover the Kodi database numbers.   |
| [Mezzmo Artwork Checker](https://github.com/jbinkley60/MezzmoArtworkChecker/releases)     | August 23, 2026      | v1.0.24 released-  Added major new features via the ["meta"](https://github.com/jbinkley60/MezzmoArtworkChecker/wiki/Metadata-Tools#tv-show-episode-nfo-and-mezzmo-direct-updates) command to support creation of NFO files for TV Show episodes and directly updating the Mezzmo server database.  |
| [Mezzmo Kodi addon](https://github.com/jbinkley60/MezzmoKodiPlugin/releases)          | July 2, 2026 | Version 2.2.2.8 Adds [new setting / feature](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#view) to automatically position on last played item in Moviesets and TV Episodes.  This will persist across Kodi restarts and is skin independent.  This will make it easier to pickup where you left off watching moviesets and TV series episodes.  Fixed a bug displaying moviesets and TV episodes that had an & in the name. |
| [Mezzmo Kodi addon](https://github.com/jbinkley60/MezzmoKodiPlugin/releases)          | June 2, 2026 | Version 2.2.2.7 Adds [setting](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#native--mode) to [manually override](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Native-Kodi-Access#kodi-video-database-numberl) Kodi Video database number to nonstandard value during Kodi alpha and beta code testing.|
| [Mezzmo Trailer Checker](https://github.com/jbinkley60/MezzmoTrailerChecker/releases)     | May 28, 2026  | Version 0.0.30 Fixed an issue with You Tube trailer downloads, added support for [Deno Javascript](https://deno.com/) parsing of You Tube format information and added [configuration option](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Configuration-File) to support Trailer Checker grabbing browser session cookies for [IMDB trailer fetching](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Configuration-File#imdb-local-trailers).| 
| [Mezzmo Artwork Checker](https://github.com/jbinkley60/MezzmoArtworkChecker/releases)     | Mach 21, 2026      | v1.0.23 released-  Moved from Python urllib to Requests library to address TMDB bug and simplify future coding. Added NFO and series.xml generation [for TV Shows](https://github.com/jbinkley60/MezzmoArtworkChecker/wiki/Metadata-Tools#nfo-tv-show-creator), as well as fetching series artwork.  |
| [Mezzmo Kodi addon](https://github.com/jbinkley60/MezzmoKodiPlugin/releases)          | May 1, 2026 | Version 2.2.2.6 fixes some minor bugs with the pause rewind functionality and creates separate addon settings for stopped and paused playback rewind timers.|
| [Mezzmo Kodi addon](https://github.com/jbinkley60/MezzmoKodiPlugin/releases)          | April 3, 2026 | Version 2.2.2.5 fixes another minor view / sort setting display issue, improves some search behavioral logic and adds support for the Kodi 22 alpha 3 release.|
| [Mezzmo Kodi addon](https://github.com/jbinkley60/MezzmoKodiPlugin/releases)          | March 25, 2026 | Version 2.2.2.4 fixes a view / sort setting bug   and adds support for [Local Custom Trailers](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Movie-Trailers#local-custom-trailers). |
| [Mezzmo Kodi addon](https://github.com/jbinkley60/MezzmoKodiPlugin/releases)          | Dec 16, 2025 | Version 2.2.2.3 fixes an obscure bug introduced in v2.2.2.2, adds additional context menu confirmations and a minor improvement in the addon setting menus. |
| [Mezzmo Kodi addon](https://github.com/jbinkley60/MezzmoKodiPlugin/releases)          | Oct 27, 2025 | Version 2.2.2.2 adds new features to [improve Bookmark & Playcount management](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#bookmarks-and-playcounts) and a few other minor logging, sync and cosmetic tweaks. |
| [Mezzmo Kodi addon](https://github.com/jbinkley60/MezzmoKodiPlugin/releases)          | Oct 5, 2025 | Version 2.2.2.1 adds new feature to [disable empty folder checking](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#diagnostics) and a couple of other minor tweaks. |
| [Mezzmo Kodi addon](https://github.com/jbinkley60/MezzmoKodiPlugin/releases)          | Sep 2, 2025 | Version 2.2.2.0 continues improving compatibility with Kodi 22 Piers .    |
| [Mezzmo Kodi addon](https://github.com/jbinkley60/MezzmoKodiPlugin/releases)          | Aug 21, 2025 | Version 2.2.1.9 Improves compatibility with Kodi 22 Piers movie version feature .    |
| [Mezzmo Kodi addon](https://github.com/jbinkley60/MezzmoKodiPlugin/releases)          | July 9, 2025 | Version 2.2.1.8 is a bug fix release to fix a bug introduced in v2.2.1.7, fix a long standing actor parsing bug and adds support for the latest Kodi 22 Piers nightly builds.    |
| [Mezzmo Kodi addon](https://github.com/jbinkley60/MezzmoKodiPlugin/releases)          | July 5, 2025 | Version 2.2.1.7 is a bug fix release to improve stability, reduce potential addon database contention issues and additional logging and settings for diagnostic troubleshooting.   |
| [Mezzmo Trailer Checker](https://github.com/jbinkley60/MezzmoTrailerChecker/releases)     | May 19, 2025  | Version 0.0.29 Increased the config setting for number of trailers per movie to 100.  See [wiki page](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Configuration-File) for updated setting recommendations.|
| [Mezzmo Kodi addon](https://github.com/jbinkley60/MezzmoKodiPlugin/releases)          | April 10, 2025 | Version 2.2.1.6 adds support for managing the textures database freshness for Kodi 22.  Previous versions only supported up to Kodi 21. |
| [Mezzmo Trailer Checker](https://github.com/jbinkley60/MezzmoTrailerChecker/releases)     | April 1, 2025  | Version 0.0.28 has a fix for handling bad data fror IMDB trailers and improves diagnostic logging.| |  
| [Mezzmo Artwork Checker](https://github.com/jbinkley60/MezzmoArtworkChecker/releases)     | Mach 19, 2025      | v1.0.21 released-  Fixed obscure bug where an actor with a Unicode character in their name that had an image in the IMDB folder that hadn't yet been moved to the userposter folder would cause TMDB fetching failures caused by logfile writing of the Unicode character. |
| [Mezzmo Artwork Checker](https://github.com/jbinkley60/MezzmoArtworkChecker/releases)     | Mach 10, 2025      | v1.0.20 released-  adds a major new feature which now allows selecting 3 sizes of actor artwork [via the configuration file](https://github.com/jbinkley60/MezzmoArtworkChecker/wiki/Configuration-File): 300x450, 500x750 or 780x1170 . It also improves the logging and adds automatic trimming of the logfile at 10,000 lines. |
| [Mezzmo Kodi addon](https://github.com/jbinkley60/MezzmoKodiPlugin/releases)          | February 25, 2025 | Version 2.2.1.5 is a bug fix release to address issue introduced in version 2.2.1.4 which could cause the sync process to end prematurely due to a metadata change in a recent video file. This had to do with attempting to parse keywords for the startskip feature when there were no keywords. My apologies for missing this in testing for version 2.2.1.4. |
| [Mezzmo Kodi addon ](https://github.com/jbinkley60/MezzmoKodiPlugin/releases)         | February 23, 2025 | Version 2.2.1.4 adds a cool new feature called [Mezzmo Autoskip](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#mezzmo-autoskip) which allows instructing Kodi to skip X number of seconds when beginning video playback to get around advertisements, splash screens open credits and more. |
| [Mezzmo Trailer Checker](https://github.com/jbinkley60/MezzmoTrailerChecker/releases)     | February 3, 2025  | Version 0.0.27 released which added checking to ensure HW acceleration was successful during reformatting of trailers.  If not, Trailer Checker will drop back to software only. It also improves status displaying of missing entries. |  
| [Mezzmo Trailer Checker](https://github.com/jbinkley60/MezzmoTrailerChecker/releases)     | January 23, 2025  | Version 0.0.26 released which has a minor bugfix, increases the maximum number of trailers to fetch per movie to 50, improves yt-dlp.exe update checking, automatically trims the logfile to 10,000 lines and more.  
| [Mezzmo Kodi addon](https://github.com/jbinkley60/MezzmoKodiPlugin/releases)          | January 10, 2025  | Versions 2.2.12 / 2.2.13 released adds a new feature to monitor the [Kodi Hide Watched](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#diagnostics) status, a bug fix and moving the Mezzmo Kodi addon repository location.|
| [Movie Trailers 2 Channel](https://github.com/jbinkley60/MezzmoMovieTrailer/releases)   | November 11, 2024 | Version 2.0.7 released which fixed a bug with TMDB nonprintable title characters that would cause an exception error and improves diagnostic logging to aid with troubleshooting issues. |
| [TV Trailers Channel](https://github.com/jbinkley60/MezzmoTVTrailer/releases)        | October 22, 2024  | Version 1.0.6 released which fixed a bug with the fetch counter and adds a Windows 64 .exe format |  
 
 


<br>

### Mezzmo Channels

[Mezzmo channels](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Server-User-Guide#adding-online-channels) are server side plugins which can provide extended functionality to all Mezzmo clients without adding any software or making any changes to the clients. These include Kodi, Roku, Android and other Mezzmo clients.  For Kodi users these are similar to addons but because they run on your Mezzmo server they can be centrally managed, support Kodi / non-Kodi clients, remain unaffected by Kodi upgrades and allow your Kodi installations to be cleaner.  

Channels are written in Python and geared towards providing additional content for clients.  Like Kodi addons, some Mezzmo channels come with Mezzmo itself and others are provided by the user community.  If there is interest, certain Kodi addons can be ported to a Mezzmo channel.  Because channels run on your Mezzmo server they may not have all of the capabilities of a Kodi addon but via the [Mezzmo Kodi addon](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki) integration they can come pretty close or equivalent.

Some channels, like [Mezzmo Movie Trailers 2](https://github.com/jbinkley60/MezzmoMovieTrailer/wiki), have two components called client and server.  The server component is like any other channel and runs on your Mezzmo server under Mezzmo.  In this example, the client component provides 2 functions, downloading trailers from You Tube and updating a database that the  server component reads from to know which trailers are available for viewing.  The advantage of this type of channel is that the trailers are downloaded in advance of viewing the channel so there is no delay watching the trailers, the trailers are of higher quality and the channel is much more reliable.  For these types of channels the client component can be run on the Mezzmo server too, just not under the Mezzmo server application.  They typically are Python or .exe files which can be run by the [Windows Task Scheduler.](https://github.com/jbinkley60/MezzmoMovieTrailer/wiki/Running-Mezzmo-Movie-Trailers-Channel-2#scheduled-task) 

For channels Movie Trailers 2 and TV Show Trailers, when running with the Mezzmo Kodi addon, there is tight integration where you get [full normal Kodi functionality](https://github.com/jbinkley60/TVTrailer/wiki/Library-Views) viewing the cast, information and more.  Additionally if the movie or TV Show series is in on Mezzmo / in your Kodi library you can launch right into a listing of the TV series or the movie associated with the trailer from the item context menu.         

<br>

**Mezzmo Available Channel Listing**

|    Channel             |   Getting the channel           |                   Channel    Description                                   |
|------------------------|---------------------------------|----------------------------------------------------------------------------|
| iHeart Radio           | [Included with Mezzmo](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Server-User-Guide#adding-online-channels)            | Stream [iHeart radio stations](https://www.iheart.com/).  iHeart podcasts are not currently included.                                  |
| Twitch                 | [Included with Mezzmo](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Server-User-Guide#adding-online-channels)            | a channel to let you view gaming videos from [http://www.twitch.com/](http://www.twitch.com/)  |
| SoundCloud             | [Included with Mezzmo](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Server-User-Guide#adding-online-channels)            | a channel to let you listen to online radio stations from [www.tunein.com](http://www.tunein.com/) }
| 500px                  | [Included with Mezzmo](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Server-User-Guide#adding-online-channels)            | a channel to let you view photos from [www.500px.com](http://www.500px.com/) |
| TED Talks              | [Included with Mezzmo](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Server-User-Guide#adding-online-channels)            | a channel to let you watch TED videos from [www.ted.com](http://www.ted.com/) |
| Movie Trailers         | [Included with Mezzmo](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Server-User-Guide#adding-online-channels)            | a channel to let you watch the latest [TMDB](https://www.themoviedb.org/movie) movie trailers from [www.youtube.com](http://www.youtube.com/)  |
| ShoutCAST              | [Included with Mezzmo](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Server-User-Guide#adding-online-channels)            | a channel to let you listen to online radio stations from [www.shoutcast.com](http://www.shoutcast.com/) |
| Movie Trailers 2       | [Available on GitHub](https://github.com/jbinkley60/MezzmoMovieTrailer/wiki)    |  An updated client/server version of the original [TMDB](https://www.themoviedb.org/movie) movie trailers channel  |
| TV Show Trailers       | [Available on GitHub](https://github.com/jbinkley60/MezzmoTVTrailer/wiki)       | A client/server channel for watching the latest [TMDB](https://www.themoviedb.org/tv) TV Show Trailers |

<br>

### Mezzmo Tools & Utilities

While Mezzmo does have a lot of built-in tools, scrapers and other things to maximize the efficiency of managing your streaming environment, there are additional tools available to help even further.  These tools include capabilities to automate getting updated actor / actress artwork as they change on the scraper sites (without requiring rescraping your media), downloading high quality movie trailers for your library without the need for another Kodi addon and more.    

|    Tool / Utility      |   Getting the tool / utility    |                           Description                                      |
|------------------------|---------------------------------|----------------------------------------------------------------------------| 
| Mezzmo Artwork Checker | [Available on GitHub](https://github.com/jbinkley60/MezzmoArtworkChecker/wiki) |  Automates downloading and updating your actor / actress artwork without rescraping your library |
| Mezzmo Trailer Checker | [Available on GitHub](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki) | Automates downloading high quality trailers and providing multiple movie trailers to Kodi clients. |
| Mezzmo Folder Manager  | [Available on GitHub](https://github.com/jbinkley60/MezzmoFolderManager/wiki)| A utility for backing up and restoring your folder / playlist information and the ability to do bulk updates |

**Note** - Mezzmo Folder Manager is new and still under development.


<br>
<br>
<br>
<br>







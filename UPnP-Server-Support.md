Last updated January 15, 2025

### Mezzmo Kodi Addon Generic UPnP Server Support

In addition to tight integration with Mezzmo media servers the Mezzmo Kodi addon has generic UPnP/DLNA support for other UPnP servers.  If you have multiple UPnP/DLNA sources on your network you can now leverage one Kodi addon for accessing them, which is superior to the Generic UPnP support in Kodi.  The Kodi Mezzmo Addon will attempt to leverage HTTP vs. UPnP connectivity for superior performance when streaming content.  When enabled in [settings](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#timers--servers) the addon will first discover all UPnP/DLNA servers on your network.  You can use the Mezzmo Kodi addon with your current UPnP server even if you don't have a Mezzmo server. Beginning with versions 1.1.9.4 / 2.1.9.4 discovery of UPnP/DLNA servers can be disabled by enabling Only Discover Mezzmo Servers in the [Timers & Servers addon settings](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#timers--servers). 

![upnp1](https://github.com/user-attachments/assets/5f83245b-1ab1-49fb-9c56-7e6997509ab3)


Once all have been discovered the Mezzmo Kodi addon will display all UPnP servers it has found.  In addition it will try and maximize the experience based upon what metadata the UPnP server provides.  Mezzmo, by far, will have the broadest set of metadata.  In addition things like background sync and such will only work with a Mezzmo server.  However, displaying of videos, music and pictures will work, if supported by the UPnP server.  In addition the [picture slideshow feature](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Library-Views#kodi-picture-view) is available.  
<br>

![upnp2](https://github.com/user-attachments/assets/a65cccb5-a90b-4729-a20e-cf31e7f88bf2)


If your UPnP/DLNA server is not automatically discovered in the server list you can add it manually.  See [here](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Installation,-Updates-and-Support#managing-your-mezzmo-servers) for more details. <br><br>

A number of common UPnP/DLNA servers have been tested for video, music and picture support.  
Here are the latest results (April 2024):  

| UPnP Server           |                         Media types and features                            |
|-----------------------|-----------------------------------------------------------------------------|
| Mezzmo                | Video, Music, Pictures and full Mezzmo integration (database sync,          |
|                       | bookmark sharing, full metadata, rapid search and much more)                |
| Windows 10            | Video, Music, Pictures                                                      |
| Bubble UPnP           | Video, Music  (via proxy mode)                                              |
| Jellyfin              | Video, Music                                                                |
| Kodi 18-21            | Video, Music                                                                |
| MediaMonkey           | Music                                                                       |
| SiliconDust           | Video                                                                       |
| PlayOn                | Video                                                                       |
| Tversity              | Video, Music   (via UPnP protocol)                                          |
| Plex                  | Video, Music, Pictures  (via DLNA mode. See note 1 below)                   |
| Synology NAS          | Video, Music, Pictures                                                      |
| Twonky                | Video, Music, Pictures                                                      | 
| Gerbera               | Video, Music, Pictures  (via UPnP protocol)                                 | 
| minidlna              | Video, Music    (via UPnP protocol)                                         |

<br>

**Note 1** - Plex provides good metadata and artwork.  Actor / actress artwork will display when browsing Plex actor / actress playlists like By Starring Actor or By Starring Director.  However actor / actress artwork will not be displayed when viewing a video information panel when positioned on a video.  This is because those information panels leverage Kodi video database queries and syncing to Kodi's video database is only currently supported with Mezzmo servers. 

<br>

For additional information regarding Mezzmo and other UPnP/DLNA server capabilities please see the [Mezzmo website comparison](http://www.conceiva.com/products/mezzmo/faqs.asp#Competitors).



<br> <br> <br>
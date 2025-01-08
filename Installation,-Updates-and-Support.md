Last updated May 12, 2023

## Mezzmo Kodi Addon Installation, Updates and Support

### Installation
Using the Mezzmo and the Kodi addon is a simple process:

**Before starting:**  While the Mezzmo Kodi addon does its utmost not to interfere with any of your current Kodi database data, **it is highly suggested to do a backup before starting**.

1. Install Mezzmo.  [Detailed instructions.](http://www.mezzmo.com/wiki/doku.php?id=mezzmo_windows_troubleshooting) .
2. Import your video, music and pictures into Mezzmo.  [Detailed instructions.](http://www.mezzmo.com/wiki/doku.php?id=mezzmo_windows_troubleshooting#adding_files_into_mezzmo)  [Supported media types.](http://www.mezzmo.com/wiki/doku.php?id=mezzmo_windows_troubleshooting#supported_formats) Click [here](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Library) to see how to manage your library and add content.  For this phase I suggest going slow and starting with a single folder (i.e. path) in your existing Kodi library.  Remember you are building a new library in Mezzmo but Mezzmo can import your existing Kodi NFO files.  
3. Installation of the Mezzmo Kodi addon is as simple as downloading from [GitHub](https://github.com/Conceiva/MezzmoKodiPlugin) and installing from the zipfile in Kodi.  Detailed instructions can be [found here](http://www.mezzmo.com/wiki/doku.php?id=mezzmo_for_kodi_user_guide#installing_the_mezzmo_for_kodi_add-on_into_your_kodi_setup) .
<br> <br>

**Mezzmo Kodi Addon only installation.**

If you have an existing Mezzmo or UPnP server and only want to install the Mezzmo Kodi addon then you can skip steps 1 & 2.  If you are accessing a new or existing UPnP server, please see the [UPnP Server page](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/uPNP-Server-Support) and pay close attention to the proper [view setting](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#view).
<br> <br>

### Updates

The latest version of the Kodi 18 version of the addon can be downloaded [found here](https://github.com/Conceiva/MezzmoKodiPlugin) .

The latest version of the Kodi 19+ version of the addon can be downloaded [found here](https://github.com/Conceiva/MezzmoKodiPlugin/tree/Kodi-19+) .  

Once you have installed versions 1.1.4.4 or 2.1.4.4 and higher and have automatic updates enabled in Kodi, future updates of the Mezzmo Kodi addon will be automatic.  The addon is continuously being developed with new features and fixes being added.  The development history can be [found here](https://github.com/Conceiva/MezzmoKodiPlugin/blob/master/README.txt) .
<br> <br>


### Support

There are two support forums for the addon.  One is hosted on Mezzmo's support site and the other in Kodi's forums.  You can use either for support questions.

[Mezzmo Support forum](http://forum.conceiva.com/showthread.php/10087-Mezzmo-Kodi-Addon-Update)

[Kodi Support forum](https://forum.kodi.tv/showthread.php?tid=366906)

Feedback is welcome. <br><br>


### Managing your Mezzmo servers

Once you install the Mezzmo Kodi addon and launch it into GUI mode the first thing you will see is a listing of Mezzmo servers that the addon automatically discovers.  You should see your Mezzmo server listed with the name you gave it when you installed Mezzmo.

<br>

![connections3](https://user-images.githubusercontent.com/63779136/177753312-9f263175-79f2-420d-af5a-65f62f71c063.jpg)


If your server is not listed you can try hitting Refresh and letting it try again to automatically discover your server.  Make sure your server is started in the Mezzmo GUI.  If your Mezzmo server still isn't automatically discovered you can enter the server IP address manually by clicking on Add Server Manually.   

<br>

![connections4](https://user-images.githubusercontent.com/63779136/177753610-045eb8c1-fab8-4999-88ef-4731f4922054.jpg)

Once you enter the IP address you will choose which server type you are adding.

![connections8](https://github.com/Conceiva/MezzmoKodiPlugin/assets/63779136/da0750aa-fef6-4947-a7db-32dcfd83e3c0)


Lastly, you will be prompted for the server port number.  The default port, based upon the server type you selected will be presented.  You can change it or stay with the default, if you didn't change it on your server.

![connections6](https://user-images.githubusercontent.com/63779136/177753923-9e2ccc66-150e-48fa-93b6-488b38516311.jpg)

You should get a notification message indicating your server was added and once the server list refreshes loading you should now see your new server in the list.

One issue which can occur is that a previously discovered server goes away but the Mezzmo Kodi addon still tries to query it on startup, eventually giving a message that the server did not respond.  The timing of this delay is based upon the [Server Search Time](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#timers--servers) value in the addon settings.  

Beginning with versions 1.1.7.2 and 2.1.7.2 you will be prompted to remove a UPnP server which is no longer responding.  If you choose "Yes" the server will be removed from the saved server list and you will not be prompted again when restarting the Mezzmo Kodi addon GUI.  If you choose "No" the server will not be removed from the saved server list and will be checked again when you restart the Mezzmo Kodi addon GUI.  This is useful when you have taken a UPnP server down for a short period of time and you don't want to rediscover your UPnP servers.  

Hitting the Refresh option will clear all currently discovered servers (including manually added servers), including the one which isn't responding, and the Mezzmo Kodi addon will rediscover all currently responding servers.  If you had previously manually entered a sever, you will need to add it again after doing a Refresh.

![connections7](https://user-images.githubusercontent.com/63779136/208249124-1cd32b6f-7d42-46b9-bcce-66f1e1eefc75.jpg)


<br>

**Notes on manually entered server IP addresses:**

* Manually entered IP addresses will be remembered through restarts of the Mezzmo Kodi addon.
* They will only be deleted if you perform a Refresh and they will need to be manually added again.
* The server name displayed in the listing is obtained from the server.  It cannot be changed in the Mezzmo Kodi addon. 
 

Support for manually adding non-Mezzmo UPnP servers and Mezzmo running on nonstandard ports is available on versions 1.1.6.1 / 2.1.6.1  and higher of the Mezzmo Kodi addon.  


<br> <br> <br>





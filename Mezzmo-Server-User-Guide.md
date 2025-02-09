<br>

Last Updated February 9, 2025

This page is a copy of some common user functions and operations from the original Mezzmo User and Reference Guides.  This page is being updated often so please check back regularly for updates.

<br> 


### Adding Folders

Adding folders gives you a 1:1 representation of your folders on disk. This is a great way to organize your files in your Mezzmo library and gives you total freedom how you want to organize your Mezzmo library.

Folders have the following benefits:

* 1:1 representation of your files and folders on your computer and NAS drives.
* Dynamically updated whenever you browse into the folder on your devices, web browsers and in Mezzmo Windows app.
* Automatically refreshed at your preferred interval. For example, you may want Mezzmo to check for new files in the folder every 6 hours so that the files are automatically added to your Mezzmo library and are ready for streaming.
* Merge folders from various locations/drives into one folder.

**Adding a folder**

To add a folder into your Mezzmo library, click **Add To Library** → **Add Folder** toolbar item. 

![add_folder1](https://github.com/user-attachments/assets/8c91d55d-eb44-41cf-a16d-f45a5ebe268b)

**Editing a folder**

To edit a folder into your Mezzmo library, right-click on the folder and click **Properties**.

**Keeping your folders up-to-date**

The best way to keep your folders up-to-date is to use the **Refresh Interval** for folders. This automatically keeps your files and folders up-to-date.

1. Right-click on a folder and click **Properties**.
2. On the **Folder Properties** dialog, select the **Check for new files every** checkbox and enter the refresh interval you prefer. For example, you may want to check for new files every 30 minutes, or every 6 hours, or every 5 days.
3. Click **OK** to save your changes.
4. Mezzmo Windows app or Mezzmo server will scan the folder on disk at the interval you have specified and add any new files that it finds into your Mezzmo library. Newly added files be ready for streaming, complete with text metadata and artwork.

**Ignoring sub-folders**

If you have sub-folders that you do not want Mezzmo to include, then simply place a **_ignore.mezzmo** file into the sub-folder. Mezzmo will not list this folder and will not add files from this folder into your Mezzmo library.

**Example:** You may want to add your NAS top level folder into your Mezzmo library, but you do not want the Documents and Programs folders added into your Mezzmo library.

  
![add_folder3](https://github.com/user-attachments/assets/343ef92e-9d8c-498f-ba73-ddf7747ea019)




*** 

### Adding Online Channels

 Mezzmo contains plugin system that lets Conceiva and third-party developers extend the capabilities of Mezzmo by creating plugins. Plugins are creating using Python scripting language. One type of plugin are channels.

Channels are sources of videos, music or photos. Typically, channels are used to retrieve interesting content from popular web sites.

Mezzmo includes a growing list of channels which can be [found here](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Ecosystem#mezzmo-channels).

More channels are being developed by Conceiva and third-pay developers. They will be included in each new Mezzmo version.

To add an online channel to your Mezzmo library:  

**1. Click Add To Library → Add Channel** to display the Channels dialog.

![add_channels1](https://github.com/user-attachments/assets/06a5b0e1-7f50-41c9-a26d-6cf54a948d31)

**2.** Select a channel from the list and click **OK**.
**3.** The **Channel Properties** dialog will be displayed.

![add_channels2](https://github.com/user-attachments/assets/b7251c7a-9c6d-4905-add2-38bec14ff0e3)

**4.** Click **the Settings** button to enter specific settings for the channel. For example, for the SoundCloud channel, you need to enter your SoundCloud username.

![add_channels3](https://github.com/user-attachments/assets/190b333e-5d52-4544-9ca7-fdcb5569cc11)

**5.** Click **OK** to save your channel. <br>
**6.** Mezzmo will contact the channel and retrieve the list of video, music and photos from the channel. <br>
**7.** You can now browse and stream your new channel to devices and web browsers inside your home or outside your home. <br>

***

### Add URLs

This dialog lets you add a video URL, music URL, image URL or a playlist URL into your Mezzmo library. After adding the URL and clicking OK, Mezzmo analyzes the URL to try to find a valid video, audio or image in the URL contents. 

![add_urls1](https://github.com/user-attachments/assets/53abf338-df09-4381-9171-8632697ba53d)

**URL**

Enter the URL that you wish to add into your Mezzmo library. The typical way to do this is to copy & paste the URL from your web browser. For example, copy & paste a YouTube URL.

**Tip:** If Mezzmo determines the URL to be a playlist URL, then Mezzmo will automatically close this dialog and display the Linked Playlist Properties dialog. Examples of playlist URLs are YouTube channel URLs, YouTube user URLs and YouTube playlist URLs.

**Live stream**

If the URL is live online video (such as a sports event or a webcam) or live online audio (such as online radio), then you can select this checkbox to tell Mezzmo that this URL is a live stream.

Mezzmo treats live streams differently to normal URLs and files - specifically when it comes to transcoding. Normally, Mezzmo will cache a transcoded file and use it when the URL or file is played again. However, for live streams, Mezzmo does not cache the transcoded file or URL so that it is always the most recent content from the web.

**Add files to playlist**

Click this checkbox if you want to add this URL to an existing playlist in your Mezzmo library. Click the Browse button to browse and select a playlist in your Mezzmo library.

***

### Backup and Restore

Mezzmo has a built-in Backup and Restore function.  To backup or restore your Mezzmo database, go to the **Options dialog (General page)**. 

![backup1](https://github.com/user-attachments/assets/eba226cf-4ff5-4265-9ed5-d54ef1be4b60)


To backup your Mezzmo database, click the **Backup Mezzmo Database button.**

To restore your Mezzmo database, click the **Restore Mezzmo Database button.**

**Warning!**

Restoring your Mezzmo database from a previous backup will delete your current Mezzmo database files and this deleted information cannot be recovered.

***

### Changing the location of your Mezzmo database on your computer

If you wish to move your Mezzmo database to another drive or folder on your computer, then go to the **Options dialog (General page)**. 

![move_media1](https://github.com/user-attachments/assets/7179f359-8ddd-4721-b84f-66e0daa9e5ba)

Click the Browse icon in the **Mezzmo database location** edit box and select the drive and folder location on your computer.

Click **OK** to save your changes.

**Note:** If you wish to move the transcoded files to another location, then use the **Transcoding Settings dialog** in Mezzmo.


***

### Merging folders 

**Mezzmo allows Merging folders from different drives (NAS, USB or internal)**

 Mezzmo supports streaming files from all popular NAS, USB and internal drives - from manufacturers such as WD, Seagate, QNAP, Synology, Netgear, Buffalo, Samsung and many more.

A great feature of Mezzmo is **Merged Folders**. If you have your media files organized across multiple drives (NAS, USB or internal), then you can use Mezzmo to merge them together in your Mezzmo library so that you see one folder structure in Mezzmo and on your devices.

**Example:** You have 3 NAS drives on your home network and you organize your media files on them as follows: 


![merge_folders2](https://github.com/user-attachments/assets/687e1806-3fc6-4714-aaf1-c964458371ce)

Rather than having 3 separate folders in your Mezzmo library, you would like to have all 3 folders merged into 1 folder for easier browsing on your devices.

To do this, you simply can create a merged folder in Mezzmo:

1. Click **Add To Library** → **Add Folder**.
2. Choose your first NAS drive folder to add (e.g. \\QNAP-NAS\Videos) and click **OK**.
3. The **Folder Properties dialog** will be displayed.

![merge_folders3](https://github.com/user-attachments/assets/87bc991c-ba02-476e-842e-adb13b7ecce1)

4. Choose a name for your merged folder and artwork if you wish.
5. Click the + **button** next to the first folder edit box you added. This will allow you to add another NAS drive folder. Click the Browse icon next to the folder edit box to choose your NAS drive folder.
6. Continue to click the + **button** to add more folders until you have selected all the NAS drive folders you wish to merge as one.

![mergedfolders4](https://github.com/user-attachments/assets/88f63fd5-fecf-462a-86f7-1abb28fa23f9)

7. Choose the type of files you wish to display in the folder (all types of files, video files, music files or photos) by choosing the **File filter** setting and the Presets button.
8. Choose if you want Mezzmo to automatically refresh your merged folder and select the interval (e.g. every 6 hours) when you want your folders scanned for new files.
9. Choose the way you would like your files to be sorted using the **Sort by** setting.
10. Click **OK** and you're done! Your merged folder will be created for you. Mezzmo will scan the folders for files and add them into your Mezzmo library if they are not already there.

**Tip**: Your merged folder is fully dynamic - Mezzmo will pick up any new sub-folders or files that have been added into the merged folder whenever you browse into the folder in Mezzmo or using your devices or web browsers. You do not need to maintain your library for new files to be picked up.



***

### Options - Streaming

![optionsstreaming](https://github.com/user-attachments/assets/27aec8be-0275-49dc-bcb5-5b37ce24ec42)

**Poster Image Width and Height**

The poster image width and height edit boxes allow you to customize the size of the thumbnails generated and stored by Mezzmo for video, music, photos, folders and playlists that you add into your Mezzmo library.

The default size is 320 x 320 pixels. It is recommended to keep this size.

The DLNA default size for thumbnail artwork is 160 x 160 pixels, although newer DLNA devices now accept and display artwork thumbnails that are larger (for example, Panasonic Viera TVs and Samsung TVs).

Enter a custom width and height in pixels for the poster images that are generated and stored by Mezzmo when you add files into Mezzmo or when your maintain your Mezzmo library.

**Note:** Existing files in your Mezzmo library will not have the new poster image size until your perform a library maintenance.

Larger-sized artwork thumbnails will only be delivered to a DLNA device by Mezzmo media server if the associated device profile for the device has been modified to increase the width and height of the JPEG_TN image definition. If you are unsure how to do this, please contact Conceiva customer support.

**Backdrop Image Width and Height**

The backdrop image width and height edit boxes allow you to customize the size of the backdrop images generated and stored by Mezzmo for video, music and photos that you add into your Mezzmo library. Backdrops are used by web browsers and Mezzmo (Android) app.

The default size is 1920 x 1080 pixels. It is recommended to keep this size.

Enter a custom width and height in pixels for the backdrop images that are generated and stored by Mezzmo when you add files into Mezzmo or when your maintain your Mezzmo library.

**Note:** Existing files in your Mezzmo library will not have the new backdrop image size until your perform a library maintenance.

**Increment play count after streaming percentage of file**

When Mezzmo streams a file to a device, the play count of the file in Mezzmo is incremented after a certain portion of the files is streamed. The play count lets you determine the most played files, the least played files and the files that you have never played as yet.

Enter the minimum portion of the file that needs to be streamed by Mezzmo to a device to automatically increment the play count for a file.

**Tip:** You can display or reset the play count for a file using the Properties dialog.

**Preferred audio language for videos**

You can use this list of languages to tell Mezzmo the audio languages that you wish to hear when you stream a video. Mezzmo will automatically select the audio language when transcoding or streaming a video to your web browsers or devices.

**Example:** You only speak English so you want English language audio played whenever possible. When a video has multiple audio channels, then Mezzmo will make sure the English audio channel is used for transcoding and streaming.

**Add**

Click this button to add a preferred audio language to the list.

**Delete**

Click this button to remove a preferred audio language from the list.

**Move Up**

Click to move a language up in the preferred audio language list. Higher listed languages are more preferred.

**Move Down**

Click to move a language down in the preferred audio language list. Lower listed languages are less preferred.

**Update All Files**

Click to update all your video files with your preferred audio language settings. This is useful when you make a preferred audio language change, Mezzmo will scan through all your video files and check for those audio languages in the video files and set them to preferred audio language.
Only stream the preferred channels to devices

When selected, Mezzmo will make sure that the video only contains the preferred audio languages and does not contain any other audio languages. This is useful if your device does not let you select the audio channel via it's remote control when the video is playing on the device.

**Default Settings**

By clicking this button, the default values will be applied to this set of options.

***

### Reinstalling your Mezzmo Server

With the [Mezzmo announcement](http://forum.conceiva.com/showthread.php/10582-End-of-Support-Notice-%96-Mezzmo-and-DownloadStudio?p=42696#post42696) of no longer providing support for the Mezzmo sever software, it is vitally important that you save a copy of your Mezzmo Pro license file.  This will be needed if you need to reinstall or move your Mezzmo server.  If you are running the free version of Mezzmo you can ignore this.

Your license file name is **nrasxp.cva**  and is typically found in the **C:\ProgramData\Conceiva\Mezzmo** folder.  You should save this file off to somewhere safe.  

**Note that the C:\ProgramData\Conceiva\Mezzmo folder is normally a hidden folder in Windows so you need to enable viewing hidden folders in the Windows File Explorer if it isn't already (this is off by default in Windows).**

The steps to reinstall or move your Windows server are:

1. Download the [Mezzmo server software](https://github.com/jbinkley60/MezzmoKodiPlugin/releases/tag/mss_6_0_6_0) and install it on your Windows computer. <br>
1. Apply the [latest patch](https://github.com/jbinkley60/MezzmoKodiPlugin/releases/tag/msp_6_0_7_25) software and follow the installation instructions <br>
1. Copy your license file back to the  C:\ProgramData\Conceiva\Mezzmo folder (Pro version only) <br>
1. Start the Mezzmo GUI and verify the license info at **Help->About Mezzmo** <br>
1. Rebuild your [Mezzmo library](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Managing-Your-Library#adding-content) <br> 

<br>

***

### Updating your Mezzmo library after you move your media files

 It is quite common that you move your media files from time-to-time. For example, you may have added a new NAS drive to your home network and want to re-locate your files onto this new NAS drive.

If you have moved your media files from one location to another location, then you change the paths for these media files in your Mezzmo library. This lets you keep all the metadata for those files without having to remove the files from Mezzmo and re-add them back into Mezzmo. 

1. After you have moved your media files to their new location, run Mezzmo.
2. Go to the** Maintain Library dialog** and click the **Tools tab**. <br>

![move_media1](https://github.com/user-attachments/assets/64aa3eae-cf94-43f4-b606-bb371da4d3c2)

3. Enter the original location of the media files into **Original path**.
4. Enter the new location of the media files into **New path**.
5. Click **Change Paths** button and wait until Mezzmo has completed changing all related files in your Mezzmo library.
6. After it has completed, right-click on a media file in Mezzmo and click **Properties** to display the **Properties dialog**. Check that the location of the file is correct. If not, then go back to the Maintain Library dialog and run Change Paths again with the corrected location.

**Note:** Mezzmo changes the path in your Mezzmo library for all related media files, subtitle files, linked playlists and folders.

**Note:** If you wish to move your Mezzmo database files to another drive/folder, then see this FAQ - [How to change the location of your Mezzmo database on your computer](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Server-User-Guide#changing-the-location-of-your-mezzmo-database-on-your-computer)

**Note:** If you wish to move your transcoded files to another drive/folder, then use the **Transcoding Settings** dialog in Mezzmo to set the new transcoded folder location.

***

### Using Smart Playlists

Smart playlists let you drill into the metadata of your collection of files and create a list of files with certain attributes.

They are fully dynamic so the list of files in the smart playlist will change as your Mezzmo library changes.

To create a smart playlist, click **Create Playlist → Smart Playlist**.

You can use smart playlists for many purposes. For example:

* A list of unwatched movies
* A list of music from the band Coldplay
* A list of photos from your vacation in Spain
* A list of highest rated Electronic music
* A list of TV shows from the 1980s
* A list of most played music
* A list of Action movies starring Robert De Niro
* A list of classical music from composer Beethoven
* A list of videos rated G from the folder \\NAS-001\Videos


![using_smart_playlists](https://github.com/user-attachments/assets/dd477505-85ea-49b6-bd7c-30f86d0fee32)

Give your smart playlist a meaningful **name** and **description**. Optionally, select some **poster artwork** and **backdrop artwork** for it - or leave it blank and Mezzmo will automatically assign artwork to it based on the files contained in the playlist.

Set the **content rating** for the smart playlist so that certain devices or users will be restricted from seeing it or playing the files within the smart playlist. For example, set the content rating to 'R' if it contains videos that are not suitable for children.

Set the way you want your titles displayed for the files in the smart playlist using the **Display Titles** button. For example, you may want your TV shows listed with full information to make them easy to identify such as “Breaking Bad: S003 E009: Kafkaesque”.

Add the **rules** that you want to use to drill into your collection of files in your Mezzmo library. The above example uses [Play Count] [is] [0] to find all files that have not yet been played (streamed) and [Category] [contains] [TV show] to find all the files that are TV show episodes. There are many metadata attributes that you can use to match on.

Choose the **types of files** that you want to find - all types of files, just video files, just music files or just photos.

Set the **Sort by** setting to match they way you want your files listed. Select **Random Shuffle** to have them randomly ordered each time you access the playlist.

If there are many files that match your rules, then you may want to limit the list of files using the **Limit playlist** setting. For example, you may only want to list the 200 unwatched TV shows.

Right-click on the smart playlist and click **Properties** to edit the playlist at any time. 

***

<br>
<br>
<br>




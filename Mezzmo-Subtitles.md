<br>

Last Updated February 24, 2025

Mezzmo has a rich subtitle support.  This page is a copy of some common user functions and operations from the original Mezzmo User and Reference Guides focused on supporting subtitiles on your Mezzmo server.  This page is being updated often so please check back regularly for updates.

<br> 


### Adding Subtitles for Video Files

Mezzmo will automatically find external subtitle files for your video files when the video files are added into your Mezzmo library or when you maintain your Mezzmo library. Mezzmo will also scan your video files for embedded subtitles channels.

To view all the subtitles for a particular video file, right-click on a video and click Properties. On the **Properties** dialog, go to the Subtitles tab. 

![adding_subtitles1](https://github.com/user-attachments/assets/c00c91c1-5510-4535-ba3a-e8f94b85420d)

**Adding a subtitle file**

Click the **Update Subtitles** button and Mezzmo will check for new external subtitle files and embedded subtitle channels for the video.

Click the **Add Subtitle** button to manually add an external subtitle file.

If your video's embedded subtitle channels are not listed, then try changing the **Default probing for embedded subtitles** setting to a larger value. Mezzmo will re-scan the video for embedded subtitles into the video file.

**Editing/previewing a subtitle file**

Click the **Subtitle Settings** button to preview, configure and convert an external subtitle file.

**Disabling/removing a subtitle**

Uncheck a subtitle in the subtitles list to exclude it from being streamed to your devices.

Click **Remove Subtitle** to remove manually added subtitles.

<br>

***

### Using Subtitles

Mezzmo includes extensive subtitling features so you can stream, play and watch all your subtitles for your videos on your devices and web browsers.
Subtitle Types

- **Text based** – means the rendering of subtitles is executed by the device (e.g. TV). It is up to the device to draw the given text in the selected size, colors and font. Subtitle text can be also encoded to allow characters for languages (e.g. Polish, Arabic) to be displayed correctly.
- **Image based** – where subtitles are specified as an image and the device displays them it as is. Advantage of this system is that devices do not need to process the text with fonts, encoding or formatting.

**Presentation Types**

- **Time based** – each subtitle text item is displayed based on the video’s timeline. Example: 1 minute 43 seconds 12 milliseconds
- **Frame based** – each subtitle text item is displayed based on the number of the video frame. Example: frame=123

**Note:** The video rate or frames per second (FPS) of a video may change if the original video is transcoded to another format. This can often occur when converting a video from PAL (25.0 fps) to NTSC (23.97 fps). In this case, frame based subtitles prepared for PAL will not match the new NTSC video and subtitles will no longer be synchronized with the video.

**Tip:** Mezzmo will automatically convert subtitles to match the video’s original FPS frame rate.

**Encoding**

Text based subtitles may be encoded, where bytes are representing different characters for various spoken languages. The most popular encoding format is UTF-8 (Unicode - 8 bits) and is commonly used for creating websites on the internet. This format covers most written languages. Other encoding formats are designed specifically for computer industry standards - for example, a text file in Polish language may be created using encoding such as 1250 ANSI Central Europe, 28592 ISO 8859-2 Central Europe or UTF-8, where 1250 and 28592 are identifiers of the code page used by Microsoft Windows.

**Example:** Reading SRT subtitles using an encoding that matches the subtitles content: UTF-8 without BOM, Mezzmo settings: Language = Korean, Code Page = 65001 UFT-8, Font = Arial Unicode MS: 

![using_subtitles1](https://github.com/user-attachments/assets/320ae440-17c4-479e-8dac-675da3a66135)

**Example:** Reading subtitles with Mezzmo settings: Font = “Arial” - the font is not supporting Korean letters: 

![using_subtitles2](https://github.com/user-attachments/assets/47c87b69-3931-4069-b52a-b96999d1faed)

**Example:** Reading subtitles with Mezzmo settings: Code Page = 1252 Font = “Arial” - the Code Page doesn't match the SRT text file: 

![using_subtitles3](https://github.com/user-attachments/assets/31a53ab0-99b6-4c10-92bc-7e6718e6992c)

**Note:** Reading text based subtitles with an incorrect encoding may result in syntax errors or displaying wrong characters. Some languages require selecting Unicode Fonts supporting all glyphs for the letters of Korean, Chinese, Hebrew or Arabic.

**Tip:** Mezzmo will automatically convert subtitles to match your device’s supported encoding formats.

**Byte Order Mark (BOM)**

Byte Order Mark (BOM) is a signature added to a Unicode text file to indicate the encoding format. For example:

- UTF-16 expects the following bytes at beginning of the file: 0xFFFE
- UTF-8 expects the following bytes at beginning of the file: 0xEFBBBF

These bytes allow devices to read the content of the text based subtitles without code page settings required.

**Tip:** Streaming text based subtitles encoded with Unicode (e.g. UTF-8 or UTF-16) allows devices to display the subtitle text automatically - without the need for you to make any extra Code Page or Encoding settings on your device using your device’s remote control.

**How Mezzmo streams subtitles**

Mezzmo uses 3 techniques for streaming subtitles.

**External subtitles**

External subtitles are stored in separate files and streamed directly to your device. Popular formats are .SRT, .SMI and .SUB.

External subtitles may be text based such as the SubRip (.SRT) format, or image based such as the VobSub (.SUB) ripped from a DVD.

This is the most effective way for streaming subtitles for a video, since it does not require any processing by Mezzmo. Unfortunately, some devices are not capable of displaying external subtitles - for example, Sony Playstation PS3, Microsoft Xbox 360 and Sony Bravia TVs.

**Embedded subtitles**

Embedded subtitles are stored inside the video file (or video container) as a stream - in the same way that video and audio streams are stored inside the video file. Not all video container formats can have embedded subtitles and there are limitations what subtitle formats are supported for each video container format.

Some popular video containers that allow embedded subtitles are:

-  Matroska (MKV) – has excellent embedded subtitle support. For example, text based subtitles such as SubRip (SRT), Advanced Substation Alpha (ASS) and SubViewer (SUB), or image based subtitles such as DVD/Bluray subtitles (VobSub).
- MPEG-4/3GP/MOV/M4V – allows Mpg4 text based XML subtitle format
- MPEG-2, MPEG-TS – allows DVD (VobSub) subtitles
- OGG – allowing SubRip (SRT) and others.
- AVI – allows image based XSub subtitles withing the DivX specification

**Note:** Support for displaying embedded subtitles varies between each device model from manufacturers. The the most popular video container with embedded subtitle support is Matroska (MKV). For example, devices from WD, Samsung and Panasonic will display embedded subtitles in MKV video files.

**Tip:** Mezzmo can automatically embed external subtitles files into a video container before streaming by “remuxing” (or inserting) the external subtitle into the transcoded video.

**Tip:** Devices typically can list list all the embedded subtitles onscreen for you to choose using the device’s remote control. This allows you to choose your preferred subtitle language.

**Burning subtitles**

Burning subtitles are drawn (or superimposed) over the video frames in the video by Mezzmo before streaming.

Some devices (e.g. Sony Bravia TVs) cannot display external subtitles or embedded subtitles, so burning the subtitles into the video is the only way to display subtitles. Burning subtitles requires Mezzmo to fully transcode the video and this can require significant CPU and memory usage. Also, choosing another subtitle will require re-transcoding the video again. Note that the original video file is preserved so burning subtitles can be repeated as many times as required.

**Tip:** Mezzmo also burns subtitles into 3D movies. Examples below: 


![using_subtitles4](https://github.com/user-attachments/assets/1f2f6eca-a0c4-4dee-93d6-c09595d43830)

 Tip: Procedure of embedding or burning subtitles will create a temporary file that will be used for streaming. Make sure the transcoded video file is deleted after changing subtitles settings or adding new external subtitle tracks.

**Detecting External Subtitles**

External subtitles are automatically detected by Mezzmo when you add your video files into your Mezzmo library or when you maintain your Mezzmo library.

The external subtitle file must exist in the same folder as the video file and should have the first part of the file name as video file name (i.e. “paired”). For example:

myvideo.avi - Video file <br>
myvideo.srt - SubRip subtitle file <br>
myvideo.txt - Subtitle file; format will be auto-detected by Mezzmo when reading the content <br>
myvideo.fr.sub - Subtitle file in French language <br>

**Subtitles for DVD or Blu-ray ISO files**

For DVD or Blu-ray ISO files, the external subtitle file must be placed in the same folder and renamed to match the ISO archive file name (i.e. “paired”) and the movie title index as detected Mezzmo. For example:

G:\video\myDVD.iso - DVD rip ISO archive file <br>
G:\video\myDVD_title1.fr.srt - SubRip subtitle file in French language for "My movie (1/2)" <br>
F:\video\myBluray.iso - Bluray rip ISO archive file <br>
F:\video\myBluray_title2.srt - SubRip subtitle file for "My movie (2/2)" <br>

**Subtitles for DVD or Blu-ray rips**

For DVD or Blu-ray rips, the external subtitle file need to be placed in rip root folder and renamed to match rip root folder name and the movie title index as detected Mezzmo. For example:

C:\video\myDVD\VIDEO_TS - DVD rip file structure <br>
C:\video\myDVD\myDVD_title1.srt - SubRip subtitle file for movie "My movie (1/2)" <br>
D:\video\myBluray\BDMV - Bluray rip file structure <br>
D:\video\myBluray\myBluray_title2.fr.srt - SubRip subtitle file in French language for movie "My movie (2/2)" <br>

**Determining where Mezzmo is looking for external subtitles**

![using_subtitles5](https://github.com/user-attachments/assets/37a77f4f-b99f-4659-95c3-169e09538aa7)

**Viewing subtitles in Mezzmo**

Detected subtitles are listed in the Properties dialog (Subtitles tab) for a video file. Right-click on a video in Mezzmo and click Properties. On the Properties dialog, go to the Subtitles tab. 

![using_subtitles7](https://github.com/user-attachments/assets/05059286-8175-4352-975a-ad82ebc6cb19)

 Subtitles listed may have various formats and it is recommended to verify your subtitles by previewing them:

1. Select a subtitle track from the Subtitle list.
2. Click the **Subtitle Settings** button to preview the subtitle.

**Tip:** External subtitle tracks may be disabled using the checkbox in the first column in the subtitle list. Unchecked subtitle tracks will not be used by Mezzmo for any subtitle processing or streaming.

**Adding an external subtitle file manually**

1. Click the **Add Subtitle** button.
2. Select the subtitle file from your computer’s hard disk or NAS.
3. Verify the subtitle content and click **OK** to accept the settings.

**Note:** If subtitles are not displayed properly on your devices, then it may be required to adjust the subtitle settings. Typically this means changing the language, font and code page. If Mezzmo reports reading errors, then the reason may be that the subtitle format may be unknown to Mezzmo or the subtitles may be corrupted. In this case, try to force the format using the Input format field.

**Using global settings to specify the way Mezzmo handles all subtitles, including your preferred subtitle language, fonts and code page**

1. Go to the Options dialog (Subtitles page).
2. Click the **Global Settings** button to specify the rules for processing all subtitles.
3. Click the **Settings** button next to Preferred Languages to specify the rules for processing subtitles prepared in selected languages.

**Detecting Embedded Subtitles**

Embedded subtitles inside video files are automatically detected by Mezzmo when you add your video files into your Mezzmo library or when you maintain your Mezzmo library.

Mezzmo will also automatically embed external subtitle tracks into a transcoded video before streaming when Stream embedded subtitles checkbox is selected.

Subtitle tracks may be disabled using the checkbox in the first column of the Subtitle list. Unchecked subtitle tracks will not be used by Mezzmo when a video is transcoded and subtitles may not be embedded into that movie. When all subtitle tracks are disabled, the transcoded video will not contain any embedded subtitles. 

![using_subtitles8](https://github.com/user-attachments/assets/5a84995e-d3f1-4df1-911a-b380cc1dca3a)

**Note**: Mezzmo lists all detected subtitle tracks - even if some of the subtitle formats are not supported by your devices. Click the Subtitle Settings button to change the language and the title of the embedded subtitle.

**Tip:** Mezzmo will arrange the order of the embedded subtitle tracks to match your preferred language.

**Tip:** Click the **Extract Subtitles** button to extract the selected embedded subtitle track from the video file and save it as an external subtitle file on your computer. Mezzmo can extract popular formats such as SubRip, ASS and VobSub. Extracted subtitles will be used by Mezzmo for streaming as external files or burning into the video.

**Burning Subtitles**

Burning subtitles should be selected in Mezzmo when your device is not capable of displaying embedded or external subtitles. Burning subtitles will require full video transcoding even when the original video format can be played natively by your device.

Some subtitle formats such as Karaoke or Advanced Substation Alpha (ASS) may have extra display or positional attributes that Mezzmo does not burn into the transcoded video. Attributes include special colors, overlapping and dynamic presentation. Mezzmo will ignore these attributes and just burn the subtitle text into the transcoded video using your selected burning font, size and color. 

![using_subtitles9](https://github.com/user-attachments/assets/ae9311db-007d-4539-a2bf-3154bcd3467f)

**Subtitle Settings dialog**

The Subtitle Settings dialog can be used for previewing subtitles and for modifying the settings when Mezzmo reads subtitles and burns subtitles.

To display the Subtitle Settings dialog:

1. Right-click on a video file and click Properties.
2. On the Properties dialog, go to the Subtitles tab.
3. Select an external subtitle track from the list.
4. Click **Subtitle Settings** button to preview the subtitles.

**Tip:** It is recommended to select the language for each subtitle track. The language is used by Mezzmo for choosing subtitle tracks for streaming, and is required for proper encoding of text based subtitle files to match your device’s capabilities.

**Tip:** Set the code page and font for the subtitle if the subtitles are not displayed correctly in the dialog or on your device.

**Tip:** Use Global Settings to specify the settings for all your subtitles for all your video files and use the Properties dialog only if there are exceptions for particular subtitle tracks. Global Settings is also available for your preferred languages. 

![using_subtitles10](https://github.com/user-attachments/assets/e0efaf73-b9e7-4856-a647-d8a9507be99d)

**Converting Subtitles**

The Subtitle Settings dialog can be used for converting or reformatting an existing external subtitle file. In some cases, the original subtitle file may have syntax errors, or be the wrong format, or may be missing important tags, or the subtitle text is not ordered correctly. In these cases, Mezzmo and your devices may reject the subtitles and not display them at all or display them incorrectly.

Click the Convert Subtitles button on the Subtitle Settings dialog to convert subtitles in Mezzmo. The **Convert Subtitles** dialog can be used to improve or modify the formatting of the original subtitle file. 

![using_subtitles11](https://github.com/user-attachments/assets/5f0c534b-f29b-4120-94e6-be7c88687711)

**Note:** Mezzmo may reject external subtitle files and display errors like: 

![using_subtitles12](https://github.com/user-attachments/assets/9fd939c5-93ff-4685-aaff-26b62b57d04a)

where ‘L’ indicate the text line, and ‘C’ the columns with the subtitle file.

**Tip:** Some XML based formats (for example: XAS, Mpg4, Timed Text) may be rejected by Mezzmo with syntax errors. You can try to load these XML/HTML files into your web browser such as Chrome, Firefox or Internet Explorer to get more detailed feedback about syntax problems.

**Tip:** Subtitle files with errors should be manually edited to resolve the errors - otherwise some of the text items may be lost, misinterpreted or ignored by Mezzmo when processing subtitles. 

**Global Subtitle Settings**

You can configure the global subtitle settings as follows:

1. Go to the Options dialog (Subtitles page).
2. Click the **Global Settings** button.
3. Click the **Browse** button and select a subtitle file from your video library.
4. Select the language for the subtitles.
5. Select the code page for the subtitles.
6. Select the font.
7. If the characters are not displayed correctly, then try a different code page or font.
8. Choose the burning settings when Mezzmo burns your subtitles.
9. Click OK to save the settings.


![using_subtitles13](https://github.com/user-attachments/assets/4e31d7a0-5253-4985-9231-e86d510ad9b4)

**Code pages used for popular languages**

- 1250 or 28592 for Czech, Hrvatski, Hungarian, Moldavian, Polish, Romanian, Slovak, Turkmen
- 1251 or 28595 for Belarusian, Bulgarian, Kirghiz, Macedonian, Russian, Serbian, Ukrainian
- 1252 or 28591 for Danish, German, English, Spanish, Finnish, French, Indonesian, Italian, Nederlands, Portuguese
- 1253 or 28597 for Greek
- 1254 or 28599 for Turkish
- 1255 or 28598 for Hebrew
- 1256 or 28596 for Arabic, Persian
- 932 or 20932 for Japanese
- 936 or 950 for Chinese
- 949 or 50225 for Korean

**Per-Language Subtitle Settings**

You can specify the subtitle settings for each of your preferred languages that you have specified in the Options dialog (Subtitles page).

1. Go to the Options dialog (Subtitles page).
2. Click the Add button and add a new language to the “Preferred subtitle language” list.
3. Order the list of languages using Up and Down buttons.
4. Click the Settings button and specify subtitle settings for the selected language.
5. Repeat the settings for each of the preferred languages.

Mezzmo automatically recognizes the language of external subtitles when the external subtitle file contains a special suffix language code. For example:

myvideo.avi - Video file <br>
myvideo.fr.srt - Subtitle file in French language <br>
myvideo.ger.srt - Subtitle file in German language <br>
myvideo.Spanish.srt - Subtitle file in Spanish language <br>
myvideo-fr-cd1.srt - Subtitle file in French language <br>

**Language identifiers that Mezzmo detects**

- two letters code, as ISO-639-1 standard, commonly used by HTML pages on Internet. Examples: pl, fr, en,
- three letter code, as ISO-639-2 standard. Examples: pol, fra, eng
- name of the language. Examples: Polish, French, English
- two letter country code, as ISO-3166 standard. Examples: pl, fr, uk, us

Some subtitle formats like [B]Sami or VobSub[/B] may have special tags with language specifications. For all these files, Mezzmo will read these special tags and detect the language automatically. These formats may also have many subtitle tracks inside the one external subtitle file. Deleting the external subtitle file may actually remove many subtitle languages from the subtitle list of the video.

**Tip:** Use **Properties dialog (Subtitles tab)** for a video to manually specify the language for each subtitle track if the language has not been detected automatically by Mezzmo.

**Alternative Folder for Subtitles**

Some users prefer to keep all subtitle files in a separate folder rather than alongside their video files. Use the **Options dialog (Subtitles / Advanced page)** to specify the alternative subtitle folder:

1. Go to the Options dialog (Subtitles → Advanced page).
2. Click the Browse button next to **Additional folder containing external subtitle files** and choose the folder.
3. Click **OK** to save your changes.
4. Run **Maintain Library** to update your Mezzmo library.

Subtitle files stored in the alternative folder must follow the same file naming strategy to be “paired” with the video file name. For example:

D:\mymovies\myvideo.avi - Video file <br>
C:\mysubtitles\myvideo.srt - SubRip subtitle file <br>
C:\mysubtitles\myvideo.fr.sub - Subtitle file written in French language <br>

**Note:** Make sure the alternative folder with subtitles is always available for reading, especially when the folder exists on a removable hard drive.

**Device Profiles and Device Settings dialog**

Device profiles are assigned to your devices in the Media Devices dialog and they tell Mezzmo what video, music, photo and subtitle formats the device supports.

For subtitles, the device profile may require you to manually override its subtitle settings to better match your particular model. This often occurs when a device’s model has regional differences (e.g. models from North America, Europe, Australia, Asia, Japan). Regional differences include the subtitle languages that are supported, fonts that are supported and encodings / code pages that are supported.

To override the subtitle settings for a device, go to the **Devices Settings dialog (Subtitles tab)** for your device:

1. Go to the Media Devices dialog.
2. Edit your device to display the Device Settings dialog.
3. Go to the Subtitles tab to view and change all your device’s subtitle settings.

![using_subtitles14](https://github.com/user-attachments/assets/b55ac957-959c-4e3d-b4d5-f22c10a380fb)

The Device Settings dialog (Subtitles page) lets you override the global subtitle settings from the Options dialog (Subtitles page) for these subtitle attributes:

- Streaming rules: External, Embedded, or Burn.
- Preferred subtitle languages

**Tip:** With Mezzmo, you can stream your preferred subtitle language of (say) English to all your devices in your home by setting the global subtitle language in the Options dialog (Subtitles page). Additionally, you can also have certain devices in your home stream a different preferred subtitle language of (say) French by setting this preferred language in the Device Settings dialog (Subtitles tab).

To change the language preference for a particular device:

1. Click the **Edit** button next to “Preferred subtitle language” .
2. Click the **Add** button to add more languages to the list.
3. Use the **Up** and **Down** buttons to change the language preference order.
5. Click **OK** to save your changes.

**Determining the Subtitle Support of your Device**

Before modifying the subtitle settings for your device using the Device Settings dialog, you will need to read the your device’s manual or product web site to learn what kind of subtitle support that your device has. Also, try searching for your device model on the internet since there may be owner forums that can help you. Finally, you may just try to stream the movie with your subtitles to confirm that your new settings are working as expected.

Support for displaying subtitles on a device can be different depending on how you play the video. For example, a device may or may not display subtitles when:

- playing the video by SMB direct access or by USB (i.e. not by UPnP or DLNA!)
- playing the video by streaming it using DLNA/UPnP (like Mezzmo server does)

Example: Western Digital TV Live Hub (WD TV Live Hub) media players display VobSub subtitles (two files: .IDX and .SUB) when playing a video by SMB or USB, but do not when playing the video via DLNA/UPnP.

**Before adjusting the subtitle settings for a particular device in Mezzmo, you need to answer the following questions:**

**1. Does the device support external and/or embedded subtitles?**

Modify the streaming subtitle rules by changing the following checkboxes:

- Stream external subtitles
- Stream embedded subtitles
- Burn subtitles

**Note:** These streaming subtitle rules are in the order that Mezzmo chooses to stream subtitles – i.e. stream external subtitles first, then if not possible to try embedding, and finally if none of these options are available, then transcode the video with subtitles burned in.

**2. What video containers support embedded subtitle formats?**

1. Click the Edit button next to “Supported video containers”,
2. Choose the Embedded subtitle tab.
3. Add or remove the video containers from the list.

![using_subtitles15](https://github.com/user-attachments/assets/cb8c8a76-56f9-49a6-822f-c81bfeae93f0)

**Note:** The most popular video containers are Matroska, MPEG, AVI or OGG. Others listed in the dialog like “Raw mpeg” or “Vcd” may not support embedded subtitles at all.

**3. What video containers support external subtitle formats?**

1. Choose the External subtitle tab.
2. Add or remove the video containers on the list.
3. Click OK to save your changes.

![using_subtitles16](https://github.com/user-attachments/assets/1f30b9bc-6744-42a4-9c85-272cd975f7e6)

**Important:** This is a negative list – i.e. the device does not display the external subtitles with certain video containers. For example, WD TV Live media players do not display external subtitles with Matroska (MKV) files and expect subtitles to be embedded in this video file. All the video formats not listed here are known to work with the external files.

**Tip:** The AVI/DivX video container is supported by many devices and typically can have embedded subtitles using the image based format called XSub. XSub is not yet read or transcoded by the current version of Mezzmo, but AVI/DivX files containing Xsub subtitles will be streamed natively by Mezzmo to your devices. 

**4. What embedded subtitle formats are supported by the device?**

1. Click the Edit button next to “Supported subtitle formats”.
2. Choose the Embedded subtitles tab.
3. Add or remove the formats on the list.


![using_subtitles17](https://github.com/user-attachments/assets/526a2728-2be8-43f9-ae46-9c099604241b)

The formats marked by “FFmpeg” are identifiers used for embedded subtitle tracks already detected in the video. All others are the names for the subtitle formats used by Mezzmo. When adding new subtitle tracks to a video container, expect some duplications - for example FFmpeg:subrip” and “SubRip” are the same subtitle format.

Adding formats marked by “FFmpeg” also tells Mezzmo to copy the already embedded subtitles into the new video format when transcoding is required. Note that not all combinations are actually supported - for example, AVI container will not accept embedded SubRip (SRT) subtitles and these subtitles will be ignored.

**5. What external subtitle formats are supported by the device?**

1. Choose the External subtitles tab.
2. Add or remove the formats on the list.

![using_subtitles18](https://github.com/user-attachments/assets/bc440a6b-3643-4c4f-b930-ebc5eef56476)

 Some devices are not able to display external subtitles when playing 3D video. When the Allow with 3D Video checkbox is unchecked, Mezzmo will force subtitles to be burnt into the 3D video.

Most devices support displaying SubRip (SRT) external subtitles. Mezzmo will automatically convert non-supported subtitles to SRT so your device can display subtitles.

There may be duplication for subtitle formats that are similar - for example, SubViewer, SubStation Alpha or TMPlayer. It is up to the device to recognize them properly.

**6. What encoding is supported by the device?**

1. Choose the Encoding tab.
2. Add or remove Code Page identifiers on the list.
3. Check BOM for Unicode files checkbox if BOM is supported by device.
4. Click OK to save your changes.

![using_subtitles19](https://github.com/user-attachments/assets/50207ccb-2df8-48e1-9669-02a9bf02485d)

Most devices support text based subtitles with Unicode (UTF-8) encoding. Also, most devices will also tolerate these files with BOM or without BOM. Proper interpretation of the subtitle encoding may be selected on your device using it’s remote control.

Encoding is not important for English language subtitles as the characters are always represented in the same way regardless of the Code Page. 

**Extracting Embedded Subtitles**

Mezzmo allows you to extract embedded subtitles from the original video file and use them as external files. This is useful particularly for devices where embedded subtitles are not supported but external subtitles are supported or burning is the only option for displaying subtitles.

Extraction of the subtitles from video files can be executed manually, one by one - or you can let Mezzmo automatically extract embedded subtitles into the subtitle cache so all are ready to use to stream as external or used for burning. 

![using_subtitles20](https://github.com/user-attachments/assets/87504ed4-27dc-4ea6-b97b-20b15ef44946)

**Advanced Extraction Features**

Mezzmo includes several third party software tools to extract embedded subtitles.

You can adjust the software tools used by Mezzmo to your needs.

**Important:** Adjusting the tools requires advanced technical knowledge and is only recommended for users with expert knowledge of these tools and video subtitles.

To modify the tools used to extract embedded subtitles: 

To modify the tools used to extract embedded subtitles:

1. Go to the Options dialog (Subtitles → Advanced tab).
2. Click the Edit Application List button.
3. The Mezzmo configuration file (called MezzmoMediaServer.INI) will be open in Notepad for editing.
4. Locate the sections marked by [SubsExtract-XX] tags. Inspect and modify the rules as required.
5. Save the text file to accept and reload tools used by Mezzmo to extract embedded subtitles.

Testing your changes:

1. Right-click on a video and click Properties to display the Properties dialog.
2. Go to the Subtitles tab.
3. Select an embedded subtitle track form the list.
4. Click the Extract Subtitles button and wait until it has completed.
5. Any new extracted subtitle files will be loaded automatically by the Subtitle Settings dialog for your your verification.
6. Adjust the language, code page and font if required.
7. Click OK to add new external subtitle to your Mezzmo library.

Example Extraction Rules: 

![using_subtitles21](https://github.com/user-attachments/assets/332b794c-0398-4d9b-89b5-0bb2be50f362)

where:

- [SubsExtract-idx] - section for the rule, where “idx” is an ordinary number in order
- Name - name of the rule
- Path - full path to the executable file (extraction tool)
- Argm - arguments for the extraction tool
- Rule - list of the identifiers of video or subtitles formats, where the rule should be applied

Note:

- Video Container IDs as reported by FFmpeg, separated by commas. Example: matroska,mpeg,mpegts,avi,mov,mp4,m4a,3gp,3g2,mj2
- Subtitle Format IDs as reported by FFmpeg/Mezzmo, separated by commas. Example: subrip,sami,ass,ssa,microdvd,subviewer,mov_text,dvd_subtitle
- Video File Name Extension IDs separated by dots. Example: .ogg.ogm.ogv.avi.mpg.divx.mkv

Rules are processed in the order from first to the last until they match the video format identifier. The tool’s command line is executed with the substituted arguments. Output files are saved into default folder for subtitles - typically in the Videos folder under the Windows Documents folder: 

C:\Users\{USER}\Videos\Subtitles

Command line arguments are substituted by Mezzmo with the keywords as following: 

- <SrcFile> - Full path to the video file for processing.
- <Index> - Natural Index of subtitles on Video Properties list.
- <TrackNr> - Absolute Track Index as reported by FFMpeg Info
- <TrackIdx> - Relative Index as FFMpeg order for subtitles class
- <OutPath> - Destination folder (as recommended by Mezzmo).
- <OutName> - Output file name (as recommended by Mezzmo)
- <LangID> - Language identifier, eg: “.pl”
- <OutExt> - Output file extension (as recommended by Mezzmo) eg: “.srt”
- <Codec> - Detected subtitles codec (as reported by FFmpeg or Mezzmo)

**Extracting subtitles from a DVD rip**

These instruction are for extracting DVD subtitles from a DVD rip - which is typically organized by the following file structure:

![using_subtitles22](https://github.com/user-attachments/assets/7f17d60f-5bee-459c-8279-293380b6049a)


Make sure you have identified the files as above. Use media player, like VLC to verify that first part is actually the movie and is having embedded DVD subtitles.

![using_subtitles23](https://github.com/user-attachments/assets/51056472-e773-4801-9047-dd57ba50b08c)

**Tip:** External VobSub subtitles are generally not supported by DLNA media devices. So there is no other choice but to burn them by full video transcoding.

**Using Mezzmo's diagnostic tools to troubleshoot subtitle issues**

Mezzmo lets you check onscreen how Mezzmo is going to deliver subtitles for your device - even before playing the video:

1. Go to the Options dialog (Logging page).
2. Select the **Add diagnostic text to titles for troubleshooting** checkbox.
3. Click OK to save your changes.
4. Restart your Mezzmo server and browse your videos on your device to see extended information about your videos when listed.

**Determining whether your device supports certain video/audio formats and containers**

1. Go to the Media Devices dialog and edit your device.
2. On the Device Settings dialog, go to the Transcoding tab.
3. Turn off the Transcode incompatible media files checkbox.
4. Click OK to save your changes.
5. Stream your video to your device.

Adjust the delivery rules for subtitles as described in the **Device Profile and Device Settings section** and then connect to your Mezzmo server using your device and browse your Mezzmo library's videos. 

![using_subtitles24](https://github.com/user-attachments/assets/5f058c1d-6134-4aa4-a04b-23bf84637127)

Mezzmo will add a special suffix to the video title with the following keys:

VideoFormatID+ SubtitlesID= OutputID)

where: 

![using_subtitles25](https://github.com/user-attachments/assets/3ffdf07c-2314-4fa9-a6df-91ddda1861e1)

**Examples:**

- “my video (avi+sx123srt=orig)” - streaming original AVI file with external subtitles converted to SubRip (srt)
- “our video (mpg+sb345=trns)” - streaming transcoded video with subtitles burned in

**Restoring your original settings**

- Turn on the Transcode incompatible media files checkbox in the Device Settings dialog (Transcoding tab).
- Turn off the Add diagnostic text to titles for troubleshooting checkbox in the Options dialog (Logging page).
- Restart your Mezzmo server.

**Troubleshooting Common Subtitle Issues**

**Issue: Subtitle file was not detected by Mezzmo**

Possible reasons your subtitles were not picked up by Mezzmo:

- Verify the subtitle file is following “video paired” naming strategy.
- Try to add the subtitle file manually. Mezzmo may report some errors that will help you understand the problem.
- Click the Update Subtitle button on Properties dialog (Subtitles tab) to refresh the subtitles list for the video.
- Run Maintain Library to to refresh your Mezzmo library.

**Issue: External subtitles are not displayed by my device**

Possible reasons external subtitles are not displayed:

- Make sure the subtitles are listed in Mezzmo. Use the Properties dialog (Subtitles tab) for the video.
- Make sure subtitles are properly displayed by Subtitles Settings dialog.
- Try popular software tools like VLC Player to play the video with your subtitles to check they are displaying.
- Verify your device’s onscreen settings when playing the video. Often subtitles are not displayed by default and you must choose the subtitle track on - your device using your device’s remote control.
- Verify your device’s settings for encoding (code page). Subtitles may be rejected if the code page does not match the device settings.
- Use the diagnostic tools in the Options dialog (Logging page) to check what subtitles Mezzmo is delivering to your device.
- Verify the settings in the Device Settings dialog (Subtitles tab) against device’s manual and other knowledge sources.
- Check the Mezzmo forum (http://forum.conceiva.com/) for other device owners with the same problem. It is possible that someone was having a similar problem and there is an easy fix for it.

**Issue: Embedded subtitles are not displayed by my media device**

Embedded subtitles must be supported and recognized by your device. Mezzmo is often just streaming the original video to your device. Note that devices often support a limited number of video and embedded subtitle formats.

- Make sure the subtitles are listed in Mezzmo. Use the Properties dialog (Subtitles tab) for the video.
- Verify your device’s onscreen settings when playing the video. Often subtitles are not displayed by default and you must choose the subtitle track on your device using your device’s remote control.
- Try popular software tools like VLC Player to play the video with your subtitles.
- Verify your device is actually supporting embedded subtitles in the video container.
- Make sure **Stream embedded subtitles** checkbox is checked. Go to the Options dialog (Subtitles page). Go to the Device Settings dialog (Subtitles tab).
- Turn off transcoding and try to play the movie with embedded already subtitles. It is possible that Mezzmo is transcoding the video file to a format that does not permit embedded subtitles (in this case, you should burn your subtitles).

**Tip:** Video hard disk recorders (DVRs/PVRs) may create video files with embedded subtitles using formats such as EIA-608, DVB Teletext, WebVTT. These embedded subtitle formats are often not supported by devices.

**Issue: I have changed my subtitles settings but TV is not displaying the modifications**

It is possible that the video file was already transcoded and the cached file is still used for streaming by Mezzmo DLNA Server.

To delete transcoded video file:

1. Right-click on the video file and click Properties.
2. On the Properties dialog, go to the Transcoding tab.
3. Select transcoded file(s) on the list.
4. Click Delete button.

![using_subtitles26](https://github.com/user-attachments/assets/fce401c2-712b-428a-9b1a-56076e964153)

 **Tip:** To remove all transcoded files for all your media files:

1. Go to the Transcoding Settings dialog.
2. Click the Delete Transcoded Files button.
3. Restart your Mezzmo DLNA Server.

**Issue: How to quickly add new subtitles for a video into your Mezzmo library?**

1. Copy new subtitles to the folder with the video file.
2. Rename the file to “pair” the file with video file.
3. In Mezzmo, right-click on the video and click Properties to display the Properties dialog.
4. Go to the Subtitles tab and click the Update Subtitles button.

**Tip:** The Update Subtitles button will preserve the settings for all your existing subtitles. New subtitle tracks will be added and subtitles that no longer exist will be removed. Make sure all removable drives are connected when using Update Subtitles.

**Tip:** Press [Ctrl] key on your keyboard and click the **Reload Subtitles** button to reload all subtitles for the video with their original settings.

**Issue: Mezzmo is reporting “Out of order” error**

Using a text editor like Notepad, open the subtitle text file. Scroll down the file to the line reported by Mezzmo in the error message, where L:9, C:10 “string” is number of the line (9), number of character in the line (10) and “string” display the text line in question. Edit the presentation time or move the line to the proper location, so that the items are ordered properly. Save the text file and verify the subtitle file again using the Add Subtitle button. 

Using a text editor like Notepad, open the subtitle text file. Scroll down the file to the line reported by Mezzmo in the error message, where L:9, C:10 “string” is number of the line (9), number of character in the line (10) and “string” display the text line in question. Edit the presentation time or move the line to the proper location, so that the items are ordered properly. Save the text file and verify the subtitle file again using the Add Subtitle button.

Typically, subtitle files are rejected when the time for the item has already passed when processing them one by one. For example: 

![using_subtitles27](https://github.com/user-attachments/assets/602ef773-77e5-4a84-9069-2c2cb73a7eca)


<br>
<br>
<br>

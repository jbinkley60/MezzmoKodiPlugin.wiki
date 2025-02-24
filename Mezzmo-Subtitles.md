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






<br>
<br>
<br>

<div align="center">
  <img src="assets/loaderly.png" width="80" height="80" alt="Loaderly">
  <h1>Loaderly</h1>
  <p>Your video. Your audio. Your way.</p>
  <p><a href="https://loaderly.app/">Website</a> · <a href="https://loaderly.app/docs/">Documentation</a> · <a href="https://github.com/voidksa/Loaderly/releases/latest">What's new</a> · <a href="README.ar.md">العربية</a></p>
</div>

Record your screen, browse and download media, edit video and audio, add captions, and make visualizers. Loaderly brings these tools into one desktop workspace for Windows, macOS, and Linux, with English, Arabic, Spanish, and Brazilian Portuguese interfaces.

## Download

| Platform | Get Loaderly |
| --- | --- |
| Windows 11 | [Microsoft Store](https://apps.microsoft.com/detail/9N1R1H10HXR7) |
| Mac with Apple silicon | [Apple silicon DMG](https://loaderly.app/download?platform=macArm) |
| Mac with Intel | [Intel DMG](https://loaderly.app/download?platform=macIntel) |
| Ubuntu / Debian, 64-bit | [DEB installer](https://loaderly.app/download?platform=linuxDeb) |
| Compatible Linux desktops, 64-bit | [AppImage](https://loaderly.app/download?platform=linuxImage) |

Windows 11 is recommended for the best experience. Loaderly may run on Windows 10, but correct operation of every feature is not guaranteed.

Windows installation and updates are managed by Microsoft Store. The Mac and Linux packages for 2.6.0 have been refreshed to receive future in-app updates. If Loaderly shows the update notice, download the current package and install it once over your existing copy, even if you already downloaded 2.6.0. Keep your recordings and settings folders.

Mac requires macOS 13.3 or later. Quit Loaderly, open the DMG, and replace the app in Applications. Mac builds are not Apple Developer ID signed or notarized. See the [installation guide](https://loaderly.app/docs/installation/) for additional requirements.

## New in 3.0.2

Show clean, unmarked guide steps and see when a new Windows release reaches Microsoft Store.

- **Show a step without a marker**: Hide the marker and clear the caption for an image-only step. Custom captions stay.
- **Windows update notices**: See the release listed by Microsoft Store. Download in Loaderly when it is offered to your device.
- **Lighter background checks**: Checks the Store listing every five minutes with a window visible, or hourly when minimized or hidden.

[Full release notes](https://loaderly.app/updates/3.0.2/)

## New in 3.0.1

Export guide steps as PNG images, compare field corners and read messages in a larger window.

- **Export steps as PNG images**: Save one step as an image, or save selected steps or the whole guide to a folder.
- **A clearer guide editor**: Step, marker, size and export controls stay in two rows on narrower windows.
- **See the field shape before choosing**: Compare square, rounded and pill shapes inline. The radius slider appears only for rounded corners.
- **More room to read messages**: Messages opens at the same size as My messages, with theme-aware selection and small-screen sizing.

**macOS**: Fixed an issue that could prevent step capture from starting after selecting a window.

https://loaderly.app/updates/3.0.1/

## New in 3.0.0

- Turn a website or app workflow into a free walkthrough. Edit descriptions, markers and zoom, then export a standalone interactive HTML file or an animated GIF.
- Try the walkthrough in the step editor before sharing. Automatic click capture and field suggestions depend on the operating system and permissions; manual steps are available.
- Review requests to view your shared library and revoke access in Settings.

## New in 2.9.0

- **Get files in Telegram.** Send a video or audio link to your own bot. Loaderly downloads it on your computer and sends the file back in the same chat, without a separate server. Invite guests, revoke access, and manage individual requests. Episode and quality selection is available on supported sites.
- **Record two displays in one take.** Show them side by side or switch to either display in the editor without recording again. Trigger a zoom while recording and refine its timing afterward.
- **Edit directly on the waveform.** Select a passage to listen, loop or delete it. Use two timers to freeze and compare moments in your video.
- **Keep a TikTok photo album as photos or video.** Save the available images in order or create an MP4 with the original audio when available.

[Full release notes](https://loaderly.app/updates/2.9.0/) · [Set up your Telegram bot](https://loaderly.app/docs/telegram-bot/)

## New in 2.8.1

Downloads retry automatically after temporary failures. For supported direct downloads, Loaderly keeps verified parts instead of fetching them again. In **What’s new**, the 2.8.0 changes are still available in a separate, expandable section.

[2.8.1 release notes](https://loaderly.app/updates/2.8.1/)

## New in 2.8.0

- **Watch your library on another screen.** Share a finished episode, selected files, or your library with a phone, tablet, or TV. To [watch away from home](https://loaderly.app/docs/watch-away/), connect both devices to the same private Tailscale network and leave Loaderly running on your computer.
- **Download supported direct links over multiple connections.** Loaderly adjusts the number of connections to the server and can share the slowest remaining part between connections near the end.
- **Spot filler and recap episodes** on supported sites. **Automatic zoom** follows clicks in recordings, and a playback fix prevents affected exports from freezing on the first frame.

[2.8.0 release notes](https://loaderly.app/updates/2.8.0/)

## New in 2.7.0

- Lighter on memory. Settings, Updates and the other windows now share the main window's memory and open faster. Parts you use only sometimes load the first time you need them.
- Background tabs go to sleep. A browser tab you have not opened for 15 minutes is released to free memory and loads again when you return to it. Tabs playing sound are kept. You can turn this off in Browser settings.
- Downloads start sooner. A download begins sooner after you add it, and many downloads at once no longer slow the interface.
- Text size reaches every text. The text size setting now applies to the editor, the small windows, the tray panel and the browser panels as well.
- A newer browser engine. The built-in browser now runs on a newer version of Chromium.
- A tidier editor. The editor's tools, menus and side panels were aligned in both themes and in Arabic, and the Tools button always opens the list of tools.
- Calmer, consistent motion. Menus, tabs and selections now move with the same short motion across the app.
- Speed up to 20×. A part of a clip can now be sped up to 20 times (the limit was 8). Above 16×, the preview plays at 16× and the export uses the exact speed.
- A second home for your library and settings. Your library, settings and drafts are now also kept in a dedicated local store on this device, so they can be brought back if the app's own storage is lost.

## New in 2.6.4

- Open links in conversations. Help links in replies are now clickable in My messages and open in your browser.
- Manage closed conversations together. Select several closed conversations, use the context menu and confirm removal in a dialog that follows your app theme. Removing a conversation from your account keeps the support team’s copy.
- A clearer recording workspace. The recording preview and saved recordings have their own space. Expanding side settings keeps recordings within reach.
- Consistent download locations. Download settings and saved locations share a clearer layout. Browser audio downloads follow the selected audio location and temporarily use the default folder when a removable drive is unavailable.
- Clearer media details. YouTube descriptions display more clearly in the browser, and the library shows where each file is actually saved.
- More helpful replies from Loodi. Loodi uses the conversation, available device information and Loaderly guides to answer support questions in the language you write.
- Clearer cursor names. The cursor picker uses the Cursorflow name consistently while preserving the original artwork.

## New in 2.6.3

- Faster supported direct downloads. Direct files can download through several connections when the source supports it. Your speed limit is respected, and incompatible sources use the regular download method.
- Your messages, within reach. Open My messages from the top bar and keep using Loaderly while the conversation is open. Talk to the team and Refresh sit together above your requests.
- A steadier conversation. New replies arrive without rebuilding the conversation or interrupting your draft. Message fields have one clear focus outline and follow your theme.
- Clearer download settings. Download settings are easier to find. Download settings and several editing dialogs now open in separate windows with the app theme and platform controls.
- Check updates from Settings. The update check in Settings now has access to the same update service used by the main menu.

## New in 2.6.2

- A clear saved rating. After sending, your rating and any suggestion stay read-only for this release. Empty suggestion fields are hidden, and the stars no longer show unwanted circles.
- An organized account menu. Your identity and account actions have clearer spacing and alignment in every supported language.
- Conversations in your account. Contact the Loaderly team and follow replies in My requests, in the app or on the website with the same account. Keep one active request at a time and share images or videos by Gofile or Catbox link.
- Clearer team messages. Messages from Loaderly can include formatted text and a button with a clear label in your language.
- A support window that fits your workspace. My requests follows your theme, corner style and the glass effects supported by your system. Menus, buttons and text alignment are consistent across all supported languages.
- Recording settings with more room. Audio sources, camera settings and shortcuts have clearer spacing in the recording sidebar, including right-to-left layouts.
- Keep the browser sidebar visible. Corrects a layout issue that could cover the media sidebar on some Windows systems. The correction applies to all supported interface languages.

## New in 2.6.1

- Send your rating with confidence. The send button stays visible. If you need to sign in or sending is temporarily unavailable, Loaderly explains the next step and keeps your draft for another try.
- Contact us without leaving Loaderly. Open Contact & feedback from your account or the menu. Send help requests, problems and ideas using your signed-in email, and get a request reference when your message is accepted. Rating is also one click away in your account.
- Check for updates from Settings. Check your installed version, look for a new release and follow its download or Microsoft Store status without leaving Settings.

## New in 2.6.0

- A redesigned workspace for Media, recording, editing, and My designs, with settings search and a collapsible sidebar.
- A built-in browser with tabs, bookmarks, page privacy tools, and detected-media downloads. Preview quality options and choose items from long playlists.
- A new default Loaderly cursor and an expanded pack catalog. Preview all cursor states and motion, with softer tilt settling, continuous motion blur, animated waiting indicators, and click effects that finish during a long press.
- A resizable timeline, direct preview positioning, flexible zoom endings, 24 new backgrounds, and individual silence-cut review.
- On-device transcription, translation, and dubbing in 23 languages. Reuse reviewed captions and adjust each speaker's voice and timing.
- My designs stores themes, visualizers, microphone filters, sound presets, and editing layouts locally. Share an exported file without an account. The online Community catalog has retired.
- A new recording studio and floating controls across Windows, macOS, and Linux. Capture and audio options depend on the operating system and devices.

Read the [2.6.0 release notes](https://github.com/voidksa/Loaderly/releases/tag/v2.6.0).

## Browser privacy

[Loaderly Web Privacy](https://loaderly.app/browser-privacy/) also lets you blur or hide selected webpage elements in your browser before recording. It follows elements as you scroll, works with any screen recorder, and does not require pairing or an account.

## Get started

- [Your first clip](https://loaderly.app/docs/getting-started/)
- [Download links](https://loaderly.app/docs/downloads/)
- [Edit video and audio](https://loaderly.app/docs/editor/)

## Support

Visit [Troubleshooting](https://loaderly.app/docs/troubleshooting/) or use the [contact page](https://loaderly.app/contact/). News and previews: [@Loaderly on X](https://x.com/Loaderly).

## About this repository

This repository provides product information and downloadable releases. New Loaderly application source is developed privately and is not distributed here. Previously published material retains its original license, and third-party components retain their own notices and licenses. See [LICENSING.md](LICENSING.md).

# RRaw Viewer privacy

RRaw Viewer is made by Tungl Media (Iceland). Last updated 8 December 2026.

**We collect nothing.** RRaw Viewer has no accounts, no analytics, no tracking and no ads. Nothing you do in the app is sent to Tungl Media. Tungl Media has no server and can't see your photos.

**Your photos stay where they are.** RRaw Viewer reads the photos and videos in the folders, drives and memory cards you open, on your Mac. It never uploads them. The location stored in a photo is only shown to you; **Open in Maps** hands it to Apple's Maps app, and only when you click it.

**What RRaw Viewer keeps on your Mac.**

- Small previews and photo details, so folders open fast: `~/Library/Caches/RRaw Viewer/`. You can delete this folder; it is made again.
- Your collections: `~/Library/Application Support/RRaw Viewer/`.
- Your settings, including camera-profile references and matches: the app's preferences (`is.tunglmedia.rrawviewer`).
- A log of every move, copy, rename and delete, so a file can always be traced: `~/Library/Logs/RRaw Viewer/file-operations.log`. It holds file names and folder paths, stays on your Mac, is never sent anywhere, and starts over at 5 MB (one older copy is kept). **File ▸ Open File Log** shows it.
- Colour tags and star ratings are written where other apps can read them: Finder tags on the file, and `.xmp` files beside your photos.
- Camera profiles and LUTs you save go where Lightroom, Capture One and DaVinci Resolve look for them, and a Capture One profile is also refreshed inside that photo's Capture One session folder.

**Updates.** A few seconds after RRaw Viewer opens, and every six hours while it's open, it asks RRaw Viewer's own download page on GitHub whether there's a newer version. The request says only that it's RRaw Viewer; nothing about you, your Mac or your photos is sent. GitHub sees it like any web visit (GitHub's privacy statement: https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). An update is only installed when you click **Update Now**, it is downloaded from that same page, and only if it carries Tungl Media's signature.

**That is the only time RRaw Viewer goes online.** Links in the app (Adobe's DNG Converter download page, LibRaw's source code) open in your browser, and only when you click them.

**What macOS may ask you.**

- **Folders and drives.** The first time you open Desktop, Documents, Downloads, a removable drive or a network drive, macOS asks if RRaw Viewer may read it. RRaw Viewer needs this to show your photos.
- **Cameras.** **Import from Camera** reads photos from a camera or phone connected by cable, through macOS. Nothing on the camera is changed or deleted.
- **Search.** Searching the whole Mac uses Spotlight, on your Mac.

RRaw Viewer does not use your camera, microphone, contacts, calendar, location or Photos library.

**Other apps.** If you have them, RRaw Viewer can run Adobe DNG Converter (to make DNG files) and exiftool (to correct capture times), and open your photos in the app you pick with **Open With**. They run on your Mac with the files you chose; what they do is under their own terms.

**Questions:** tunglmedia@gmail.com

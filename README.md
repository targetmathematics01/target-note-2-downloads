# Target Note 2 downloads

A notebook and mathematics whiteboard for teaching, writing on PDFs and drawing diagrams. This repository hosts installers and the update feed. [View the source](https://github.com/targetmathematics01/target-note-2) · [မြန်မာဘာသာ လမ်းညွှန်](GUIDE-MM.md)

![Dark grid notebook with a selected cuboid and the drawing tools](preview.png)

## Download 2.1.15 · Android build 25 · Desktop build 23

**[Android APK](https://github.com/targetmathematics01/target-note-2-downloads/releases/download/v2.1.15/Target-Note-2.1.15-25-Android.apk)** · **[Mac DMG](https://github.com/targetmathematics01/target-note-2-downloads/releases/download/v2.1.15/Target-Note-2.1.15-23-arm64.dmg)** · **[Windows ZIP](https://github.com/targetmathematics01/target-note-2-downloads/releases/download/v2.1.15/Target-Note-2.1.15-23-Windows-x64.zip)** · [Optional Mac formula model](https://github.com/targetmathematics01/target-note-2-downloads/releases/download/v2.1.11/Target-Note-2.1.11-16-Mac-Formula-Optional.zip)

[Release notes](https://github.com/targetmathematics01/target-note-2-downloads/releases/tag/v2.1.15) · [SHA-256 checksums](SHA256SUMS-2.1.15.txt)

## Before updating

Install over the current app. The regular Android download is build 25. The separately listed 2.1.11 recovery APK, build 26, is for emergency rollback only. A subsequent regular Android release must be build 27 or newer.

**Auto Backup is enabled by default.** Desktop copies go to Documents/Target Note Backups. Android 10 and newer use Downloads/Target Note Backups. These files may be accessible outside the app, including all hidden answers. Anyone with folder access can read them. To stop new snapshots use Teaching Studio → Storage & backup. On Android 7–9 use Back up to folder manually.

See the [Burmese guide](GUIDE-MM.md) for offline English and Myanmar OCR, handwriting search, graph editing, conflict review, folder recovery, storage and crash reports. Android background synchronization depends on OS scheduling and the linked provider.

## Install the classroom preview

Use [GitHub Releases](https://github.com/targetmathematics01/target-note-2-downloads/releases) to get the files for your device. Use the named assets in a release. GitHub's automatic source archives contain only this download page and its documents.

| Device | Package | How to start |
| --- | --- | --- |
| Android 7 or newer | Android.apk | Open the signed APK on the tablet. To upgrade, install over the existing copy and keep your notebooks. |
| Apple silicon Mac, macOS 13+ | arm64.dmg | Open the disk image and copy Target Note 2 to Applications. The preview is ad hoc signed and has not been notarized by Apple. macOS may block it. |
| Windows 10 or 11, 64-bit Intel/AMD | Windows-x64.zip | Choose Extract All. Keep the folder together and open target_note_app.exe. The preview is unsigned. Some OCR libraries require the Microsoft Visual C++ x64 runtime. |

Back up important notebooks before upgrading. Test your pen and cloud folder before teaching live. The Windows build was checked through CrossOver on macOS. Native Windows hardware testing is pending.

## Optional Mac formula reader

The standard Mac app includes offline math, Myanmar and English OCR. The additional GLM-OCR model can provide a second reading of handwritten formulas in mixed content. To enable it, unzip the optional Mac Formula package. In Finder, choose Go → Go to Folder and open `~/Library/Application Support/`. Create a folder named `Target Note 2` there if needed. Move the extracted `HandwrittenFormula` folder inside it. The model file should be at `~/Library/Application Support/Target Note 2/HandwrittenFormula/model.safetensors`. Restart the app. The model is optional and can be removed separately.

## Updates and privacy

Open File & settings → Check for updates. The app checks at launch by default. Choose Update to review the new version, or Later to dismiss the notice. To switch to manual checks, turn off Check at launch and choose Save & check. Updates are downloaded only when requested. On older builds paste the following URL into the feed field and choose Save & check.

```
https://raw.githubusercontent.com/targetmathematics01/target-note-2-downloads/main/update.json
```

Backup folders may also be synced by a drive client on your device. If you turn on Auto Sync, your chosen storage provider handles transfers. Gemini OCR sends the selected content to Google when used. The optional desktop OCR bridge uses unencrypted HTTP and should be used only on a trusted private network.

## Use and licensing

The [proprietary app license](LICENSE) permits free use of official builds, including classroom use. Please share links to this repository. The original app cannot be rebranded or redistributed without written permission. [Component notices](THIRD_PARTY_NOTICES.md) and [OCR model conditions](MODEL-TERMS.md) apply separately. Review the [Surya license](licenses/Surya-LICENSE.txt) including sections 4–8 and Attachment A before using or distributing its models or outputs. Check OCR and calculations before relying on the result.

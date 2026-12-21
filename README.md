<p align="center">
  <img src="assets/icon.png" width="128" alt="WhatsApp Cleaner">
</p>

<h1 align="center">WhatsApp Cleaner</h1>

<p align="center">
  Clean WhatsApp and WhatsApp Business storage, save statuses, search media, maintain storage, and tidy duplicate contacts — right from your phone.
</p>

<p align="center">
  <a href="https://github.com/draxen555/whatsapp-cleaner/releases/latest"><img src="https://img.shields.io/github/v/release/draxen555/whatsapp-cleaner?label=release&color=128C7E" alt="Release"></a>
  <a href="https://github.com/draxen555/whatsapp-cleaner/releases"><img src="https://img.shields.io/github/downloads/draxen555/whatsapp-cleaner/total?label=downloads&color=25D366" alt="Downloads"></a>
  <a href="https://github.com/draxen555/whatsapp-cleaner/stargazers"><img src="https://img.shields.io/github/stars/draxen555/whatsapp-cleaner?color=128C7E" alt="Stars"></a>
  <img src="https://img.shields.io/badge/Android-8%2B-128C7E" alt="Android 8+">
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-proprietary-555555" alt="License"></a>
</p>

---

## Download

Get the APK from the [Releases](https://github.com/draxen555/whatsapp-cleaner/releases/latest) page and pick the one for your device:

| APK | For |
| --- | --- |
| `arm64-v8a` | Almost all modern Android phones (recommended) |
| `armeabi-v7a` | Older 32-bit phones on Android 8+ |
| `x86_64` | Emulators / 64-bit Intel devices |
| `x86` | Emulators / 32-bit Intel devices |
| `universal` | All devices, largest file size |

Verify your download with the `SHA256SUMS.txt` file in the same release.


## Screenshots

<p align="center">
  <img src="assets/screenshots/home.jpg" width="220" alt="Home">
  <img src="assets/screenshots/cleaner.jpg" width="220" alt="Cleaner">
  <img src="assets/screenshots/auto-clean.jpg" width="220" alt="Auto-clean">
  <img src="assets/screenshots/history.jpg" width="220" alt="History">
</p>

## Features

- **Clean media** per detected WhatsApp, WhatsApp Business, and clone/profile: photos, videos, video notes, audio, voice notes, documents, GIFs, stickers, statuses, and AI media, with age filters that also apply in file lists and separate protection for sent and received files.
- **Separate manual folders**: Databases, `.Shared`, `.StickerThumbs`, `.Thumbs`, `.trash`, and Backups each have their own category. They start unchecked, sensitive folders ask first, and none of them are cleaned automatically.
- **Cleaning presets**: Safe, Balanced, and Aggressive.
- **Auto-clean** on a schedule or when size passes a threshold, with notifications, a widget, and a Quick Settings tile.
- **Status Saver**: save WhatsApp and Business status photos/videos, filter and sort, bulk save, periodic auto-save, share, and delete expired statuses.
- **Chat Without Saving**: open a WhatsApp/Business chat without saving the contact, with an opening message, templates, copy/share `wa.me` links, and recent numbers.
- **Search All Media**: search by name, category, or app, with type and age filters, preview, audio playback, and bulk save/share/delete.
- **Care and Storage**: Media, Database, Backup, root-folder, and other folder sizes per WhatsApp; delete empty folders, expired statuses, old backups while keeping the newest, and unknown-extension files older than 30 days.
- **Clean Contacts**: detect WhatsApp/Business contacts and phone/Google contacts, WA-only and phone-only categories, duplicate numbers/names, no-number and number-only contacts, with a `.vcf` backup before deleting.
- **Tools**: large files, duplicate files, similar photos grouped for review, and old files.
- **Cleaning history** with a chart.
- **Info**: version, language, donations, official repository, Discord community, Terms of Service, and privacy.

## How to use

1. Install the APK and open the app.
2. Grant storage access so WhatsApp folders can be read. Android 8–10 uses the classic storage permission; Android 11+ uses all-files access. Contacts permission is only requested when opening Clean Contacts.
3. Pick the WhatsApp to clean, review categories and sizes, then tap Clean.
4. For Status Saver, view the status in WhatsApp first so its file can be read, then save it from this app.

> Deleted files cannot be recovered by this app. Review your selection before deleting and back up anything important.

## Permissions

| Permission | Reason |
| --- | --- |
| Storage access | Read and delete media in WhatsApp/Business folders |
| Contacts (optional) | Detect and delete duplicate/empty contacts in Clean Contacts |
| Notifications | Auto-clean results and status auto-save |
| Query packages | Detect installed WhatsApp, Business, and clones |

## Privacy

WhatsApp Cleaner processes data directly on your device. The app does not send your files, contacts, statuses, or media lists to any server. Read more in [PRIVACY.md](PRIVACY.md).

## Community

Questions, ideas, or bug reports: join the Projects Lounge Discord at <https://dc.draxen.biz.id>.

## Support

WhatsApp Cleaner is free. If it helps you, star this repository and consider supporting it:

<p>
  <a href="https://tako.id/draxen"><img src="assets/tako.png" width="48" alt="Tako"></a>
  &nbsp;
  <a href="https://ko-fi.com/draxen5555"><img src="assets/ko-fi.png" width="48" alt="Ko-fi"></a>
</p>

- Tako: <https://tako.id/draxen>
- Ko-fi: <https://ko-fi.com/draxen5555>

Donations are voluntary and do not purchase features or any rights to the app.

## Terms of Service

By using WhatsApp Cleaner, you agree to the [Terms of Service](TERMS.md). In short: you are responsible for the files you delete, the app is provided "as is" without warranties, and this app is not affiliated with WhatsApp LLC or Meta Platforms, Inc.

## FAQ

**Why don't statuses show up?**
A status can only be read after you view it in WhatsApp. Open WhatsApp, view the status, then come back and refresh Status Saver.

**Which APK should I download?**
Almost all modern phones use `arm64-v8a`. If unsure, download `universal`.

**Is the chat database deleted too?**
Only if you choose it yourself. Databases is a separate manual category at the top of Cleaner, starts unchecked, asks for confirmation, and is never included in presets or automatic cleaning. Deleting it can remove chats or make WhatsApp restore them, so leave it unchecked unless you know what you are doing.

**Is this an official WhatsApp app?**
No. WhatsApp Cleaner is a third-party app and is not affiliated with, endorsed by, or sponsored by WhatsApp LLC or Meta Platforms, Inc.

**Why do WA-only contacts come back after deletion?**
Contacts stored only in WhatsApp may be synced back by WhatsApp. Delete them inside WhatsApp as well to make it permanent.


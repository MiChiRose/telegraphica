<div align="center">
  <img src="readme-assets/app-icon.png" alt="Telegraphica app icon" width="120" />
  <h1>Telegraphica</h1>
  <p><b>For the Intel Macs that still have plenty of life left in them.</b></p>
  <p>
    <img src="https://img.shields.io/badge/version-0.6.7.1-2784c5" alt="Version 0.6.7.1" />
    <img src="https://img.shields.io/badge/status-open%20beta-55a96b" alt="Open beta" />
    <img src="https://img.shields.io/badge/Mac%20OS%20X-10.8%E2%80%9310.13-silver" alt="OS X 10.8 through macOS 10.13" />
    <img src="https://img.shields.io/badge/appearance-Classic%20%2B%20Aqua-6a71c5" alt="Classic and Aqua" />
  </p>
  <p>
    <a href="https://github.com/MiChiRose/telegraphica/releases/latest"><b>Download Telegraphica</b></a>
    · <a href="https://t.me/macos_telegraphica">News on Telegram</a>
    · <a href="https://github.com/MiChiRose/telegraphica/issues">Report a problem</a>
  </p>
</div>

## A personal note

I started Telegraphica to help people keep using the Macs they love. Behind
it are many hours of development, testing, design work, and care for the small
details. Seeing that work copied, renamed, and presented as somebody else's
original development is disheartening. The hardest part is the time and
effort that disappear behind somebody else's name.

That is why source development for future releases, starting with **0.6.3**,
is maintained in a private repository. This public page remains the home for
Telegraphica's downloads and updates.

I am happy to share the source code free of charge with people who contact me
first. Please write to me to discuss access and the intended use; the source is
not being offered as a public download or under a new blanket license.

I am always open to a conversation and to working together. If you would
like to discuss development, source access or a collaboration, please
[email me](mailto:yura.menschikov@icloud.com) or reach out through the
[Telegram channel](https://t.me/macos_telegraphica).
Please respect authorship: copying the project, changing its name, and
claiming the work as your own crosses a line.

— **Yura Menschikov**, creator of Telegraphica

---

## An older Mac can still be a good place to talk

Telegraphica is an independent, unofficial Telegram client for
**OS X 10.8 Mountain Lion through macOS 10.13 High Sierra** on Intel Macs.
It brings everyday conversations to older hardware, with a choice of
**Classic** and **Aqua** appearance. It is not affiliated with Telegram.

- Private conversations, groups, channels, folders, and forum topics.
- Photos, voice messages, stickers, media browsing, and downloads.
- Replies, reactions, pinned messages, and scheduled sending.
- Local chat backgrounds, colors, textures, and your own images.
- Optional Workshop modules for a few extra things to explore.

Telegraphica is an **open beta**. Some features have limitations on older
systems, and there are still rough edges to improve.

## New in 0.6.7.1

- Fixed a Mountain Lion compatibility issue that could crash Telegraphica when loading chat avatars or opening photos.
- Prevented TDLib from printing chat details to the console and removed raw response data from JSON errors.

[Read the 0.6.7.1 release notes](https://github.com/MiChiRose/telegraphica/releases/tag/v0.6.7.1).

## New in 0.6.7

- Search settings by name, and return to the last forum topic you opened.
- Browse saved GIFs or search in a separate tab, with an attachment preview before sending. If a search stalls, retry the page without losing your place. Visible previews retry once automatically.
- Download the original photo or share the displayed message directly from the media viewer, including individual album items, subject to Telegram's content restrictions.
- Choose captions above or below photos, GIFs and albums on supported TDLib runtimes.
- Enable an optional local app lock with manual and idle locking. It hides the interface and suppresses message notifications while locked; it does not encrypt every application file.
- Fixed a crash after sending attachments, voice messages or polls. Late confirmations no longer move another conversation.
- Update checks now explain when signed release information has expired.

[Read the 0.6.7 release notes](https://github.com/MiChiRose/telegraphica/releases/tag/v0.6.7).

## New in 0.6.6.3

- Aqua shows a banner when a new version is available, with a shortcut to update settings.
- Failed outgoing messages show retry and delete actions in the conversation.
- GIFs start more reliably, downloads do less work on the main thread, and older history preserves your place while loading.

[Read the 0.6.6.3 release notes](https://github.com/MiChiRose/telegraphica/releases/tag/v0.6.6.3).

## New in 0.6.6.2

Aqua conversations with solid backgrounds scroll more smoothly. The app reuses
already drawn rows and limits download indicator work to visible messages.

[Read the 0.6.6.2 release notes](https://github.com/MiChiRose/telegraphica/releases/tag/v0.6.6.2).

## New in 0.6.6.1

- Fixed attachment sends that could get stuck before uploading.
- Automatic mode sends supported media inline and keeps DMG, PDF, TXT and other documents as files.
- The attachment window shows actual upload progress and waits for Telegram to confirm the send.
- Command-C copies selected text from conversations as well as the message composer.

[Read the 0.6.6.1 release notes](https://github.com/MiChiRose/telegraphica/releases/tag/v0.6.6.1).

## New in 0.6.6: steadier conversations

- Publisher-signed update metadata now binds the download to its version, size
  and SHA-256. Invalid, expired or older signed releases are rejected. Ordinary
  installation needs no new password or account.
- Connection recovery keeps cached conversations and drafts visible, then
  refreshes them when Telegram reconnects. Uncertain sends are not automatically
  repeated; partial retries keep track of the parts already accepted.
- Attachments have clearer media/original-file choices, bounded background
  previews and more consistent retry/cancel behavior. Temporary download-metadata
  failures retry with backoff. GIF previews show their first frame before sending.
- Choose Compact, Standard or Spacious chat density. Workshop appearance previews
  can save and load combinations of the bundled colors, materials and controls.
- Voice recordings can be trimmed locally before sending. More targeted redraws
  and retained message rows reduce unnecessary work during conversation updates.

[Read the 0.6.6 release notes](https://github.com/MiChiRose/telegraphica/releases/tag/v0.6.6).

## New in 0.6.5: a warmer look

Telegraphica has a new knitted icon, supplied by a friend of the author: a blue
paper plane on a cream yarn cushion. It appears in the Dock, Finder, system
notification branding, sign-in and About screens. Its transparent outline fits
light and dark backgrounds, with native icon sizes for small and large displays.

This update keeps the clipboard shortcut fix from 0.6.4.1 and all existing Aqua
control styles. The application, account data and settings work as before.

[Read the 0.6.5 release notes](https://github.com/MiChiRose/telegraphica/releases/tag/v0.6.5).

## New in 0.6.4.1: clipboard shortcut hotfix

**Cmd+C and Cmd+V work again in the message composer.** The message list no
longer intercepts clipboard shortcuts while you are typing. Copying messages
and pasting files or images remain available. The fix applies to Classic and Aqua.

[Read the 0.6.4.1 release notes](https://github.com/MiChiRose/telegraphica/releases/tag/v0.6.4.1).

## New in 0.6.4: Aqua with a choice

Choose **Glass Aqua**, **Mavericks** or **High Sierra** controls in
**Settings → General → Aqua appearance → Controls**. Buttons, dropdowns,
Settings navigation, chat search and folder rows follow the selected finish.
The change applies immediately, independently of your colors and materials.
Padding, caption alignment and compact chat tools have been refined throughout.

- Local text drafts survive navigation and restarts in an authenticated encrypted
  store; a red pencil marks chats with unsent text.
- Edited messages display a small localized “(edited)” label beside their time.
- Sticker search supports words on the normal TDLib runtime; previews load
  correctly and Aqua thumbnails no longer sit on circular glass backdrops.
- Workshop gains local search, clearer details/status, better narrow layouts and
  background installation/verification with safer cancellation.
- Update downloads and diagnostics receive additional bounds and failure checks;
  Workshop checks installed module files before loading them.

Independent publisher-signed application updates are not enabled in this release.
The local draft store does not encrypt every file used by the application.

[Read the 0.6.4 release notes](https://github.com/MiChiRose/telegraphica/releases/tag/v0.6.4).

## Aqua, your way

Aqua includes seven color palettes, eight surface materials and three control finishes,
system-style Settings and local chat backgrounds. Classic remains available.

<p align="center">
  <img src="readme-assets/aqua-appearance.png" alt="Telegraphica 0.6.2 Aqua appearance preview with Sea blue colors and Waves material" width="620" />
</p>
<p align="center"><em>Aqua's appearance preview: colors and materials can be combined.</em></p>

To enable Aqua, open **Settings → Appearance → Interface → Aqua** and confirm
the restart. In Aqua, colors and materials are under **Settings → General →
Aqua appearance**, including **Controls → Glass Aqua / Mavericks / High Sierra**.
Conversation backgrounds are separate: **Settings → Chats →
Change background…**. Classic remains available in the same interface selector.

<details>
<summary><b>A look at Classic</b></summary>

<p align="center">
  <img src="readme-assets/classic-demo.png" alt="Telegraphica Classic interface in an offline demo with sample conversations" width="900" />
</p>

An offline demo with sample conversations. Classic is still part of Telegraphica.

</details>

## Download and install

One application covers **OS X 10.8–macOS 10.13, Intel x86_64**.

| Download | What to choose |
| --- | --- |
| [0.6.7.1 DMG installer](https://github.com/MiChiRose/telegraphica/releases/download/v0.6.7.1/Telegraphica-v0.6.7.1-macos10.8-10.13-x86_64.dmg) | Open it and drag Telegraphica into Applications. |
| [0.6.7.1 application ZIP](https://github.com/MiChiRose/telegraphica/releases/download/v0.6.7.1/Telegraphica-v0.6.7.1-macos10.8-10.13-x86_64.app.zip) | The same application in a ZIP archive. |
| [Release notes and SHA-256 checksums](https://github.com/MiChiRose/telegraphica/releases/latest) | Read about the update and verify your download. |

If macOS blocks first launch, Control-click the application and choose **Open**.
When updating, quit Telegraphica before replacing it. Keep your existing
application data and settings; there is no need to delete your session.

Local text drafts are now restored after navigation and restart. Files selected
for attachment are not preserved as draft uploads.

## Staying up to date

While running, Telegraphica checks for updates once an hour and adds an
indicator in Settings when an update is available. Aqua also shows a banner
below the toolbar, with a shortcut to Updates and an option to postpone it
for a day. Updates are not installed automatically. You can also choose **Settings → Check for updates**.

The public repository contains project information, README illustrations,
ready-to-use application releases, and Workshop downloads. Source code and
development history are maintained privately.

[News and discussion on Telegram](https://t.me/macos_telegraphica) ·
[Email the author](mailto:yura.menschikov@icloud.com) ·
[Report a problem](https://github.com/MiChiRose/telegraphica/issues)

<sub>Aqua preview texture: “Wavecut” by Ian Soper, [Subtle Patterns](https://www.toptal.com/designers/subtlepatterns/wavecut/), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).</sub>

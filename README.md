<p align="center"><img src="icon.png" width="88" alt=""></p>

<h1 align="center">Whisperit Companion</h1>

<p align="center"><strong>Dictate into your apps. Find the decisions in your meetings.</strong><br>
Transcription and drafting run on your Mac, even offline.</p>

<p align="center">
  <a href="https://whisperithq.github.io/companion/"><strong>Download for Mac</strong></a> ·
  <a href="https://whisperithq.github.io/companion/#windows-preview">Windows x64 preview (unsigned)</a> ·
  <a href="https://github.com/whisperithq/companion/releases">Release notes</a> ·
  <a href="README.fr.md">Français</a>
</p>

## From conversation to meeting minutes

Who agreed to send the invitations, and by when? The first row below gives you the answer. If you kept the recording, click **14:06** in Companion to hear exactly what was agreed.

![Meeting minutes in Companion showing decisions, owners, deadlines and links to the recording](screenshots/minutes-en.png)

With everyone’s consent, record a conversation in the room or an online call. Companion captures your microphone and, with permission, the other participants’ voices through your Mac’s system audio. You can also import an existing recording.

Local AI transcribes the conversation and drafts the minutes. Review decisions, check names and dates, then copy the text or save a PDF. Later, search across meeting titles, transcripts and minutes.

## Write with your voice

1. Place the cursor in an email, document or message.
2. Press <kbd>Ctrl</kbd> + <kbd>Space</kbd> and speak. A small window responds to your voice.
3. Press the shortcut again to insert the text at the cursor. If the app blocks insertion, find the dictation in your history and copy it.

![Dictation history in dark mode with search, the Fn shortcut and a copy button for each entry](screenshots/dictation-en.png)

Prefer **Fn / Globe**? Choose it in **Settings → Dictation**. If macOS asks for Input Monitoring, grant access to enable Fn. The panel shows which shortcut is currently active.

Open **Dictation → Vocabulary** to add names and specialist terms, one per line. A correction such as `gallery lumiere → Galerie Lumière` applies to both dictations and meetings.

## How local AI works

Download the recommended models during setup. A speech recognition model turns audio into text. A writing model then uses the transcript to draft your minutes. **No Whisperit account is required.**

- **Storage.** Choose a folder for your recordings, transcripts, notes and minutes. Markdown files stay readable outside Companion.
- **Privacy.** AI processes audio and text on your Mac. To keep files on this computer alone, choose a folder that doesn’t sync to a cloud service.
- **Offline use.** Once the models are installed, you can disconnect from the internet. Companion’s offline mode also pauses model downloads and update checks.

## Install Companion

On an **Apple silicon Mac running macOS 14.2 or later**, [download the Stable release](https://whisperithq.github.io/companion/), open the DMG and drag **Whisperit Companion** into **Applications**. Launch it from there. macOS should identify the developer as **Whisperit SA**.

In **Settings → Permissions**, check Microphone for your voice, System Audio for calls and Accessibility for inserting text into other apps.

<details>
<summary><strong>Updates and beta releases</strong></summary>

When online, Companion downloads updates in the background and installs them when you quit the app. Closing the window leaves Companion running in the menu bar. To check for updates manually, open **Settings → About**.

Stable is the default channel. To try a beta when available, install it from the download page. To return to Stable, install an equal or newer stable version.

</details>

---

*Screenshots use fictional data. This repository hosts official installers and update metadata. The application source is private.*

[Whisperit](https://whisperit.ai) · [Contact support](mailto:support@whisperit.ch) · Keep recordings, transcripts and personal information out of public issues.

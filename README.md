[![TinyASR Offline by Devdorado.io · iPhone · DE EN ES FR](media/tinyasr.svg)](https://devdorado.io/)

# TinyASR Offline for iPhone

Turn a voice message into a transcript, jump back to a sentence in the recording, and save it alongside scans and chat excerpts. Speech recognition, text recognition and project search run on the iPhone. The speech models ship with the app.

**Internal TestFlight beta** · iOS 17 or later · Interface and transcription in English, German, Spanish and French

[Quick start](#from-a-voice-message-to-a-report) · [Try a sample](#try-a-sample) · [Data and storage](#data-and-storage) · [German guide](ANLEITUNG.md) · [Devdorado.io](https://devdorado.io/)

<p align="center">
  <img src="media/projects.png" width="30%" alt="Local projects and inbox">
  <img src="media/scanner.png" width="30%" alt="Camera and image import options">
  <img src="media/info.png" width="30%" alt="App language, Face ID and offline settings">
</p>

## From a voice message to a report

1. **Share an audio file.** In WhatsApp, select a downloaded message, choose Forward, then tap the iOS share icon. Choose **TinyASR** in the app row, or look under **More**. Wait for the confirmation and tap **Done**.
2. **Open TinyASR.** Go to **Projects → Inbox**, open the recording and choose **Transcribe**. You can also paste a copied audio file. The sending app must provide audio data.
3. **Check the wording.** Tap a time mark to listen again. Speaker numbers are acoustic estimates within a single recording. You can correct them. A chat sender and the recorded speaker may differ.
4. **Export a selection.** Filter a project by sender, date, file type, size or duration. Review suggested tasks and dates against their source sentences. Save the selected records as PDF, TXT, CSV or JSON.

<details>
<summary>See TinyASR in the iOS share sheet</summary>

<p align="center">
  <img src="media/share.png" width="32%" alt="TinyASR in the iOS share sheet for an Opus recording">
  <img src="media/received.png" width="32%" alt="Saved to TinyASR confirmation with instructions for opening the Inbox">
</p>

These simulator screenshots show a test app sharing a synthetic recording. The sending app determines which files it makes available.

</details>

## Choose the app language

TinyASR follows your iPhone’s language preferences. To use a different interface language, go to **Info → Change language in iOS**. If the language choice is hidden, add a second preferred language in iOS. The language picker in **Dictation** or **Projects** controls speech recognition separately. For example, you can use the interface in English and transcribe a Spanish interview.

## What you can bring in

| Source | Supported input |
| --- | --- |
| Voice recordings | Record up to ten minutes in dictation. In a project, import audio including Ogg/Opus or a video with sound, up to two hours. An import can contain up to 512 MiB of unpacked files. |
| Paper and photos | Multiple scanned pages or local images. Save a searchable scan PDF or export corrected text separately. |
| WhatsApp | A chat export with media as ZIP or an unpacked folder. |
| Telegram | Desktop export with JSON and media, or supported HTML pages. |
| Signal | Individually shared files and readable text excerpts. Encrypted backups cannot be opened. |

## Scan and organize documents

In **Scanner**, choose **Open camera** or **Choose photos**. Check page order and rotation, then choose **Save scan as PDF** to keep the photographed pages with searchable text. To share corrected wording, edit the recognized text and export a text PDF. Use **Projects → Create project** to organize scans, recordings and conversations into folders and threads.

## Working with a growing project

- **Continue an interview.** Keep TinyASR open while it processes the recording. If interrupted, open the item and tap **Resume transcription**. Completed sections and the language choice stay on the device.
- **Correct the transcription language.** Select the language actually spoken and choose **Create new version**. Compare the texts and choose which one to keep active. The previous version stays available for recovery.
- **Bookmark a sentence.** Tap **Time note at** during playback. Leave the field empty to save just the time. Search by note, filename, sender, text or active transcript. Notes can be shared separately.
- **Update a chat.** In its existing thread choose **Update chat** and select a fresh export with media. Check the counts and decide whether to add ambiguous entries. The app preserves previous edits.

## Try a sample

[Download the sample chat with two recordings](https://raw.githubusercontent.com/Devdorado/tinyasr/main/examples/WhatsApp-Team.zip) · [Read the transcript fixture](examples/chat.txt)

This is a fictional exchange about a train reservation. Both voices are synthetic. If you have the internal beta, open the intact ZIP via **Projects → Open → Files or ZIP**. Select German and transcribe both recordings. Open **Speakers and timestamps** to replay a passage. Try **Update chat** with the same ZIP to check that the original records are recognized. Open **Summary, tasks, and dates** to find the meeting on 19 May, then use **Anonymize report** to remove `Komet42` from the export copy. The original conversation should stay intact.

## Data and storage

- Once installed, the app works offline with files already on the device. Installation, TestFlight updates, visiting a website and downloading files require a connection.
- Optional **Info → Lock app** protects the app with Face ID, Touch ID or the device passcode. The library and shared inbox are excluded from device backups.
- Project backups include original files, transcript history and time notes. Version 1.4 defaults to password protection (`.aea`). Choose **Save as archive** inside a project and use **Projects → Restore archive** to open an independent copy. Keep the password separately. It cannot be recovered. The optional plain ZIP and older ZIP backups remain unencrypted.
- Save a backup before deleting the app. Choosing a cloud storage provider or sharing a file can send a copy outside your device.
- Redaction changes the text report copy. Check every row before exporting. Photos, original recordings, source documents and ordinary summaries may still identify people.

## About this project

Developed by [Devdorado.io](https://devdorado.io/) · iOS provider **Workandsun Canarias** (WORKANDSUN CANARIAS, SOCIEDAD LIMITADA).

This repository contains product documentation and synthetic examples. The iPhone app is in internal testing. There is no public installation link. Screen captures show the English interface in the iOS Simulator.

The speech engine builds on [TinyASR by dkaraush](https://github.com/dkaraush/tinyasr). The app also uses [Silero VAD](https://github.com/snakers4/silero-vad), technology from [Whisper](https://github.com/openai/whisper), [Opus](https://opus-codec.org/) and [ZIPFoundation](https://github.com/weichsel/ZIPFoundation). Attribution and licences are available in **Info → Sources and licenses**.

For questions, use the [Devdorado contact page](https://devdorado.io/#contact). Please leave out private recordings, chats and personal details.

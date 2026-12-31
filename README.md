[![TinyASR Offline by Devdorado.io · iPhone · DE EN ES FR](media/tinyasr.svg)](https://devdorado.io/)

# TinyASR Offline for iPhone

Turn a voice message into a transcript, jump back to a sentence in the recording, and save it alongside scans and chat excerpts. Speech recognition, text recognition and project search run on the iPhone. The speech models ship with the app.

**Internal TestFlight beta** · iOS 17 or later · German interface · Speech in German, English, Spanish and French

[Deutsche Anleitung](ANLEITUNG.md) · [Try a sample](#try-a-sample) · [Data and storage](#data-and-storage) · [Devdorado.io](https://devdorado.io/)

<p align="center">
  <img src="media/dictation.png" width="30%" alt="Dictation and audio import screen in German">
  <img src="media/projects.png" width="30%" alt="Local projects and inbox">
  <img src="media/scanner.png" width="30%" alt="Camera and image import options">
</p>

## From a voice message to a report

1. **Share an audio file.** In WhatsApp, select a downloaded message, choose Forward, then tap the iOS share icon. Choose **TinyASR** in the app row, or look under **More**. Wait for the confirmation and tap **Done**.
2. **Open TinyASR.** Go to **Projekte → Eingang**, open the recording and choose **Transkribieren**. You can also paste a copied audio file. The sending app must provide audio data.
3. **Check the wording.** Tap a time mark to listen again. Speaker numbers are acoustic estimates within a single recording. You can correct them. A chat sender and the recorded speaker may differ.
4. **Export a selection.** Filter a project by sender, date, file type, size or duration. Review suggested tasks and dates against their source sentences. Save the selected records as PDF, TXT, CSV or JSON.

## What you can bring in

| Source | Supported input |
| --- | --- |
| Voice recordings | Microphone, shared audio including Ogg/Opus, or an audio track from a local video. Up to ten minutes per transcription. |
| Paper and photos | Multiple scanned pages or local images. Save a searchable scan PDF or export corrected text separately. |
| WhatsApp | A chat export with media as ZIP or an unpacked folder. |
| Telegram | Desktop export with JSON and media, or supported HTML pages. |
| Signal | Individually shared files and readable text excerpts. Encrypted backups cannot be opened. |

## Try a sample

[Download the sample chat with two recordings](https://raw.githubusercontent.com/Devdorado/tinyasr/main/examples/WhatsApp-Team.zip) · [Read the transcript fixture](examples/chat.txt)

This is a fictional exchange about a train reservation. Both voices are synthetic. If you have the internal beta, open the intact ZIP via **Projekte → Öffnen → Dateien oder ZIP**. Select German and transcribe both recordings. Find the meeting on 19 May, then try removing `Komet42` from the export copy. The original conversation should stay intact.

## Data and storage

- Once installed, the app works offline with files already on the device. Installation, TestFlight updates, visiting a website and downloading files require a connection.
- Optional **Info → App sperren** protects the app with Face ID, Touch ID or the device passcode. The library and shared inbox are excluded from device backups.
- **Project ZIPs are unencrypted and include original files.** Keep a protected copy before deleting the app. Choosing a cloud storage provider or sharing a file can send a copy outside your device.
- Redaction changes the text report copy. Check every row before exporting. Photos, original recordings, source documents and ordinary summaries may still identify people.

## About this project

Developed by [Devdorado.io](https://devdorado.io/) · iOS provider **Workandsun Canarias** (WORKANDSUN CANARIAS, SOCIEDAD LIMITADA).

This repository contains product documentation and synthetic examples. The iPhone app is in internal testing. There is no public installation link. Screen captures show the German interface in the iOS Simulator.

The speech engine builds on [TinyASR by dkaraush](https://github.com/dkaraush/tinyasr). The app also uses [Silero VAD](https://github.com/snakers4/silero-vad), technology from [Whisper](https://github.com/openai/whisper), [Opus](https://opus-codec.org/) and [ZIPFoundation](https://github.com/weichsel/ZIPFoundation). Attribution and licences are available in **Info → Quellen und Lizenzen**.

For questions, use the [Devdorado contact page](https://devdorado.io/#contact). Please leave out private recordings, chats and personal details.

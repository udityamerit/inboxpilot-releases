# InboxPilot for Windows

InboxPilot is a local Gmail assistant for students, employees and job seekers. It reads your mail on your own computer, brings jobs, interviews, tests, shortlists and deadlines to the top, reminds you before events, and prepares professional application drafts that you review before anything is sent.

This repository only hosts the Windows downloads. Each version is on the [Releases page](https://github.com/udityamerit/inboxpilot-releases/releases/latest).

## Download

**[Download the latest InboxPilot for Windows (x64 ZIP)](https://github.com/udityamerit/inboxpilot-releases/releases/latest)**: open the newest release and choose `InboxPilot-<version>-windows-x64.zip`.

Requirements: Windows 10 or 11 (64-bit), about 300 MB of disk space, and either [Ollama](https://ollama.com) with a local text model or a free cloud model key (OpenRouter or Groq), entered in the app.

## Install

1. Download the ZIP and extract **all** of it to a permanent folder, such as `Documents\InboxPilot`. Do not run it from inside the ZIP.
2. Double-click **Start InboxPilot.cmd**. Node.js is bundled; nothing else needs installing. Keep the launcher window open while you use the app.
3. Your browser opens `http://127.0.0.1:3210`. Follow **Model & setup**, **Profile & resumes** and **Accounts & schedules**.

Windows may show "Windows protected your PC" because the app is not code-signed. Choose **More info → Run anyway** only if you downloaded the ZIP from this page. You can compare the file with the `.sha256` checksum published with each release:

```powershell
Get-FileHash .\InboxPilot-0.2.2-windows-x64.zip -Algorithm SHA256
```

## Connecting Gmail

InboxPilot connects with Google's desktop sign-in. During this preview, each person uses their own Google Cloud OAuth client (Gmail API enabled, your account added as a test user). The app's **Google app setup** panel and the bundled README walk through it. Your client secret and tokens stay encrypted on your computer.

## Privacy

- Mail, resumes, profile and settings are stored encrypted on your computer only.
- With a local Ollama model, your mail never leaves the computer. If you choose a free cloud model, that provider receives the text being analysed.
- Nothing is sent from your Gmail account unless you approve it, or you set up approved automatic-sending rules yourself.
- The update check asks GitHub for the latest version number. No account or mail data is sent.

## Updates

InboxPilot checks this page shortly after it starts and twice a day. When a new version is out, a **Download update** banner appears in the app. Download the new ZIP, close the launcher window, extract the ZIP to a new folder and start **Start InboxPilot.cmd** there. Your profile, resumes and accounts are kept. If **Start with Windows** is on, turn it off in the old version first and on again in the new one.

## Licenses

Each ZIP bundles the Node.js runtime and its license (`runtime/LICENSE.txt`) plus the third-party document parsers in `node_modules`, each with its own license. Ollama and model weights are not included.

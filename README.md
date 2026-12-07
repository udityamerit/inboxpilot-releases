# InboxPilot for Windows

InboxPilot is a local Gmail assistant for students, employees and job seekers. It reads your mail on your own computer, brings jobs, interviews, tests, shortlists and deadlines to the top, reminds you before events, and prepares professional application drafts that you review before anything is sent.

This repository only hosts the Windows downloads. Each version is on the [Releases page](https://github.com/udityamerit/inboxpilot-releases/releases/latest).

## Download

**[Download the latest InboxPilot for Windows](https://udityamerit.github.io/inboxpilot/)** from the download page, or open the [newest release](https://github.com/udityamerit/inboxpilot-releases/releases/latest) and choose `InboxPilot-<version>-windows-x64-setup.exe`.

Requirements: Windows 10 or 11 (64-bit) with the Microsoft Edge WebView2 Runtime (included in Windows 11 and in up-to-date Windows 10), about 300 MB of disk space, and either [Ollama](https://ollama.com) with a local text model or a free cloud model key (OpenRouter, Groq or Google Gemini), entered in the app.

## Install

1. Download the setup file and open it.
2. Choose **Install**. InboxPilot installs for your Windows account only, without administrator rights, into `%LOCALAPPDATA%\Programs\InboxPilot`, and adds a Start menu shortcut and, if you keep the box ticked, a desktop shortcut. Node.js is bundled; nothing else needs installing.
3. InboxPilot opens in its own window, like any other desktop app. Follow **Model & setup**, **Profile & resumes** and **Accounts & schedules**. Opening InboxPilot again brings its window to the front.

Scheduled scans run while InboxPilot is open. With **Start with Windows** on, it starts with Windows as an icon in the notification area: closing the window then keeps it running there, and **Quit InboxPilot** in that icon's menu stops it.

Windows may show "Windows protected your PC" because the app is not code-signed. Choose **More info**, then **Run anyway**, only if you downloaded the file from this page. You can compare it with the `.sha256` checksum published with each release:

```powershell
Get-FileHash .\InboxPilot-0.3.0-windows-x64-setup.exe -Algorithm SHA256
```

To remove InboxPilot, open **Settings > Apps > Installed apps > InboxPilot > Uninstall**. Your profile, resumes, drafts and settings are kept unless you tick **Also delete my InboxPilot data**.

Prefer no installer? Each release also has a portable `InboxPilot-<version>-windows-x64.zip`. Extract **all** of it to a permanent folder, such as `Documents\InboxPilot`, and double-click **InboxPilot.exe**.

## Connecting Gmail

InboxPilot connects with Google's desktop sign-in. During this preview, each person uses their own Google Cloud OAuth client (Gmail API enabled, your account added as a test user). The app's **Google app setup** panel and the bundled README walk through it. Google's sign-in opens in your browser; when it finishes, the browser offers to open InboxPilot again, and the new account appears in the app. Your client secret and tokens stay encrypted on your computer.

## Privacy

- Mail, resumes, profile and settings are stored encrypted on your computer only.
- With a local Ollama model, your mail never leaves the computer. If you choose a free cloud model, that provider receives the text being analysed.
- Nothing is sent from your Gmail account unless you approve it, or you set up approved automatic-sending rules yourself.
- The update check asks GitHub for the latest version number. No account or mail data is sent.

## Updates

InboxPilot checks this page shortly after it starts and twice a day. When a new version is out, a **Download update** banner appears in the app. Download the new setup file and open it: it closes InboxPilot, replaces the installed version and keeps your profile, resumes, accounts and **Start with Windows** setting.

Coming from a portable ZIP copy (such as 0.2.2)? Download the new setup file and open it; it closes the running ZIP copy too, and your data is kept. Afterwards, start InboxPilot from the Start menu and delete the old ZIP folder. If **Start with Windows** was on, the installer moves it to the installed copy.

## Licenses

The installer and each ZIP bundle the Node.js runtime and its license (`runtime/LICENSE.txt`), the Microsoft WebView2 SDK files the app window uses and their license (`runtime/webview2/LICENSE.txt`), plus the third-party document parsers in `node_modules`, each with its own license. `THIRD-PARTY-NOTICES.txt` lists them. Ollama, the WebView2 Runtime and model weights are not included.

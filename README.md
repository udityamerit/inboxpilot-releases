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

Windows may show "Windows protected your PC" because the installer has no code-signing certificate yet. Choose **More info**, then **Run anyway**, only if you downloaded the file from this page. You can compare it with the `.sha256` checksum published with each release:

```powershell
Get-FileHash .\InboxPilot-0.3.3-windows-x64-setup.exe -Algorithm SHA256
```

Each file also has a `.sig` file: InboxPilot's release signature (Ed25519). The app checks it before it installs an update.

To remove InboxPilot, open **Settings > Apps > Installed apps > InboxPilot > Uninstall**. Your profile, resumes, drafts and settings are kept unless you tick **Also delete my InboxPilot data**.

Prefer no installer? Each release also has a portable `InboxPilot-<version>-windows-x64.zip`. Extract **all** of it to a permanent folder, such as `Documents\InboxPilot`, and double-click **InboxPilot.exe**.

## Connecting Gmail

InboxPilot signs in to Gmail through a Google app of your own, so your mail travels only between Google and your computer. You set it up once in Google Cloud, which takes about 10 minutes. After that, connecting an account takes one click. The same steps are on the [website](https://udityamerit.github.io/inboxpilot/#connect) and in the app's **Google app setup** panel.

**Once: create your Google app**

1. [Create a Google Cloud project](https://console.cloud.google.com/projectcreate), for example "InboxPilot".
2. Enable the [Gmail API](https://console.cloud.google.com/apis/library/gmail.googleapis.com). For calendar events, also enable the [Google Calendar API](https://console.cloud.google.com/apis/library/calendar-json.googleapis.com).
3. Open [Google Auth Platform](https://console.cloud.google.com/auth/overview) and choose **Get started**. Enter an app name and your email, choose **External**, and finish.
4. Under [Branding](https://console.cloud.google.com/auth/branding), add the links Google needs before you can publish: **Application home page** `https://udityamerit.github.io/inboxpilot/`, **Application privacy policy link** `https://udityamerit.github.io/inboxpilot/#privacy`, and under **Authorized domains** `udityamerit.github.io`. Choose **Save**.
5. Under [Audience](https://console.cloud.google.com/auth/audience), choose **Publish app**, then **Confirm**. The status changes to **In production**: you need no test users, and accounts stay connected instead of signing out every 7 days.
6. Under [Clients](https://console.cloud.google.com/auth/clients), choose **Create client** with the application type **Desktop app**. Copy the client ID and secret straight away: Google shows the secret only when you create the client.

**In InboxPilot: connect an account**

1. Open **Accounts & schedules**, then **Google app setup**. Paste the client ID and secret and choose **Save Google app settings**.
2. Tick **Allow creating Calendar events** or **Allow sending approved applications** if you want them. Without them, InboxPilot only reads your mail.
3. Choose **Connect a Gmail account**. Google's sign-in opens in your browser.
4. Google says it **hasn't verified this app**. Choose **Advanced**, then **Go to InboxPilot (unsafe)** (Google shows the name you gave your app): it is your own Google app. Tick every permission Google lists and choose **Continue**.
5. Choose **Open InboxPilot** when the browser offers it. The new account appears in the app by itself.

Your Google app stays unverified, which is fine for your own use: Google shows its warning and allows up to 100 accounts in total. Your client secret and tokens stay encrypted on your computer: enter the secret only in InboxPilot, never in an email, a chat or a GitHub issue.

Set up your Google app in **Testing** before? Do steps 4 and 5, then connect each account again once: Google can still end a sign-in made in Testing 7 days after it was made.

A school or work account can be blocked by its organization. If Google says your administrator blocked access, only that administrator can allow your app.

## Privacy

- Mail, resumes, profile and settings are stored encrypted on your computer only.
- With a local Ollama model, your mail never leaves the computer. If you choose a free cloud model, that provider receives the text being analysed.
- Nothing is sent from your Gmail account unless you approve it, or you set up approved automatic-sending rules yourself.
- InboxPilot connects only to the services it needs: Google (sign-in, Gmail, Calendar), GitHub for updates, OpenRouter, Groq and Google Gemini (contacted only with a key you added), and Ollama on your computer. Anything else is blocked. **Model & setup > Network activity** lists each connection, without its contents.
- Only InboxPilot's own window can use its local service: the session secret is never served over the network.
- Disconnecting an account asks Google to cancel InboxPilot's access, so its tokens stop working everywhere.
- Tokens, keys and email addresses are masked in InboxPilot's log file.
- The update check asks GitHub for the latest version number. No account or mail data is sent.

To report a security problem, see the [security policy](https://github.com/udityamerit/inboxpilot/security/policy).

## Updates

InboxPilot checks this page shortly after it starts and twice a day; **Check for updates** in the sidebar checks now. When a new version is out, a banner appears in the app.

Choose **Update now**: InboxPilot downloads the new setup file, checks its checksum and release signature, installs it and opens again. Your profile, resumes, accounts and **Start with Windows** setting are kept. Tick **Install updates automatically** to have InboxPilot do this by itself: it downloads each update in the background, shows a two-minute notice with **Install now** and **Not now**, and waits while a scan is running. If an update cannot be installed, InboxPilot keeps the previous version, opens again and says so.

Versions before 0.3.2 cannot update themselves: download the new setup file once and open it. It closes InboxPilot, replaces the installed version and keeps your data. Coming from a portable ZIP copy (such as 0.2.2)? Do the same; afterwards, start InboxPilot from the Start menu and delete the old ZIP folder. If **Start with Windows** was on, the installer moves it to the installed copy.

## Licenses

The installer and each ZIP bundle the Node.js runtime and its license (`runtime/LICENSE.txt`), the Microsoft WebView2 SDK files the app window uses and their license (`runtime/webview2/LICENSE.txt`), plus the third-party document parsers in `node_modules`, each with its own license. `THIRD-PARTY-NOTICES.txt` lists them. Ollama, the WebView2 Runtime and model weights are not included.

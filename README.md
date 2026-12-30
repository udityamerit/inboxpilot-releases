# InboxPilot for Windows

InboxPilot is a local Gmail assistant for students, employees and job seekers. It reads your mail on your own computer as it arrives, brings jobs, interviews, tests, shortlists and deadlines to the top, answers questions, carries out commands and changes its settings when you type or speak, and reminds you before events. It fills in your profile from your resume, checks your eligibility and fit for each job, scores your resume the way recruiting software reads it, and prepares professional application drafts. You review each one, or let InboxPilot send those that pass eleven checks.

This repository only hosts the Windows downloads. Each version is on the [Releases page](https://github.com/udityamerit/inboxpilot-releases/releases/latest).

## Download

**[Download the latest InboxPilot for Windows](https://udityamerit.github.io/inboxpilot/)** from the download page, or open the [newest release](https://github.com/udityamerit/inboxpilot-releases/releases/latest) and choose `InboxPilot-<version>-windows-x64-setup.exe`.

Requirements: Windows 10 or 11 (64-bit) with the Microsoft Edge WebView2 Runtime (included in Windows 11 and in up-to-date Windows 10), about 350 MB of disk space (550 MB more if you add voice), and either [Ollama](https://ollama.com) with a local text model or a free cloud model key (OpenRouter, Groq or Google Gemini), entered in the app.

## Install

1. Download the setup file and open it.
2. Choose **Install**. InboxPilot installs for your Windows account only, without administrator rights, into `%LOCALAPPDATA%\Programs\InboxPilot`, and adds a Start menu shortcut and, if you keep the box ticked, a desktop shortcut. Node.js is bundled; nothing else needs installing.
3. InboxPilot opens in its own window, like any other desktop app. Follow **Model & setup**, **Profile & resumes** and **Accounts & schedules**. The first and the last are in the settings menu behind the gear. Opening InboxPilot again brings its window to the front.

Scans, live or scheduled, run while InboxPilot is open. With **Start with Windows** on, it starts with Windows as an icon in the notification area: closing the window then keeps it running there, and **Quit InboxPilot** in that icon's menu stops it.

Windows may show "Windows protected your PC" because the installer has no code-signing certificate yet. Choose **More info**, then **Run anyway**, only if you downloaded the file from this page. You can compare it with the `.sha256` checksum published with each release:

```powershell
Get-FileHash .\InboxPilot-0.11.10-windows-x64-setup.exe -Algorithm SHA256
```

Each file also has a `.sig` file: InboxPilot's release signature (Ed25519). The app checks it before it installs an update. From 0.4, the files are built by GitHub Actions from the public source: with the [GitHub CLI](https://cli.github.com), `gh attestation verify <file> -R udityamerit/inboxpilot` shows which commit and workflow built a file.

To remove InboxPilot, open **Settings > Apps > Installed apps > InboxPilot > Uninstall**. Your profile, resumes, drafts and settings are kept unless you tick **Also delete my InboxPilot data**.

Prefer no installer? Each release also has a portable `InboxPilot-<version>-windows-x64.zip`. Extract **all** of it to a permanent folder, such as `Documents\InboxPilot`, and double-click **InboxPilot.exe**.

## Connecting Gmail

Open **Accounts & schedules** and choose **Continue with Google**. A window shows you three steps, with nothing to copy or type:

1. **Open Google's page** and sign in with the Gmail you want to connect. Everything is chosen there already: tick the box to agree, then choose **Continue**. The first time, Google also asks you to accept its terms.
2. Choose **Download JSON** at the end of Google's page. InboxPilot finds the file in your Downloads folder by itself, or you choose it.
3. Google's sign-in opens. Choose the same account and allow what Google lists. Your account then appears in InboxPilot.

Tick **Allow creating Calendar events** or **Keep application drafts in this Gmail and send them** (personal Gmail only) first if you want them. Without them, InboxPilot only reads your mail.

Google makes a small app that belongs to your account, so your mail travels only between Google and your computer, with nobody in between. Do this once for each account. To use one Google app for several accounts, or to set everything up by hand, see **More ways to connect** on the [website](https://udityamerit.github.io/inboxpilot/#connect).

**Connected your Gmail before version 0.10?** Google needs two more settings from 1 February 2027. Until then everything works as before. The account card under **Accounts & schedules** says whether yours is ready. If it is not, choose **Set it up in a few clicks** there, or follow the steps for your present Google app on the [website](https://udityamerit.github.io/inboxpilot/#connect). Do not choose **Disconnect account** for this: it removes what was made from that account's mail.

A school or work account can be blocked by its organization. If Google says your administrator blocked access, only that administrator can allow it. Outlook, Yahoo and other mail services cannot be connected yet.

## Privacy

- Mail, resumes, profile and settings are stored encrypted on your computer only, in `%LOCALAPPDATA%\InboxPilot Data`. **Model & setup > Data protection** can add a passphrase, and InboxPilot then locks itself after the time you choose.
- Attachments are read in a sandbox that cannot read your other files, start programs or reach the network.
- With a local Ollama model, your mail never leaves the computer. If you choose a free cloud model, that provider receives the text being analysed.
- Nothing is sent from your Gmail account unless you approve it, confirm the list a command shows you, save a routine that sends, or switch to **Automatic**. Automatic sends only what passes eleven checks, from your personal Gmail, with time to cancel.
- InboxPilot connects only to the services it needs: Google (sign-in, Gmail, Calendar), GitHub for updates, OpenRouter, Groq and Google Gemini (contacted only with a key you added), Hugging Face for the voice model if you download it, and Ollama on your computer. Anything else is blocked. **Model & setup > Network activity** lists each connection, without its contents.
- Only InboxPilot's own window can use its local service: the session secret is never served over the network.
- From 1 February 2027, what InboxPilot makes from your mail (summaries, applications, answers, your learned writing style) is removed after 30 days, as Google's rules ask. You can choose fewer days. Your mail stays in Gmail. Your profile, resumes and settings stay until you delete them.
- Disconnecting an account asks Google to cancel InboxPilot's access, so its tokens stop working everywhere, and removes everything made from that account's mail.
- **Model & setup > Data protection > Delete my data** ends InboxPilot's access to every Gmail account, destroys the key that opens your data and deletes the data. Nobody can bring it back.
- When Google asks for your OK before an email goes out, InboxPilot shows Google's question and never answers it for you.
- From 1 February 2027 InboxPilot reaches Gmail only through Google's service for AI tools. It does not hand over attached files, so InboxPilot names them and you open them in Gmail.
- The use of information received from Google Workspace scopes will adhere to the [Google User Data Policy](https://developers.google.com/workspace/workspace-api-user-data-developer-policy), including the Limited Use requirements.
- Tokens, keys and email addresses are masked in InboxPilot's log file.
- Something does not work? Open **App health** from the settings menu, choose **Save health report** and send the ZIP from your Downloads folder to the developer yourself. Nothing is sent by InboxPilot. It says which part failed and why. It holds no name, address, email, company, resume, letter, question, password or key.
- The update check asks GitHub for the latest version number. No account or mail data is sent.

To report a security problem, see the [security policy](https://github.com/udityamerit/inboxpilot/security/policy).

## Updates

InboxPilot checks this page shortly after it starts and twice a day; **Check for updates** in the settings menu (the gear) checks now. When a new version is out, a banner appears in the app.

Choose **Update now**: InboxPilot downloads the new setup file, checks its checksum and release signature, installs it and opens again. Leave InboxPilot open until then. If you close it before, it asks first and finishes the update the next time. Your profile, resumes, accounts and **Start with Windows** setting are kept. Tick **Install updates automatically** to have InboxPilot do this by itself: it downloads each update in the background, shows a two-minute notice with **Install now** and **Not now**, and waits while a scan is running. If an update cannot be installed or does not work, InboxPilot goes back to the previous version with your data as it was, opens again and says so.

Updating to 0.4 moves your data from `%APPDATA%\OllamaMail` to `%LOCALAPPDATA%\InboxPilot Data` on the first start, checks the copy and keeps the old files in its `backup` folder. Updating to 0.5 sets **Accounts & schedules > When scans run** to **Live**; choose **At fixed times** there to keep your schedule. After updating to 0.6, upload your resume under **Profile & resumes** and choose **Everything is correct**, so InboxPilot can check your eligibility and fit; automatic sending then also needs a fit of 75 or more, which you can change there. After updating to 0.7, connect your personal Gmail again once with **Keep application drafts in this Gmail and send them** ticked; automatic sending starts as Manual. Updating to 0.8 or 0.9 needs nothing from you. Updating to 0.10 needs two settings in your Google app before 1 February 2027: see [Connecting Gmail](#connecting-gmail).

An update never removes your information. What was made from your mail is limited to 30 days by Google's rules from 1 February 2027. From 0.9.1 on, the first start of a new version also makes a checked copy of your data in the `backup` folder of `%LOCALAPPDATA%\InboxPilot Data` before it opens it. The last two copies are kept for 30 days.

Versions before 0.3.2 cannot update themselves: download the new setup file once and open it. It closes InboxPilot, replaces the installed version and keeps your data. Coming from a portable ZIP copy (such as 0.2.2)? Do the same; afterwards, start InboxPilot from the Start menu and delete the old ZIP folder. If **Start with Windows** was on, the installer moves it to the installed copy.

## Licenses

The installer and each ZIP bundle the Node.js runtime and its license (`runtime/LICENSE.txt`), the Microsoft WebView2 SDK files the app window uses and their license (`runtime/webview2/LICENSE.txt`), the whisper.cpp voice engine with ggml's graphics part from llama.cpp and their licenses, plus the third-party document parsers in `node_modules`, each with its own license. `THIRD-PARTY-NOTICES.txt` lists them. Ollama, the WebView2 Runtime and model weights are not included.

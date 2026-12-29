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
Get-FileHash .\InboxPilot-0.10.2-windows-x64-setup.exe -Algorithm SHA256
```

Each file also has a `.sig` file: InboxPilot's release signature (Ed25519). The app checks it before it installs an update. From 0.4, the files are built by GitHub Actions from the public source: with the [GitHub CLI](https://cli.github.com), `gh attestation verify <file> -R udityamerit/inboxpilot` shows which commit and workflow built a file.

To remove InboxPilot, open **Settings > Apps > Installed apps > InboxPilot > Uninstall**. Your profile, resumes, drafts and settings are kept unless you tick **Also delete my InboxPilot data**.

Prefer no installer? Each release also has a portable `InboxPilot-<version>-windows-x64.zip`. Extract **all** of it to a permanent folder, such as `Documents\InboxPilot`, and double-click **InboxPilot.exe**.

## Connecting Gmail

InboxPilot signs in to Gmail through a Google app of your own, so your mail travels only between Google and your computer. You set it up once in Google Cloud, which takes about 10 minutes. After that, connecting an account takes one click. The same steps are on the [website](https://udityamerit.github.io/inboxpilot/#connect) and in the app's **Google app setup** panel.

**Once: create your Google app**

1. [Create a Google Cloud project](https://console.cloud.google.com/projectcreate), for example "InboxPilot".
2. Enable the [Gmail API](https://console.cloud.google.com/apis/library/gmail.googleapis.com) and the [Gmail MCP API](https://console.cloud.google.com/apis/library/gmailmcp.googleapis.com). For calendar events, also enable the [Google Calendar API](https://console.cloud.google.com/apis/library/calendar-json.googleapis.com).
3. Open [Google Auth Platform](https://console.cloud.google.com/auth/overview) and choose **Get started**. Enter an app name and your email, choose **External**, and finish.
4. Under [Branding](https://console.cloud.google.com/auth/branding), add the links Google needs before you can publish: **Application home page** `https://udityamerit.github.io/inboxpilot/`, **Application privacy policy link** `https://udityamerit.github.io/inboxpilot/#privacy`, and under **Authorized domains** `udityamerit.github.io`. Choose **Save**.
5. Under [Audience](https://console.cloud.google.com/auth/audience), choose **Publish app**, then **Confirm**. The status changes to **In production**: you need no test users, and accounts stay connected instead of signing out every 7 days.
6. Under [Clients](https://console.cloud.google.com/auth/clients), choose **Create client** with the application type **Desktop app**, and tick **Use this client for an AI-powered agent**. Copy the client ID and secret straight away: Google shows the secret only when you create the client.

**In InboxPilot: connect an account**

1. Open **Accounts & schedules**, then **Google app setup**. Paste the client ID and secret and choose **Save Google app settings**.
2. Tick **Allow creating Calendar events** or **Keep application drafts in this Gmail and send them** (personal Gmail only) if you want them. Without them, InboxPilot only reads your mail.
3. Choose **Connect a Gmail account**. InboxPilot says what it does with your mail, and then Google's sign-in opens in your browser.
4. Google says it **hasn't verified this app**. Choose **Advanced**, then **Go to InboxPilot (unsafe)** (Google shows the name you gave your app): it is your own Google app. Tick every permission Google lists and choose **Continue**.
5. Choose **Open InboxPilot** when the browser offers it. The new account appears in the app by itself.

Your Google app stays unverified, which is fine for your own use: Google shows its warning and allows up to 100 accounts in total. Your client secret and tokens stay encrypted on your computer: enter the secret only in InboxPilot, never in an email, a chat or a GitHub issue.

**Set up your Google app before version 0.10?** Google needs two more settings from 1 February 2027. Until then everything works as before. Do this once, with the Google account you made your Google app with: it counts for every account connected through it. First [enable the Gmail MCP API](https://console.cloud.google.com/flows/enableapi?apiid=gmailmcp.googleapis.com) in the same project. It is only an addition: InboxPilot and your connected accounts keep working as before. Then open the client you use for InboxPilot under [Clients](https://console.cloud.google.com/auth/clients). If you can tick **Use this client for an AI-powered agent**, tick it, save, and choose **Check again** on the account in InboxPilot, under **Accounts & schedules**.

You cannot tick it? Google no longer changes clients that were not marked by [12 November 2026](https://developers.google.com/workspace/release-notes). [Create a new client](https://console.cloud.google.com/auth/clients/create) in the same project: choose **Desktop app** and tick **Use this client for an AI-powered agent**. In InboxPilot (0.10.2 or newer), paste its ID and secret under **Google app setup**, save, and choose **Connect again** on each account. Nothing InboxPilot made from your mail is removed. Do not choose **Disconnect account** for this.

Set up your Google app in **Testing** before? Do steps 4 and 5, then connect each account again once: Google can still end a sign-in made in Testing 7 days after it was made.

A school or work account can be blocked by its organization. If Google says your administrator blocked access, only that administrator can allow your app.

**Or: connect one account with its own Personal-mode app**

Google's Personal mode makes a Google app that only the account that created it can sign in to. It needs no publishing and shows no unverified-app screen, and accounts stay connected. Each account needs its own Personal-mode app.

1. Sign in to the Google Cloud console with the account you want to connect and open [Personal mode](https://console.cloud.google.com/auth/overview/personal).
2. Choose **Desktop app**, leave **Use this client for an AI-powered agent** ticked, tick the Terms of Service box and choose **Continue**. Copy the client ID and secret straight away: Google shows the secret only now.
3. With the project Google created selected (`personal-mode-app` unless you chose another), enable the [Gmail API](https://console.cloud.google.com/apis/library/gmail.googleapis.com) and the [Gmail MCP API](https://console.cloud.google.com/apis/library/gmailmcp.googleapis.com). For calendar events, also enable the [Google Calendar API](https://console.cloud.google.com/apis/library/calendar-json.googleapis.com).
4. In InboxPilot, open **Accounts & schedules** and, under **Connect Gmail**, open **Or connect one account with its own Personal-mode app**. Paste both, choose **Connect with this app** and sign in with the same account. The **Allow creating Calendar events** and **Keep application drafts in this Gmail and send them** ticks apply.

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

Choose **Update now**: InboxPilot downloads the new setup file, checks its checksum and release signature, installs it and opens again. Your profile, resumes, accounts and **Start with Windows** setting are kept. Tick **Install updates automatically** to have InboxPilot do this by itself: it downloads each update in the background, shows a two-minute notice with **Install now** and **Not now**, and waits while a scan is running. If an update cannot be installed, InboxPilot keeps the previous version, opens again and says so.

Updating to 0.4 moves your data from `%APPDATA%\OllamaMail` to `%LOCALAPPDATA%\InboxPilot Data` on the first start, checks the copy and keeps the old files in its `backup` folder. Updating to 0.5 sets **Accounts & schedules > When scans run** to **Live**; choose **At fixed times** there to keep your schedule. After updating to 0.6, upload your resume under **Profile & resumes** and choose **Everything is correct**, so InboxPilot can check your eligibility and fit; automatic sending then also needs a fit of 75 or more, which you can change there. After updating to 0.7, connect your personal Gmail again once with **Keep application drafts in this Gmail and send them** ticked; automatic sending starts as Manual. Updating to 0.8 or 0.9 needs nothing from you. Updating to 0.10 needs two settings in your Google app before 1 February 2027: see [Connecting Gmail](#connecting-gmail).

An update never removes your information. What was made from your mail is limited to 30 days by Google's rules from 1 February 2027. From 0.9.1 on, the first start of a new version also makes a checked copy of your data in the `backup` folder of `%LOCALAPPDATA%\InboxPilot Data` before it opens it. The last two copies are kept for 30 days.

Versions before 0.3.2 cannot update themselves: download the new setup file once and open it. It closes InboxPilot, replaces the installed version and keeps your data. Coming from a portable ZIP copy (such as 0.2.2)? Do the same; afterwards, start InboxPilot from the Start menu and delete the old ZIP folder. If **Start with Windows** was on, the installer moves it to the installed copy.

## Licenses

The installer and each ZIP bundle the Node.js runtime and its license (`runtime/LICENSE.txt`), the Microsoft WebView2 SDK files the app window uses and their license (`runtime/webview2/LICENSE.txt`), the whisper.cpp voice engine with ggml's graphics part from llama.cpp and their licenses, plus the third-party document parsers in `node_modules`, each with its own license. `THIRD-PARTY-NOTICES.txt` lists them. Ollama, the WebView2 Runtime and model weights are not included.

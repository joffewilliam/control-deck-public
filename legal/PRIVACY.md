# Control Deck Privacy

_Updated November 28, 2026. It replaces the policy dated November 20, 2026._

Control Deck runs on your machine. There is no Control Deck account. This page lists what leaves your machine, who gets it, and what I keep.

- **No account.** You don't sign up. The app runs from a license key.
- **No tracking by default.** Crash reports stay off until you turn them on. While they are off, the app does not track what you do. While they are on, they include a record of each app run and the controls you click.
- **Five automatic requests.** A license check, an update check, a usage lookup at your AI providers (not for AntiGravity), a price list download, and a version lookup.
- **Your agents, your providers.** Prompts and code go from each agent's own program to its provider. I don't receive them, but a crash report, if you turn those on, can hold pieces of them.

## What the app sends on its own

Every request on this page also shows your IP address to whoever receives it.

### License check

- **What is sent:** Your license key, a random ID for this device, and the Windows name of your computer.
- **Who gets it:** My license server, hosted by Supabase.
- **When:** When you activate, each time the app starts, and when you click **Check now** in the **Check license** row of **Settings > License**.
- **Off switch:** None.

### Update check

- **What is sent:** A request for the newest release, with a random ID that the updater saves on your machine. No license key and no license device ID. A copy installed with the old installer sends the app version and your platform (64-bit Windows) instead of the random ID.
- **Who gets it:** GitHub. A copy installed with the old installer also asks the Electron project's update service, `update.electronjs.org`.
- **When:** 10 seconds after the app starts, then every 5 minutes until it finds an update. Also when you click **Check now** in the **Check for updates** row of **Settings > General**.
- **Off switch:** None.

### Usage lookup

- **What is sent:** A sign-in token or key for that provider: the one its program saved on your machine, one set in an environment variable, or the API key of a Cursor account you added. The app uses it to ask that provider how much of your plan you have used. For Cursor, one request can also hold your Cursor user ID.
- **Who gets it:** Anthropic, OpenAI, xAI, Cursor, and OpenCode. Each one gets only its own token or key. For OpenAI, your Codex program makes the request. Nothing is sent for AntiGravity. Its usage comes from the AntiGravity commander and terminal cards that you open.
- **When:** While a deck screen is open and visible, at once and then every 5 minutes. Also when you open usage in **Settings > Providers**, when the app picks a provider or account for a worker, and while an agent waits for its usage to reset. Only for providers that are turned on and signed in.
- **Off switch:** Turn the provider off in **Settings > Providers**.

### Version lookup

- **What is sent:** A request for the newest version numbers of the Claude, Codex, Cursor, AntiGravity, Grok, and OpenCode programs. The app adds no data about you.
- **Who gets it:** The npm registry, `registry.npmjs.org`, for Claude, Codex, and OpenCode. GitHub for AntiGravity. `cursor.com` for Cursor. For Grok, your Grok program runs its own check.
- **When:** After the app starts. The answer is kept for 6 hours, then read again when the app next needs it. A manual usage refresh reads it at once.
- **Off switch:** None.

### Price list download

- **What is sent:** A request for a public list of AI model prices, used to estimate usage costs. No data about you.
- **Who gets it:** GitHub.
- **When:** During a usage lookup, when the saved list is more than a day old or your usage names a model that is not in it.
- **Off switch:** No separate switch.

## What it sends only when you choose

Each row is off until you turn it on or click.

### When you turn on crash reports

**What is sent:** The error and where in the code it happened. Up to 100 recent events: messages the app writes to its console, including some log lines, addresses of pages and requests, and the controls you clicked. App and Windows versions. Processor, memory, screen, and graphics details. Language and time zone. One record for each app run, with a random ID, start time, and length. After a hard crash, a crash dump of the crashed process: the stack of each thread, the list of loaded modules with their file paths, and Windows and processor details. Before the app sends the dump, it removes all other memory from it. That includes the command line and the environment variables the app started with.

The app masks the license keys, API keys, tokens, and passwords that it recognizes in the text of a report. It does not mask other text, such as file paths, web addresses, email addresses, deck and card names, or the rest of an error or console message. It can't mask a thread stack. A stack can hold pieces of what the app was working on at the moment of the crash.

The app does not attach your license key, device ID, or email. It asks once during setup. The switch is **Send crash reports** in **Settings > General**.

**Who gets it:** Sentry, in the United States.

### When you send a bug report

**What is sent:** What you type and pick, your contact email if you give one, a screenshot if you add one, app and system details such as versions and processor type, a timeline of app events without message text, and the last 15 minutes of log lines about the app itself. The system details can include facts about another install that uses the same data folder, or about a session that closed unexpectedly.

The form shows you everything before it sends, and you can remove each diagnostic part. The app removes the keys, tokens, and passwords it recognizes, web addresses, file paths, email addresses, your Windows user name, and your computer name from the typed text and the logs. A user name or computer name shorter than 3 characters stays. The screenshot and the contact email go as they are.

**Who gets it:** My server, hosted by Supabase. The server also files a summary as an issue in my GitHub support repository and emails it to me through Resend. The summary has your contact email if you gave one. It has no logs and no screenshot.

### When you click Open public summary

**What is sent:** Your report's title and text answers, how often the problem happens, the app version, your platform, and a report code, filled into a new GitHub issue in your browser. If you clear **App and system versions**, the version and platform are left out. GitHub receives the text when the page opens, also if you never post it. What you post there is public.

**Who gets it:** GitHub.

### When you use a cloud voice engine

**What is sent:** Your microphone audio. The names of your deck, agents, and tables. The model list. The result of each voice command. Text you type in the command bar during the session. When you ask about an agent, its summary or the end of its last reply (up to 4,000 characters), or else the end of its terminal text (up to 2,000 characters). Your own API key signs the requests. Practice recordings, in the introduction and the practice dialog, also go there to be turned into text.

The microphone stays live until the session closes. With OpenAI, turn on **Push-to-talk turns** to mute it between turns.

The default voice engine is local and sends no audio. The text of what you say goes to Control or an agent, and from there to its provider.

**Who gets it:** OpenAI or xAI, whichever engine you pick.

### When you install local voice

**What is sent:** A download request for six files, about 1.9 GB. No data about you. If an installed voice pack is missing a speech-to-text model, the app downloads it in the background. If you pick the experimental Whisper speech engine, its model downloads from Hugging Face.

**Who gets it:** GitHub. Hugging Face for Whisper.

### When you install an agent program

**What is sent:** A download request made by the provider's own install command, for each agent program you select in the installer or install during setup.

**Who gets it:** The program's install source: `claude.ai`, `chatgpt.com`, `cursor.com`, `x.ai`, `antigravity.google`, or the npm registry.

### When you click the update button

**What is sent:** A download request for the new version.

**Who gets it:** GitHub. A copy installed with the old installer can also ask the Electron update service.

### When you start an agent

**What is sent:** Your prompts, code, and files. They go from the agent's own program straight to its provider, under your account with that provider. The app is not in the path.

**Who gets it:** The agent's provider: Anthropic, OpenAI, Google, Cursor, xAI, OpenCode, or one you add.

### When you pick a provider for Control

**What is sent:** Your messages to Control, files you attach there, what it reads about your decks, and the results of its actions. Control is off while no provider is set. Setup selects the first installed provider unless you choose another or **Not set**. You can change it in **Settings > Control**.

**Who gets it:** The provider you pick.

### When you ask for a device release code

**What is sent:** Your license key. The server emails a one-time code to your purchase email. When you enter the code, your key and the code are sent.

**Who gets it:** My license server and Resend.

### When you connect to a remote host

**What is sent:** An SSH connection with your SSH keys and settings. Hosts set to **Reconnect on launch** connect when the app starts.

**Who gets it:** Your SSH server.

### When you open the preview pane

**What is sent:** Normal web browsing to the address you or an agent opens. Cookies from those sites stay on your machine between runs. If the preview is opened without an address and the deck has no saved one, it opens `ctrldeck.dev`.

**Who gets it:** The site that is opened.

### When you use pull requests or Git

**What is sent:** Opening a pull request sends the branch and the pull request text. The app then checks its state while it is open, also in the background. Fetch, pull, push, publish, and large file downloads (Git LFS) send what Git sends. All use your own Git and GitHub sign-ins.

**Who gets it:** GitHub, or your repository's server.

### When you use these Settings options

**What is sent:** **From registry** in **Settings > Providers** fetches the ACP registry's list of agents. Installing or updating one downloads it and its icon.

**Update provider CLIs at launch** (off until you turn it on) runs the provider's own update command. So do **Update** and **Update all** for agent programs.

**Who gets it:** The registry at `cdn.agentclientprotocol.com`, the addresses it names, the npm registry, or the Python package index. The provider.

## Buying

Checkout runs on Stripe. Stripe gets your payment details and your email. My server does not receive or store your card details.

After you pay, my server stores your email, a new license key, and three Stripe reference numbers. Resend emails you the key. The page after checkout sends its checkout reference to my server and shows your key and email. That works for 24 hours.

## License server

For each license, the server holds the key, your email, the license status, and the Stripe reference numbers. For each device, it holds the random device ID, the Windows name of the computer, the time of first activation, and the time of the last check.

A change to a license, such as a device release, is recorded with your email and the device details.

To limit abuse, the server counts requests against a keyed hash of the IP address. It does not store the IP address itself.

## Website

Cloudflare hosts `ctrldeck.dev` and sees each page request. The pages load fonts from Google Fonts, so Google sees your IP address and browser details. The site's own code sets no cookies and has no forms. The pages also load Cloudflare Web Analytics, a script from `static.cloudflareinsights.com` that counts page views and measures page speed. It records the page, the site you came from, your country, and your device type. Cloudflare says it uses no cookies or local storage. Download links go to GitHub.

## On your machine

Decks, settings, and logs stay in the app's data folder. The app does not upload your log files. Some log lines leave in a bug report you send, or, if crash reports are on, as recent app messages in a crash report.

API keys you enter go in the Windows credential store. Speech with the default engine runs on your machine. Dictation always runs on your machine.

## How long I keep it

- Bug reports: 30 days in the database. The cleanup runs when the next report arrives, so a report can stay longer if no new report comes in.
- The GitHub issue and the email for a bug report: until I delete them.
- Device records: until you release the device. A device with no check for 30 days is replaced when a new device needs its place. The record of a release keeps a copy of the device details.
- Request counters: about 2 days.

## Your choices

Turn crash reports on or off in **Settings > General**. Turning them off stops new reports. Use the local voice engine to keep audio on your machine.

To get a copy of what I hold about you, to correct it, or to have it deleted, email **license@ctrldeck.dev**. I handle each request by hand.

I don't sell your data, and I don't use it for advertising.

## Other companies

Each company handles what it receives under its own policy.

- [Stripe](https://stripe.com/privacy): payment.
- [Supabase](https://supabase.com/privacy): the license server and bug report storage.
- [Resend](https://resend.com/legal/privacy-policy): email.
- [Sentry](https://sentry.io/privacy/): crash reports.
- [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement): update checks, version checks, downloads, pull requests, and bug report issues.
- [Electron update service](https://github.com/electron/update.electronjs.org): update checks from copies installed with the old installer.
- [Cloudflare](https://www.cloudflare.com/privacypolicy/) and [Google Fonts](https://policies.google.com/privacy): the website.
- The npm registry: downloads and version checks. The Python package index and Hugging Face: downloads.
- The AI providers you sign in to: [Anthropic](https://www.anthropic.com/legal/privacy), [OpenAI](https://openai.com/policies/privacy-policy/), [Google](https://policies.google.com/privacy), [xAI](https://x.ai/legal/privacy-policy), [Cursor](https://cursor.com/privacy), and [OpenCode](https://opencode.ai/legal/privacy-policy).

## Contact

One developer makes Control Deck. It is not a company. Email **license@ctrldeck.dev**.

Control Deck is for adults. The [Terms](https://ctrldeck.dev/terms/) require you to be 18 or older.

## Changes

When this page changes, the date at the top changes.

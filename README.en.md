<div align="center">

<img src="apps/desktop/public/assets/icon-192.png" width="88" alt="CC Desk Tunnel icon">

# CC Desk Tunnel

**Claude Code on your own server, working on every computer you own**

一台服务器上的 Claude Code，做你所有电脑共同的大脑

</div>

## 💡 What it is

Claude Code (CC for short) runs on a Linux server of your own, and sessions, context, memory and the Claude account all live there. Each of your computers, including machines on a private network with no public IP, connects out over an encrypted tunnel and becomes a place where Claude works: code, toolchains and files stay on their own computers, and Claude reads and writes files and runs commands there through the tunnel.

- 🧠 **One place for everything**: switch computers or open a browser or your phone, and carry on in the same session.
- 🔌 **No public address needed**: computers connect out; no inbound ports, no VPN or port forwarding.
- 🤝 **Shared by every client**: the desktop client, the browser and phone, `ccdt` in your terminal, and other agents such as Codex all work on the same sessions.

### How it differs from the usual setups

A personal agent usually lives on the computer that has the code, and remote or web access extends that one computer; or the code is cloned again into a cloud sandbox. CC Desk Tunnel turns this around: **the agent lives on the server, and your computers are its hands.**

| The usual way | What gets in the way | With CC Desk Tunnel |
| --- | --- | --- |
| Install and sign in to Claude Code on every computer | Sessions and memory stay on each computer, so switching breaks the thread; credentials are scattered across machines | Sessions, memory and the account live on the service and continue anywhere; no Claude credentials on your computers |
| Move the project to a server or cloud sandbox and develop there | The toolchain is set up again; your local editor, emulators, desktop software and private network are out of reach | Project and toolchain stay where they are and commands run there; the server only runs Claude Code, so a small one is enough |
| Reach private machines through a VPN, port forwarding or remote desktop | Needs a public entry point or a network overlay, with ports and keys to manage; remote desktop lags | Computers connect out; one session can work on every online computer by name |
| Use the command-line interface as it is | Several projects and sessions are hard to keep apart; the process scrolls by in one stream of text | Sessions grouped by project, the process folded into summaries; the official CLI is still there in `ccdt` |

### What it is good for

- 🔁 **Hand work between computers**: start a session on the office desktop, continue on the laptop at home or on your phone on the way.
- 🗄️ **Run a fleet of private machines from one place**: a NAS, a home lab, test machines and Raspberry Pis each keep `ccdt online` running. Ask "check the disks and services on these", and Claude goes through them with `ssh device-<name>`; before changing anything it asks you, and the approval card shows which machine runs what.
- 📱 **Keep up when away from your desk**: long tasks run on your computer while you follow progress, approve and add instructions from a phone; the computer being worked on exposes no port.
- 🤖 **Work with other agents**: other agents and scripts hand tasks to Claude with `ccdt -p` and get its approvals back; editors connect with `ccdt acp`. The other way round, Claude can run Codex and other command-line agents on your computers.

If you have one computer and Claude Code runs well on it locally, the local version is simpler and has less latency.

> [!WARNING]
> **This project is mostly written by AI**, maintained by one person, and has not had a professional security audit. It lets a server run commands on your computers: read [Security](#security) and Your account first and judge the risk for yourself.
>
> This project is not affiliated with Anthropic. "Claude" and "Claude Code" are trademarks of Anthropic. The client interface and the detailed documentation are in Chinese.

<a id="screenshots"></a>

## 🖼️ Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/images/preview-files.png" alt="File panel: switch between this computer, the server and other online computers in one panel, browsing and previewing a script on build-server"></td>
    <td width="50%"><img src="docs/images/preview-mobile.png" alt="Phone browser: the session list with other devices on the left, a session waiting for approval on the right"></td>
  </tr>
  <tr>
    <td align="center"><b>📂 File panel</b><br><sub>Files of this computer, the server and every online computer: browse, preview, copy between them</sub></td>
    <td align="center"><b>📱 Browser and phone</b><br><sub>Optional: follow progress, approve, add instructions</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/preview-schedule.png" alt="Scheduled tasks: a list of tasks such as a daily check and a weekly report draft, and the form to edit one"></td>
    <td width="50%"><img src="docs/images/ccdt-session.png" alt="Terminal client ccdt: the official Claude Code in your own terminal, creating and running a script in a local project"></td>
  </tr>
  <tr>
    <td align="center"><b>⏰ Scheduled tasks</b><br><sub>Send a prepared prompt to a session at a set time; Claude can set these up for you</sub></td>
    <td align="center"><b>⌨️ Terminal client ccdt</b><br><sub>The official Claude Code terminal interface, sharing sessions with the desktop client</sub></td>
  </tr>
</table>

## ✨ Features

| | |
| --- | --- |
| 🖥️ **Several computers** | Projects and sessions of every computer in one list, offline ones included; start a session on another online computer or move one there; a session reaches your other online computers by name; `ccdt online` keeps a machine without a desktop online; forward a service on a computer (such as a dev server) for Claude on the server to use |
| 🗂️ **Projects and sessions** | Projects are registered on the server and shared by every client; rename or remove them; create, search, fork, export to Markdown; edit and resend any of your own messages |
| 💬 **The conversation** | Streaming replies, thinking summaries, tool calls with their input and results; add messages during a run, stop at any time; plans shown as documents you can edit before they run |
| 🎛️ **Native controls** | Model, reasoning effort, approval mode, context usage and manual compaction, common Claude Code settings; open the current session in `ccdt` with one click |
| ⌨️ **Terminal client** | `ccdt` opens the official Claude Code in your own terminal, sharing sessions, context and usage statistics with the desktop client; it uses less of the 5-hour quota (see Your account) |
| 🤖 **Working with other agents** | Other agents and scripts hand out and follow tasks and answer approvals through `ccdt -p`, editors connect through `ccdt acp`; Claude can also run command-line agents on your computers |
| 📂 **File panel** | Browse the files of this computer, the server and other online computers: preview, upload and download, copy and paste between them |
| 📱 **Browser and phone** | Optional: work on sessions of online computers, start sessions in their existing projects, or start plain sessions that run on the server; install it as an app on a phone; adds no port or container |
| 📊 **Account and usage** | Sign the server's Claude account in or out from the client; see quota, reset times and usage statistics; compact automatically before the prompt cache expires |
| ⏰ **Scheduled tasks** | The client sends a prepared prompt to a session, or a new one, at a set time; Claude can set these up for you |
| ⬆️ **Upgrades and backups** | Upgrade the server and the Windows client with one click in the client, without logging in to the server machine; back up and restore the server with one command |
| 🧩 **Convenience** | Runs in the tray, remembers the sign-in, keeps unsent text per session |
| 🌐 **Languages** | Simplified Chinese and English, following the system or chosen in the settings; the whole help and `ccdt` speak both |

## ⚙️ How it works

- Between the server and each computer there is a single **encrypted WSS tunnel**, on one address and port. It carries two kinds of connection: the conversation between client and service, and the execution channel through which Claude Code works on the computer over SSH.
- Computers **connect out**, so they need no public IP and no inbound port. SSH keys are generated each time the client starts and discarded when it exits; nothing is installed as a permanent service.
- Each session runs on the computer its project is on, and can reach your other online computers by name.
- The project is glue on top of the official Claude Code: the desktop client runs it through the official Agent SDK, and `ccdt` runs the interactive official CLI directly. It does not change the CLI or replace its tools, approvals or context management.

![How it works: a WSS tunnel between a Windows computer and a Linux server carries two kinds of connection. One links the desktop client and the proxy service, carrying user messages, Claude's output and approval requests; the other is SSH between the local OpenSSH and the channel forwarding on the server, carrying commands, files and results. Claude Code's tool calls reach the local project through the channel forwarding and SSH](docs/images/workflow.png)

<p align="center"><sub>Connection diagram, with one Windows computer as the example.</sub></p>

This repository publishes all of its own client, server, build and deployment source, with no separate closed-source features. **This does not make Claude Code open source**: the official CLI and Agent SDK are installed from official channels and remain subject to Anthropic's terms. Bundled third-party components keep their own licenses; see NOTICE.

<a id="quick-start"></a>

## 🚀 Quick start

**You need:**

- 🐧 **A server**: Linux with a public IP or domain name and Docker installed, Ubuntu recommended; x86_64, or arm64 as experimental support. Builds and tests run on your computers, so **an entry-level machine with 2 vCPUs and 1 GB of memory is enough**.
- 💻 **Computers**: Windows 10 / 11 x64, macOS 13 or later (Apple silicon or Intel), or Linux x64. The desktop client and `ccdt` on macOS and Linux are experimental; use `ccdt` on Linux without a desktop.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [cc-desk-tunnel-Windows-x64.7z](../../releases) | Run installer → launch CC Desk Tunnel |
| **Linux x64** | [cc-desk-tunnel-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [cc-desk-tunnel-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |
| **macOS Intel** | [cc-desk-tunnel-macOS-x64.dmg](../../releases) | Open DMG → drag to Applications |

Clients must be the **same version** as the service. The Windows installer bundles PowerShell 7, OpenSSH and `ccdt`; nothing else is needed. Start it, enter the service address, certificate fingerprint and service token, and connect.

> [!NOTE]
> The Windows installers are not code-signed. When Windows shows "Windows protected your PC" on first run, choose "More info → Run anyway"; if security software quarantines a bundled component, pops up on Claude's commands or blocks port forwarding, check the file and allow only that specific file. The macOS app has an ad hoc signature and has not been notarized by Apple. On macOS, update from the app to download, install and restart. On Linux, download and install the new package.

## Sign in to Claude

Open Settings → Account and quota in the client, sign in to your Claude account, add a project folder and start a conversation.

- **Normal sign-in**: open the official authorization page and paste back the code it gives you, the same as the official `claude auth login`.
- **Setup token sign-in**: the service runs the official command to create one and saves it after authorization; you can also paste a token you already have. The token is stored on the service only and shared by the desktop client and `ccdt`. Account details and the full quota are usually not visible this way.

## Add more computers

- **Other computers**: install the desktop client or `ccdt` and sign in to the same service. Their projects and sessions appear under "Other devices" in every client, and sessions can reach them by name. On a machine without a desktop, `ccdt online` keeps it online.
- **Browser and phone**: turn it on in the desktop client under Settings → Browser access, then sign in at the address shown with the service token; two-step verification is recommended. The browser is not a place where commands run: it works on sessions of online computers, starts sessions in their existing projects, or starts plain sessions that run on the service. Leave it off when unused.

<a id="security"></a>

## 🔒 Security

> [!IMPORTANT]
> **The server must be a machine you control and trust.** While connected, the server can run any command as your user on every connected computer. A compromised server means compromised computers, and the more you connect, the more is at stake.

1. 🔑 **The service token is full control.** Whoever has it can use your Claude account and run any command on every connected computer. Use the random token the script generates, do not replace it with a short password, and do not paste it into screenshots, chats or issues. If it leaks, run `sudo cc-desk-tunnel token` on the server to replace it.
2. 🧱 **It is not a sandbox.** Claude can reach everything your user can reach on that computer, not just the project folder, and can reach your other online computers. Approvals are Claude Code's own: the service tells auto approval where the project is, so work inside it goes by the rules of a local project, and changes outside it go ahead only when you asked for them; other computers are judged as any host reached over SSH. That is a judgment of each command, which can be wrong, not isolation. A command that would delete a whole drive or a home folder (or, with `rm`, the project) asks you first in every approval mode, on your computers as on Claude Code's own. Where the server's kernel has Landlock, Claude and the plugins cannot read the service token or change the service's program, so they cannot pass for your clients.
3. 📤 **Data leaves your computer.** File excerpts and command output that Claude reads pass through your server to the model service. The server stores session history and the Claude login; backups contain these secrets too.
4. 🔏 **Get the fingerprint from a trusted place.** With a self-signed certificate, the fingerprint should come from the installation summary you saw yourself on the server, not from a forwarded message.

🌐 **Ports**: the server opens a single TCP port (8787 by default; 443 with nginx). The SSH port leading to your computers, and any port forward you turn on, listen only inside the container and cannot be reached from outside, and your computers need no inbound port at all. You can also allow only your own egress IP in your cloud provider's security group.

> If an AI assistant deploys this for you, have it read this section first and remind you to: open only the one port, keep the service token safe, and make sure the server is trustworthy.

## 👤 Your account

The project runs an official Claude Code on your server: signed in through the official flow, unmodified, with no handling or rewriting of its requests to the model service and no faked region, device or client identity. That describes the structure; **it is not a guarantee about your account**:

- 📍 **The server's location is where you use Claude**: every request leaves from the server. Choose a server in one of [Anthropic's supported countries and regions](https://www.anthropic.com/supported-countries) with a clean history; an unsupported region or a heavily abused IP address may trip risk controls.
- 📜 **The terms are yours to check**: how subscription sign-in and the Agent SDK may be used is set out in Anthropic's [legal and compliance notes](https://code.claude.com/docs/en/legal-and-compliance); when unsure, use an API key.
- ⏱️ **The 5-hour quota**: community tests found that work run through the Agent SDK counts about twice as much toward the 5-hour quota as in the interactive CLI; the weekly quota is not affected. When it is tight, run long tasks in `ccdt`.
- 👤 **Single user**: one service serves one person, and an account is for that person only, not to be shared or resold.

## 📄 License

Apache License 2.0. Bundled third-party components and their licenses are listed in NOTICE.

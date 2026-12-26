<a href="https://zarc.space"><img src="https://zarc.space/img/github-banner.svg?v=2" alt="Zach, founder of zarc: backend developer in Ireland, building V2 of iDevice Panic Log Analyzer" width="100%"></a>

<p align="center">
  <a href="https://zarc.space"><img src="https://img.shields.io/badge/zarc.space-0b0320?style=for-the-badge&labelColor=00e5ff" alt="zarc.space"></a>
  <a href="mailto:zach@zarc.space"><img src="https://img.shields.io/badge/zach@zarc.space-0b0320?style=for-the-badge&labelColor=ff3ea5&color=0b0320" alt="Email zach@zarc.space"></a>
  <a href="https://instagram.com/z4ch_00"><img src="https://img.shields.io/badge/@z4ch__00-0b0320?style=for-the-badge&logo=instagram&logoColor=ffd400" alt="Instagram @z4ch_00"></a>
  <a href="https://panicloganalyzer.com"><img src="https://img.shields.io/badge/Panic_Log_Analyzer-0b0320?style=for-the-badge&logo=apple&logoColor=7af3ff" alt="iDevice Panic Log Analyzer"></a>
</p>

## Hey, I'm Zach 👋

I founded **[zarc](https://zarc.space)**, a small software company in Ireland. I build tools that start fast, use little memory and stay up. Most of my work is on the backend: services, APIs, and the servers they run on, which I also look after myself.

> [!NOTE]
> **Right now:** building V2 of **[iDevice Panic Log Analyzer](https://panicloganalyzer.com)**. [Wayne](https://github.com/waynebonc) created the app and is its main developer. V2 isn't released yet: PanicNet is invite-only for testers for now.

---

## 🔧 iDevice Panic Log Analyzer · V2

<a href="https://panicloganalyzer.com"><img src="https://panicloganalyzer.com/site-static/img/app-overview.png" alt="iDevice Panic Log Analyzer reading an iPhone over USB and naming the faulty part" width="100%"></a>

When an iPhone keeps restarting, it writes a panic log saying why. The catch: the same panic code points to a different part on each iPhone model. The app reads the log for that exact model and names the part to test first, so a repair starts with the right part instead of a guess.

The free 1.x versions, up to 1.7.4, are on [Wayne's GitHub](https://github.com/waynebonc/iDeviceLogAnalyzer-public). For V2 I'm building four pieces:

| Piece | What it does | Built with |
|---|---|---|
| 🖥️ **Windows app** | Gets panic logs off a phone by cable, without a cable when Stolen Device Protection is on, or from `.ips` files, and explains each one | C#, WPF, .NET |
| 🧠 **PanicNet** | The diagnosis service. It learns from repairs that were solved, so its answers get better with every fixed phone. **Invite-only for testers right now** | Python, Flask, SQLite |
| 🔑 **Licensing and billing** | Licence keys, subscriptions, a client portal, and the update feed the app installs from | Python, Stripe |
| 🌐 **Website** | Repair guides, a panic code reference and a page for each iPhone model | Flask, Jinja, plain CSS and JS |

### ✨ Full feature list

Also on the site: [panicloganalyzer.com/features](https://panicloganalyzer.com/features).

#### 📲 Getting the logs off the phone

- **By cable.** Plug the iPhone in and tap Trust. The app pairs with it and reads every panic log in the phone's crash reports, including the `Panics` and `Retired` folders where recent iOS versions move them.
- **Without a cable, for Stolen Device Protection.** When the phone won't trust a computer, press **Open Assistant**. The app shows a QR code and a short code. Scan it with the iPhone's camera, copy the log from *Analytics Data* in Safari and tap **Paste and send**. It reaches the app through PanicNet in a couple of seconds.
  - An animated guide in the assistant shows each tap.
  - The code stays valid while the app is waiting, so a phone stuck in a restart loop can try again after every restart.
  - The log is saved under the phone's model, like one read by cable.
- **From files.** Drag `.ips` or `.txt` panic logs anywhere onto the window, or use **Import from Files**. Imported logs are filed under the iPhone model they name.
- **No fighting over the phone.** iTunes and 3uTools both grab a connected iPhone. The app can stop them launching. It runs without admin rights, which keeps drag and drop working on Windows 10, and asks for admin only for the moment it closes 3uTools' service.

#### 🔍 Reading a panic

- **Overview tab.** The issues found in the log, with the raw panic text next to them.
- **PanicNet tab.** The parts to test, ranked, each with a percentage, so you know how far to trust it. Parts that are certain together show as one repair (*Battery + Charging port*), not a list to pick from.
- **Per model, per iOS version.** The same panic code means a different part on different iPhones. PanicNet only uses repairs confirmed on that model.
- **Report the fix.** Fixed the phone? Tick the part, or type several at once, add a note and send. A person reviews every report before it's used, or it goes straight in when technicians agree.

#### 💾 Keeping your logs

- **Nothing gets lost.** A phone can wipe its panic logs when it restarts, so every log read off a phone is also saved on the PC until you delete it.
- **Filed by iPhone model,** and kept separately for each licence.
- **Save, export or delete** one log, **save all**, or **export all to a .zip**. Deleting a copy on the phone keeps the one on the PC, and the other way round.
- **Share my logs for training** (optional). Sends each log read off a phone to PanicNet once, so the model sees every panic, not only the ones you open. The app remembers what it sent by hash, without keeping any log content.

#### 🧩 The app itself

- **Light, dark, or follow Windows.** Every open window repaints straight away.
- **Updates itself** over HTTPS, and shows *What's new* for every version since the one you last ran.
- **Welcome and terms** once per major version.
- **Windows 10 and 11.**

#### 🔑 Licence and account

- **One licence, one computer.** A licence locks to a hashed ID of the PC, made from its machine ID, CPU and motherboard serial. The raw values are never sent.
- **The key survives a reinstall.** It's kept in your Windows user profile, so wiping the app's settings doesn't lose it.
- **Client portal.** Plan, renewal date, invoices and card, and moving the licence to another computer yourself.
- **Buy online.** Monthly or yearly through Stripe, with the key shown as soon as you've paid and emailed to you. Cancel any time.
- **EU and UK withdrawal form** for a refund within 14 days.

#### 🔐 Security

- **Encrypted envelope for every API call,** with a new session key every 15 minutes (forward secrecy). A recording of the traffic can't be read later, even with the server's long-term key.
- **The server's key is pinned.** Release builds only talk to the real PanicNet, so a look-alike server can't approve a licence.
- **Licence checks keep running.** Every 5 minutes the app checks its licence. A revoked, expired or moved licence locks it straight away, while a server outage of up to 24 hours doesn't.
- **reCAPTCHA** on the portal sign-in and the public forms.

#### 🧠 PanicNet, behind the scenes · invite-only for testers

- **Five ways to answer, in order:** a confirmed fix on this model and iOS version, the same fault on another iOS version, a code made of several known faults, the closest solved panic by its text, or an honest *no data yet*.
- **Review inbox.** Every case stays there until a person confirms what fixed the phone.
- **A code library** for each iPhone model.
- **V1 and V2 run side by side,** and the dashboard switches every app between them.
- **Admin dashboard** for licences, payment links, billing, release notes, the update source and refund requests.

#### 🌐 The website

- **15 repair guides:** restarting, won't turn on, overheating, restart loops and more.
- **38 panic code pages,** each with the part it points to.
- **19 iPhone model pages** with that model's codes.
- Pricing, help, downloads, *What's new*, and `llms.txt` for AI search.

### 🗺️ How everything fits together

**1 · From a restarting iPhone to the part to test**

```mermaid
flowchart TB
    subgraph bench["🔧 Repair bench"]
        direction LR
        phone["📱 iPhone<br/>by cable"]
        safari["🧭 iPhone with Stolen<br/>Device Protection<br/>Safari"]
        files["📄 .ips / .txt files"]
    end

    subgraph app["🖥️ Windows app · C# · WPF"]
        direction LR
        reader["Log reader<br/>USB · pairing"]
        assistant["SDP assistant<br/>QR code · waits for the log"]
        saved[("Saved logs<br/>filed by model")]
        viewer["Overview + PanicNet tabs<br/>parts ranked with %"]
        report["Report the fix"]
    end

    subgraph pn["🧠 PanicNet · Python · Flask · invite-only"]
        direction LR
        drop["Phone drop page<br/>/p/CODE"]
        api["🔐 Encrypted API<br/>PNX2"]
        diag["Diagnosis<br/>same model only<br/>5 steps"]
        inbox["📥 Review inbox"]
        solved[("Solved repairs<br/>+ code library")]
    end

    phone --> reader --> saved
    files -- "drag and drop" --> saved
    safari -- "paste and send" --> drop -- "log" --> assistant --> saved
    saved --> viewer -- "panic log" --> api --> diag
    solved -- "what fixed it before" --> diag
    diag -- "every case" --> inbox
    report -- "the part that fixed it" --> inbox
    inbox -- "confirmed by a reviewer" --> solved
```

**2 · Licences, payments and updates**

```mermaid
flowchart LR
    buyer["🧑 Customer"] -- "buys monthly or yearly" --> stripe["💳 Stripe"]
    stripe -- "webhooks" --> billing["Billing"] --> licences[("🔑 Licences<br/>one computer each")]
    buyer -- "invoices · card · move computer" --> portal["👤 Client portal"] --- licences
    app["🖥️ Windows app"] -. "licence check every 5 min<br/>encrypted" .-> licences
    app -. "HTTPS" .-> feed["📦 Update feed"]
    app -. "after an update" .-> notes["📝 What's new"]
    admin["🛠️ Admin dashboard"] --- licences
    admin --- feed
    admin --- notes
    site["🌐 panicloganalyzer.com<br/>guides · panic codes · models"] --> buyer
```

<details>
<summary><b>3 · One repair, step by step</b></summary>

```mermaid
sequenceDiagram
    autonumber
    actor Tech as 🔧 Tech
    participant Phone as 📱 iPhone
    participant App as 🖥️ App
    participant PN as 🧠 PanicNet
    actor Rev as 👩‍🔧 Reviewer
    alt By cable
        Tech->>Phone: Plug in and tap Trust
        App->>Phone: Read the crash reports
        Phone-->>App: Panic logs
    else Stolen Device Protection is on
        Tech->>App: Open Assistant
        App-->>Tech: QR code and short code
        Tech->>Phone: Scan it, copy the log in Safari
        Phone->>PN: Paste and send
        App->>PN: Is the log there yet? (every 2 s)
        PN-->>App: The log
    end
    App->>App: Save the log under the phone's model
    App->>PN: Panic log, in the encrypted envelope
    PN->>PN: Look only at repairs on this model
    PN-->>App: Parts to test, each with a %
    Tech->>App: Report the fix
    App->>PN: The part that fixed it
    Rev->>PN: Confirm in the review inbox
    Note over PN: The next phone with this panic gets a better answer
```

</details>

**Windows 10 and 11** · from **€11.11 a month** · [Pricing](https://panicloganalyzer.com/pricing) · [Panic codes](https://panicloganalyzer.com/panics) · [Repair guides](https://panicloganalyzer.com/guides) · [Download](https://panicloganalyzer.com/download)

---

## 📼 zarc.space

[My site](https://zarc.space). One small Go binary with every page, font and image built in, so there's nothing else to deploy and nothing to install on the server. The menu is a VHS deck that fast-forwards as you scroll, and there's a working shell in the browser too: type `help`.

## 🗄️ Home lab

Everything above runs on hardware I look after myself:

- **Dell PowerEdge R730** running **Proxmox VE**, with each service in its own container
- **nginx** in front of it all, with HTTP/2, compression and Let's Encrypt certificates that renew on their own
- **My own mail server**: Postfix, Dovecot, rspamd and Roundcube, with DKIM, SPF and DMARC for both domains
- **Backups before every change**, health checks after, and an automatic roll-back if something breaks

---

## 🛠️ What I write in

| | Language | What I use it for |
|:-:|---|---|
| ![Go](https://img.shields.io/badge/-00ADD8?style=flat-square&logo=go&logoColor=white) | **Go** | Services, APIs and CLIs. My first choice when speed and one small binary matter |
| ![C](https://img.shields.io/badge/-A8B9CC?style=flat-square&logo=c&logoColor=black) | **C** | Systems code, close to the metal |
| ![C++](https://img.shields.io/badge/-00599C?style=flat-square&logo=cplusplus&logoColor=white) | **C++** | Performance-critical software |
| ![C#](https://img.shields.io/badge/-239120?style=flat-square&logo=csharp&logoColor=white) | **C#** | Desktop and service apps, like Panic Log Analyzer |
| ![Rust](https://img.shields.io/badge/-000000?style=flat-square&logo=rust&logoColor=white) | **Rust** | Safe, fast, concurrent systems |
| ![Python](https://img.shields.io/badge/-3776AB?style=flat-square&logo=python&logoColor=white) | **Python** | Automation, data and services like PanicNet |
| ![JavaScript](https://img.shields.io/badge/-F7DF1E?style=flat-square&logo=javascript&logoColor=black) | **JavaScript** | Web interfaces and tooling |
| ![Java](https://img.shields.io/badge/-ED8B00?style=flat-square&logo=openjdk&logoColor=white) | **Java** | Enterprise and backend services |

**Also work with**

![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white)
![nginx](https://img.shields.io/badge/nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## 🧠 How I work

- **Small and fast.** One binary beats a pile of dependencies. A page should load before you notice it loading.
- **Systems that stay up.** Back up first, check after, and always keep a way back.
- **Plain words.** An error message should say what happened and what to do next.
- **Neural nets.** I like seeing how far a model can go on real data, like the repairs PanicNet learns from.

---

<p align="center">
  Want to work together, or need help with the app?<br>
  Email <a href="mailto:zach@zarc.space">zach@zarc.space</a> · <a href="https://panicloganalyzer.com/help">Panic Log Analyzer help</a><br><br>
  <sub>Formerly @ZachC137 (that account is closed)</sub>
</p>

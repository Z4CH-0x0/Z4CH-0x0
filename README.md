
<a href="https://zarc.space"><img src="https://zarc.space/img/github-banner.svg" alt="Zach, founder of zarc: backend developer in Ireland, building V2 of iDevice Panic Log Analyzer" width="100%"></a>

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
| 🖥️ **Windows app** | Pulls panic logs straight off a phone over USB, or opens `.ips` files you drop in, and explains each panic in plain words | C#, WPF, .NET |
| 🧠 **PanicNet** | The diagnosis service. It learns from repairs that were solved, so its answers get better with every fixed phone. **Invite-only for testers right now** | Python, Flask, SQLite |
| 🔑 **Licensing and billing** | Licence keys, subscriptions, a client portal, and the update feed the app installs from | Python, Stripe |
| 🌐 **Website** | Repair guides, a panic code reference and a page for each iPhone model | Flask, Jinja, plain CSS and JS |

<details open>
<summary><b>How the pieces fit together</b></summary>

```mermaid
flowchart LR
    subgraph bench["🔧 On the repair bench"]
        phone["📱 iPhone<br/>panic logs"]
        ips["📄 .ips file"]
        app["🖥️ Windows app<br/>C# · WPF"]
    end

    subgraph server["🗄️ PanicNet server · invite-only testing"]
        api["🔐 API<br/>encrypted envelope"]
        diag["🧠 Diagnosis<br/>per model and iOS"]
        inbox["📥 Review inbox"]
        db[("Solved repairs<br/>SQLite")]
    end

    subgraph account["🔑 Accounts"]
        lic["Licence keys<br/>one computer each"]
        stripe["💳 Stripe<br/>subscriptions"]
        portal["Client portal"]
    end

    subgraph ship["📦 Delivery"]
        feed["Update feed"]
        web["🌐 panicloganalyzer.com"]
    end

    phone -- "USB" --> app
    ips -- "drag and drop" --> app
    app -- "1 · panic log" --> api
    api -- "2" --> diag
    db -- "3 · what fixed it before" --> diag
    diag -- "4 · part to test first" --> app
    diag -- "5 · every new case" --> inbox
    inbox -- "6 · fix confirmed" --> db
    app -. "licence check" .-> lic
    stripe -- "payment" --> lic
    portal --- lic
    app -. "updates" .-> feed
    web --- portal
```

**What happens when a phone keeps restarting**

1. The tech plugs the iPhone in, or drops in an `.ips` file. The app pulls the panic logs and reads which model and iOS version they came from.
2. The app sends the log to PanicNet inside an encrypted envelope, with a fresh session key every 15 minutes, so a recording of the traffic can't be read later.
3. PanicNet looks only at repairs confirmed on **the same model**, so a fix learnt on one iPhone never leaks onto another. It tries, in order:

   | Step | When it answers |
   |---|---|
   | ✅ **Confirmed** | This exact fault was fixed on this model and this iOS version |
   | 🔁 **Other iOS** | Fixed on this model on another iOS version. The further away the version, the lower the confidence |
   | ➕ **Combined** | A panic code that adds up several faults, each fixed on its own before. The answer is those parts together |
   | 🔍 **Similar** | No code in the panic: the closest solved panic on this model, by its text. Never shown as certain |
   | ❔ **No data yet** | Nothing known for this model, and it says so instead of guessing |

4. The app shows the part to test first and how sure PanicNet is.
5. Every case lands in the review inbox, whatever the answer was.
6. Once a person confirms what actually fixed the phone, it joins the solved repairs, so the next phone with that panic gets a better answer.

Licences are bought through Stripe, lock to one computer, and can be moved from the client portal. The app installs and updates itself from the update feed.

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

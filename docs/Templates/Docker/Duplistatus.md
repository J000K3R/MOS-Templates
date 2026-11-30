---
title: 🗄️ Duplistatus
layout: default
parent: 🐳 Docker
grand_parent: 🗂️ Templates
nav_order: 54
---

# 🗄️ Duplistatus

<img src="https://raw.githubusercontent.com/J000K3R/MOS-Templates/main/icons/duplistatus.png" width="80" />

**duplistatus** is a monitoring dashboard for **Duplicati** backups. Every Duplicati
instance (server, NAS, Windows PC …) sends its backup report to duplistatus after each
run, so you see the status of all machines and jobs at a glance: green, warning or error.

It also detects **overdue backups** (a job that did not run at all) and can notify you via
**ntfy** or **email**, including an optional **daily summary**.

🏷️ **Category:** Monitoring

🐳 **Image:** `wsjbr/duplistatus:latest`

---

## 🔗 Links

| | |
|---|---|
| 📦 **Project** | [github.com/wsj-br/duplistatus](https://github.com/wsj-br/duplistatus) |
| 📚 **Docs** | [wsj-br.github.io/duplistatus](https://wsj-br.github.io/duplistatus/) |
| 🐛 **Support** | [GitHub Issues](https://github.com/wsj-br/duplistatus/issues) |

---

## 🌐 Ports

| Port | Protocol | Description |
|---|---|---|
| `9666` | TCP | Web interface & API (`/api/upload` receives the Duplicati reports) |

---

## 💾 Volumes

| Host Path | Container Path | Mode | Description |
|---|---|---|---|
| `/mnt/cache/appdata/duplistatus` | `/app/data` | RW | SQLite database, users & settings. Host folder must be chowned to 500:500 to match the `--user 500:500` override. |

---

## ⚙️ Environment Variables

| Variable | Default | Description |
|---|---|---|
| `TZ` | `Europe/Vienna` | Timezone (overdue checks & daily summary) |

---

## 🚀 Quick Start

1. Create the data folder and fix permissions:
   ```bash
   mkdir -p /mnt/cache/appdata/duplistatus
   chown -R 500:500 /mnt/cache/appdata/duplistatus
   ```
2. Open the **MOS Hub**, search for **Duplistatus** and click **Install**
3. Open `http://your-server-ip:9666`
4. Log in with the default account **admin** / **Duplistatus09** – you must change the password on first login
5. Configure Duplicati (see below) and run a backup – the job appears automatically

---

## 🔗 Connect Duplicati

Add these **advanced options** to every Duplicati backup job
(or once under **Settings → Default options** to apply them to all jobs):

| Option | Value |
|---|---|
| `send-http-json-urls` | `http://your-server-ip:9666/api/upload` |
| `send-http-log-level` | `Information` |
| `send-http-max-log-lines` | `500` |

> ⚠️ **Note:** Use the **IP address** of the host running duplistatus – not `localhost`.
> Inside the Duplicati container, `localhost` is the Duplicati container itself.

> 💡 **Older Duplicati (< 2.0.9.106):** use `send-http-url` instead of `send-http-json-urls`
> and additionally set `send-http-result-output-format` to `Json`.

---

## 🔔 Notifications & Overdue Detection

- Set the **expected backup interval** per job – duplistatus warns if a backup is overdue
- Notifications via **ntfy** and **SMTP email**, filterable per job (all / warnings / errors)
- Optional **daily summary email** for all jobs

---

> 💡 **Tip:** Create a separate account with the **User** role (not Admin) for people who
> only need to check whether the backups are green.

> 🔒 **Security Tip:** duplistatus shows machine names, job names and paths.
> Keep it in your LAN or behind a VPN instead of exposing it to the internet.

> 💡 **Tip:** Run duplistatus on a **different machine** than the one being backed up –
> if your main server fails, the dashboard is still available.

> 📚 **For more information:** Visit the [duplistatus documentation](https://wsj-br.github.io/duplistatus/)
> for API keys, IP allowlists and advanced configuration.

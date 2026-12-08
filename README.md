<div align="center">

# ⚡ TG ID BAN — OTP REQUEST TOOL

**Code Name:** `NETPULSE_NEXA_CORE` · **Developer:** **Dev by MUBIN BRO**

[![Python](https://img.shields.io/badge/Python-3.10%2B-00F59B?style=for-the-badge&logo=python&logoColor=05080F)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/Platform-Termux%20%7C%20Linux-00D8FF?style=for-the-badge&logo=android&logoColor=05080F)](https://termux.dev/)
[![Status](https://img.shields.io/badge/Status-Active-FF2A5F?style=for-the-badge)](#)

---

### 🔗 Community & Updates
**Telegram Channel:** [https://t.me/hello_join_our_chennel](https://t.me/hello_join_our_chennel)

</div>

## ✨ Features

* **Session-Only Proxy Handler:** Supports `http://`, `https://`, `socks4://`, `socks5://`, and extracts proxy URLs from pasted `curl` commands without saving proxies to disk.
* **Controlled Concurrency:** Uses `threading.Semaphore` and `requests.Session` with configurable request counts and safe `Ctrl+C` shutdown.
* **Styled CLI Interface:** ANSI color output, banner, and interactive prompts for Termux and desktop terminals.

## 📦 Installation (Termux / Linux)

```bash
git clone [https://github.com/](https://github.com/)<your-username>/tg-otp-tool.git
cd tg-otp-tool
pip install -r requirements.txt
python3 tg_ban.py

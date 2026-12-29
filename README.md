# GEMINIX v2.0.0
![geminix preview](geminix.jpg)

<p align="center">
  <strong>Cyberpunk Neon Chat Bot – Powered by Gemini API</strong><br>
  <em>"Your terminal AI companion, glowing in the dark." – Mr.X</em>
</p>

## Introduction
GEMINIX is a stylish terminal-based AI assistant with a cyberpunk neon theme. It lets you chat interactively with a large language model, keeps conversation history, manages free quota and personal API keys, and provides automatic bot status detection on startup—all from the comfort of your terminal. Built with Python and powered by the Gemini API, GEMINIX runs smoothly on **Termux (Android)**, Linux, Windows, and macOS—**no root required**.

## Installation
```bash
$ pkg update -y && pkg upgrade -y
$ pkg install git python -y
$ git clone https://github.com/Whomrx666/geminix.git
$ cd geminix
$ python3 install.py
```

## Run manually
```bash
$ python3 geminix.py
```

## Features
- **Interactive Chat** – Talk to the AI with real-time responses and conversation memory (last 10 message pairs).
- **Free Quota System** – 3 free chats per device using the built-in temporary API key; afterwards you must use your own Gemini API key.
- **Own Gemini API Key Support** – Enter your own key from Google AI Studio (`gemini-2.5-flash`, up to 4096 max tokens) to chat without limits.
- **Secure State Storage** – Usage counter and saved API key are stored privately in `~/.geminix/state.json` (mode `0600`).
- **Bot Status Detection** – Automatically verifies the API key on startup with Retry / Continue / Quit options.
- **Reset History** – Clear chat memory anytime from the main menu.
- **Creator Recognition** – GEMINIX answers questions about its creator (Mr.X) automatically in both English and Indonesian.
- **Indonesian Responses** – System prompt instructs the AI to always reply in Bahasa Indonesia.
- **Author Info Panel** – Displays developer, website, blog, GitHub, Bot, and Market links.
- **Cyberpunk UI** – Neon banner, double-edge panels, progress bars, and responsive layout.
- **Rich & ANSI Fallback** – Works with or without the `rich` library.
- **Automatic Retry** – Handles timeouts, connection errors, and HTTP 429/5xx with 3 retries and exponential backoff.
- **Multi-Platform** – Automatically detects Termux (Android), Linux, Windows, and macOS.
- **Easy Exit** – Press Ctrl+C anytime for a stylish goodbye.

## Menu Options
| #  | Option | Description |
|----|--------|-------------|
| 1  |  Start Chat | Enter conversation mode with the AI |
| 2  |  Reset History | Clear chat memory |
| 3  |  Author Info | Show developer information and links |
| 4  |  Bot Status | View the startup API check result |
| 5  |  Panduan API Key | Step-by-step guide to get a Gemini API key |
| 6  |  Ubah API Key | Add, replace, or delete your own API key |
| 7  |  About | Detailed information about the tool |
| 8  |  Help | User guide, chat commands, and FAQ |
| 9  |  Exit | Quit the program |

## In-Chat Commands
| Command | Action |
|---------|--------|
| `menu` / `back` | Return to the main menu |
| `exit` / `quit` / `leave` | Exit GEMINIX gracefully |
| `Ctrl+C` | Safe interrupt and stylish farewell |

## API Key Setup Guide
1. Open [https://aistudio.google.com/apikey](https://aistudio.google.com/apikey) in your browser.
2. Log in with your Google account.
3. Click **Create API key** and copy the generated key.
4. Return to GEMINIX and choose menu option **6 (Ubah API Key)**.
5. Paste your key (input is hidden) and press Enter.
6. To remove a saved key, type `hapus` when prompted.

*Saved key location:* `~/.geminix/state.json`  
*User Key Endpoint:* `https://generativelanguage.googleapis.com/v1beta/openai/chat/completions`  
*Displayed Model:* `gemini-2.5-flash`

## Instructions
1. **Install** the tool using the commands above.
2. **Run** `python3 geminix.py` to start.
3. **Wait for startup check** – GEMINIX verifies the API key once at launch. If offline, press `R` to retry, `C` to continue, or `Q` to quit.
4. **Chat** – choose option `1` to begin a conversation. You get 3 free chats per device; once exhausted, you will be prompted to enter your own Gemini API key.
5. **Manage key** – use option `5` for the guide and option `6` to change or delete your key.
6. **Check status** – use option `4` to view the stored API status without making a new request.
7. **Reset memory** – use option `2` to clear chat history.
8. **Exit** – choose option `9` or press Ctrl+C anytime.

## Observation
This tool is intended for **educational and personal use only**. The built-in temporary API key is provided for limited demonstration (3 free chats per device); replace it with your own Gemini API key for continued use. The author is not responsible for any misuse, API abuse, quota exhaustion, or consequences arising from the use of this tool.

### Original Author
<a href="https://github.com/Whomrx666"><img src="https://img.shields.io/badge/Original-Author-brightgreen.svg" alt=""/></a>

### <<< If you copy, then give me the credits >>>

## CONNECT WITH ME :

[![Website](https://img.shields.io/badge/WEBSITE-VISIT-red?style=for-the-badge&logo=google-chrome)](https://whomrx.pages.dev)<br>
[![Blog](https://img.shields.io/badge/BLOG-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrxhackers.blogspot.com)<br>
[![Twitter](https://img.shields.io/badge/TWITTER-FOLLOW-red?style=for-the-badge&logo=x)](https://twitter.com/whomrx666)<br>
[![WhatsApp](https://img.shields.io/badge/WHATSAPP-CHATME-red?style=for-the-badge&logo=whatsapp)](https://wa.me/6285926601133?text=Halo%2C%20Mr.X)<br>
[![Facebook](https://img.shields.io/badge/FACEBOOK-LIKE-red?style=for-the-badge&logo=facebook)](https://www.facebook.com/whomrx.666)<br>
[![Telegram](https://img.shields.io/badge/TELEGRAM-CONNECT-red?style=for-the-badge&logo=telegram)](https://t.me/Whomr_X)<br>
[![Gmail](https://img.shields.io/badge/GMAIL-CONTACT-red?style=for-the-badge&logo=gmail)](mailto:whomrx666@gmail.com)<br>
[![TikTok](https://img.shields.io/badge/TIKTOK-FOLLOW-red?style=for-the-badge&logo=tiktok)](https://www.tiktok.com/@whomr.x)<br>
[![Bot](https://img.shields.io/badge/BOT-VISIT-red?style=for-the-badge&logo=probot)](https://whomrx-bot.pages.dev)<br>
[![Market](https://img.shields.io/badge/MARKET-VISIT-red?style=for-the-badge&logo=shopify)](https://whomrx-market.pages.dev)

**If you want to donate, click on the button**<br>
<a href="https://saweria.co/whomrx"><img title="Donate" src="https://img.shields.io/badge/Donate-GEMINIX-yellow?style=for-the-badge&logo=github"></a>

---

<p align="left">
  <img src="https://img.shields.io/badge/Thank_you_for_visiting!-808080?style=for-the-badge&logo=github" alt="Thanks badge"/>
</p>
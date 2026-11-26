<div align="center">

# 📢✨ NoticeBandhu — College Notice, Made Simple ✨📢

### *Paste a notice, get What, Last Date, Fees and Who Must Act — in simple English, Bengali and Hindi, with parent audio.*

![NoticeBandhu](https://img.shields.io/badge/📢_NoticeBandhu-v1-16A67A?style=for-the-badge)
![No API](https://img.shields.io/badge/No_API-✅-16A67A?style=for-the-badge)
![No Server](https://img.shields.io/badge/No_Server-✅-16A67A?style=for-the-badge)
![100% Free](https://img.shields.io/badge/100%25_Free-✅-16A67A?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

**College notice, made simple — for first-generation students and their parents.**

[![Live Site](https://img.shields.io/badge/🌐_Live_Site-aryancodes--dev.github.io-16A67A?style=for-the-badge)](https://aryancodes-dev.github.io/noticebandhu/)
[![GitHub](https://img.shields.io/badge/GitHub-aryancodes--dev-181717?style=for-the-badge&logo=github)](https://github.com/aryancodes-dev/noticebandhu)
[![Portfolio](https://img.shields.io/badge/🌐_Portfolio-aryancodes--dev.github.io-0B1220?style=for-the-badge)](https://aryancodes-dev.github.io/)

</div>

---

## 📑 Table of Contents

- [✨ What is NoticeBandhu?](#-what-is-noticebandhu)
- [😟 The Problem](#-the-problem)
- [🎯 What v1 Does](#-what-v1-does)
- [🚀 How to Use](#-how-to-use)
- [🧪 Try the Example](#-try-the-example)
- [🛠️ Tech Stack](#️-tech-stack)
- [📁 Project Structure](#-project-structure)
- [🔒 Privacy & Honest Limits](#-privacy--honest-limits)
- [🤝 Contributing](#-contributing)
- [💜 Credits](#-credits)

---

## ✨ What is NoticeBandhu?

<div align="center">

| 📢 | 📅 | 💰 | 👨‍👩‍👦 |
|:---:|:---:|:---:|:---:|
| **What is it?** | **Last date?** | **How much?** | **Who must act?** |

</div>

**NoticeBandhu answers those 4 questions from pasted notice text — in simple words, with a parent audio button and a WhatsApp-ready message.**

```
Paste a long college notice  →  NoticeBandhu  →  ✅ What?  📅 Last date?  💰 Fees?  👤 Who must act?
```

> **No API, no server, 100% free.** 💚

---

## 😟 The Problem

Colleges send **long, dense English notices** on WhatsApp as PDFs / photos.

First-generation students — and their parents, who must pay the fees or sign — often **can't decode** them:

> *What is it? Last date? How much? Who must act?*

**Missing an exam-form or scholarship notice can cost a semester.** 😟

NoticeBandhu v1 answers those 4 questions from pasted notice text, in simple words, with a parent audio button and a WhatsApp-ready message.

---

## 🎯 What v1 Does

<div align="center">

| Feature | What it does |
|:---|:---|
| 📋 **Paste notice text** | Or tap a sample: **Exam Form, Fee Due, Scholarship** |
| 🔍 **Extracts** | Category, what, last date (+ days left), fees, who must act |
| 📝 **Simple English summary** | Plain words anyone can understand |
| 🇧🇩🇮🇳 **Bengali / Hindi summaries** | Fixed templates for common notice types, with the real date and fee from *your* notice filled in |
| 🔊 **Play Audio** | Uses the device's built-in speech (free, no server, no recording) — play on speaker for a parent, or screen-record to forward |
| 💬 **Copy WhatsApp message** | One tap, ready to forward |

</div>

### Example

```
📢 NOTICE (pasted):
"All BCA students: Exam form last date is 15/11/2026.
 Fee Rs. 1200. Submit at office with signed form."

✨ NoticeBandhu says:
📌 What:      Exam form submission
📅 Last date:  15 Nov 2026 (5 days left)
💰 Fees:       Rs. 1200
👤 Who acts:   All BCA students + parent (sign the form)
```

---

## 🚀 How to Use

| Step | What to do |
|:---:|---|
| **1** | 🌐 Open the [live site](https://aryancodes-dev.github.io/noticebandhu/) |
| **2** | 📋 **Paste your notice text** — or tap a sample (Exam Form / Fee Due / Scholarship) |
| **3** | ✨ Read the **simple summary** — What, Last Date, Fees, Who Must Act |
| **4** | 🔊 Tap **Play Audio** — play it on speaker for a parent |
| **5** | 💬 Tap **Copy WhatsApp message** — forward it in one tap |

### Run It Locally

```bash
# Open index.html in any browser, or:
python3 -m http.server 8000
# then open http://localhost:8000
```

---

## 🧪 Try the Example

Test the extraction logic — Node, no browser needed:

```bash
node -e "
const { analyzeNotice, simpleSummary } = require('./app.js');
const n = 'All BCA students: Exam form last date is 15/11/2026. Fee Rs. 1200.';
console.log(analyzeNotice(n));
console.log(simpleSummary(analyzeNotice(n)));
"
```

---

## 🛠️ Tech Stack

<div align="center">

| Layer | Technology |
|:---:|:---|
| 🌐 **Frontend** | HTML5, CSS3, JavaScript |
| 🔊 **Audio** | Device built-in speech synthesis (free, no server) |
| 🧪 **Testing** | Node.js — extraction logic testable without a browser |
| 🌐 **Hosting** | GitHub Pages |

</div>

---

## 📁 Project Structure

```
📢 noticebandhu/
│
├── 🏠 index.html            # Main site — paste notice, see summary
├── 🎨 style.css             # All styling
├── ⚙️ app.js                # All logic — extract, summarise, audio, WhatsApp
├── 🖼️ favicon.ico           # App icon
└── 📖 README.md             # You are here ✨
```

---

## 🔒 Privacy & Honest Limits

- 🔑 **No API, no server** — everything runs on your device
- 📵 **No data leaves your phone** — your notice text stays with you
- 💰 **100% free** — forever

### What v1 Honestly Does NOT Do (v2)

| Feature | Why not yet |
|:---|:---|
| 📸 **Photo / PDF reading (OCR)** | Needs an OCR service — not faked here. Paste the text, or copy it from the PDF, for v1 |
| 🌐 **Full automatic translation** | Needs a translation API. v1 uses fixed templates for exam-form / fee / scholarship notices, plus a generic template for other notices — with real dates/fees filled in |

---

## 🤝 Contributing

Found a notice type NoticeBandhu doesn't understand? A better Bengali / Hindi template?

> Open an issue with the notice text (no personal details) — **real improvements only, no fake features.** 📢

---

## 💜 Credits

<div align="center">

### Built with 💜 by

## **[Aryan Kumar Shah](https://github.com/aryancodes-dev)**
### *Aspiring Software Developer*

[![GitHub](https://img.shields.io/badge/GitHub-aryancodes--dev-181717?style=for-the-badge&logo=github)](https://github.com/aryancodes-dev)
[![YouTube](https://img.shields.io/badge/YouTube-@aryancodes__dev-FF0000?style=for-the-badge&logo=youtube)](https://www.youtube.com/@aryancodes_dev)
[![Portfolio](https://img.shields.io/badge/Portfolio-aryancodes--dev.github.io-0B1220?style=for-the-badge)](https://aryancodes-dev.github.io/)

📧 **Email:** arynkmrshh@gmail.com

---

📢 *College notice, made simple — for every student and every parent.* 💚

**⭐ If NoticeBandhu saved a semester, star this repo! ⭐**

</div>

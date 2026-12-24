<div align="center">

# 💍 Chathurika & Thilanka 💍

### ✨ A Sealed-Envelope Wedding Invitation Website ✨

*Tap the seal. Open the envelope. Step into our story.*

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Netlify](https://img.shields.io/badge/Deploy-Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)
![Made with Love](https://img.shields.io/badge/Made%20with-❤️-C0392B?style=for-the-badge)

🗓️ **Friday, 13th November 2026** &nbsp;|&nbsp; 🪔 **Poruwa Ceremony 8:36 AM** &nbsp;|&nbsp; 📍 **Amaya Grand Hotel, Giriulla** 🇱🇰

</div>

---

## 📖 Table of Contents

- [🌸 About](#-about)
- [🎬 The Experience](#-the-experience)
- [🧰 Feature Highlights](#-feature-highlights)
- [📁 Project Structure](#-project-structure)
- [🚀 Quick Start](#-quick-start)
- [🎵 Adding the Music](#-adding-the-music)
- [🎨 Customizing](#-customizing)
- [🌐 Deploy to Netlify via GitHub](#-deploy-to-netlify-via-github)
- [📱 Device Support](#-device-support)
- [♿ Accessibility](#-accessibility)
- [🗺️ Roadmap](#️-roadmap)
- [🔒 Privacy](#-privacy)
- [💌 Credits](#-credits)

---

## 🌸 About

A modern, mobile-first wedding invitation that feels like holding the real card.
Guests land on a **sealed envelope** that bears the couple's photo, tap the seal,
and the envelope slowly opens to reveal the full invitation, with soft music,
floating hearts, flowers and balloons, and a Sinhalese-inspired golden theme
drawn straight from the printed card. 🪷

> 💡 **Zero frameworks. Zero build step. Zero dependencies.**
> Just clean HTML, CSS and vanilla JavaScript. 🧼

---

## 🎬 The Experience

```
 ✉️  Sealed envelope      →   👆 Tap the photo seal   →   📬 Flap swings open
        │                                                        │
        ▼                                                        ▼
 🎶 Music starts      ←   🌟 Full site revealed   ←   📜 Letter rises out
```

1. ✉️ **Envelope gate**: a cream-and-maroon envelope with the couple illustrated on the left and a flower spray in the corner, just like the printed one.
2. 🔴 **Photo wax seal**: the couple's portrait sits in a gold-ringed medallion where the flap meets the body.
3. 🎞️ **Slow-motion opening**: the 3D flap rotates, the seal shrinks away, the letter rises.
4. 🎶 **Music begins** on that very tap (the one moment browsers reliably allow sound).
5. 🎉 **The full site fades in** with petals, hearts and balloons drifting by.

---

## 🧰 Feature Highlights

| | Feature | Details |
|---|---|---|
| ✉️ | **Sealed envelope intro** | 3D flap animation, couple and floral artwork bleeding off the envelope edges |
| 🎶 | **Background music + mute** | Starts on seal tap, floating 🔊 / 🔇 button always within reach |
| ⏳ | **Live countdown** | Days · Hours · Minutes · Seconds to the Poruwa ceremony (Sri Lanka time, UTC+5:30) |
| 📅 | **Event details** | Date, ceremony and reception times, venue, as three elegant cards |
| 🗺️ | **Mini Google Map** | Embedded map of Amaya Grand Hotel + a **Get Directions** button |
| 🖼️ | **Personalized card download** | Guest types their name → downloads the real invitation with their name printed on it (rendered in-browser via `<canvas>`) |
| 💬 | **RSVP on WhatsApp** | Pre-filled message sent straight to the couple's WhatsApp |
| 💖 | **Floating hearts, petals & balloons** | Density scales automatically for phone / tablet / desktop / wide screens |
| 🪔 | **Sinhalese motifs** | Mandala corners, an oil lamp (pahana) and betel-leaf outlines |
| 🖱️ | **Heart cursor** | Cream heart that turns maroon over clickable things (mouse devices only) |
| 📱 | **Fully responsive** | Phone 📱 · Tablet 📲 · Laptop 💻 · Desktop 🖥️ |

---

## 📁 Project Structure

```
💒 Wedding/
├── 📄 index.html                 ← all the content & markup
├── ⚙️ netlify.toml               ← tells Netlify "just serve this folder"
├── 🙈 .gitignore
├── 📘 README.md                  ← you are here ✨
└── 📂 Assets/
    ├── 📂 css/
    │   └── 🎨 style.css          ← palette, layout, animations
    ├── 📂 js/
    │   └── 🧠 main.js            ← envelope, music, countdown, RSVP, card download
    ├── 📂 images/
    │   ├── 🃏 invcard.png        ← the original printed invitation card
    │   ├── 🔴 couple-seal.png    ← round crop used on the wax seal
    │   ├── 👫 couple-side.png    ← couple illustration on the envelope
    │   └── 🌹 flowers.png        ← flower spray on the envelope corner
    └── 📂 music/
        └── 🎵 bg_music.mp3       ← ⚠️ YOU add this file (see below)
```

---

## 🚀 Quick Start

### 1️⃣ Unzip the project
Keep the folder structure exactly as shown above. 📦

### 2️⃣ Add your music 🎵
Drop an MP3 named **`bg_music.mp3`** into `Assets/music/`.

### 3️⃣ Preview it locally 👀

> ⚠️ Don't just double-click `index.html`. The **Download My Invitation** button
> needs the site served over `http(s)`, because browsers block canvas downloads
> from `file://` pages.

```bash
# from inside the Wedding/ folder
python -m http.server 8000
```

Then open 👉 **http://localhost:8000**

---

## 🎵 Adding the Music

- 📛 File name must be exactly **`bg_music.mp3`**
- 📍 Location: **`Assets/music/`**
- ⚖️ Use a track you **own or are licensed to use** (royalty-free is perfect)
- 🔁 It loops automatically, and guests can mute it anytime with the 🔇 button
- 🤫 Keep the file reasonably small (≈ 3–5 MB) so phones load it quickly

> 🎧 **Why does music start on the seal tap?**
> Browsers block audible autoplay until a user interacts with the page. The seal
> tap is that interaction, so the song begins at the exact moment the envelope opens. 🪄

---

## 🎨 Customizing

| 🎯 I want to change… | 📂 File | 🔎 Look for |
|---|---|---|
| Names, hosts, venue text, phone numbers | `index.html` | plain text, just edit it ✏️ |
| Colors & fonts | `Assets/css/style.css` | the `:root { … }` block at the top 🎨 |
| Countdown date/time | `Assets/js/main.js` | `const target =` ⏰ |
| WhatsApp number | `Assets/js/main.js` | `WHATSAPP_NUMBER` 💬 |
| Map location | `index.html` | the `<iframe>` `src` and the **Get Directions** link 📍 |
| Where the guest's name is printed on the downloaded card | `Assets/js/main.js` | `NAME_Y`, `NAME_CENTER_X`, `NAME_MAX_WIDTH` 🖋️ |
| Envelope artwork size/position | `Assets/css/style.css` | `.couple-side`, `.flowers-side` 🖼️ |

### 🎨 Color Palette (pulled from the printed card)

| Swatch | Name | Hex |
|---|---|---|
| 🟨 | Cream | `#FBF0D6` |
| 🟡 | Gold | `#C89B3C` |
| 🟥 | Maroon | `#7A1230` |
| 🟩 | Leaf Green | `#2F5233` |
| 🔴 | Heart Red | `#C0392B` |

### 🔤 Fonts
`Mrs Saint Delafield` (script names ✒️) · `Playfair Display` (headings 📰) · `Cormorant Garamond` (body 📜), all from Google Fonts.

---

## 🌐 Deploy to Netlify via GitHub

> 🆓 100% free for a static site like this.

**1️⃣ Push to GitHub** 🐙

*No command line? Create a repo on github.com → **uploading an existing file** → drag in everything inside `Wedding/` → **Commit changes**.*

```bash
git init
git add .
git commit -m "💍 Wedding invitation"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
git push -u origin main
```

**2️⃣ Connect Netlify** 🌍
1. Netlify → **Add new site → Import an existing project → GitHub**
2. Pick your repo
3. Leave **build command** and **publish directory** blank (`netlify.toml` handles it ✅)
4. Click **Deploy** 🚀

**3️⃣ Share the link** 💌
You'll get a free `*.netlify.app` address within a minute. Rename it under
**Site settings → Change site name**, or attach your own domain later. 🔗

**4️⃣ Updating later** 🔄
Edit a file on GitHub → commit → Netlify redeploys automatically. ⚡

---

## 📱 Device Support

| Device | Status |
|---|---|
| 📱 Phones (iOS Safari, Android Chrome) | ✅ |
| 📲 Tablets | ✅ |
| 💻 Laptops | ✅ |
| 🖥️ Large desktops (1600 px+) | ✅ extra-rich background animation |
| 🌐 Chrome · Safari · Firefox · Edge | ✅ latest versions |

---

## ♿ Accessibility

- 🐢 **Reduced motion respected**: visitors with "reduce motion" enabled see no floating effects and only minimal animation.
- ⌨️ Visible keyboard focus on the seal and buttons.
- 🏷️ Descriptive `aria-label`s on the seal and the music button.
- 🖱️ The custom heart cursor only applies to mouse devices, so touch screens are unaffected.

---

## 🗺️ Roadmap

Ideas on the wishlist 🌠

- [ ] 🇱🇰 **EN / SI language switch** on the envelope screen (with grammar-checked Sinhala)
- [ ] 🎶 Separate English and Sinhala songs for each language version
- [ ] 📸 Photo gallery section
- [ ] 📝 Guest wishes / guestbook
- [ ] 🗓️ "Add to Calendar" button (.ics)

---

## 🔒 Privacy

- 🙅 This site **does not store** any guest data. The RSVP form just opens a WhatsApp chat with a pre-filled message.
- 🖼️ The personalized card is generated **entirely in the guest's browser**; the name never leaves their device.
- 🔐 Keep your GitHub repository **Private** if it contains personal phone numbers.

---

## 💌 Credits

- 💑 **The Couple**: Chathurika & Thilanka
- 🎨 **Artwork**: couple illustration and floral spray from the printed invitation and envelope
- 🔤 **Fonts**: [Google Fonts](https://fonts.google.com/)
- 🗺️ **Maps**: Google Maps embed
- 🤖 **Built with**: HTML, CSS, JavaScript, and a lot of ❤️ with help from Claude

<div align="center">

---

### 🌺 *"Two families, one celebration, a lifetime to begin."* 🌺

**Thank you for being part of our day.** 🙏💖

🪷 &nbsp; 💍 &nbsp; 🪔 &nbsp; 💐 &nbsp; 🎈 &nbsp; 💞 &nbsp; 🪷

</div>

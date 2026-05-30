# Sachin Kumar — Personal Portfolio Website

A cinematic, dark-themed single-page portfolio built with pure HTML, CSS, and vanilla JavaScript. No frameworks, no build tools — just open `index.html` in any browser.

---

## 📁 File Structure

```
portfolio/
├── index.html       ← The complete website (self-contained)
└── README.md        ← This file
```

> **Note:** The photo is embedded as a Base64 string directly inside `index.html`, so the site works completely offline — no server needed.

---

## 🚀 How to Open

### Option 1 — Local (no server needed)
Just double-click `index.html`. It opens in your browser instantly.

### Option 2 — VS Code Live Server
1. Install the **Live Server** extension in VS Code
2. Right-click `index.html` → **Open with Live Server**

### Option 3 — Deploy Online (Free)

**GitHub Pages:**
1. Create a new GitHub repository
2. Upload `index.html` and `README.md`
3. Go to **Settings → Pages → Source → main branch**
4. Your site will be live at `https://yourusername.github.io/repo-name`

**Netlify (drag & drop):**
1. Go to [netlify.com](https://netlify.com)
2. Drag the folder containing `index.html` onto the Netlify dashboard
3. Done — live URL in seconds

**Vercel:**
1. Go to [vercel.com](https://vercel.com)
2. Import your GitHub repo or drag the folder
3. Deploy

---

## 🎨 Design System

| Property | Value |
|---|---|
| Background | `#080810` (near-black) |
| Accent | `#f97316` (orange) |
| Secondary | `#3b82f6` (blue) |
| Display Font | Syne (Google Fonts) |
| Body Font | DM Sans (Google Fonts) |
| Icons | Tabler Icons (CDN) |

---

## ✏️ How to Update Content

All content is plain HTML — just open `index.html` in any text editor (Notepad, VS Code, etc.) and find the section you want to edit.

### Update your name / title
Search for `SACHIN` or `hero-name` in the file.

### Add a new project
Copy one `<div class="proj-card">` block inside the `#projects` section and edit the name, description, and tech pills.

### Update contact info
Search for `flashx532006@gmail.com` and `linkedin.com/in/sachin-kumarsde-ai-ml` — replace with your actual links.

### Change the profile photo
Replace the base64 string in the `<script>` block at the bottom:
```js
heroPhoto.src = 'data:image/jpeg;base64,YOUR_NEW_BASE64_HERE';
```
To convert a new image to base64, use:
```bash
base64 -w 0 your_photo.jpg
```
Or use an online converter like [base64.guru](https://base64.guru/converter/encode/image).

---

## 🌐 External Dependencies (CDN)

The site loads two resources from CDN (requires internet for fonts/icons):

| Resource | URL |
|---|---|
| Google Fonts (Syne + DM Sans) | `fonts.googleapis.com` |
| Tabler Icons | `cdn.jsdelivr.net` |

For a fully offline version, download these and host them locally.

---

## 📱 Responsive Breakpoints

| Breakpoint | Layout |
|---|---|
| `> 768px` | Two-column hero, full nav |
| `≤ 768px` | Single-column, nav links hidden |

---

## 🔧 Customisation Tips

- **Change accent color:** Find `--orange: #f97316` in the `:root` CSS block and replace it globally
- **Change fonts:** Replace the Google Fonts `<link>` at the top and update `--font-display` and `--font-body` variables
- **Add a resume download button:** Add `<a href="resume.pdf" download class="btn-outline">Download CV</a>` in the hero actions section
- **Add Google Analytics:** Paste your GA script tag just before `</head>`

---

## 👤 About

**Sachin Kumar** — Software Development Engineer  
📧 flashx532006@gmail.com  
🔗 [linkedin.com/in/sachin-kumarsde-ai-ml](https://linkedin.com/in/sachin-kumarsde-ai-ml)  
📍 Lucknow, Uttar Pradesh, India

---

*Built with precision and passion.*

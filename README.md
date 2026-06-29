# 🏠 HomeGuard – AI Home Security Dashboard

A complete frontend for your surveillance UI & query system.
Built with HTML, Tailwind CSS, and vanilla JavaScript. No backend required to run the UI.

---

## 📁 Project Structure

```
homeguard/
├── index.html               ← Sign In page (START HERE)
├── register.html            ← Create Account page
├── css/
│   └── style.css            ← All shared styles
├── js/
│   └── sidebar.js           ← Shared sidebar & topbar component
└── pages/
    ├── dashboard.html       ← System Overview + live cams + timeline
    ├── live.html            ← Live Surveillance full view
    ├── timeline.html        ← Activity Timeline with filters
    ├── alerts.html          ← Alerts Center
    ├── members.html         ← Household Members
    ├── cameras.html         ← Camera Management
    ├── assistant.html       ← Smart Assistant (AI Chat)
    └── settings.html        ← Settings & Automation Rules
```

---

## 🚀 How to Run in VS Code (Step by Step)

### Step 1 — Install VS Code
Download from: https://code.visualstudio.com/
Install it normally like any program.

### Step 2 — Install the "Live Server" Extension
1. Open VS Code
2. Click the **Extensions icon** on the left sidebar (looks like 4 squares)
3. Search for: `Live Server`
4. Click **Install** on the one by "Ritwick Dey"

### Step 3 — Open the Project Folder
1. In VS Code, go to **File → Open Folder**
2. Select the `homeguard` folder you downloaded
3. You will see all the files appear in the left panel

### Step 4 — Run the Project
1. In the left panel, click on `index.html` to open it
2. At the bottom right of VS Code, click **"Go Live"**
3. Your browser will open automatically at `http://127.0.0.1:5500/index.html`
4. Done! 🎉

---

## 🗺️ Page Navigation Guide

| Page | File | Description |
|------|------|-------------|
| Sign In | `index.html` | Login screen — click "Sign in" to enter |
| Register | `register.html` | Create account screen |
| Dashboard | `pages/dashboard.html` | Main overview with cams, stats, timeline |
| Live Surveillance | `pages/live.html` | Full camera feed view |
| Activity Timeline | `pages/timeline.html` | All events with filter tabs |
| Alerts | `pages/alerts.html` | Active alerts with resolve/dismiss |
| Members | `pages/members.html` | Household member management |
| Cameras | `pages/cameras.html` | Camera device management |
| Smart Assistant | `pages/assistant.html` | AI chat — ask questions about your home |
| Settings | `pages/settings.html` | Toggles, sensitivity, account |

---

## ✨ Features Included

- ✅ Sign In & Register pages with grid background design
- ✅ Persistent sidebar navigation across all pages
- ✅ Dashboard with AI brief, security mode, stats, live feeds, timeline
- ✅ Live Surveillance with large main feed + camera list panel
- ✅ Activity Timeline with filter tabs (All, Recognized, Unknown, Alerts, Vehicles, Animals)
- ✅ Alerts Center with Critical/Warning cards + Resolve & Dismiss buttons
- ✅ Members page with search + Add Member modal
- ✅ Cameras page with 4-camera grid + settings buttons
- ✅ Smart Assistant chat with typing animation and smart keyword responses
- ✅ Settings with toggle switches, sensitivity slider, account section, save button
- ✅ System status panel in sidebar on all pages

---

## 🔧 How to Customize

### Change your name / initials
Search for `PR` and `Alex Reyes` across files and replace with your own.

### Add more events to the timeline
Open `pages/timeline.html`, find the `events` array and add objects like:
```js
{ type:'recognized', cam:'CAM-01', time:'10:30', title:'Your event', sub:'Details here', dot:'#22c55e', badge:'RECOGNIZED', badgeClass:'badge-recognized' }
```

### Add smart assistant responses
Open `pages/assistant.html`, find the `smartResponses` object and add:
```js
"your keyword": "Your custom response here",
```

### Change colors
The main blue is `#3b82f6`. Search and replace to use a different brand color.

---

## 🌐 Deploy to a Web Server (VPS/Cloud)

Once you're happy with the frontend:

1. Upload the entire `homeguard/` folder to your server using **FileZilla** (FTP) or **scp**
2. Point your web server (Nginx/Apache) to the `homeguard/` folder
3. Visit your domain — it will work as a static site instantly

Example Nginx config:
```nginx
server {
    listen 80;
    server_name yourdomain.com;
    root /var/www/homeguard;
    index index.html;
}
```

---

## 📌 Notes

- This is a **pure frontend** — no server, no database needed to run the UI
- The Smart Assistant uses built-in keyword matching (no API key needed)
- To connect to a real Django backend later, replace the JS responses with `fetch()` API calls
- All camera feeds use SVG art — replace with real `<video>` or `<img>` tags when you have real streams

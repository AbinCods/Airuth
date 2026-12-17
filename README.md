# Airuth

> **🚧 Under Construction:** Airuth is currently in active development. Core habit tracking and visual analytics are live, with daily numeric metrics and voice-assisted logging coming soon.

**Airuth** is a fast, offline-first personal habit and daily rhythm dashboard built with pure HTML, CSS, and vanilla JavaScript. Designed with a permanent high-contrast dark mode, it helps you track daily routines, break habits into actionable sub-steps, and visualize consistency without accounts, subscriptions, or servers.

---

## ✨ Current Features

* **Permanent Obsidian Dark Mode:** High-contrast dark interface with customizable vibrant accent colors per habit.
* **Habits & Sub-Steps:** Create habits with custom icons, colors, and collapsible sub-step checklists that automatically complete the parent habit when all steps are checked.
* **Interactive Analytics & Filtering:**
  * **12-Week Consistency Heatmap:** GitHub-style activity grid showing long-term momentum.
  * **Daily Completions Graph:** Toggle between **Week (7-day)** and **Month (30-day)** views with clean hover/tap tooltips.
  * **Per-Habit Focus:** Hover over (desktop) or tap (mobile) any habit card to filter all charts and streak stats to that specific habit.
* **100% Offline & Private:** All data is stored locally in your browser via `localStorage`, complete with one-click JSON export and import backups.

---

## 🛠️ Roadmap (In Progress)

* [ ] **Daily Numeric Metrics:** Track sleep hours, calorie intake, and daily spending (`₹`) with target/limit indicators and trend charts.
* [ ] **Voice-Assisted Logging:** Speak natural sentences (meals or expenses) to automatically estimate calories/amounts and log them to your daily total.
* [ ] **Mobile Quick-Action Triggers:** URL-based quick-log triggers (`?quick=spent`) for instant logging via iOS Shortcuts or Android routines.
* [ ] **PWA Support:** Installable home-screen web app experience for mobile devices.

---

## 🚀 Running Locally

Because Airuth uses zero external build tools or backend dependencies, you can run it directly in any modern browser:

1. Clone or download this repository:
   ```bash
   git clone https://github.com
   ```
2. Open `index.html` directly in Chrome, Edge, Brave, or Safari.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

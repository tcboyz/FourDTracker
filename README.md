# 🎯 FOUR D Tracker

A modern mobile-first 4D lottery tracking and permutation analysis system built with Google Apps Script + Google Sheets.

Track Magnum, Damacai, and Toto draw results with a sleek dashboard UI, live Google Sheets backend, ranking analytics, and permutation frequency analysis.

---

# ✨ Features

## 📊 Permutation Ranking System
- Groups 4D numbers by digit permutation
- Example:
  - `1234`
  - `2143`
  - `4321`
  all belong to the same permutation group

- Ranks groups by frequency
- Interactive chart visualization using Chart.js

---

## 🎯 Latest Draw Dashboard
- Responsive grid layout
- Grouped by draw date
- Categories sorted automatically:
  1. First
  2. Second
  3. Third
  4. Special
  5. Consolation

- Mobile-friendly UI cards

---

## ➕ Insert Draw Entries
Add draw results directly from the app:
- Draw date
- 4-digit number
- Prize category
- Lottery source
  - Magnum
  - Damacai
  - Toto

Saved instantly into Google Sheets.

---

## ☁️ Google Sheets Backend
Powered entirely by Google Apps Script.

Benefits:
- Free hosting
- Easy deployment
- No database required
- Real-time updates
- Easy maintenance

---

# 🛠️ Tech Stack

- Google Apps Script
- Google Sheets
- HTML5
- CSS3
- Vanilla JavaScript
- Chart.js

---

# 📱 UI Design

Designed with:
- Mobile-first layout
- Glassmorphism-inspired cards
- Responsive grid system
- Smooth animations
- Bottom navigation app experience

---

# 📂 Project Structure

```text
Code.gs        → Google Apps Script backend
index.html     → Frontend app
Google Sheets  → Database
````

---

# 🚀 Deployment

## 1. Create Google Sheet

Create sheets:

* Magnum
* Damacai
* Toto

---

## 2. Open Apps Script

From Google Sheets:

Extensions → Apps Script

---

## 3. Add Files

Create:

* `Code.gs`
* `index.html`

Paste project code.

---

## 4. Deploy Web App

Deploy → New Deployment → Web App

Settings:

* Execute as: Me
* Access: Anyone

---

# 📊 Sheet Format

Each sheet uses:

| Year | Month | Day | First | Second | Third | Special 1-10 | Consolation 1-10 |
| ---- | ----- | --- | ----- | ------ | ----- | ------------ | ---------------- |

---

# 🔥 Supported Lottery Sources

* 🎰 Magnum
* 🎲 Damacai
* 🎯 Toto

---

# 📈 Future Improvements

Planned:

* Search system
* Hot/cold number analysis
* Number prediction tools
* PWA support
* Offline caching
* Dark/light mode switch
* Export analytics
* Statistics dashboard

---

# 🧠 Permutation Logic Example

```text
1234
1243
2143
4321
```

All belong to permutation group:

```text
1234
```

because digits are sorted internally before counting frequency.

---

# 📸 Screenshots

Add screenshots here later.

Example:

```markdown
![Home](screenshots/home.png)
```

---

# ⚡ Performance Optimizations

* Single `getRange()` read
* No excessive Spreadsheet calls
* Lightweight frontend rendering
* Paginated latest results
* Optimized sorting/grouping logic

---

# 📄 License

MIT License

Free to use and modify.

---

# 👨‍💻 Author

Built for 4D permutation tracking and analytics using Google Apps Script.

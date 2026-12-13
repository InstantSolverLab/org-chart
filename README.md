# Org Chart

**Turn a staff list into an org chart in your browser. Free, private, and it works offline.**

👉 **Use it now: [instantsolverlab.github.io/org-chart](https://instantsolverlab.github.io/org-chart/)**

You don't need to install anything, create an account, or know how GitHub works. Open the link, load your spreadsheet, and your chart is ready. Your data never leaves your device.

---

## Why use it

- **Private by design.** The page has a strict Content Security Policy (`default-src 'none'`), so it can't make network requests. Your staff list is read and drawn entirely inside your browser.
- **Works offline.** The whole app is one self-contained HTML file with no external scripts, fonts or images. Once it's loaded, you don't need an internet connection.
- **Free and open source.** MIT licensed.
- **Fast.** A typical staff list becomes a finished chart in about a minute.

## Quick start

1. Open **[instantsolverlab.github.io/org-chart](https://instantsolverlab.github.io/org-chart/)**.
2. Choose how to start:
   - **Open a staff list**: an Excel, LibreOffice or CSV file (you can also drag the file onto the window)
   - **Paste from a spreadsheet**: copy the rows, including the header row
   - **Start from scratch**: add people one by one
   - **Sample company**: a 24-person demo to explore
3. Check the **Match the columns** screen and click **Build the chart**.

### Keep a copy that works with no internet

Press **Ctrl + S** (Windows/Linux) or **⌘ + S** (Mac) to save the page. You can then open the saved file any time, even with no connection. You can also download the HTML file from this repository.

> Charts are stored per browser *and* per address. Charts you build on the website won't automatically appear in a saved copy, and the reverse is also true. To move charts between them, use **Export ▸ Chart file (.json)** or **Back up all charts**, then open that file from the **Import** menu.

## Preparing your staff list

Only a **name** is required. For a real org chart, you'll want these columns:

| Column | Required | Notes |
|---|---|---|
| Name | ✅ | Or separate **First name** and **Last name** columns |
| Job title | Recommended | |
| Reports to | Recommended | The manager's **name**, **email** or **employee ID**. "Last, First" also works. |
| Department | Optional | Used for colours and the legend |
| Email | Optional | |
| Phone | Optional | |
| Location | Optional | e.g. office, site or city |
| Employee ID | Optional | Useful when names aren't unique |

- Column names don't have to match exactly. The app recognises common headers such as *Full name*, *Position*, *Manager*, *Supervisor*, *Team*, *Office* and *Staff ID*, and lets you fix anything it guessed wrong.
- **Open positions:** type `Vacant`, `Open`, `TBD`, `TBH`, `To be hired`, `Open position` or `Vacancy` as the name. These show as dashed placeholder boxes.
- **Missing managers:** if someone reports to a person who isn't in the list, the preview tells you. You can add the missing managers as people with one tick.
- **Reporting loops** (A reports to B, B reports to A) are detected and fixed automatically.
- Need a starting point? Choose **Import ▸ Download a blank template (CSV)**.

### Supported files

| Opens | Doesn't open (save as .xlsx first) |
|---|---|
| `.xlsx` `.xlsm` `.xltx` (Excel) | `.xls` (Excel 97–2003) |
| `.ods` (LibreOffice / OpenOffice) | `.xlsb` (Excel binary) |
| `.csv` `.tsv` `.txt` (comma, semicolon, tab or pipe separated) | `.numbers` (export to Excel from Numbers) |
| `.json` (chart files and backups from this app) | Password-protected workbooks |

If a workbook has more than one sheet, the app asks which sheet holds the staff list.

## Working with the chart

| To… | Do this |
|---|---|
| Zoom | Scroll, pinch, or use **−** / **+** |
| Move around | Drag the background |
| See everything | **Fit** button (⤢) |
| Edit someone | Click their box. The side panel opens and changes appear as you type. |
| Change who someone reports to | Drag their box onto the new manager (their team moves with them), or use **Reports to** in the side panel |
| Fold / unfold a team | Click the number under a manager's box |
| Show just one team | Select a manager, then **Show only this team** |
| Find someone | Search by name, title, department, email or location. Press **Enter** for the next match. |
| Mark a role as unfilled | Tick **Open position** in the side panel |
| Remove someone | **Remove**. If they have a team, choose whether to move the team up a level, keep the box as an open position, or remove the whole team. |

Charts with more than 60 people open with the deeper levels folded, so they're easy to read from the start.

### View options

From the **View** menu you can:

- colour boxes by **department**, **level**, or nothing
- stack small teams in a column to save space
- show or hide initials, department and location on each box
- fold all teams below the top, or unfold everything

Click any colour in the legend to choose a new colour for that department.

The stats along the bottom show headcount, open positions, managers, number of levels and average team size. A warning appears if more than one person has no manager.

### Keyboard shortcuts

| Key | Action |
|---|---|
| **Ctrl/⌘ + Z** | Undo |
| **Ctrl/⌘ + Shift + Z** or **Ctrl/⌘ + Y** | Redo |
| **Ctrl/⌘ + F** | Search |
| **Ctrl/⌘ + 0** | Fit to screen |
| **Tab** or **Insert** | Add a report to the selected person |
| **Enter** | Add a peer (same manager) |
| **↑ ↓ ← →** | Move between manager, reports and peers |
| **Space** | Fold / unfold the selected team |
| **Delete** or **Backspace** | Remove the selected person |
| **Double-click** a box | Edit the name |
| **Esc** | Close a dialog or clear the search |

## Saving and exporting

Every change is **saved automatically** in your browser (IndexedDB), on this device only. The home screen (click the logo) lists all your charts, where you can open, duplicate or delete them.

| Export | What you get |
|---|---|
| **Print / PDF** | A print-ready page that switches between portrait and landscape to fit the chart |
| **Picture (PNG)** | A high-resolution image |
| **Drawing (SVG)** | A scalable vector file for design tools and presentations |
| **Staff list (CSV)** | Your data back as a spreadsheet, with each person's level, number of direct reports and manager's ID added |
| **Chart file (.json)** | The full chart, to reopen later or on another computer |
| **Back up all charts** | Every chart in one `.json` file (on the home screen) |

Exports match what's on screen. Fold teams, or use **Show only this team**, to export just that part of the organisation.

> Clearing your browser data deletes your saved charts. Keep a **.json backup** of anything important.

## Privacy

- Nothing is uploaded. There's no server, no analytics, no cookies and no account.
- The Content Security Policy blocks all network connections, so the page can't send data anywhere even by accident.
- Your charts live only in your own browser's storage on your device.
- In browsers that block storage (some private-browsing modes), the app still works, but charts last only until you close the tab. It warns you when this happens.

## Browser support

The app works in current versions of Chrome, Edge, Firefox and Safari, on desktop, tablet and phone. Touch gestures (drag and pinch) are supported.

## Self-hosting

There's nothing to build. Put the single HTML file on any static web host (GitHub Pages, Netlify, an intranet share), or just open it from a local folder.

## Credits

- Excel and OpenDocument files are unzipped with **[fflate](https://github.com/101arrowz/fflate)** by Arjun Barrett (MIT), which is included in the HTML file.

## License

[MIT](LICENSE) © 2026 Instant Solver Lab

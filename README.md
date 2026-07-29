# 🎮 Steam Family Library Extractor

A lightweight, browser-based script that extracts your entire Steam Family Sharing library into a clean, normalized spreadsheet. 

If you are part of a massive Steam Family and want to know exactly **who owns which games**, how many copies of a game your family shares, or you just want to track down low-spec co-op games in a partner's library, this script does the heavy lifting for you.

## ✨ Features
*   **Zero Installation:** No downloads, no Python, no API keys. It runs entirely in your browser's Developer Tools.
*   **Normalized Data:** Automatically duplicates rows for games owned by multiple family members so you can easily filter your spreadsheet.
*   **Built-in Excel Fix:** SteamIDs are 17 digits long, which normally breaks Excel's 15-digit math limit (turning IDs into `E+16`). This script automatically wraps IDs in a text string so they import perfectly every time.
*   **Total Copies:** Automatically counts and lists how many licenses of a specific game your family pools together.

## 🚀 How to Use (Step-by-Step)

### Step 1: Configure Your Family
Copy the script below. At the very top, you will see a `FAMILY_MEMBERS` section. Replace the default IDs and names with your own family's 17-digit SteamIDs. *(Any ID not listed will just show up as "Unknown Member", which is fine!)*

### Step 2: Target the Steam Interface
1. Log into Steam on your web browser (Chrome, Edge, or Firefox).
2. Go to your **Family Management** page and click the **Library** tab.
3. **Important:** Right-click on any game cover art in the grid and click **Inspect**. 
   *(This ensures your browser's console is locked onto the correct background data).*

### Step 3: Run the Script
1. In the Developer Tools window that opened, click the **Console** tab.
2. Paste your configured script and press **Enter**.
3. If successful, the console will print exactly how many games it found and automatically copy the formatted data to your clipboard.

### Step 4: Paste to Excel
1. Open a simple text editor (like Notepad on Windows or TextEdit on Mac).
2. Paste the data (`Ctrl+V` / `Cmd+V`).
3. Save the file as `SteamLibrary.csv`.
4. Double-click the file to open it in Excel or Google Sheets. Click the **Data > Filter** button, and you are ready to sort your family's library!

---

## 📜 The Script

```javascript
// === 1. USER CONFIGURATION ===
// Fill in your family's Steam IDs and Names here! 
const FAMILY_MEMBERS = {
    "76561198344850751": "aijec",
    "76561199611857555": "Member 2",
    "76561198238880554": "Member 3",
    "76561199236180553": "Member 4",
    "76561199506432552": "Member 5",
    "76561199211333551": "Member 6"
};
// =============================

let fiber = $0[Object.keys($0).find(k => k.startsWith("__reactFiber"))];
let foundArray = null;

while (fiber && !foundArray) {
    if (fiber.memoizedProps) {
        Object.values(fiber.memoizedProps).forEach(val => {
            if (!val) return;
            if (Array.isArray(val) && val.length > 10 && val.some(g => g?.owner_steamids)) {
                foundArray = val;
            } else if (typeof val === 'object' && !Array.isArray(val)) {
                const vals = Object.values(val);
                if (vals.length > 10 && vals.some(g => g?.owner_steamids)) {
                    foundArray = vals;
                }
            }
        });
    }
    fiber = fiber.return;
}

if (foundArray) {
    console.log(`Found ${foundArray.length} games. Generating normalized CSV...`);
    let finalRows = [];

    foundArray.forEach(g => {
        const ids = g.owner_steamids || [];
        const totalCopies = ids.length;

        if (totalCopies === 0) return;

        ids.forEach(id => {
            const alias = FAMILY_MEMBERS[id] || "Unknown Member";
            finalRows.push({
                appid: g.appid,
                name: g.name || "Unknown Game",
                owner: id,
                alias: alias,
                copies: totalCopies
            });
        });
    });

    const header = "AppID,Game,OwnerSteamID,Alias,TotalCopies\n";
    const csvRows = finalRows.map(r => {
        const cleanName = `"${r.name.replace(/"/g, '""')}"`;
        const safeID = `="${r.owner}"`; 
        return `${r.appid},${cleanName},${safeID},${r.alias},${r.copies}`;
    });

    copy(header + csvRows.join("\n"));
    console.log("🎉 Success! The ultimate CSV is on your clipboard. Paste it into a .csv file and open it in Excel!");
} else {
    console.log("❌ Couldn't find the Family Sharing list. Make sure you Right-Click -> Inspect a game tile first!");
}

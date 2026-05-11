# Tab Out

**Keep tabs on your tabs.**

Tab Out is a Chrome extension that replaces your new tab page with a clean dashboard of everything you have open. Tabs are grouped by domain and by your Chrome tab groups. Close tabs with a satisfying swoosh + confetti.

No server. No account. No external API calls. Just a Chrome extension.

![Tab Out dashboard](docs/screenshot.png)

---

## Install

**1. Clone the repo**

```bash
git clone https://github.com/zarazhangrui/tab-out.git
```

**2. Load into Chrome**

1. Go to `chrome://extensions`
2. Enable **Developer mode** (top-right toggle)
3. Click **Load unpacked**
4. Select the `extension/` folder inside the cloned repo

**3. Open a new tab** — you'll see Tab Out.

---

## The dashboard

Tab Out has three columns:

| Column | What's in it |
|--------|-------------|
| **My groups** | Your existing Chrome tab groups (only shown if you have any) |
| **Domains** | All other open tabs, grouped by website |
| **Saved for later** | Tabs you've bookmarked to come back to |

---

## What you can do

### Quick links bar
At the top of the page, add shortcuts to your most-used URLs. Click **+ Add**, enter a URL and a short label. Links persist across sessions. Hover a chip to see the × remove button.

### Tab chips
Each tab appears as a chip inside its group card. Hover a chip to:
- See the **page description** (pulled from the site's meta description)
- **Click** — jump to that tab
- **Bookmark icon** — save for later (closes the tab, adds to the right column)
- **↕ icon** — move into one of your Chrome groups (only appears when you have groups)
- **× icon** — close the tab

When you close or save the last tab in a domain card, the card automatically disappears.

### Group cards
Each card (whether a Chrome group or a domain group) has controls in the top-right corner:

| Button | What it does |
|--------|-------------|
| Collapse / expand | Hide or show the tab chips inside |
| Pin | Float the card to the top of its column. Pinned cards have an amber outline and can't be dragged. |
| Drag handle (⠿) | Drag to reorder cards within the column. Hidden on pinned cards. |

### Saved for later
Tabs you save land in the right column as a checklist. Check one off to archive it. Use the **Archive** section at the bottom to search through everything you've ever saved.

### Close all
Each domain card has a **Close all N tabs** button to clear the whole group at once. The **Domains** column header also has a **Close all** button for all ungrouped tabs.

---

## A few small things

- **Duplicate tabs** — if you have the same page open twice, the chip shows a `(2x)` badge
- **Homepages** — Gmail inbox, X, LinkedIn, GitHub home, etc. get pulled into their own group so they don't clutter domain cards
- **Localhost tabs** — port numbers are shown next to each tab so you can tell your projects apart
- **Multiple Tab Out tabs** — a banner appears if you accidentally have more than one Tab Out tab open, with a one-click fix
- **Confetti** — closing tabs is more fun this way

---

## Privacy

Everything runs inside Chrome. No data is sent anywhere. Saved tabs and your quick links are stored in `chrome.storage.local` on your own machine.

---

## Tech

| What | How |
|------|-----|
| Extension | Chrome Manifest V3 |
| Storage | chrome.storage.local |
| Sound | Web Audio API (synthesized, no files) |
| Animations | CSS transitions + JS confetti |
| Page descriptions | chrome.scripting (reads meta description from open tabs) |

---

---

## Credits

Originally built by [Zara](https://x.com/zarazhangrui) — [original repo](https://github.com/zarazhangrui/tab-out).

This fork adds:
- **Chrome tab groups** — your existing Chrome groups appear as a left column
- **Three-column layout** — groups / domains / saved for later
- **Collapse & expand** on each card
- **Pin to top** on each card
- **Drag to reorder** cards within each column (pinned cards stay put)
- **Move tab to group** — move any domain tab into one of your Chrome groups
- **Auto-close empty cards** — domain cards disappear when the last tab is closed or saved
- **Page description tooltip** — hover a tab chip to see the site's meta description
- **Quick links bar** — persistent shortcuts at the top of the page

---

MIT License

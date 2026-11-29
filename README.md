# Events Page

A lightweight, dependency-free events listing that pulls its data from a Google Sheet. Edit the spreadsheet, refresh the page, and the cards update. Visitors can switch between soonest-first and furthest-first ordering, and the page heading changes to match.

**[Live demo →](https://eika12345.github.io/events-page/)**

---

## Features

- **Google Sheets as the data source.** Add, edit or remove rows in the sheet and the page reflects it on the next load. No code changes needed.
- **One card per event.** Each card shows the title, date and description.
- **Sort dropdown.** Switch between soonest-first ("Upcoming Events") and furthest-first ("Future Events"). Dates are compared as real dates, not text.
- **Dynamic heading.** The `<h1>` updates to match the selected option. The browser tab title is left alone, so your own `<title>` stays as written.
- **Intro paragraph.** A short `.sub` paragraph under the heading explains how the page works.
- **Soft animations.** Cards fade in on load and lift slightly on hover.
- **Responsive.** Layout and spacing adjust for screens narrower than 768px.
- **Themeable.** Colours, corner radius and content width are CSS custom properties at the top of the stylesheet.
- **Error message.** If the sheet can't be loaded, the page shows "Failed to load events." and logs the details to the console.

---

## Quick start

1. Put `events.html` (or `index.html`), `logo black.png` and `NeueMontreal-Medium.otf` in the same folder.
2. Set up your Google Sheet (see below).
3. Paste your sheet's ID into `sheetUrl` in the script.
4. Open the page with a local server, such as the VS Code **Live Server** extension.

```js
const sheetUrl = "https://opensheet.elk.sh/YOUR_SHEET_ID/Sheet1";
```

---

## Setting up the sheet

The page reads the sheet through [opensheet](https://github.com/benborgers/opensheet), a free service that turns a public Google Sheet into JSON.

1. Create a Google Sheet.
2. Make the first row the headers, spelled exactly: `Title`, `Date`, `Description`.
3. Add one event per row below that.
4. Click **Share** and set general access to **Anyone with the link can view**.
5. Copy the sheet ID from the URL. It's the long string between `/d/` and `/edit`:

```
https://docs.google.com/spreadsheets/d/THIS_PART_IS_THE_ID/edit
```

6. Use it in `sheetUrl`. The last part of the URL (`Sheet1`) is the **tab name**, so change it if your tab is called something else.

### Example sheet

| Title             | Date       | Description                          |
| ----------------- | ---------- | ------------------------------------ |
| Vintage Pop-up    | 14/12/2026 | Pop-up stall with 70s and 80s pieces |
| Record Swap Night | 21/12/2026 | Bring vinyl to trade                 |
| Spring Market     | 15/03/2027 | Indoor market with dozens of stalls  |

### Columns

| Column        | Description                         |
| ------------- | ----------------------------------- |
| `Title`       | Shown as the card heading           |
| `Date`        | Event date, written as `DD/MM/YYYY` |
| `Description` | Paragraph of text on the card       |

Column names are case-sensitive. `title` or `Event Name` will show as `undefined`.

> **Date format:** the page splits dates on `/` and reads them as day, month, year. A date like `2026-12-14` or `12/14/2026` will sort incorrectly. In Google Sheets, format the column as plain text, or make sure the displayed value is `DD/MM/YYYY`.

---

## Sorting

The dropdown has two options, and the heading changes with them:

| Option value | Dropdown label  | Heading         | Order                         |
| ------------ | --------------- | --------------- | ----------------------------- |
| `closest`    | Upcoming Events | Upcoming Events | Earliest date first (default) |
| `furthest`   | Future Events   | Future Events   | Latest date first             |

Sorting only changes the order. It does not hide past events, so remove or archive old rows in the sheet if you don't want them listed.

To change the heading text, edit the `titles` object. The keys must match the `value` attributes on the `<option>` tags:

```js
const titles = {
  closest: "Upcoming Events",
  furthest: "Future Events",
};
```

To also change the browser tab title with the dropdown, add this line inside `renderEvents`:

```js
document.title = titles[sortOrder];
```

---

## Theming

Colours and sizing live in `:root`:

```css
:root {
  --bg: #e9e7e7; /* page background */
  --card-bg: #3a3535; /* event cards and dropdown */
  --head-text: #3a3535; /* heading and intro paragraph */
  --text: #d1cccc; /* card body text */
  --accent: #d1cccc; /* card titles and hover border */
  --muted: #d1cccc; /* card dates */
  --radius: 14px; /* corner radius */
  --max-width: 700px; /* width of the list */
}
```

### Font

The page loads `NeueMontreal-Medium.otf` from the same folder via `@font-face`. To use another font, change the `src` and the `font-family` name, or replace both with a system font such as `system-ui, sans-serif`.

### Logo

The logo is `logo black.png`, shown at up to 150px wide and centered. File names with spaces can cause trouble on some hosts, so consider renaming it to `logo-black.png` and updating the `src`.

### Hover glow

The card hover shadow uses a blue tint (`rgba(74,144,226,0.25)`). Change it in `.event:hover` and `select#sort-select:hover` if you want it to match a different palette.

---

## How it works

1. On load, the page fetches the sheet as JSON and stores the rows in `eventsData`.
2. `renderEvents()` copies and sorts the rows by date, updates the heading, and builds one card per event.
3. When the dropdown changes, `renderEvents()` runs again with the new sort order.

The sort works on a copy of the data, so switching back and forth never loses or reorders the original rows.

---

## Security note

Cards are built with `innerHTML`, so anything in the sheet is inserted as HTML. That is convenient (you can use `<b>` or `<a>` in a description) but it means anyone who can edit the sheet can add markup or scripts to your page. Only share edit access with people you trust, or switch the card to `textContent` if you want plain text only.

---

## Troubleshooting

| Problem                         | Likely cause                                                                                              |
| ------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Browser shows a folder listing  | Live Server found no `index.html`. Click the file, or right-click it and choose **Open with Live Server** |
| "Failed to load events."        | Sheet isn't shared as "Anyone with the link", wrong sheet ID, or the tab name doesn't match `Sheet1`      |
| Cards show `undefined`          | Header names in row 1 don't match `Title`, `Date`, `Description` exactly                                  |
| Events are in the wrong order   | Dates aren't in `DD/MM/YYYY` format                                                                       |
| Broken logo or fallback font    | `logo black.png` or `NeueMontreal-Medium.otf` isn't in the same folder as the HTML file                   |
| Changes in the sheet don't show | The browser or opensheet cached the old data. Hard refresh, or wait a minute                              |

---

## Hosting on GitHub Pages

Put the HTML file and its assets in the same folder and enable Pages for the repository (Settings, then Pages). Pages serves `index.html` as the front page. If your page has another name, such as `events.html`, link to it directly. File names are case-sensitive on Pages, so `Logo black.png` and `logo black.png` are different files.

---

## Browser support

Current versions of Chrome, Edge, Firefox and Safari, on desktop and mobile. It uses `fetch`, CSS custom properties and CSS animations. Internet Explorer is not supported.

---

## License

MIT

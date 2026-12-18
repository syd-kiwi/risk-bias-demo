# Developer README

Use this guide to find the right file, make a change, and check the result. For everyday tool edits, see the [main README](README.md).

## 1. Find what you want to change

| I want to… | Edit here | What to do |
| --- | --- | --- |
| Update a tool, description, citation, or link | Team’s private Excel workbook | Follow the [review and publishing steps](README.md#part-1-update-the-tool-collection). |
| Change the homepage wording or section order | [index.html](index.html) | Find the visible text or section and edit it. |
| Change colors, spacing, fonts, or table layout | [styles.css](styles.css) | Edit the matching style rule. This also styles the author page. |
| Update author names, biographies, or photos | [authors.html](authors.html) | Edit the matching author section. Photos are embedded image data URLs. |
| Change search, filters, sorting, or tool details | [app.js](app.js) | Use the function guide below. Also edit the control or table markup in `index.html` when needed. |
| Publish an approved Excel workbook | [Published workbook](Repository%20of%20Quality%20Assessment%20and%20Risk%20of%20Bias%20Tools%20OSF.xlsx) | Upload the approved Excel copy to `main` using the exact filename. |

**Adding tools requires team approval.** Keep unapproved candidates outside the published directory.

## 2. Preview your changes

For small text edits, use GitHub: open the file, choose the pencil icon, edit, and use **Preview** to review the diff before committing.

For layout or code changes, preview locally with Python 3:

```bash
git clone https://github.com/syd-kiwi/risk-bias-demo.git
cd risk-bias-demo
python3 -m http.server 8000
```

If you already have the repo, run the last command inside its folder. Open <http://localhost:8000/>. Stop the server with **Ctrl+C**.

There is no install or build step. Use the local server because opening an HTML file directly will prevent some data requests from working.

## 3. Follow the recipe for your change

### Change homepage text or design

1. Search `index.html` for the words you see on the page.
2. Edit the text, or move the whole section to change its order.
3. For appearance, edit the matching class in `styles.css`.
4. Refresh your preview and check both a wide and narrow window.

Keep element IDs when moving sections: JavaScript uses them. Navigation, logos, and footers are repeated across pages; update each affected page.

### Add a new spreadsheet field

Example: add a **Maintainer** field to each tool.

1. Add a `Maintainer` column to the private Excel workbook and publishing copy.
2. In `workbook.js`, add `maintainer: 'Maintainer'` to the `headers` object.
3. In the record object inside `parseWorkbook()`, add `maintainer: text(cell(row, 'maintainer'))`.
4. In `app.js`, add `['Maintainer', r.maintainer]` to the list of detail fields in `render()`.
5. To make it searchable, add `r.maintainer` to the search field list in `filterRecords()`.
6. Preview the published workbook locally and confirm the new field loads.

Follow the existing comma placement in each object or list. Adding a heading to `headers` makes it required in the published workbook. If you want a separate table column, also add its heading in `index.html` and its cell in `render()`.

### Add or change a filter

1. Add the labeled control in `index.html`.
2. Update `filterRecords()` and its call in `render()` in `app.js`.
3. In `startDirectory()`, include the new control in loading, event handling, and reset behavior.
4. Check the new filter alone, with other filters, and after **Clear filters**.

Study type choices come from the spreadsheet automatically. Evidence choices are written directly in `index.html`.

### Preview a replacement workbook

Replace `Repository of Quality Assessment and Risk of Bias Tools OSF.xlsx` in your local checkout with an approved workbook using the same filename. Keep **Sheet1** and the headings below. The entire uploaded workbook remains publicly accessible even though the website does not offer a download button. Refresh the local site and confirm that the updated tools load. The published site reads this file directly.

## 4. Understand the small amount of code

| File / function | Purpose |
| --- | --- |
| `workbook.js → loadWorkbook()` | Fetches and parses the published Excel workbook. |
| `workbook.js → parseWorkbook()` | Turns spreadsheet rows into tool records. |
| `app.js → startDirectory()` | Loads records, fills study type choices, and connects controls. |
| `app.js → filterRecords()` | Applies text search, study type, and evidence filters. |
| `app.js → render()` | Sorts results and builds the table and expanded details. |

The main page loads scripts in this order: **SheetJS → workbook.js → app.js**. Keep that order. SheetJS is bundled in `vendor/`; preserve its license.

### Spreadsheet rules to preserve

| Heading in the first row | Property used by JavaScript |
| --- | --- |
| Tool Name | `name` |
| Tool Description | `description` |
| Citation | `citation` |
| Link to tool | `url` |
| Study Type/Intended Use | `studyTypes` |
| Validation/Reliability information published | `evidence` |
| Notes | `notes` |

All seven headings are required. Column order can change.

A row with a tool name starts a record. A following row with a blank name adds only its study type to that tool. Keep those rows together. Use full visible URLs for tool links, including `https://`.

### When reorganizing files

Keep paths relative so the site works under `/risk-bias-demo/`. Update HTML links, script paths, downloads, and JavaScript fetch paths together. Fetch paths are relative to the page, not the script's folder.

Render spreadsheet content with text nodes or `textContent`, and keep the HTTP/HTTPS link checks.

## 5. Check and publish

Before committing, check the parts you changed:

- Text or design: check desktop and narrow layouts, links, and keyboard access.
- Directory code: check search, combined filters, sorting, clear filters, expanded details, and no results.
- Data loading: confirm the approved workbook loads. Block the workbook request and reload to verify the error message, then unblock it.

Review the diff and preview website changes before committing to `main`. This repo has no committed automated test suite.

After merging, check the deployment in GitHub **Settings → Pages**, then open [the published website](https://syd-kiwi.github.io/risk-bias-demo/) and verify the change. Workbook and code changes appear after the Pages deployment.

To roll back, revert the change in GitHub or publish the previous approved workbook. Keep the author credits, original Duke attribution and shared Virginia Tech and Duke identity, collection license, and dependency license.

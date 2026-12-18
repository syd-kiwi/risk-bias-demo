# Quality Assessment and Risk of Bias Tool Repository

[View the website](https://syd-kiwi.github.io/risk-bias-demo/) | [About the authors](https://syd-kiwi.github.io/risk-bias-demo/authors.html)

A searchable collection of assessment tools by Leila Ledbetter and Stephanie Hendren.

This guide explains how librarians can maintain the website.

- [Part 1: Update the tool collection](#part-1-update-the-tool-collection). No coding required.
- [Part 2: Update the website layout](#part-2-update-the-website-layout). Basic website edits.

## Part 1: Update the tool collection

The website gets its tool information from an Excel file. To update the website, simply edit the workbook, get approval, and upload the approved version to GitHub.

### Step 1: Download the Excel file from GitHub

1. Open the [GitHub repository](https://github.com/syd-kiwi/risk-bias-demo).
2. Select the [Excel file](Repository%20of%20Quality%20Assessment%20and%20Risk%20of%20Bias%20Tools%20OSF.xlsx).
3. Select **Download raw file** to save it to your computer.
4. Keep a backup of the original file.
5. Open the downloaded file in Excel and select the **Sheet1** tab.

You will edit this file on your computer and upload it to GitHub to replace the existing file.

### Step 2: Add, edit, or remove tools

#### Add a tool

1. Check that the tool is not already listed.
2. Add a new row after the last study type of an existing tool, or at the end of the sheet.
3. Fill in the following columns:

| Column | What to enter |
| --- | --- |
| Tool Name | Full name of the tool |
| Tool Description | What the tool assesses |
| Citation | Original publication or reference |
| Link to tool | Full website link, starting with `https://` |
| Study Type/Intended Use | Type of study or intended use |
| Validation/Reliability information published | Yes or No, based on the source. Leave blank if not recorded. |
| Notes | Additional information that can be shared publicly |

If a tool applies to more than one study type, add a separate row directly below it for each additional study type. Fill in only the **Study Type/Intended Use** column in those rows.

Example:

| Tool Name | Study Type/Intended Use |
| --- | --- |
| Example Tool A | Cohort studies |
| | Case-control studies |
| Example Tool B | Randomized controlled trials |

This example contains two tools. Tool A has two study types.

Check the citation and open the link to make sure it works.

#### Edit a tool

1. Use **Find** in Excel to search for the tool name.
2. Update the information in the relevant cells.
3. Add or remove study type rows if needed.

#### Remove a tool

1. Find the tool in Excel.
2. Select the entire row and any additional study type rows directly beneath it, stopping before the next named tool.
3. Right-click the selected row numbers and select **Delete**.

Do not just erase the tool name. This may cause the website to attach the remaining study types to the previous tool.

### Step 3: Review and save

Get team approval, including Leila's approval for new tools, before publishing.

Save the approved Excel Workbook (.xlsx) with this exact filename:

`Repository of Quality Assessment and Risk of Bias Tools OSF.xlsx`

Before uploading, check that:

- The worksheet is named **Sheet1**.
- All seven column headings are unchanged and in the first row.
- The existing Excel formatting is preserved.
- Each tool and its study type rows stay together. Do not sort individual rows separately.
- Private notes, candidate tools, and unapproved information have been removed from every tab, including hidden tabs. Visitors can download the entire workbook.

Close the Excel file after saving it.

### Step 4: Upload the Excel file to GitHub

1. Sign in to GitHub.
2. Open the [GitHub repository](https://github.com/syd-kiwi/risk-bias-demo).
3. Make sure you are on the **main** branch.
4. Select **Add file → Upload files**.
5. Drag the updated Excel file into the upload area, or select it from your computer. Upload it to the main file list, not a folder.
6. Make sure the filename matches the existing file exactly. Do not add a date, version number, or `(1)`.
7. Enter a short description, such as "Add approved assessment tool."
8. Select **Commit directly to the main branch**, then **Commit changes**.

A commit saves your changes to GitHub. You do not need to edit any code or create a new branch.

If you cannot upload or save the file, contact the repository administrator.

### Step 5: Check the website

1. Open the [Actions tab](https://github.com/syd-kiwi/risk-bias-demo/actions).
2. Wait for the website update (GitHub Pages deployment) to show a green check mark.
3. Open the [website](https://syd-kiwi.github.io/risk-bias-demo/) and refresh it.
4. Search for the updated tool. If you removed a tool, make sure it is gone.
5. Check its citation, link, and study types.
6. Select **Download tool data** and check that the downloaded file contains your changes.

**If the changes do not appear:** Check that the upload succeeded, confirm the filename, and refresh the website again.

**To undo an update:** Upload the previous approved workbook using the same filename and follow the same steps.

## Part 2: Update the website layout

The Excel file controls the tool data. The following files control how the website looks and works.

### Which file should I edit?

| What to change | File |
| --- | --- |
| Homepage text, titles, and headings | [index.html](index.html) |
| Colors, fonts, spacing, and table layout | [styles.css](styles.css) |
| Author names, photos, biographies, and links | [authors.html](authors.html) |
| Search, filters, sorting logic, and tool details | [app.js](app.js) |
| How the website reads Excel files | [workbook.js](workbook.js) |

### How to edit a website file

1. Open the file on the **main** branch.
2. Select the pencil icon (**Edit this file**).
3. Find the text or setting you want to change.
4. Edit the text or setting.
5. Review your changes. To see how a layout change will look on the website, follow the [local preview instructions](DEVELOPER_README.md#2-preview-your-changes). GitHub's file preview does not show the actual website.
6. After review, select **Commit changes**, enter a brief description, and save to **main**.
7. Wait for the update in [Actions](https://github.com/syd-kiwi/risk-bias-demo/actions), then check the website on a computer and phone.

### Common changes

**Change a heading:** Open `index.html`. Search for `Browse assessment tools` and replace it with the new heading.

**Change the default tool order:** The website currently opens with **Tool name A–Z** selected. Open `index.html` and search for `id="sort"`. Move the word `selected` to the option you want:

- Spreadsheet order: displays tools in the order they appear in Sheet1.
- Tool name A–Z: displays tools alphabetically.
- Tool name Z–A: displays tools in reverse alphabetical order.

The current A–Z default is:

```html
<select id="sort">
  <option value="source">Spreadsheet order</option>
  <option value="az" selected>Tool name A–Z</option>
  <option value="za">Tool name Z–A</option>
</select>
```

**Change the appearance:** Open `styles.css` and search for the following settings:

| Website area | What to search for |
| --- | --- |
| Header and title | `header`, `.hero`, `h1` |
| Page width and spacing | `main`, `nav`, `.hero`, `footer` |
| Search and filters | `.filters` |
| Table | `.table-wrap`, `table`, `th`, `td` |
| Author page | `.author-profile`, `.author-photo`, `.author-bio` |

Keep the existing element IDs, credits, license, and university branding. Ask the website maintainer before changing filters, table columns, or Excel column headings.

For more technical instructions, see the [Developer README](DEVELOPER_README.md).

## Credits and license

Repository © 2026 Leila Ledbetter and Stephanie Hendren. [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). [Original OSF repository](https://osf.io/ws824/). Web adaptation by [Sydney Johns](https://github.com/syd-kiwi).

Spreadsheet reader: SheetJS Community Edition 0.20.3, Apache 2.0. See [license](vendor/SHEETJS-LICENSE.txt).

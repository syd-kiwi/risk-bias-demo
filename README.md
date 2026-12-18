# Quality Assessment and Risk of Bias Tool Repository

[View the website](https://syd-kiwi.github.io/risk-bias-demo/) · [About the authors](https://syd-kiwi.github.io/risk-bias-demo/authors.html)

A searchable collection of assessment tools by Leila Ledbetter and Stephanie Hendren.

This guide is for librarians maintaining the collection. You do not need to know how to code to add, edit, or remove a tool.

## Part 1: Update the tool collection

### Review and publish tool updates

The website reads an Excel spreadsheet. To update the collection, edit the spreadsheet, obtain approval, and upload the updated file to GitHub. The website will use the new spreadsheet after it is published.

### Step 1: Open the Excel workbook

- Open the team's private working workbook in the shared folder. Work there so that candidate tools and reviewer notes remain private.
- If you need a reference copy of what is currently on the website, select **Download tool data** on the [website](https://syd-kiwi.github.io/risk-bias-demo/) or download the [published Excel workbook](Repository%20of%20Quality%20Assessment%20and%20Risk%20of%20Bias%20Tools%20OSF.xlsx).
- Keep a backup of the previous approved workbook before making changes.
- Open the **Sheet1** tab in Microsoft Excel.

### Step 2: Make your changes

#### Add a tool

1. Check that the tool is not already listed.
2. Insert a new row at the desired location, between existing tools and their associated study types, or at the end of the spreadsheet.
3. Enter the tool's information using the existing column headings:

| Column | What to enter |
| --- | --- |
| Tool Name | Full name of the assessment tool. |
| Tool Description | A brief description of what the tool assesses. |
| Citation | The original reference or publication. |
| Link to tool | Full web address, beginning with `https://`. |
| Study Type/Intended Use | The study design or intended application. |
| Validation/Reliability information published | Yes or No, as supported by the source; leave blank if not recorded. |
| Notes | Any additional public information about the tool. |

4. If a tool has multiple study types, insert one additional row per study type directly below its main row. Leave the **Tool Name** and all other cells blank on those additional rows; complete only **Study Type/Intended Use**.

For example, the following rows represent **two tools**, not three. The names and study types here are illustrative.

| Tool Name | Study Type/Intended Use |
| --- | --- |
| Example Tool A | Cohort studies |
| | Case-control studies |
| Example Tool B | Randomized controlled trials |

5. Verify the citation and test the link. Obtain team approval before publishing any new tool.

#### Edit an existing tool

1. Use Excel's **Find** feature to locate the tool by name.
2. Update the relevant cells, such as its description, citation, link, or notes.
3. To add or remove an intended use, update the study type rows associated with that tool.

#### Remove a tool

1. Find the tool in Excel.
2. Select its row number and any additional study type rows immediately below it (up to, but not including, the next named tool).
3. Right-click the selected row numbers and choose **Delete** to remove the entire rows. Do not just clear the name cell; otherwise, leftover study types may be assigned to the previous tool.

### Step 3: Review and save the approved workbook

- Confirm the changes with the team before publishing.
- Save a separate public copy as an **Excel Workbook (.xlsx)** with this exact filename:

  `Repository of Quality Assessment and Risk of Bias Tools OSF.xlsx`

- Keep the worksheet named **Sheet1**, all seven column headings in the first row, and the existing spreadsheet formatting. You do not need to change any headings.
- Keep each tool and its study type rows together. The website's default **Spreadsheet order** follows the order in Sheet1, so avoid sorting individual rows separately.
- Check every worksheet, including hidden tabs. Remove private notes, unapproved tools, and other internal information from the public copy. Visitors can download the entire workbook, not just Sheet1.
- Close the saved Excel file before uploading.

### Step 4: Upload the updated workbook to GitHub

1. Sign in to GitHub using an account with permission to edit this repository.
2. Open the [repository](https://github.com/syd-kiwi/risk-bias-demo) and make sure the branch selector says **main**.
3. Select **Add file → Upload files**.
4. Drag the updated Excel workbook into the upload area, or choose it from your computer. Upload it to the main file list, not a subfolder.
5. Check that the filename matches the existing workbook exactly. Do not include an extra date, version number, or `(1)` in the filename.
6. Enter a short description of the update (for example, "Add approved assessment tool").
7. Choose **Commit directly to the main branch** and select **Commit changes**.

A commit saves the new version of the workbook on GitHub. You do not need to edit any website files or create a new branch for a routine tool update. If the upload option or direct commit is unavailable, ask the repository administrator for assistance.

### Step 5: Confirm the update on the website

1. Open the repository's [Actions tab](https://github.com/syd-kiwi/risk-bias-demo/actions) and wait for the GitHub Pages deployment to finish successfully (a green check mark).
2. Open the [website](https://syd-kiwi.github.io/risk-bias-demo/) and refresh the page.
3. Search for the tool you added or edited. If you removed a tool, confirm it no longer appears.
4. Check its citation, link, and study type filters as applicable.
5. Select **Download tool data** and confirm that the downloaded workbook contains the approved changes.

If the website still shows the old information, confirm the deployment succeeded, check the uploaded filename, and refresh the page again. If you need to undo a change, upload the previous approved workbook using the same filename and repeat the verification steps.

## Part 2: Update the website layout

Layout changes are separate from updates to the tool collection. They require small edits to the website files rather than the Excel workbook.

### Which file should I edit?

| What I want to change | File |
| --- | --- |
| Homepage title, introduction, headings, or section order | [index.html](index.html) |
| Colors, font sizes, spacing, table widths, or overall appearance | [styles.css](styles.css) |
| Author names, biographies, links, or photos | [authors.html](authors.html) |
| Search, filters, sorting behavior, or information shown in each tool's details | [app.js](app.js) |
| How the website reads the Excel spreadsheet | [workbook.js](workbook.js) |

### How to make a small layout or wording change

1. Open the relevant file from the table above on the **main** branch.
2. Select the pencil icon (**Edit this file**) in GitHub.
3. Find the text or style you want to update.
4. Make your change. For example, to rename the directory heading, find `Browse assessment tools` in `index.html` and replace those words with the new heading.
5. Select **Preview** to review the edits to the file. For a visual layout change, follow the [Developer README](DEVELOPER_README.md#2-preview-your-changes) to test the website locally before publishing; GitHub's file preview is not a live website preview.
6. Select **Commit changes**, enter a short description, and commit to `main` after review.
7. Wait for the Pages deployment in [Actions](https://github.com/syd-kiwi/risk-bias-demo/actions), then check the updated website on a computer and a narrow or mobile screen.

### Where to find common layout settings

| Website area | What to look for |
| --- | --- |
| Header and page title | `header`, `.hero`, and `h1` in `styles.css` |
| Page width and spacing | `main`, `nav`, `.hero`, and `footer` in `styles.css` |
| Search and filter layout | `.filters` in `styles.css` |
| Table appearance | `.table-wrap`, `table`, `th`, and `td` in `styles.css` |
| Author page layout | `.author-profile`, `.author-photo`, and `.author-bio` in `styles.css` |
| Default tool order | The `sort` dropdown in `index.html`; move the `selected` attribute to the preferred existing option (spreadsheet order, A–Z, or Z–A). |

Preserve existing element IDs, attribution, license information, and Duke branding. Changes to filters, table columns, or spreadsheet headings may require coordinated edits to more than one file. See the [Developer README](DEVELOPER_README.md) for detailed instructions or ask the website maintainer for assistance.

## Credits and license

Repository © 2026 Leila Ledbetter and Stephanie Hendren. [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). [Original OSF repository](https://osf.io/ws824/). Web adaptation by [Sydney Johns](https://github.com/syd-kiwi).

Spreadsheet reader: SheetJS Community Edition 0.20.3, Apache 2.0. See [license](vendor/SHEETJS-LICENSE.txt).

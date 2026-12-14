# Quality Assessment and Risk of Bias Tool Repository

[View the website](https://syd-kiwi.github.io/risk-bias-demo/) · [About the authors](https://syd-kiwi.github.io/risk-bias-demo/authors.html)

A searchable collection of assessment tools by Leila Ledbetter and Stephanie Hendren.

## Review and publish tool updates

1. Edit the team's private Excel workbook in your shared folder. Keep candidate tools and reviewer notes there. Get Leila's approval before adding tools.
2. Create a separate Excel file with only the approved **Sheet1** and save it as `source-workbook.xlsx`. Open that copy before uploading and confirm it contains one tab and only public content. The website offers this whole file for download.
3. In the [GitHub repository](https://github.com/syd-kiwi/risk-bias-demo), choose **Add file → Upload files** and upload `source-workbook.xlsx` at the top level. Choose **Create a new branch for this commit and start a pull request**. Include a short summary of the approved changes so the publisher can review it.
4. Merge the pull request to publish. When the [GitHub Pages deployment](https://github.com/syd-kiwi/risk-bias-demo/actions) succeeds, [open the website](https://syd-kiwi.github.io/risk-bias-demo/) and check a tool you changed.

### Spreadsheet rules

- Keep the tab named **Sheet1** and keep all seven column headings.
- Keep each tool’s rows together. Additional study types go below the tool with the name cell blank. Remove the full group of rows when deleting a tool.
- Use the full address, including `https://`, in **Link to tool**.

If you need to undo a published change, upload the previous approved workbook and merge it through the same process.

For website maintenance and layout changes, see the [Developer README](DEVELOPER_README.md).

## Credits and license

Repository © 2026 Leila Ledbetter and Stephanie Hendren. [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). [Original OSF repository](https://osf.io/ws824/). Web adaptation by [Sydney Johns](https://github.com/syd-kiwi).

Spreadsheet reader: SheetJS Community Edition 0.20.3, Apache 2.0. See [license](vendor/SHEETJS-LICENSE.txt).

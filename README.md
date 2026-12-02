# Wmreport Format

## Installing

*TODO*: Replace the `<github-organization>` with your GitHub organization.

```bash
quarto use template <github-organization>/wmreport
```

This will install the extension and create an example qmd file that you can use as a starting place for your article.

## Using

*TODO*: Describe how to use your extension.

## Format Options

Set these in the document YAML. Empty fields are not printed on the cover, colophon or justification.

- `cover_image`: path to an image, shown at the top of a digital cover page before the title page (16.5 cm wide).
- `# Annex ...` headings: level-1 sections starting with `Annex` are placed after the Justification, each on a new page, unnumbered.

## Example

Here is the source code for a minimal sample document: [example.qmd](example.qmd).


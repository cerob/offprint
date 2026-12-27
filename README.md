# Offprint

Read your notes like a journal article, and export them as a two-column PDF.

![A note in Offprint](screenshots/screenshot.png)

An offprint is a separate printing of a single journal article. This theme sets notes in a Palatino-style text face with sans-serif headings, abstracts and captions, in black, white and grey. Color appears only in code, highlights, and callouts that report a problem. Dark mode uses the same greys, reversed.

Inspired by the typography of two-column engineering journals. Not affiliated with or endorsed by any of them.

## PDF export

Use **Export to PDF** as usual. You get two columns, a full-width title and abstract, and page numbers. The theme sets its own page margins, so the Margin option in the export window has no effect.

![The first page of an exported PDF](screenshots/pdf.png)

## Writing with it

An abstract:

```md
> [!abstract]
> What the note says, in a few sentences.
```

A figure or table with a caption. Add `|wide` to span both columns in the PDF:

```md
> [!figure] Fig. 1. What the picture shows.
> ![[picture.png]]

> [!table|wide] Table 1. What the table compares
> | Method | Error |
> | ------ | ----: |
> | First | 0.02 |
```

Footnotes appear as numbered citations, such as [1].

The `sample` folder has a complete note to try.

## Accent colour

Links, citations, tags, checkboxes and buttons are grey by default. To use your own colour, go to **Settings -> Appearance -> Accent color**. Pick a darker colour for light mode or a lighter one for dark mode, so links stay easy to read.

## Options

Install the [Style Settings](https://community.obsidian.md/plugins/obsidian-style-settings) plugin to change these for the whole vault. To change one note, add the class to its `cssclasses` property.

| Option                                  | Class                 |
| --------------------------------------- | --------------------- |
| Left-align text                         | `offprint-ragged`     |
| Space between paragraphs, not an indent | `offprint-spaced`     |
| One-column PDF                          | `offprint-one-column` |

## Accessibility

- With the default accent colour, text has a contrast ratio of at least 4.5:1 in light and dark mode, including code and muted labels.
- Links are underlined, not marked by color alone.
- Keyboard focus has a clear outline.
- Increased contrast, reduced motion and high contrast settings are respected.
- Text is justified only in wide panes. If justified text is hard for you to read, turn on **Left-align text**.

Hyphenation depends on your device. Where Obsidian has no hyphenation dictionary, justified lines can look a little looser. It also follows the language set for Obsidian, not the language of the note.

## Install by hand

1. Create the folder `.obsidian/themes/Offprint` in your vault.
2. Copy `theme.css` and `manifest.json` into it.
3. Restart Obsidian, then choose Offprint under **Settings -> Appearance -> Themes**.

Requires Obsidian 1.13.4 or later.

## Editing the theme

All the styles are at the top of `theme.css`. The embedded fonts are at the end. To check your changes against the rules Obsidian uses for review:

```sh
npm install --no-save stylelint@17 stylelint-config-obsidianmd
npx stylelint theme.css
```

## Licence

The theme is under the MIT License.

The fonts are modified versions of TeX Gyre Pagella and TeX Gyre Heros under the GUST Font License. See `fonts/NOTICE.md`.

Offprint theme makes no network requests.

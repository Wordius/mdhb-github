+++
title = "Obsidian plugins: Shunn Export"
description = "News from the world of markdown"
date = 2026-12-05
[taxonomies]
tags = ["markdown", "markdown editors", "Obsidian", "plugins", "Shunn Exporter", "Shunn", "writers", "writing", "manuscript exporters"]
+++

### The developer says…

Export your Obsidian notes as properly formatted Shunn manuscript DOCX files, ready for short fiction submission.

The plugin implements William Shunn’s Proper Manuscript Format – the industry standard for short fiction submissions to speculative fiction magazines and beyond.

### Features

Mechanical formatting requirements are handled automatically:

- Font and size: Courier New, Courier or Times New Roman. Set at 12pt throughout.
- Line spacing: double-spaced.
- Paragraph indent: ½ inch first-line indent on every body paragraph.
- Margins: 1 inch on all four sides.
- First-page header: contact block (name, address, phone, email) upper-left; approximate word count upper-right, rounded to the nearest 100.
- Running header: `Surname / Title / Page` flush right from page 2 onwards, suppressed on page 1.
- Title page: title bold and centred roughly one-third down the page, byline below it.
- YAML frontmatter: stripped before export.
- Scene breaks: `#`, `* * *`, `---`, or `***` on their own line all become a centred `#`.
- Scene labels: markdown headings (`## Part Two`) become bold centred text with an automatic `#` break before them.
- Italics: `*word*` or `_word_` becomes italic (or underline, via toggle).
- Em dashes: `--` is converted to `—`.

### Our view

Everything that helps towards getting you published is a good thing.

#### Links

- [GitHub](https://github.com/easonblackwood/shunn-exporter) 
- [Obsidian Community Plugins](https://community.obsidian.md/plugins/shunn-export)

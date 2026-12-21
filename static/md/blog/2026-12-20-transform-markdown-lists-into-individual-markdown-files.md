+++
title = "Transform a markdown list into individual markdown files"
description = "Faced with a markdown list containing more than 800 items, I turned to AI to transform that list into documents. Python, as it turns out, was the tool of choice"
date = 2026-12-20
[taxonomies]
tags = ["markdown", "python", "markdown lists", "DeepSeek"]
+++

Anyone who has read my posts here will be aware that a) I am not a coder and b) I am not on board with AI, not fully anyway. Using AI to plan a trip to the States in 2025 is about the sum of my journeys into AI-Land. Oh, plus there’s my experiment to [make a markdown editor](/blog/use-ai-make-markdown-editor-notes-app/).

But I had a problem. Over the past 14 months, I have built up a list of more than 800 markdown-related apps and services. I wanted to transform that list into individual documents. The thought of creating those documents manually was something I kept putting off, naturally. So I turned to AI.

Some of those documents will never be opened, but a fair number will. Those that are opened will eventually contain details about the app or service, links to the various conversations I have had with developers, issues reported, etc.

I instructed the AI agent as follows:

> Transform a markdown list into individual markdown documents. Use a specific folder in user/documents containing the list and put the results in a folder called users/documents/output. Please provide results in zsh and python

Take out the bit where I mention the shell (`zsh`); to my mind, it’s not worth the hassle. This was about my third attempt at formulating a question. I had no clue as to what package the AI agent would use until I had read through the first reponse. It was only when I spotted Python in that response that I realised I had that package installed already. 

Each list item starts with a `[link]()`. The aim of the script is to create the document from the part that says ‘link‘, or the visible text. So one item in the list is 

```
- [Obsidian](https://obsidian.md/) Text…
```

This is the part I wanted to become the file name of the resulting document. For an additional challenge I wanted all file names in lowercase.

It’s worth noting that my list is broken up by headings, so `### A`, `### B`, `### C`, and so on, to make navigating the document via its outline easier. The script recognises this and ignores all headings.

Tools you need:

- Terminal
- Python 3.

I created the following document structure. First, I created the directory called ‘List’ in the ‘Documents’ folder. Inside that folder I put a file called ‘list.md‘, which contained my list of links. Then I added another directory called ‘scripts’, which contained the script detailed below. The ‘output’ directory is created by the script so there’s no need to create that.

```
/Users/USERNAME/Documents/
├─- List/
├── list.md                          ← input
├── scripts/
│   └── split_list_by_link.py        ← script (BASE_DIR points here)
```

And here’s the script that AI came up with. If you want to use it, the only thing you need to change is one instance of USERNAME on line 7:

```python
#!/usr/bin/env python3
"""Split a Markdown list (### section dividers + `-` items) into one file per item, named by the first link's bracket text in each item (lowercase filenames)."""
import re
from pathlib import Path
BASE_DIR = Path("/Users/USERNAME/Documents/List")
INPUT_FILE = BASE_DIR / "list.md"
OUTPUT_DIR = BASE_DIR / "output"
HEADING_RE = re.compile(r"^#{1,6}\s+")
ITEM_RE = re.compile(r"^-\s+(.*)$")
FIRST_LINK_RE = re.compile(r"\[([^\]]+)\]\([^)]+\)")
def sanitize_filename(name: str) -> str:
    name = re.sub(r'[<>:"/\\|?*]', "_", name.strip())
    name = re.sub(r"\s+", "_", name)
    name = name.lower()
    return name[:100] or "untitled"
def split_items(content: str):
    items = []
    current = None
    for line in content.splitlines():
        if ITEM_RE.match(line):
            if current is not None:
                items.append(current)
            current = [line]
        elif current is not None and line.startswith((" ", "\t")):
            current.append(line)
        elif HEADING_RE.match(line) or line.strip() == "":
            if current is not None:
                items.append(current)
                current = None
        else:
            if current is not None:
                items.append(current)
                current = None
    if current is not None:
        items.append(current)
    return ["\n".join(item).strip() for item in items]
def main():
    if not INPUT_FILE.exists():
        raise FileNotFoundError(f"Input file not found: {INPUT_FILE}")
    content = INPUT_FILE.read_text(encoding="utf-8")
    items = split_items(content)
    if not items:
        print("No `-` list items found.")
        return
    OUTPUT_DIR.mkdir(parents=True, exist_ok=True)
    used = set()
    for item in items:
        first_line = item.splitlines()[0]
        m = FIRST_LINK_RE.search(first_line)
        base = sanitize_filename(m.group(1)) if m else "untitled"
        filename = f"{base}.md"
        n = 2
        while filename in used:
            filename = f"{base}_{n}.md"
            n += 1
        used.add(filename)
        (OUTPUT_DIR / filename).write_text(item + "\n", encoding="utf-8")
        print(f"Written: {OUTPUT_DIR / filename}")
    print(f"\nDone. {len(items)} files written to {OUTPUT_DIR}")
if __name__ == "__main__":
    main()
```

To execute the script, type the following into Terminal (again, change USERNAME):

```zsh
python3 /Users/USERNAME/Documents/List/scripts/split_list_by_link.py
```

### Result

The result can be seen in the `output` directory below:

```
/Users/USERNAME/Documents/
├─- List/
├─- list.md                          ← input
├── scripts/
│   └── split_list_by_link.py        ← script (BASE_DIR points here)
└── output/                          ← created automatically
    ├── apple.md
    ├── apricot.md
    ├── banana.md
    └── obsidian.md
```

I could have claimed to be a python ninja, but I’m not. That accolade goes to [DeepSeek](https://deepseek.com/), which saved me a tonne of work, and it was free.

*Haven’t found what you’re looking for? Try this site’s list of recommended [markdown editors](/markdown-editors/).*
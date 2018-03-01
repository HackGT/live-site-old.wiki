Generic pages are great for:
* Things that shouldn't go in a block
* Special pages that require JavaScript

To make a generic page:
1. Add a Markdown file to the _event_pages directory
2. Add and modify the frontmatter below.  Replace the parts in [brackets] with the appropriate text (but without the brackets)
```yaml
---
layout: page
title: [Your title here]
permalink: [If you want one]
---
```

**title** is text displayed as the main page header as well as how the page will be identified in the navigation bar.

**permalink** is an optional field.  By default, the page will be accessible at whatever.hack.gt/file_name.  That means for a file called "about.md," you would access it at whatever.hack.gt/about

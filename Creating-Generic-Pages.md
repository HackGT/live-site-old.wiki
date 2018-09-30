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

# Adding and Formatting Text
You can use standard Markdown syntax to format text, but here's the *really* abbreviated version.

For normal text, you can just type:
`This text appears without any formatting.`

To create bold text, surround it with `**`:
`**This text will appear bold.**`

To create italicized text, surround it with `*`:
`*This text is italicized.*`

To create a link:
`[link text](https://example.com)`

To create a new line, press enter two times wherever you want the new line to start.

To use code styling:
```
`This is inline code styling.`
```
On a real page, you can leave out the `\`

# Adding Images
To add an image to a generic page, use the standard Markdown image syntax:
```markdown
![alt-text](/path/to/image.png)
```

Put your image in the `assets` folder.  Then reference it on your page using the path `/assets/image.png`.  Remember to include the leading `/`!

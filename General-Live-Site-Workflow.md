We've got blocks, pages, schedules, and a whole lot more, but where do you even start?  Here's a sample way to organize live site content using blocks, pages, and schedules, to help you get comfortable, especially if you don't have Jekyll installed locally to preview the site.

# Structure of a Live Site Repository
When you're adding content to the live site, there are a few folders and files that you'll want to pay attention to.  These are:

* `_event_pages` - These represent all the pages that go on the live site.  Each file in this folder will have a link to it in the site's navigation bar.
* `_blocks` - This is a special folder that contains reusable bits of information.  Say you had a block of WiFi information - you could create a block for this and include it on multiple pages.
* `_data/navbar_links.yaml` - This file contains custom links you'd like to appear in the navbar.  The file contains an example of how to add more links.
* `_config.yml` - This contains certain parameters like the site name and social media handles.
* `_sass` - All the live site's custom styling is contained in this folder.

# The Home Page
The home page should be the first page visitors to the live site see, and it should be constructed using [blocks](https://github.com/HackGT/live-site/wiki/Blocks).  Create a block for each group of important information you need to include on this page.  The Blocks page has more information about this.

## General steps to create a home page:

1. Add a file called `home.md` to `_event_pages`
2. In the [frontmatter](https://github.com/HackGT/live-site/wiki/Jekyll-Basics), add
```yaml
permalink: /
```
so this page appears when you visit `live.event.hack.gt`

3. Follow the instructions in [Blocks](https://github.com/HackGT/live-site/wiki/Blocks) to create a `two_column` layout and add information blocks to it.

# Generic Pages
For pages where you need some text content or otherwise, create a generic page using the `page` template.  See [Creating Pages](https://github.com/HackGT/live-site/wiki/Creating-Generic-Pages) for details on how to add elements like text and images.  By default, pages in `_event_pages` have a permalink `/` and then the file's name without the extension (so `map.md` would be accessible by default at `/map`.  You can add the `permalink` variable to the page's frontmatter to set a different permalink.

# Schedule Pages
Schedule pages use custom Javascript to render the latest schedule from a version of the schedule defined in Google Calendar.  Check out the [Schedule](https://github.com/HackGT/live-site/wiki/Add-Schedules) docs for all the details.

# The Navigation Bar
## What is the navigation bar?
The navigation bar, or navbar for short, is the area of the page at the top of the screen.  It contains:

1. The title of the site, for example, HackGT Live
2. Links to all the pages (in `_event_pages`) on the site
3. Custom links you define (in `_data/navbar_links.yaml`)

## Adjusting the Navbar Contents

### Change the Site Title
You can do this in `_config.yml`.  Change the value of the `title` variable.

### Change the Links in the Navbar
There are 2 reasons a link appears in the navbar:

1. A file exists in `_event_pages`
2. A link is defined in `_data/navbar_links.yaml`

To change a link in the navbar, you'll want to look to one of these 2 places to make the adjustment.  For `_event_pages` files, you can change what name appears in the navbar by changing the `title` frontmatter parameter for the page.





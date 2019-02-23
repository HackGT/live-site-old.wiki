Live site schedules are defined using a public Google Calendar, which means that updating events during an event is super simple - change a calendar event, and the new schedule is available to participants as soon as they refresh the schedule page.

# What does a schedule look like?

The schedule looks a lot like a [block](https://github.com/HackGT/live-site/wiki/Blocks), but the content is generated when the page is loaded.

Schedules:
* Fade out completed events
* Separate events by day
* Sort events by earliest day, then earliest start time, then earliest end time, then alphabetically by title
* Can be collapsed by day
* Always fetch the latest information when they are loaded
* Will show pretty error messages if there are any JS errors

Sample page with two schedules:
![Example schedule page](https://i.imgur.com/nOYyaRi.png)


# How do I add a schedule?
To create a schedule page, you'll need to complete three primary steps:
1. Create a Google Calendar for each schedule to be included on the page
2. Obtain an API key
3. Add specific metadata about each calendar to the schedule page's [frontmatter](https://github.com/HackGT/live-site/wiki/Jekyll-Basics)

**For best results, don't include more than 2 calendars on a single page.**

## Create the Google Calendar
1. Sign in to a Google Account whose **email address can be public** (i.e., you would be comfortable posting this email on a public contact page)
2. Go to [Google Calendar](calendar.google.com)
3. Click the + in the left sidebar, and then click **New calendar**
4. Enter a name for the calendar in the **Name** field.  Remember that this will be publicly visible!
5. Click **Create**
6. Find the name of your new calendar in the left sidebar, under **Settings for my calendars**, then click on it.
7. In the top block of the Settings page, check that the calendar's **Time zone** is correct.
8. In the **Auto-accept invitations** block, change the dropdown menu so it's set to **Do not show invitations**
9. In the **Access permission** block, check the box to **Make available to public**.  Click **OK** in the confirmation box that appears.  Make sure the dropdown menu on the same line as the checkbox says **See all event details**, not See only free/busy details.
10. Scroll down to the **Integrate calendar** block.  Make a note of the **Calendar ID** here.  It looks like lettersAndNumbers@group.calendar.google.com

## Obtain an API key
1. In order for the live site to access calendars, you'll need to create an API key.  Go to [https://console.developers.google.com/apis](https://console.developers.google.com/apis)
2. If you haven't already, create a project for storing live-site API keys.  You don't need to create a new project for every event, however.
3. Make sure you're in the right project and on the **APIs & Services Dashboard**.
4. If this is your first time doing this for this Google Developers project, click **Enable APIs and Services** at the top-middle area of the screen.
5. Search for **calendar**
6. Click on **Google Calendar API**
7. If you see **Enable**, click that.  If you see **API enabled**, click **Manage**.
8. You'll be taken to a new page.  On this page, look at the left sidebar and click on **Credentials**.
9. Click **Create credentials**, then choose **API key**.
10. Make a note of the API key that appears on-screen.
11. Click **Restrict Key**.
12. On the new screen, enter a name for this API key in the **Name** field.  For example, **HackGT Live Site**.
13. For **Key restriction**, choose **HTTP referrers**.  Add `*.hack.gt` to this list, if it's not there already.
14. That's it for this step, yay!

## Set up the live site schedule page
1. Create a new file in the `_event_pages` folder, or use the example `schedule.md` file already there.
2. Add the [frontmatter](https://github.com/HackGT/live-site/wiki/Jekyll-Basics):
```yaml
---
calendars:
    -
      title: Calendar #1
      id: Calendar #1's ID
    -
      title: Calendar #2
      id: Calendar #2's ID
  api_key: Your API Key
  start_datetime: "2018-02-22T18:00:00-0500" #Be sure to enclose this in quotes so Jekyll doesn't interpret as a Date!
  end_datetime: "2018-02-27T15:00:01-0500" #This is the absolute latest start time to include an event on the page.  The timestamp is exclusive, meaning that to include events at 3:00 PM, you would write T15:01:00 (includes events starting as late as 15:00:59)
title: Your Title Here
layout: schedule
---
```
The **calendars** variable contains one entry (starting with the - on its own line) for each calendar you want included on the page.  Follow the example given above since the indentation of each line is very important.

For each entry in `calendars`, the `title` will be the header of the block that includes the schedule when it is rendered on the actual page.  The `id` is the calendar's ID you found in Google Calendar earlier.

For `api_key`, paste the API key you created or obtained from the Google Developers Console earlier.

For `start_datetime`, edit the date and time here so that only the events relevant to this specific event are included.  The format is year-month-day`T`hours:minutes:seconds-timezone (note the `T` after the day), or YYYY-MM-DD`T`hh:mm:ss-timezone, where `Y` is year, `M` is month (numerical, with January being 1), `d` is day, `h` is hour, `m` is minutes, `s` is seconds, and the timezone is the offset from UTC (e.g., `-0500` for Eastern time).

`end_datetime` is a similar format to `start_datetime`.  Note that this value is exclusive, so if you enter 15:00:00, events that start at 3:00:00 PM will not be included in the schedule.

For an event to be included on the schedule, its **start time** must be equal to or greater than `start_datetime` and less than `end_datetime`.

`title` is the page's overall title and the biggest text on the page.  It should be generic enough to cover both schedules on a page with two schedules, so for example, "Schedule" might be a good value for this.
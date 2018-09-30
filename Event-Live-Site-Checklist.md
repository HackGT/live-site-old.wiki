When you're creating a live site for an event, there's a lot of little things that have to be done right.  Follow this checklist to make sure you don't miss anything!  

- [ ] Add event-specific styling
- [ ] Add a favicon
- [ ] Add app icons (in `/assets`)
- [ ] Add content to the home page
- [ ] If your event has a map, add a page for it (you might want to [add an image](https://github.com/HackGT/live-site/wiki/Creating-Generic-Pages#adding-images) as well)
- [ ] Create and add content for any other custom pages you want
- [ ] Add or update the custom navbar links (see `_data/navbar_links.yaml`)
- [ ] Link to your social media in the footer (see `_data/social_media.yaml`)
- [ ] Create OneSignal integration and update `oneSignalAppId` in `_config.yml`
- [ ] Setup Google Calendar(s) for your event schedule(s) and add your API key and calendar ID(s)
- [ ] If you want to use the feedback form (appears in the footer), set the `url`, `form_id`, and `feedback` variables in `_config.yml`
- [ ] For larger events, have people test the site on various platforms (Android, iOS, Mac, Windows, Linux), devices (phone, laptop), and browsers (Chrome, Firefox, Edge, Safari)
- [ ] Deploy the site (if HackGT, in Biodomes)
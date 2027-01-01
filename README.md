# roku-feed

This repository hosts the public video feed for **The Lightbubbles** Roku channel, published by The Lightbubbles Syndicate, LLC.

- `feed.json` is the channel's video list, in Roku direct-publisher style (categories, playlists and shortFormVideos).
- The channel loads it from GitHub Pages at runtime and falls back to a copy bundled inside the channel if the network is unavailable.
- To add a section later, add a playlist and a matching entry in `categories`. To add a video, add it to `shortFormVideos` and list its `id` in a playlist.

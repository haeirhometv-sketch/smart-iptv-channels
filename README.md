# Smart IPTV channels

The channel list that the Smart IPTV app reads. It holds only channel names and links to the broadcasters' own free streams.

The app looks for a new list about once an hour, and takes it over when the number after `#X-LIST:` in `channels.m3u` is higher than the one it has. A list with fewer than 100 channels is ignored.


`live_videos.txt` holds the current live video of each YouTube channel (from version 1.26 on). It is renewed once a week. The app takes it over when the number after `#X-VIDEOS:` is higher than the one it has, and ignores a file that is short or damaged.

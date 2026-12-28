# Smart IPTV channels

The channel list that the Smart IPTV app reads. It holds only channel names and links to the broadcasters' own free streams.

The app looks for a new list every half hour while it is on, and takes it over when the number after `#X-LIST:` in `channels.m3u` is higher than the one it has. A list with fewer than 100 channels is ignored.

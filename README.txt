ANNI PERSONAL SITE — QUICK START

FILES
- index.html                     Main website
- assets/avatar.webp            Supplied illustrated avatar, converted to correctly named WebP
- assets/poster.webp            Supplied anime-sky poster, converted to correctly named WebP
- assets/video.mp4              Supplied background video converted to browser-friendly H.264/AAC MP4
- original-index-backup.html    Original source HTML kept as a rollback copy

PREVIEW
Open index.html in a browser. For the best preview of video, audio and live connections, serve the folder locally:
  python -m http.server 8000
Then visit http://localhost:8000

PUBLISH
Upload the contents of this folder to the same directory on your static host. Keep the assets/ folder beside index.html so all relative paths work. Use HTTPS so the live WebSocket and clipboard API work as expected.

LIVE DISCORD STATUS / SPOTIFY
The page uses the public Lanyard WebSocket at wss://api.lanyard.rest/socket. The Discord user ID from the original file has been retained in CONFIG.discordId. The account must first join the Lanyard Discord server (https://discord.gg/lanyard) for its presence to be available. If the live card stays on “Connecting”, check the ID, Lanyard opt-in, and whether the browser/network allows WebSockets.

CUSTOMIZE
Edit the CONFIG object near the bottom of index.html:
- discordId, displayName, username, clanTag, thought
- chips and about cards
- links (add only real public HTTPS links)

NOTES
- No API keys, passwords, or private tokens are included.
- The website only displays presence returned by Lanyard; it does not control Discord or Spotify playback.
- Background video sound starts muted. Visitors can enable it with the sound button.
- Reduced-motion preferences and data-saver mode disable background video playback.

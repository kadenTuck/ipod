# iPod Classic (web app)

An iPod Classic with a working click wheel that you add to your iPhone's Home Screen.
It browses your Spotify library, controls playback, and plays music files you add yourself.

## Put it on your iPhone (no Mac needed)

1. **Host the files (free).** Make a free GitHub account, create a new public repository,
   upload every file in this folder, then go to Settings > Pages and publish the main branch.
   You get an address like `https://yourname.github.io/ipod/`.
2. **Open that address in Safari** on your iPhone.
3. Tap **Share > Add to Home Screen**. It now opens full screen like an app.

## Connect Spotify (needs Spotify Premium)

1. Go to https://developer.spotify.com/dashboard and create an app.
2. In the app's settings add the **Redirect URI** shown in the app's Customize sheet
   (it is your page address, for example `https://yourname.github.io/ipod/`). It must match exactly.
3. Under User Management, add your own Spotify email if the dashboard asks.
4. Copy the **Client ID**, open the iPod app, tap **Customize**, paste it, tap **Connect Spotify**.
5. Open the Spotify app once and play any song so your phone shows up as a device.
   Music plays through the Spotify app; this app is the remote and display.

## Using it

- Turn your finger around the wheel to scroll. Tap the center to select.
- MENU goes back. Tap the right side to skip, left to go back a track, bottom to play/pause.
- On Now Playing, the wheel changes volume. Tap the center to switch to scrubbing.
- Customize (button under the iPod): case, wheel, screen colors, finish, wallpaper photo.
- My Library: add songs from your Files app. They are saved on the phone and play in the app.

## Notes

- iPhone does not let web apps change the system volume, so use the side buttons.
- Spotify rules for developer apps change. If playback control is refused, check the app's
  settings in the Spotify developer dashboard.

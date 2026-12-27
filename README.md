# Game Website (free on GitHub Pages)

Privacy policy + app-ads.txt + admin panel (config.json) for your Android games.

1. Use this template. Repository name must be exactly `YOUR-USERNAME.github.io`, Public.
2. Edit `site.json`: your name, email, app name.
3. Edit `app-ads.txt`: put your AdMob publisher ID (`pub-...`).
4. Settings > Pages > Deploy from a branch > `main` > Save.
5. Your links: `https://YOUR-USERNAME.github.io`, `/privacy.html`, `/app-ads.txt`, `/config.json`.

**Admin panel:** edit `config.json` to turn ads on/off or change how often interstitial ads show. The app reads it every time it opens.


## Game icons

1. Open the `images` folder in your repository.
2. Upload each game's icon there (recommended: square PNG, 512 × 512 px).
3. In `site.json`, add an `icon` field to that game's object. Example:

```json
{
  "name": "Color Match Sort",
  "icon": "images/color-match-sort.png",
  "dirUrl": "YOUR_APK_LINK",
  "playUrl": "YOUR_STORE_LINK",
  "storeName": "Amazon Appstore"
}
```

Use a different filename for every game. If an icon is missing, the website automatically displays `images/default-game-icon.svg`.

## Text selection / copying

The website source had no automatic clipboard-copy code. Text can be selected normally; it is not copied just by clicking. Copy only after selecting text with the mouse and pressing `Ctrl+C`.

# Moja Telewizja: online list

The TV reads `tiles.json` from here each time the big buttons appear. Changes can take about 5 minutes to reach it.

## Change a button or show

Edit `tiles.json` and commit to `main`. If the file has a mistake in it, the TV ignores it and keeps the last good list.

- A button has a `title`, `icon`, `color`, `type` and `url`.
- Icons: `radio`, `tv`, `news`, `dog`, `bicycle`, `church`, `hotel`, `star`, `help`.
- Types: `radio` and `video` play a stream. `app` opens a show in SBS On Demand or Stan. `suggest` offers one of its `shows` each day.
- `show` is what the TV looks for before it presses Play. For Stan, use the show's name exactly as Stan writes it. For SBS, use the last part of the show's web address.
- `until` is the last day a suggested show can be watched. It is skipped after that.
- There can be up to 8 buttons.

## Update the app

1. Build a new version with a higher `versionCode`, signed with the same key as before.
2. Add the file here.
3. Add this to `tiles.json`, next to `"tiles"`, with the new `versionCode` and the file's `raw.githubusercontent.com` address:

   ```
   "app": { "version": 10, "url": "https://raw.githubusercontent.com/hockleyjp/moja-tv/main/FILE.apk" }
   ```

The next time the big buttons appear, the TV shows a mostly white screen in English. **CANCEL** is selected first, so someone there has to press the **right arrow**, then **OK** on **INSTALL**. If they cancel, the TV asks again after 12 hours. It refuses anything that isn't a newer copy of the app with the same signature.

Never put the signing key here. This page is public.

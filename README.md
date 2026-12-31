<p align="center">
  <img src="banner.png" alt="Guckliste: everything you've watched, on one timeline." width="820">
</p>

<p align="center">
  <b>No ratings. No reviews. No sign-up. Just your history.</b>
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#using-sidestore">SideStore</a> ·
  <a href="#your-data">Your data</a> ·
  <a href="https://github.com/Todt40/Guckliste-Releases/releases">All releases</a>
</p>

---

Guckliste (German for "watch list") remembers the movies and shows you've seen. This is
where you get it for iPhone.

- 🎬 **One timeline** for movies and series, grouped by date
- 📺 **Episode by episode:** the shows you're watching stay pinned on top
- 🕰️ **Watched it ages ago?** There's a section for things you can't date anymore
- 🔁 **Rewatches** count too
- 🫧 **Liquid Glass** design, light and dark

The app itself is in German.

## Install

You need iOS 15 or later and either
[LiveContainer](https://github.com/LiveContainer/LiveContainer) (3.7.0 or later) or
[SideStore](https://sidestore.io).

**1. Add this source:**

```
https://raw.githubusercontent.com/Todt40/Guckliste-Releases/main/apps.json
```

**2. Pick your app and install it:**

| App | What it is |
|---|---|
| **Guckliste** | The regular app. This is the one you want. |
| **Guckliste Dev** | Test builds. Newer, but things may break. Keeps its own separate data. |

On the [releases page](https://github.com/Todt40/Guckliste-Releases/releases), test builds are
marked **Pre-release**; the regular app's newest version is marked **Latest**.

An app shows up in the source once its first version is out.

<details>
<summary>Other ways to install</summary>

<br>

**LiveContainer shortcut:** open this link in Safari to add the source.

```
livecontainer://sources?url=https://raw.githubusercontent.com/Todt40/Guckliste-Releases/main/apps.json
```

**By hand:** download the `.ipa` from the
[releases](https://github.com/Todt40/Guckliste-Releases/releases). It's unsigned, so it has
to be installed through LiveContainer, SideStore or a similar tool.

</details>

## Using SideStore

- **Refresh every 7 days.** With a free Apple account, apps signed by SideStore expire after a
  week and won't open until you refresh them in SideStore. Your data stays, so don't delete
  the app.
- **App limit.** A free Apple account allows 3 sideloaded apps at a time, and SideStore is one
  of them. Short on slots? Use LiveContainer, where apps inside it don't count.
- **Updates.** New versions come through the source. Install them over the existing app
  instead of deleting it first.
- **Pick one place.** Guckliste in SideStore and Guckliste in LiveContainer don't share data.
  To move, export a backup in one and import it in the other.

## Your data

Your history is stored on your iPhone only. **If you delete the app or LiveContainer, it's
gone**, so set up a backup:

- **Automatic:** Einstellungen → "Automatische Sicherung", then pick a folder, for example in
  iCloud Drive.
- **Before an update:** Einstellungen → "Sicherung exportieren".
- **To restore:** Einstellungen → "Sicherung importieren".

File picker won't open? Turn on "Fix File Picker" in LiveContainer's settings for the app.

---

<sub>This repo only holds the finished iOS builds; the source code is private. The builds,
<code>apps.json</code> and <code>icon.png</code> are published automatically.</sub>

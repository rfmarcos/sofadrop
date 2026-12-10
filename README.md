<p align="center">
  <img src="docs/icon/sofadrop-icon-rounded.png" width="110" alt="Sofadrop icon">
</p>

<h1 align="center">Sofadrop</h1>

<p align="center"><b>Movie &amp; TV wallpapers and screensaver for Android TV and Google TV.</b></p>

<p align="center">
  <a href="https://github.com/rfmarcos/sofadrop/releases/latest"><img src="https://img.shields.io/github/v/release/rfmarcos/sofadrop?label=release&amp;logo=github&amp;color=FB8B2F&amp;style=for-the-badge&amp;labelColor=0F0F1F&amp;logoColor=white" alt="Latest release"></a>
  <a href="https://github.com/rfmarcos/sofadrop/releases"><img src="https://img.shields.io/github/downloads/rfmarcos/sofadrop/total?label=downloads&amp;logo=github&amp;color=F76B3B&amp;style=for-the-badge&amp;labelColor=0F0F1F&amp;logoColor=white" alt="Downloads"></a>
  <a href="#-installation"><img src="https://img.shields.io/badge/Downloader-7882519-F44C46?logo=android&amp;style=for-the-badge&amp;labelColor=0F0F1F&amp;logoColor=white" alt="Downloader code 7882519"></a>
  <a href="https://play.google.com/store/apps/details?id=com.rfmarcos.sofadrop"><img src="https://img.shields.io/badge/Google%20Play-get%20it-E33553?logo=googleplay&amp;style=for-the-badge&amp;labelColor=0F0F1F&amp;logoColor=white" alt="Get it on Google Play"></a>
  <a href="https://ko-fi.com/rfmarcos"><img src="https://img.shields.io/badge/support-Ko--fi-C62660?logo=kofi&amp;style=for-the-badge&amp;labelColor=0F0F1F&amp;logoColor=white" alt="Support on Ko-fi"></a>
</p>

Sofadrop is an Android TV and Google TV app that turns your TV's screensaver or the home screen of a compatible launcher (such as [Projectivy Launcher](https://github.com/spocky/miproja1) or [Monet Launcher](https://github.com/Klevico/Monet-Launcher)) into a rotating showcase of **movies and TV shows** from the lists you choose: what's trending, your Trakt or Simkl lists, any public Trakt or MDBList list, your own Plex or Jellyfin library… Everything runs **locally on your TV**, with a live preview.

![The Mandalorian and Grogu on Projectivy's home screen](docs/images/projectivy_home_en.jpg)

Watch the 1-minute demo on YouTube: **[English](https://www.youtube.com/watch?v=kLd2bOt7i34)** · **[Español](https://www.youtube.com/watch?v=yhAU5KOML9w)**

## What you need

| Mode | Requirements |
|---|---|
| **Home screen wallpapers** | A launcher supporting wallpaper plugins — such as **[Projectivy Launcher](https://github.com/spocky/miproja1)** (requires Premium for plugins) or **[Monet Launcher](https://github.com/Klevico/Monet-Launcher)** (`v1.1.8+`, free native plugin support including scrolling synopsis videos and the ▶ button) — or [*Save in a folder*](docs/SETTINGS.md#folder) for folder-based launchers (static images only). |
| **Screensaver** | Works with any launcher. On Android TV, pick Sofadrop in the TV's screensaver settings; Google TV and Fire OS 7 need a [one-time ADB step from a computer](docs/SCREENSAVER.md) (Fire OS 8.1+ blocks third-party screensavers). Anywhere, *Start screensaver* runs it until you press a button. |

## Features

* **Your lists**: TMDB (no account needed, including *Because you watched* and any TMDB list), Trakt, Simkl and MDBList lists and watchlists, upcoming episodes of your Trakt shows, public Trakt/MDBList lists, public Trakt profiles, and your **Plex** or **Jellyfin** libraries, collections and playlists. One search finds lists across every service, and each list can have its own share of wallpapers and priority.
* **QR account sign-in**: connect accounts from your phone with a QR code.
* **Customizable wallpapers**: title logo, ratings (IMDb, Rotten Tomatoes, Metacritic, Letterboxd, MyAnimeList…), year, release dates, genres, synopsis (including full scrolling synopses) and cast, in fixed, rotating or custom positions.
* **Where to watch**: streaming availability in your country, and the ▶ button (or **OK** in the screensaver) opens the title across 28 streaming platforms, a trailer player of your choice, or Nuvio, Stremio, WuPlay, ARVIO, STRMR, AIOStreams, Plex or Jellyfin.
* **Focused card** (in launchers that report card focus, such as Projectivy): the wallpaper switches to the movie or episode you highlight in its channels, with optional dark, blurred or custom backgrounds on other cards.
* **Watched titles**: mark or hide what you've seen using your Trakt, Simkl, MDBList, Plex or Jellyfin history.
* **Filters**: age, rating, genres (including a separate Anime filter), countries of origin, language, only on your streaming platforms, blocked titles (globally or per list).
* **Screensaver**: full-screen slideshow with clock and weather, working standalone with any launcher.
* **Supporter extras** (optional one-time purchase on Google Play): wallpaper-matched clock colours, more clock styles, an animated weather icon with forecast, and an OLED-friendly rest mode that dims or blacks out the screen at night or after idle time. Everything else is free, with no ads.
* **22 languages**, with built-in self-updates on the GitHub APK.

All options are documented in the [settings guide](docs/SETTINGS.md).

## Screenshots

| | |
|---|---|
| ![On a Severance card in Projectivy, the wallpaper becomes Severance](docs/images/projectivy_focused_card.jpg) | ![Sofadrop's settings, with the live preview](docs/images/settings_en.jpg) |
| ![The Sofadrop screensaver on The Odyssey, its clock in the wallpaper's colour](docs/images/screensaver_en.jpg) | ![Rest mode (Supporter): only the logo and the clock on a black screen](docs/images/rest_mode_en.jpg) |

## Installation

1. <a id="google-play-test"></a>Install it from **[Google Play](https://play.google.com/store/apps/details?id=com.rfmarcos.sofadrop)** on your TV (search for *Sofadrop*). Or, **with [Downloader](https://www.aftvnews.com/downloader/)**, enter the code **`7882519`**, or download the latest APK: [**sofadrop.apk**](https://github.com/rfmarcos/sofadrop/releases/latest/download/sofadrop.apk).
2. For wallpapers, open a compatible launcher's wallpaper plugin settings and pick **🔌 Sofadrop** (e.g. **Settings → Appearance → Wallpaper → Launcher wallpaper** in Projectivy, or the wallpaper provider setting in Monet Launcher — Sofadrop connects automatically on first request), or enable *Wallpapers → Save in a folder* for folder-based launchers.
3. Choose **Configure** there (or open Sofadrop from your apps): a short **guided setup** asks for your lists and style, with a live preview.

Both versions are the same app. The Google Play one updates through Google Play and is where the Supporter extras are bought; the APK updates itself. Installing the Google Play version over the APK keeps your settings.

> **Google Play Protect** may block the APK's install. Choose **More details → Install anyway**.

<a id="screensaver"></a>
## Screensaver

Choose *Settings → Screensaver → Use as the TV's screensaver*: Sofadrop recognises your TV and opens the right settings or steps. Google TV and Fire OS 7 need a one-time step from a computer; Fire OS 8.1 and above don't allow it. See **[how to switch it on on each device](docs/SCREENSAVER.md)**.

## Support

Sofadrop is free. If you enjoy it, you can become a Supporter on Google Play or [buy me a coffee on Ko-fi](https://ko-fi.com/rfmarcos). Bug reports and ideas are welcome in the [issues](../../issues).

## Credits

* Based on the official [Projectivy wallpaper provider template](https://github.com/spocky/projectivy-plugin-wallpaper-provider) by spocky (Apache 2.0).
* Movie and TV data, images and logos from [TMDB](https://www.themoviedb.org/). *This product uses the TMDB API but is not endorsed or certified by TMDB.*
* Lists and watch history from [Trakt](https://trakt.tv/), [Simkl](https://simkl.com/) and [MDBList](https://mdblist.com/), and from your own [Plex](https://www.plex.tv/) or [Jellyfin](https://jellyfin.org/) server. *Sofadrop uses Trakt but is not endorsed or certified by Trakt.*
* The Trakt logo is the official dark-background logo from [trakt.tv/branding](https://trakt.tv/branding), used unaltered; the Simkl and MDBList logos come from their own sites; the Jellyfin logo is from [jellyfin-ux](https://github.com/jellyfin/jellyfin-ux) by the Jellyfin contributors ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)); the Plex logo is the version on [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Plex_logo_2022_full-color-on-black.svg) (public domain), a trademark of Plex, Inc. Ratings come from MDBList and Trakt; without MDBList, IMDb ratings come from IMDb's official [dataset](https://developer.imdb.com/non-commercial-datasets/) (about 9 MB, refreshed weekly). *Information courtesy of IMDb (https://www.imdb.com). Used with permission.* The IMDb, Rotten Tomatoes, Metacritic, Letterboxd and MyAnimeList logos are the versions on [Wikimedia Commons](https://commons.wikimedia.org/), used unaltered next to each score. All names and logos belong to their owners.
* Streaming availability and links to each title on streaming apps from TMDB Watch Providers and [JustWatch](https://www.justwatch.com/), with [Wikidata](https://www.wikidata.org/) as fallback.
* The Sofadrop screensaver started from [schumi2004](https://github.com/schumi2004)'s work, who also contributed the Dutch translation, the minimum rating, the block list and more. Weather by [Open-Meteo](https://open-meteo.com/). Thanks also to Sofadrop Screensaver by ilee ([itslee.nl](https://itslee.nl)), the first screensaver for Sofadrop's wallpapers, where the Projectivy screensaver tip comes from.
* [Roboto](https://github.com/googlefonts/roboto) (Apache 2.0) and [Nunito](https://github.com/googlefonts/nunito) (SIL Open Font License 1.1) fonts, and Material Icons (Apache 2.0).
* Thanks to [adelatour11/androidtvbackground](https://github.com/adelatour11/androidtvbackground), the script that started [androidtvbackground-reddit](https://github.com/rfmarcos/androidtvbackground-reddit) and, through it, this app.

## License

Sofadrop is free to use, but from 1.3.0 on it isn't open source. Version 1.2.4 and earlier were published under the Apache License 2.0 ([LICENSE](LICENSE)), and their code stays available under it.

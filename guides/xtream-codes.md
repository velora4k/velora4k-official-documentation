---
description: >-
  Xtream Codes explained: what the login is, how it differs from M3U and how to
  add it in IBO Player, TiviMate or Smarters in 5 steps. Try our free trial.
tagTitle: 'Xtream Codes Explained: Easy 5-Step Login Guide (2027)'
cover: ../.gitbook/assets/xtream-codes-cover.png
coverY: 0
---

# What Are Xtream Codes and How Do You Log In With Them?

**Ownership and update disclosure:** Written by the Velora4K team; links point to velora4k.com, which we operate. Checked on December 7, 2026.

Xtream Codes is the login format most IPTV providers use today: a server URL, a username and a password that you type into a player app. It replaced long M3U links for many users because it loads channels, movies, series and the TV guide in one step, and it is easier to type on a TV remote. [Velora4K](https://velora4k.com/) sends Xtream Codes details with every trial and every plan.

In this guide you will learn what Xtream Codes are, how they compare with M3U playlists, where to find yours, and how to add them in IBO Player, TiviMate and IPTV Smarters in 5 steps. Everything here applies to the free 24-hour trial too.

**In this guide**

* What are Xtream Codes for IPTV?
* Xtream Codes vs M3U: which login to use
* How to add Xtream Codes in 5 steps
* Frequently asked questions

## What are Xtream Codes for IPTV?

The name comes from Xtream Codes, a server panel once used by many IPTV providers. The original company stopped operating years ago, but its login format, often called the Xtream Codes API, became the standard that almost every player app still supports. Today, when a provider says "Xtream login", it means three pieces of information:

| Field             | Example format               | Where it goes                     |
| ----------------- | ---------------------------- | --------------------------------- |
| Server URL (host) | http://line.example.com:8080 | "URL", "Server" or "Portal" field |
| Username          | your line's username         | "Username" field                  |
| Password          | your line's password         | "Password" field                  |

The player sends these to the provider's server, which returns your channel list, movie and series library and EPG. Nothing else is needed. These are examples of the format only; use the exact details your provider sends you, including the port number after the colon.

### What Xtream Codes are not

Xtream Codes are not a source of channels. Lists of "free Xtream Codes" and "free public Xtream code playlists" shared online are other people's logins or unlicensed streams; they stop working quickly and can expose your device to malware. Get your login only from the provider you pay or trial with.

## Xtream Codes vs M3U: which login to use

Both formats give access to the same line. The difference is how the app receives the data.

| Point                 | Xtream Codes                                | M3U playlist                              |
| --------------------- | ------------------------------------------- | ----------------------------------------- |
| What you enter        | URL + username + password                   | One long link (or a file)                 |
| Movies and series     | Sorted into libraries automatically         | Often mixed into one long list            |
| EPG                   | Loaded automatically                        | Usually needs a separate EPG URL          |
| Typing on a TV remote | Short and easy                              | Long link, easy to mistype                |
| Supported apps        | IBO Player, TiviMate, Smarters, most others | Nearly every player                       |
| Best for              | Most users on TVs and sticks                | Apps with no Xtream option, editing lists |

Our verdict: use the Xtream login when your app supports it, and keep the M3U link as a backup. The Velora4K blog explains both in more detail: [Xtream Codes guide](https://velora4k.com/xtream-codes/) and [M3U playlist guide](https://velora4k.com/m3u-playlist/).

## How to add Xtream Codes in 5 steps

1. **Get your details.** Request the [free 24-hour trial](https://velora4k.com/usa-free-trial-iptv/) or buy a plan; you receive the server URL, username and password.
2. **Install a player.** [IBO Player](https://iboplayer.com/) Pro (free license with Velora4K), TiviMate or IPTV Smarters Pro. Our [setup guide](https://velora4k.gitbook.io/velora4k-official-documentation/guides/velora4k-setup-guide-firestick-smart-tv-android-and-apple-tv) covers Firestick, Smart TVs, Android and Apple TV.
3. **Choose the Xtream login option.** In the app, pick "Login with Xtream Codes API", "Xtream" or "Add playlist > Xtream".
4. **Type the three fields carefully.** Include http:// and the port; the username and password are case-sensitive.
5. **Wait for the first load.** Channels, VOD and EPG can take one to three minutes the first time, faster on a solid connection (the FCC's [broadband speed guide](https://www.fcc.gov/consumers/guides/broadband-speed-guide) lists 5-8 Mbps for HD video). Then open a live channel to confirm.

### App by app

| App               | Where to find the Xtream option                                                             | Tip                                            |
| ----------------- | ------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| IBO Player Pro    | Activate the device by MAC, then add the playlist with Xtream details on the app's web page | Keep the MAC and device key handy              |
| TiviMate          | Add playlist > Xtream Codes                                                                 | Turn on EPG update on app start                |
| IPTV Smarters Pro | Login with Xtream Codes API                                                                 | Give the list a clear name, such as "Velora4K" |

Our [players guide](https://velora4k.gitbook.io/velora4k-official-documentation/guides/velora4k-players-tivimate-iptv-smarters-m3u-and-xtream-codes) has screenshots for each app.

## How an Xtream login works behind the scenes

When you press "Add user" or "Next", the player sends your username and password to the server address you typed. The server checks that the line is active, that the plan has not expired and that you have not reached your connection limit. If everything is fine, it answers with four lists: live categories and channels, movie categories and titles, series with seasons and episodes, and the guide data for the coming days.

The app stores these lists on your device, which is why the first load is slow and later starts are fast. Each time you open a channel, the player asks the server for that one stream using the same login. That is also why a 1-connection plan stops when a second device starts playing: the server sees two streams on one line.

### Keeping your login safe

* **Do not share it outside your home.** Every extra viewer uses one of your connections and can get your line blocked.
* **Do not paste it into unknown websites** that promise to "convert" or "check" your playlist.
* **Save it in one safe place,** such as a password manager, so you can re-enter it after a device reset.
* **Ask for new details** if you think someone else is using your line; the provider can reset the password.

### Which devices accept an Xtream login?

| Device                         | Common apps                               | Notes                                       |
| ------------------------------ | ----------------------------------------- | ------------------------------------------- |
| Amazon Firestick / Fire TV     | IBO Player Pro, TiviMate, IPTV Smarters   | Most popular US setup                       |
| Android TV / Google TV         | TiviMate, IBO Player Pro                  | TiviMate's grid guide works best here       |
| Samsung (Tizen) and LG (webOS) | IBO Player Pro and similar store apps     | Check the app is in your TV's store         |
| Apple TV, iPhone, iPad         | IPTV Smarters and other App Store players | App names change; check the store           |
| Windows and Mac                | IPTV Smarters desktop, VLC (M3U)          | VLC uses the M3U link, not the Xtream login |

Our [device compatibility guide](https://velora4k.gitbook.io/velora4k-official-documentation/guides/velora4k-devices-and-connections-usa-and-canada-compatibility-guide) lists more models and settings for US and Canadian homes.

## Xtream Codes problems and quick fixes

| Error                          | Likely cause                             | Fix                                                                                                                                                               |
| ------------------------------ | ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| "Invalid username or password" | Typo, wrong case, extra space            | Retype; copy-paste from your phone if the app allows                                                                                                              |
| "Server not reachable"         | Missing http:// or port                  | Use the full URL exactly as sent                                                                                                                                  |
| Channels load but no EPG       | Guide not refreshed                      | Update EPG in settings or see our [EPG checklist](https://velora4k.gitbook.io/velora4k-official-documentation/guides/velora4k-epg-not-loading-tv-guide-checklist) |
| Worked yesterday, not today    | Line expired or connection limit reached | Check plan dates; close other devices                                                                                                                             |
| Slow loading                   | Huge list on a small device              | Hide unused groups, clear cache                                                                                                                                   |

If none of these work, the [Velora4K support page](https://velora4k.com/iptv-support/) lists the contact options, available 24/7.

## Frequently asked questions

### What is an Xtream code?

An Xtream code is a login made of a server URL, a username and a password, used by IPTV player apps to load your provider's channels, movies, series and TV guide. The name comes from the old Xtream Codes server panel, whose login format became a standard. Your provider creates the code for your line; it only works for the length of your plan and the number of connections you paid for.

### Where do I get Xtream Codes?

From your IPTV provider, after you request a trial or buy a plan. With Velora4K, you request the 24-hour free trial on WhatsApp and receive the server URL, username and password within minutes; paid plans get new details after payment. Avoid "free Xtream Codes" lists online: they are shared or stolen logins, stop working quickly, and can be unsafe.

### How do I add Xtream Codes to TiviMate?

Open TiviMate, choose Add playlist, then Xtream Codes. Enter the server URL with http:// and the port, then your username and password, and press Next. TiviMate loads the channels and asks about the EPG; keep the provider's guide selected. If the guide is empty, open Settings > EPG and press Update. TiviMate's main features need its paid Premium.

### Are Xtream Codes better than M3U?

For most people, yes: the Xtream login is shorter to type, loads the EPG automatically and sorts movies and series into libraries. M3U links still have uses, for apps without an Xtream option or for users who edit their lists. Both open the same line, so keep the M3U link your provider sends as a backup if an app refuses the Xtream login.

### Why are my Xtream Codes not working?

Most failures are typing errors: a missing http://, a missing port, or a wrong capital letter in the username or password. Other causes are an expired line or too many devices playing at once. Check the details character by character, close other devices, and restart the app. If it still fails, contact your provider's support with a screenshot of the error.

## Conclusion

Xtream Codes are the simplest way to load an IPTV line into a player app: three fields, one login, and the app does the rest. Use them when your app supports them, keep the M3U link as a backup, and never use shared codes from the internet. Test your own Xtream login with the [Velora4K free trial](https://velora4k.com/usa-free-trial-iptv/), or go back to the [Velora4K documentation hub](https://velora4k.gitbook.io/velora4k-official-documentation/guides/velora4k-official-documentation-hub-setup-pricing-and-support).

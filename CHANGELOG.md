# Changelog

## 1.35.2
- **Calendar seriale: poster cards.** In Descoperă → Calendar seriale, the day's premieres are now a horizontal row of poster cards: the series poster, a "Serial nou" or "Premieră sezon" pill, the episode code and a bookmark when the series is in your library. Tap a card to open the series in Cinema; cards whose series the addons don't know show a TV placeholder, and cards still looking up show a shimmer.
- **Calendar lookups fixed.** A series is no longer remembered as missing when the addons simply didn't answer: it is looked up again later and as soon as the internet comes back. Tapping several cards while one is still looking up works, leaving the tab during a lookup no longer shows "not found", and each day keeps its row scroll when you come back.
- **Downloads resume safely.** Resuming a direct-link download checks that the file online is still the same and starts over if it changed. A split download moved to a memory card copies only the part already downloaded, and a move interrupted by the app closing is picked up the next time.
- **Pause stays paused.** A Pause tapped while a download was waiting or starting is no longer undone by the scheduler. A download being watched can't be paused, and torrents run at most four at a time whatever "Downloads at once" says (direct links keep the full limit).
- **Addons that stop answering.** Search results and stream lists keep the answers already saved on the phone when an addon hangs, instead of losing them when the addon's time runs out.
- **Styled subtitles fall back to plain text.** If the styled subtitle renderer fails, the subtitle is shown in the normal subtitle style instead of disappearing.
- **Romanian text completed.** Download lines, download notices, settings search labels and download notifications are now translated in Romanian.
- **"Subtitles own look".** The setting that keeps a subtitle's own fonts, colours and signs is now called "Subtitles own look" (Romanian: "Subtitrări cu stilul lor propriu") in Settings → Subtitle style, the player's Style panel and TV settings.

## 1.35.1
- **Calendar in Descoperă.** The release calendar has moved out of Home into the Descoperă tab, which now has two tabs at the top: "IMDb" and "Series calendar". The "Calendarul lansărilor" card is gone from Home → În curând.
- **Each tab keeps its place.** Scrolling IMDb, switching to the calendar and coming back leaves the results where they were, and the calendar keeps its month and the day you tapped. Switching tabs no longer shifts the layout.
- **Filters stay on IMDb.** The Filtre button is shown on the IMDb tab only, and a search started from the filters opens at the top of the new results.

## 1.35.0
- **Release calendar.** Home → În curând has a new "Calendarul lansărilor" card that opens the release calendar: new series and new seasons, as a month grid from pogdesign's TV calendar. Every day shows how many premieres it has and a dot for each kind (yellow = new series, green = season premiere); today's number is in the accent colour, and the day tapped has a border. Below the grid are the premieres of the tapped day, with the kind, the episode code (S03E01) and a bookmark when the series is in your library.
- **Only what starts.** The calendar lists only new series and new seasons of existing series — the ordinary episodes airing each day are left out.
- **Across months, also offline.** ‹ and › change the month; "Astăzi" comes back to today. Months read once are kept on the phone, so they open at once and still show without internet; when pogdesign can't be reached, the calendar offers Retry. Tap a premiere to open the series' page in Cinema.

## 1.34.9
- **Descoperă tab: search with IMDb's own filters.** A new tab (4th in the bottom bar) searches IMDb's advanced title search: kind (movie, series, mini-series, TV movie, short, video), release-date range, IMDb rating and number of votes (minimum to maximum), genres, runtime and the order (most voted, IMDb rating, popularity, newest, oldest, runtime, A–Z). The line under the title shows the filters in use; "Filtre" opens them. Results are IMDb's own, as posters with IMDb rating and year and the same library / download / watch marks as everywhere else; tap one to open its page. The next 50 results load by themselves as you scroll.
- **Filters are kept.** The Descoperă tab remembers the filters between launches and runs the last search again when opened.
- **When IMDb doesn't answer,** the tab offers Retry or "Open on IMDb" in the browser.

## 1.34.8
- **Library mark on posters; "In library" button filled.** In the browse lists (Home rows, "See all" catalogs, search results) a poster shows an accent bookmark badge when the title is already in the library. The library button on a title's page, in the Home hero and on the top search result is filled with the accent while the title is in the library; when it isn't, it stays outlined as before.
- **Download marks on posters.** A title that is downloading gets a download badge with a progress ring around it that fills up as it goes; paused and failed downloads keep the mark with the ring where it stopped. Downloaded titles keep their "Downloaded" badge.
- **Watch progress line on posters.** Like the Continue watching row, posters in the browse lists show a thin progress line at the bottom for films and series you are in the middle of: how much of the film you watched, or, for a series, of the episode you are at.

## 1.34.7
- **Stream list sorted by seeders.** Streams now show with the most seeders first; equal seeders go to the better resolution, and streams with no seeder count (direct/debrid links) come after the counted ones. "Last played" and the quality setting's "Best pick" (★) still stay at the top.
- **Tabs: Downloads second, Groups hidden.** The bottom bar is now Home, Downloads, Library, Settings; the Groups tab is hidden on the phone.

## 1.34.6
- **About: "Problem reports" removed.** The About page now shows only the version and the licences.

## 1.34.5
- **"What's new" popup simplified.** After an update the popup has a single "OK" button; the "Support Cinema" button is gone.
- **Fewer choices in Settings.** Sound offers only Original, English and Romanian. Subtitles offers Off by default, English and Romanian (the same two for "Save with downloads"). Downloads at once offers 1, 2, 3, 4, 5, 10, 15, 20 and Unlimited.
- **About cleaned up.** No developer name, email or GitHub source link, and no "Support Cinema" section: only the version, problem reports and licences remain.

## 1.34.4
- **Home tab starts at "Toate" (All).** The chosen Home tab (Toate / Filme / Seriale / În curând) is no longer saved: every time Cinema is opened again (launcher icon, recent apps, or coming back from another app) Home is back on Toate. It stays while you move around inside the app (other tabs, a title page, the player).
- **Downloads: red delete buttons.** The delete icon on each download, the delete button for picked ones, the confirm "Delete" and the other delete-download buttons (Storage card, "Delete download" on a title, Settings → Downloads) are red now.
- **Downloads: pick several with a long press.** Long-press a title card at the top of Downloads, or a download inside a title, to start picking (a tick shows on each). Only then does the red delete button show in the header, next to All / None; it deletes the picked downloads after you confirm. Back or ✕ stops picking. The old always-visible "delete all" icon in a title's header is gone (long-press → All → delete does that now).

## 1.34.3
- **Cinema 1.34.3.** Same app as 1.34.2, rebuilt with a higher version number so the fixed in-app updater can update 1.34.2 → 1.34.3 (verified on a Pixel 4 running Android 13: download on Wi‑Fi, signature check, Install, restart).
- **In-app updates fixed (1.34.2).** On Android 13 a downloaded update was refused as "not signed with the Cinema key"; the signature check now works. On 1.34.2 and later: Settings → App updates → Check now → "Download & install", or with "Download updates automatically on Wi‑Fi" on, the APK downloads by itself and you only tap Install in the Android dialog.
- **Romanian app language fixed (1.34.1).** Settings → General → Language → Română now translates the menus, settings, buttons and messages for real, with more labels.
- Everything from 1.34.0 is included: Romanian subtitles, subtitles saved with downloads, 1–20 or Unlimited downloads at once, own update channel and relay, no anime servers, the Cinema name.

## 1.34.2
- **Cinema 1.34.2.** Fixes installing updates from inside the app on Android 13: after downloading a new version, the app refused it as "not signed with the Cinema key" because Android 13 doesn't report the APK's signature to `getPackageArchiveInfo` unless the old `GET_SIGNATURES` flag is asked for too (Google issue 243324820). The signature check now asks for both and falls back to the old signatures field.
- Everything from 1.34.1 and 1.34.0 is included: the Romanian app language now really translates the menus, settings, buttons and messages (plus more labels), Romanian subtitles, subtitles saved with downloads, 1–20 or Unlimited downloads at once, own update channel and relay, no anime servers, the Cinema name.
- After updating to this version, the next release can be installed from Settings → App updates (Check now → Download & install, or automatically on Wi‑Fi when "Download updates automatically on Wi‑Fi" is on, then one tap on Install).

## 1.34.1
- **Cinema 1.34.1.** Fixes the Romanian app language: choosing Settings → General → Language → Română now translates the menus, settings, buttons and messages for real. (In 1.34.0 only a few words changed.) Everything else from 1.34.0 is included.
- **More Romanian labels.** Groups, Details, Remove, Share, Sort, Sound, Speed, More, Install, Password, Today / Tomorrow / Yesterday, Try again, In library and others; text built around "·" (like "★ 7.5 · 2026 · Movie" or "Wi‑Fi only · smart downloads off") is translated part by part.
- **Romanian app language.** Settings → General → Language: System, English or Română. Menus, buttons, messages and notifications are translated.
- **Romanian subtitles.** Romanian is in the subtitle language list (and is picked automatically on Romanian phones in the welcome setup).
- **Subtitles saved with downloads.** Settings → Subtitles → "Save with downloads" picks extra languages besides the default one. Every download saves up to 2 subtitles per chosen language; a finished download's ⋮ menu has "Download subtitles" to fetch them again.
- **Downloads at once: 1–20 or Unlimited.** Settings → Downloads and the Downloads menu offer 1–20 at a time plus Unlimited.
- **Own update channel.** Update checks, release links and "What's new" use `v-b7/stremio-android-releases` instead of the upstream repository.
- **Own relay.** Groups, watch parties, phone→TV pairing and the Upcoming tab use the family's own Cloudflare Worker (`stremio-android-relay`) instead of the author's relay. The relay address can still be changed per device in Groups → "Set relay address".
- **No anime servers.** The Anime tab, the Anime Kitsu install prompt, the recommended Anime Kitsu addon, the weekly Fribb anime-lists download and the AniSkip/Kitsu skip-intro lookups are removed. Locally learned intro skips still work.
- **Cinema name.** Launcher name, in-app text, notifications and release files are Cinema; the package id and update channel stay the same, so it updates over the installed app.

## 1.34.0
- **Cinema 1.34.0 (family build).** Rebuilt and signed with the family release key; all changes from upstream 1.34.0 are included. The app is now called **Cinema** (launcher name, in-app text, notifications, release files); the package id and update channel stay the same, so it updates over the installed app.
- **Romanian app language.** Settings → General → Language: System, English or Română. Menus, buttons, messages and notifications are translated.
- **Romanian subtitles.** Romanian is in the subtitle language list (and is picked automatically on Romanian phones in the welcome setup).
- **Subtitles saved with downloads.** Settings → Subtitles → "Save with downloads" picks extra languages besides the default one. Every download saves up to 2 subtitles per chosen language; a finished download's ⋮ menu has "Download subtitles" to fetch them again.
- **Downloads at once: 1–20 or Unlimited.** Settings → Downloads and the Downloads menu offer 1–20 at a time plus Unlimited.
- **Own update channel.** Update checks, release links and "What's new" use `v-b7/stremio-android-releases` instead of the upstream repository.
- **Own relay.** Groups, watch parties, phone→TV pairing and the Upcoming tab use the family's own Cloudflare Worker (`stremio-android-relay`) instead of the author's relay. The relay address can still be changed per device in Groups → "Set relay address".
- **No anime servers.** The Anime tab, the Anime Kitsu install prompt, the recommended Anime Kitsu addon, the weekly Fribb anime-lists download and the AniSkip/Kitsu skip-intro lookups are removed. Locally learned intro skips still work.

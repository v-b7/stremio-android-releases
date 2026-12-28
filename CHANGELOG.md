# Changelog

## 1.34.0
- **Family build 1.34.0.** Rebuilt and signed with the family release key; all changes from upstream 1.34.0 are included.
- **Own update channel.** Update checks, release links and "What's new" use `v-b7/stremio-android-releases` instead of the upstream repository.
- **Own relay.** Groups, watch parties, phone→TV pairing and the Upcoming tab use the family's own Cloudflare Worker (`stremio-android-relay`) instead of the author's relay. The relay address can still be changed per device in Groups → "Set relay address".
- **No anime servers.** The Anime tab, the Anime Kitsu install prompt, the recommended Anime Kitsu addon, the weekly Fribb anime-lists download and the AniSkip/Kitsu skip-intro lookups are removed. Locally learned intro skips still work.

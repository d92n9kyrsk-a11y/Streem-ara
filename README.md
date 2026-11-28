# Arabic Stream Providers

A Nuvio repository for Turkish and Arabic streaming sources, including Arabic-subtitled and Arabic-dubbed editions where available.

## Install in Nuvio

Repository manifest:
`https://raw.githubusercontent.com/d92n9kyrsk-a11y/Streem-ara/main/manifest.json`

In Nuvio, open **Settings → Content & Discovery → Plugins → Add Repository**, paste the manifest URL, refresh, then enable the providers.

## Providers

- **Krmzy** — current domain `krmzi-tv.com`; Turkish series.
- **3isk | قصة عشق** — current domain `3iskk.xyz`; Turkish series and films, including dubbed catalogue entries.
- **AlooyTV** — current watch host discovered from its official links page; accepts both dubbed and Arabic-subtitled editions.
- **ShoofLive** — `shooflive.watch`; searches the catalogue and selected episode player, including dubbed entries.
- **Qeseh | قصة عشق** — `qeseh.net`; searches series and episode pages.
- **TopCinema** — current domains `topcinemaa.tv` / `topcinemaa.vip`; searches series, episode pages, and watch servers.

## Validation status

The manifest registers all six provider files. Domains and edition filters have been refreshed, including restoring dubbed results in AlooyTV, ShoofLive, Qeseh, and TopCinema. Repository wiring and live page availability do not guarantee that every title, episode, embed, or player is playable; verify each provider in Nuvio.

## Notes

- The repository does not host video content.
- Returned servers depend on source-site availability, embed hosts, and Nuvio runtime/player support.


## Additional official services (external playback)

These services offer Turkish content with Arabic subtitles, but they are **not Nuvio scrapers**. They require playback on their own website/app and may require an account or subscription.

- **RuvioTV** — Turkish original audio with Arabic subtitles; licensed catalog and subscription required: https://ruviotv.com/ar/musalsalat-wa-aflam
- **tabii (TRT)** — official TRT streaming platform with Arabic among its supported languages; subtitle availability depends on the title: https://www.tabii.com/ar
- **Netflix Saudi Arabia** — selected Turkish productions offer Turkish original audio and Arabic subtitles; availability varies by title: https://www.netflix.com/sa/

Do not list these as selectable Nuvio servers unless an official, supported playback integration becomes available. The repository does not bypass account checks, subscriptions, or DRM.

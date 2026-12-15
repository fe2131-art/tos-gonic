# gonic for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for gonic v0.23.0-1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/sentriz/gonic
Help / documentation: https://github.com/sentriz/gonic
Source repository: https://github.com/fe2131-art/tos-gonic
Publisher: fe2131-art

## Package contents

The submitted package (`gonic-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `gonic-fe2131art.lang`, `gonic-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-gonic#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-gonic (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party disclosure: by default, gonic only contacts MusicBrainz (musicbrainz.org) for artist/album metadata when artist or album info is requested, using the MusicBrainz IDs scanned from your music files' tags. Only if configured does gonic contact Last.fm (ws.audioscrobbler.com, scrobbling and artist info), ListenBrainz (api.listenbrainz.org, scrobbling), or podcast RSS feeds an administrator adds. No analytics or telemetry. The fixed default admin/admin is rotated on first start to a random password in data/initial-password.txt. Plain HTTP, LAN only.

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party disclosure: by default, gonic only contacts MusicBrainz (musicbrainz.org) for artist/album metadata when artist or album info is requested, using the MusicBrainz IDs scanned from your music files' tags. Only if configured does gonic contact Last.fm (ws.audioscrobbler.com, scrobbling and artist info), ListenBrainz (api.listenbrainz.org, scrobbling), or podcast RSS feeds an administrator adds. No analytics or telemetry. The fixed default admin/admin is rotated on first start to a random password in data/initial-password.txt. Plain HTTP, LAN only.

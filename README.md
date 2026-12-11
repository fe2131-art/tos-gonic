# gonic for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for gonic v0.23.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/sentriz/gonic
Help / documentation: https://github.com/sentriz/gonic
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

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: nothing is sent out by default. Only when configured does gonic contact Last.fm (ws.audioscrobbler.com, scrobbling and artist info), ListenBrainz (api.listenbrainz.org, scrobbling), MusicBrainz (musicbrainz.org, artist metadata) or podcast RSS feeds an administrator adds. No analytics or telemetry. The fixed upstream default login admin/admin is rotated on first start to a random generated password saved as data/initial-password.txt in the app data folder and verified rejected; log in as admin with it and change it. Plain HTTP, trusted LAN only, never expose it to the internet. Root-start exemption: the official image has no USER, binds port 80 and writes the data folder as root, the wrapper must write the generated initial password into the TOS data folder, and gonic itself runs as root inside the container with no upstream privilege drop, so the container must start as root

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: nothing is sent out by default. Only when configured does gonic contact Last.fm (ws.audioscrobbler.com, scrobbling and artist info), ListenBrainz (api.listenbrainz.org, scrobbling), MusicBrainz (musicbrainz.org, artist metadata) or podcast RSS feeds an administrator adds. No analytics or telemetry. The fixed upstream default login admin/admin is rotated on first start to a random generated password saved as data/initial-password.txt in the app data folder and verified rejected; log in as admin with it and change it. Plain HTTP, trusted LAN only, never expose it to the internet.

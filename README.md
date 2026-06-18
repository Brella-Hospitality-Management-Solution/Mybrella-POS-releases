# Mybrella POS — Release Feed

This public repository hosts the Windows POS auto-update feed: the NSIS installers
(`Mybrella-POS-*.exe`) and the `latest.yml` manifest read by electron-updater.

**No source code lives here.** The application source is in the private
`Mybrella-POS-App` repository. Builds are produced by GitHub Actions there and
published to the Releases of this repo so terminals can read updates without a token.

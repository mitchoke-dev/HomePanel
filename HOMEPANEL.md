# HomePanel 0.1 preview

HomePanel is a Home Assistant-focused fork of [Webview Kiosk 0.26.29](https://github.com/nktnet1/webview-kiosk), retaining the upstream license and notices. The source for this modified version is [this repository](https://github.com/mitchoke-dev/HomePanel).

## First installation

Use the preview APK produced by GitHub Actions. It has a separate app ID (`io.github.mitchokedev.homepanel.debug`), so it can coexist with the upstream app. Preview builds use a test signing key, not a production key. Fresh CI runners may generate different keys; uninstalling a preview to replace it may lose its settings. A persistent release key is required before production deployment.

1. Install on a spare or test tablet first. Update Android System WebView to the newest available version for the device.
2. In Web Content, enter the exact Home Assistant dashboard URL. Sign in using a dedicated non-administrator HA user.
3. In Appearance, hide the address bar and floating toolbar when locked. Confirm how to access the kiosk control panel and set a local admin password **before** enabling lock on launch. Select HomePanel as the Android default Home app to launch at boot. Do not provision device owner until the basic setup works.
4. In Device settings, choose orientation and brightness. HomePanel defaults to immersive mode, a 60-second inactivity dim, and keep-screen-on. Actual display-off/tap-to-wake behavior varies by device.
5. In MQTT settings, configure a dedicated authenticated broker account and enable MQTT. Home Assistant discovery and the foreground service are enabled by default, but MQTT networking itself remains off until configured. Use the `homeassistant` discovery prefix. Do not store credentials or private URLs in this public repository.
6. Check that the tablet appears under Settings > Devices & services > MQTT in HA. Test remote commands individually.

The upstream minimum SDK remains 21; Android 6 is API 23. Compiling successfully does not prove that a specific HA dashboard renders in an old WebView. Physical device testing, MQTT pairing, and stable release signing are still required.

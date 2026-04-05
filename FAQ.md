# Frequently Asked Questions

## General

### What is Chromecast Ultimate?

Chromecast Ultimate is a Firefox extension that allows you to cast videos and mirror browser tabs to Chromecast devices. It works in two modes: standalone (no external app required) or with the ChromecastUltimate Android app.

### Is it free?

Yes, the Firefox extension is completely free.

### Which browsers are supported?

Currently, this extension supports Firefox Desktop and Firefox for Android.

## Standalone Mode

### How does standalone mode work?

Standalone mode uses the Castv2 protocol to communicate directly with Chromecast devices on your local network. It performs a network scan to discover available devices.

### Why can't I find my Chromecast?

- Ensure both devices are on the same network
- Some corporate networks block multicast traffic
- Try restarting your router

### Does standalone mode work with all video sites?

Standalone mode works with most HTML5 video players. It may not work with sites that use DRM-protected content or non-standard video players.

## App Mode

### What is App mode?

App mode connects to the ChromecastUltimate Android app, which acts as a backend server. This provides additional features and may work better on some networks.

### Where do I get the Android app?

The app is available on Google Play Store.

### What IP address should I use?

Enter the IP address of your Android device on your local network. You can find this in your Android Wi-Fi settings.

## Privacy & Security

### Does the extension collect any data?

No. The extension does not collect, store, or transmit any personal data.

### Why does the extension need permission to access all websites?

The extension needs this permission to inject a cast button overlay on video players across all websites. It only interacts with video elements and does not read or modify any other page content.

### Is my network traffic secure?

All communication happens locally on your network between your browser and your Chromecast device.

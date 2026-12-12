# Home Assistant Helper

The small Windows helper for the **Home Assistance** widget (iCUE on the CORSAIR XENEON EDGE, and Spacedash). It signs the widget in to your Home Assistant server and talks to it for the widget. Your sign-in stays encrypted on this PC.

It replaces the Home Assistant module of **Qaem Hub**, which is discontinued. It answers at the same address, `ws://127.0.0.1:57100/m/homeassistant`, so the widget you already have keeps working: there's nothing to update in iCUE.

## Install

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. The same goes for a "… Module" app from qaemdev.com. The installer refuses to run while either is installed, because they hold the same port.
2. Download **[the latest Home Assistant Helper installer (.msi)](https://github.com/QaemAlManasif/home-assistant-helper/releases/latest)** from Releases.
3. Open the downloaded file. It installs for your Windows account only: no administrator rights and no restart.

Windows may say "Windows protected your PC", because the installer isn't code-signed yet. Choose **More info > Run anyway**. Each release lists the file's SHA-256, so you can check you got the file published here.

## What it does on your PC

- Installs into `%LOCALAPPDATA%\QaemDev\Home Assistant Helper`.
- Runs in the background and starts with Windows. It has no window and no tray icon: open **Home Assistant Helper** from the Start menu to see whether it's running, reset the widgets you allowed, or quit it.
- Listens only on this PC, on `127.0.0.1:57100`, which it shares with the other QaemDev helpers. Only widgets running in iCUE or Spacedash may connect; web pages can't. Nothing is reachable from the network.
- The first time a widget asks to use it, a small window asks you to allow it. The widget shows a 4-digit code: allow it only if the codes match.
- Signing in opens Home Assistant's own page in your browser, through QaemDev's sign-in relay at qaemdev.com. The sign-in is encrypted with your Windows account (DPAPI) and never leaves the helper.
- Keeps its data in `%LOCALAPPDATA%\QaemHub\data\homeassistant`, the folder Qaem Hub used, so your sign-ins and allowed widgets carry over.
- Downloads nothing and updates nothing by itself. New versions are published here as releases.

## Uninstall

Settings > Apps > Installed apps > **Home Assistant Helper** > Uninstall. Its data and log stay in `%LOCALAPPDATA%\QaemHub\data\homeassistant`; delete that folder to remove them as well.

## Support

- **Setup guide:** [qaemdev.com/guides/home-assistance-setup](https://qaemdev.com/guides/home-assistance-setup)
- **Product page:** [qaemdev.com/products/home-assistance](https://qaemdev.com/products/home-assistance)
- **Help:** [qaemdev.com/support](https://qaemdev.com/support)

A copy of the setup guide is also in [SETUP.md](SETUP.md).

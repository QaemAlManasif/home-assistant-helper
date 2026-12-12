# Set up Home Assistance with the Home Assistant Helper

> The latest version of this guide is at **[qaemdev.com/guides/home-assistance-setup](https://qaemdev.com/guides/home-assistance-setup)**.

Home Assistance puts your Home Assistant on the XENEON EDGE: lights, climate, blinds, media, scenes, locks, sensors and cameras, live, with the controls for each. The widget reaches Home Assistant through the Home Assistant Helper, a free app for your PC, so you'll install that first, then import the widget and connect.

Widgets you imported before the helpers came out may still say **Qaem Hub** in their messages; they mean this helper.

## Before you start

> **What you need**
>
> - **A CORSAIR XENEON EDGE with iCUE 5.45 or newer, on Windows.**
> - **The Home Assistant Helper**, QaemDev's free helper app. Step 1 installs it.
> - **Home Assistant** running on your network, or reachable from your PC, and a Home Assistant user to sign in with.

## Step 1: Install the Home Assistant Helper

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. Do the same for a "… Module" app from qaemdev.com. The installer refuses to run while either is installed.
2. Download the latest **Home Assistant Helper** installer (`.msi`) from [Releases](https://github.com/QaemAlManasif/home-assistant-helper/releases/latest).
3. Open the downloaded file. It installs for your Windows account only: no administrator rights and no restart.

> **Expect a SmartScreen warning**
>
> The installer isn't code-signed yet, so Windows may say **Windows protected your PC**. Choose **More info**, then **Run anyway**. Each release lists the file's SHA-256, so you can check you got the file published there.

The helper keeps the connection to your Home Assistant and holds the sign-in. It starts with Windows and runs in the background, with no window and no tray icon: open **Home Assistant Helper** from the Start menu to see whether it's running, reset the widgets you allowed, or quit it.

If you used Home Assistance before, your settings and sign-in carry over: they live in `%LOCALAPPDATA%\QaemHub\data\homeassistant`, and the helper uses the same folder.

## Step 2: Get and import the widget

1. Get the `.icuewidget` file from the Elgato Marketplace. If you bought it on qaemdev.com, download it from [Account → Downloads](https://qaemdev.com/account/downloads). The [Home Assistance page](https://qaemdev.com/products/home-assistance) links to both.
2. Double-click the file. iCUE picks it up and imports it.
3. If nothing happens, open iCUE, go to the **Widgets** panel, use the **+** button and choose the file.

## Step 3: Place it and pick its Widget type

Open your EDGE's layout in iCUE and drag **Home Assistance** onto it. Every layout fits any tile size, landscape or portrait.

In the widget's settings beside the layout, choose a **Widget type**:

| Widget type | What it shows |
| --- | --- |
| Tiles | A grid of devices to switch, with their levels. |
| Control | One device, large, with all its controls. |
| Room | One room's lights and devices. |
| Sensors | Sensor values, each with its last 24 hours as a graph. |
| Scenes | Your scenes and scripts, one tap to run. |
| Camera | Camera stills, refreshed every 10 seconds. |

Add the widget more than once to give each copy its own job.

## Step 4: Connect your Home Assistant

On the EDGE, the widget shows **Connect Home Assistant**. It looks for Home Assistant on your network as soon as it opens.

1. Pick your Home Assistant from the list, or type its address, such as `http://homeassistant.local:8123`. **Find again** looks once more.
2. Tap **Connect**. A browser tab opens on your PC with your Home Assistant's own login page.
3. Sign in and approve. The widget shows **Finish in your browser** until you do, then loads your home. If you closed the tab, tap **Open again**.

> **Prefer a token?**
>
> Tap **Use a token** instead of **Connect**:
>
> 1. In Home Assistant, open your profile (bottom left), then **Security**.
> 2. Under **Long-lived access tokens**, choose **Create token** and name it Home Assistance.
> 3. Copy the token and paste it into the widget, then tap **Connect with token**. Home Assistant shows the token only once.

On a small tile the widget shows just a **Connect** button, which opens the same form in its settings. You sign in once: every copy of Home Assistance on this PC uses the same connection.

## Step 5: Allow the widget

The first time the widget connects, a small window from the Home Assistant Helper asks whether **Home Assistance** may control your home, with a 4-digit code. The widget shows its code too.

1. Check that the two codes match.
2. Click **Allow**.

You do this once: copies of the same widget share the approval.

> **iCUE 5.51 and newer**
>
> If iCUE asks, allow the widget to reach `127.0.0.1` under **Settings → Widget Access** in iCUE. That's the Home Assistant Helper on your own PC.

## Pick what each copy shows

Tap the gear on the widget to open its settings. They have four tabs:

- **Entities.** Pick up to 12 entities for this copy, by room or by kind, in the order you like. With none picked, the copy chooses for its type: lights for Tiles, sensors for Sensors, your scenes for Scenes.
- **Layout.** Widget type, density, tile style, names, states, levels and graphs, and text size.
- **Home Assistant.** Which server you're connected to, and the sign-in form.
- **More.** How the alarm arms (Home, Away or Night), the alarm code if yours asks for one, and colours.

Layout, text size and colour settings are also in iCUE's widget settings, and the two stay in step. Entities, **Allow opening**, the alarm code and the sign-in are only in the widget.

## Locks, alarms and garage doors

Locking and arming take one tap. Unlocking, disarming and opening a garage door work only for the entities you allow: in **Entities**, tap **Allow opening** next to each one. Even then, the widget asks for a second tap ("Tap again to unlock"), and the helper refuses the action unless the widget confirms it.

## What it can access

Home Assistance sees the entities your Home Assistant user can see, and calls the same services you could call from Home Assistant: switching a light, setting a temperature, running a scene. While a copy is on screen, the helper keeps a live connection for the entities, sensor history and camera stills that copy shows.

The sign-in stays encrypted on your PC, in the Home Assistant Helper. The widget talks only to the helper on `127.0.0.1`, and the helper talks to your Home Assistant directly. Signing in with **Connect** opens Home Assistant's own page through QaemDev's sign-in relay at qaemdev.com; after that, nothing goes through QaemDev's servers. Only widgets you allow can use the connection.

## Good to know

- **Only what's in Home Assistant shows.** Tapo, Hue, Alexa-connected and other devices appear once they're added to your Home Assistant.
- **Changes show live.** Switch a light from Home Assistant or a wall switch and the widget follows straight away.
- **Cameras** show a fresh still every 10 seconds. Tap one for a new still now.
- **Lights** switch with a tap, set brightness with a slider, and colour bulbs offer six colours.
- **Follow iCUE screen colours** in the widget's colour settings uses your EDGE's screen theme instead of the widget's own colours.

## Troubleshooting

### "Qaem Hub isn't running"

The Home Assistant Helper isn't running. Open **Home Assistant Helper** from the Start menu to start it. If it isn't installed, install it as in Step 1.

### "Turn on Home Assistant in Qaem Hub"

The widget can't find the Home Assistant Helper. Install it as in Step 1, or open it from the Start menu if it's installed but not running.

### "Not allowed"

The helper was told no, or nobody answered in time. If nobody answered, tap **Ask again** and click **Allow** in the helper's window. If it was denied, open **Home Assistant Helper** from the Start menu and reset the allowed widgets, so the widget asks again.

### None found on your network

Some networks don't pass the discovery the widget uses. Type your Home Assistant's address instead, the one you open it at in your browser, including the port, such as `http://192.168.1.20:8123`.

### "Can't reach Home Assistant"

The helper lost its connection to Home Assistant. Check that Home Assistant is running and that your PC can open it in a browser, then tap **Try again**.

### "Home Assistant refused the sign-in" or "Home Assistant signed you out"

The sign-in or token is no longer valid, for example because the token was deleted in Home Assistant. Tap **Connect again** and sign in, or paste a new token.

### A device shows "Unavailable"

Home Assistant itself reports the device as unavailable or unknown. Check it in Home Assistant: the widget can't control it until Home Assistant can.

### The text is too small, or too large

Use **Text size** in iCUE's widget settings, or in the widget's **Layout** tab. Each copy has its own.

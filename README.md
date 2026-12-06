# RF2 Server Manager

**English** · [Italiano](README.it.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md)

**Download:** [latest version](https://github.com/KarmaTV80/rf2-server-manager/releases/latest)

**Support the project:** [donate with PayPal](https://www.paypal.com/donate/?business=3T7ZTAXBQY3EN&no_recurring=0&item_name=Sostieni+Karma+TV%3A+progetti+e+canali+YouTube%2C+Instagram%2C+TikTok.+Support+my+projects+and+channels.+Grazie%21+Thanks%21&currency_code=EUR) – the app is free, every donation helps keep it updated.

---

A Windows tool that sets up and runs an RF2 dedicated server.
It is not an official product and is not affiliated with Studio 397 or Motorsport Games.

At first start the app detects the Windows language: Italian, English, Spanish, French, German or Portuguese. Any other language falls back to English. The flag button at the top right changes it, and the app remembers your choice.

## Requirements

- Windows 10 or 11, 64-bit. .NET is already included in the exe.
- Disk space for the server and the content.
- Microsoft Edge WebView2 Runtime, only for the browser in the Workshop tab. Without it, you can paste the Workshop ID by hand. The setup installs it by itself if it is missing.

The dedicated server and SteamCMD are not included: the app can download them from Valve and Steam with the setup wizard.

## First start

1. Download `RF2ServerManager-Setup-<version>.exe` and follow the setup: it installs the program for your user, without administrator rights, with an icon and an uninstaller. If you prefer not to install anything, download `RF2ServerManager.exe` and run it: it is the same program in a single file. If you already had the single file, at its first start the installed copy moves the old one to the Recycle Bin; settings, profiles and schedule stay.
2. If Windows shows "Windows protected your PC", choose **More info** and then **Run anyway**. It appears because the exe has no digital signature.
3. In the setup wizard choose the SteamCMD and server folders, or let the app download them.
4. Start the server once: it creates its configuration files. If Windows asks for firewall permission, choose **Allow**.

## Automatic saving and step-by-step guide

There are no Save buttons in the steps: every change is saved in the app by itself, and when you reopen it you find everything as it was. The server gets everything when you press **Start server**; if you want the server files updated right away, use **Write to the server now** in the bar at the bottom. The same bar tells you what a step is missing and takes you to the previous or next one. In the menu on the left a green badge with ✓ marks complete steps, an orange one with ! marks those that are missing something.

There are nine steps, in three groups. **Only once**: 1. Your server and 2. Network and ports. **For each event**: 3. Cars and tracks, 4. Event and races, 5. Sessions and weather, 6. Rules (with the quick choices Simple and Realistic) and 7. Extras, optional. **On track**: 8. Summary and start says for each step whether it is fine or what is missing, and from there you start the server, save the event or schedule it in the calendar; 9. Live has the controls while the server is on. At the top of the menu is **Home**, the page the app opens on: **New event** takes you through the steps, **Resume an event** loads a saved event and takes you to the summary, and the calendar is below.

**Quick event**, also in Home, prepares an event ready to start: it randomly picks a car and a track among those installed and downloadable by your friends, the time, the weather and the lengths, with the Simple rules. You see it before it's created: you can ask for another one, keep the car or the track, or exclude a content from the suggestions. **Create and go to the summary** prepares it in about a minute, with the server stopped. Each quick event replaces the previous one, unless you saved it. Hovering over any button shows a short explanation.

## Updates

At start the app checks on GitHub whether a new version is available. If there is one, an **Update now** box appears at the bottom of the left menu. The app downloads it, checks its SHA-256 fingerprint and reopens by itself; a server that is on stays on. Below the version number, **Check for updates** checks again by hand. If the app's folder cannot be written to (for example inside Program Files), download the new version from the [releases page](https://github.com/KarmaTV80/rf2-server-manager/releases).

## Content you already have in the game

You don't need to download it again or copy it by hand. The app finds the game folder by itself, and you can also choose it in step 1. Your server. In step 3. Cars and tracks press **Add from game**, select cars and tracks and press **Copy to server**. The game is only read.

In **Library** each item shows its state: *Ready*, *To install* or *Package missing*, when friends cannot download it. The button on the row does the right thing: it installs, copies the package from the game, or opens the Workshop searching for that item. The event's cars and tracks are chosen in step 4. Event and races, with **Create a new event**.

From version 1.1.2 each row also shows the version, the space used and the events that use that item. When an update comes out in the Workshop, or the game has a newer version, the item becomes *To update* and the **Update** button downloads and installs it. A free item installed without its package is fixed with **Rebuild the package**: the app rebuilds an identical one from the installed files; paid items stay *Paid*, because every driver must have bought them. **Remove** takes away the ticked items and warns you if an event uses them; **Free up space** lists download copies, packages of superseded versions and duplicates, and moves them to the Recycle Bin.

Content installed in the game without an `.rfcmp` package (for example bought from a website) appears at the bottom of the lists: its installation is copied to the server, and only drivers who already have it, in the same version, can join.

Official DLC you bought works on the server: the app copies by itself the unlock file the game prepares (`ServerUnlock.bin`). Content updates are applied by themselves too.

## Playing with other people

On the router, forward to the PC's IP:

| Port | Protocol | Use |
|---|---|---|
| 54297 | TCP and UDP | Simulation |
| 64297 | TCP | File downloads by clients |
| 64299 | UDP | Steam: without it the server doesn't appear in the game's list |

UDP 64298 is not needed: the server never opens it (measured on the real server).

**Never open ports 5397 and 5398**: they control the server and the game. Always set a join password and an admin password that differ from each other. The **Check network and ports** button in step 2. Network and ports helps you check: it runs from your PC, so only a test from another connection confirms the ports are open.

**Car not in the event.** If a driver joins with a car the event doesn't contain (it happens with league livery packs, when the car class is the same), the server lets them run practice and qualifying and excludes them when the race starts. From version 1.1.1 the app notices: it warns the driver in chat and flags them in Live, so they can leave, pick one of the event's cars and rejoin in time.

### CGNAT, double router and VPN

If your provider uses CGNAT (one public IP shared by several customers), forwarding ports on the router does nothing: friends can't reach the server. From version 1.0.7 **Check network and ports** tells you when it finds a CGNAT address on the way to the internet. You can also compare the WAN IP shown on your router's page with the public IP shown by the app: if they differ, you are behind CGNAT or behind a second router. Then ask your provider for a public IP, or forward the ports on both routers. VPN setups (Hamachi, ZeroTier and similar) are not handled by the app.

## Server on the same PC as the game

A separate PC is the ideal setup, but many people have only one, and the app is designed for that case too:

- The dedicated server is a separate program: the app installs it with SteamCMD in a folder of its own. The game also contains a dedicated server, but from version 1.0.11 the app refuses the game's folder, so it can't modify the game.
- Game and server both use port 5397 for their web interface: before every start if the server is still on 5397 the app moves it to 5398, so they don't use the same port.
- Starting the server while the game is loading slows both down: with **Start the game first** the app waits until the game is in the menu, then starts the server by itself.
- For big events a separate PC is still better: the server doesn't take resources away from the game.

## Packages and paid DLC

- Friends download cars, tracks and events only from the server's `Packages` folder: every `.rfcmp` and `.rfmod` must be there, or they get an error when joining. The Library marks what is missing (*Package missing*) and can copy it from the game, and events created with the app put their `.rfmod` there by themselves.
- Official paid DLC opens on the server only with `ServerUnlock.bin`, which the game creates in its `UserData` folder for the content you own. The app copies it into the server's `UserData` folder before installing content and before every start. If the server runs on another PC, copy that file by hand, and again after buying new DLC.

## Anti-cheat

In step 7. Extras the app can report drivers with impossible laps or speeds and jumps from one point of the track to another, comparing each driver with the others in the same class. It disconnects nobody: it warns you and writes everything to the suspects log (`sospetti.log`), then whoever runs the server decides. The server cannot see inside the drivers' PCs, so it finds the effects of cheats, not the programs.

## Where the data is

- Settings and log: `%AppData%\RF2ServerManager`
- Passwords: only in the server's configuration files, which store them in plain text. They don't go into the profiles.

## Reporting a problem

Use **Report** at the top right of the app, or **Info → Report a problem** (from version 1.0.6). The app shows the log after hiding the data it recognizes (Windows user name, driver names, Steam IDs, public IP addresses and chat messages). Read it before sharing, because something may have been missed. The app saves it to a text file and opens the [report form](https://github.com/KarmaTV80/rf2-server-manager/issues/new?template=segnalazione.yml) on GitHub: describe what happened and attach the file. Reports are public and need a free GitHub account. The **Open log folder** button is in step 1. Your server.

## Known limits

- Building mods and installing packages drive MAS2 and ModMgr in the background, with their windows hidden: progress shows in the app's log. With "Start the session right away" the server window also starts minimized: reopen it from the Windows taskbar. An update of those tools may require adapting the app.
- Paid content and packages copied from the Workshop may fail to install: the app shows the error and cleans up the files.
- Practice 2 has no start time and duration of its own in the server configuration.

## Terms of use

Free, also for championships and leagues. Modifying, decompiling, reselling or distributing it from other sites is not allowed: share only the official link. Full text in `LICENSE.txt` and in the app's **About** window.

Third-party components: FlaUI and Newtonsoft.Json (MIT license), Microsoft WebView2 SDK (Microsoft license), .NET (MIT license), Saira Extra Condensed and Barlow fonts (SIL Open Font License, texts in `Licenze\`).

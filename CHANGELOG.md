# Changelog

What's new in each version of DazMode Monitor. Download the latest version from [Releases](../../releases).

## 0.9.4.1 (December 11, 2026)

- Hover cards no longer have a white frame around them.
- About and the tray menu show the full version number ("0.9.4.1"). In the office view, a PC on 0.9.4 is now marked as older than one on 0.9.4.1.

## 0.9.4 (December 11, 2026)

- **Hover cards now work on the Windows 11 taskbar.** Hover over any tray icon to see the card with the value, the minimum and maximum since start and the 5-minute graph, in pinned icons and in the hidden icons (^) alike. In 0.9.3 Windows showed only the plain text tooltip instead.

## 0.9.3 (December 1, 2026)

- **Volume from the tray:** middle-click the speaker icon to mute or unmute. Turn the mouse wheel over it to change the volume by 2 % per notch (turning it up also unmutes). Clicking "Vol" in the panel's status strip mutes too. A left click still opens the panel.
- **Hover cards:** hovering over any tray icon, including other office PCs' icons, now shows a card in the panel's theme. It has the reading's name, its value in the status colour, the minimum and maximum since start, a 5-minute graph, and "Warning", "Alert" or "No data" when needed. (On Windows 11 the card only appears from 0.9.4; 0.9.3 showed the plain text tooltip.)
- **Coolant reminder** for PCs with aquasuite: in Settings > Loop, enter the date the loop was filled and how often to change the coolant (12 months by default). The panel's loop card shows the coolant's age, turns yellow 30 days before a change is due and red once it's due. When it's due you get one quiet Windows notification, repeated weekly until you change it, with no sound and no flashing icon. From the tray, "Alerts" then offers "Remind me in a week" and "Coolant changed today". You can also add a link to your favourite coolant shop. The dates stay on each PC and are never shared or exported. Leave the date empty to turn the reminder off.
- **Office view:** a PC whose coolant change is due shows "coolant change due" in its group header, and the main PC gets the same reminder ("Back-room PC: coolant change due").
- **Office view:** each PC's group header shows the DazMode Monitor version it runs. It turns yellow when that PC has an older version than this one, with the tooltip "update this PC".

## 0.9.2 (December 1, 2026)

- Office PCs find each other more reliably, including on PCs with Hyper-V, WSL, Docker or VPN network adapters, and when the network only lets the discovery messages through in one direction.
- The panel can be resized from its top edge as well as its bottom edge, and stays on screen when it grows.
- Click a section title in the panel to fold it to one line. A folded section still shows how many alerts it has.
- About now has a "Contact us" link for bugs and ideas.

## 0.9.1 (November 30, 2026)

- Better motherboard sensor names on the Gigabyte Z590 AORUS MASTER. The built-in sensor reader now shows the board's Vcore and memory voltage.

## 0.9.0 (November 30, 2026)

- Office PCs that have answered once are remembered. If one is already switched off when this PC starts, it shows "not reachable" and alerts after 30 seconds. Right-click its name and choose "Forget this PC" to drop it.
- Drag a tile onto another tile to reorder the panel. Right-click a tile and choose "Show 5-minute graph" to add a graph to it.
- Motherboard sensors get the board's own names (Gigabyte boards first), with the same names whether they come from HWiNFO or the built-in reader.

## 0.8.0 – 0.8.2 (November 2026)

- **Office view:** turn on LAN sharing on each PC with the same office key, and the panel gets a "This PC" tab and an "Office" tab. The Office tab shows the other PCs' loops and temperatures, grouped by PC, with alerts such as "Back-room PC: Flow: 0 l/h" or "Back-room PC not reachable".
- Give each PC a friendly name ("Back-room PC"), fold a PC's group to one line, and pick its tiles.
- Drag the panel's bottom edge to set its height. It scrolls beyond that.
- A shared settings file on a mapped network drive keeps working when the app runs as administrator.

## 0.7.0 (November 22, 2026)

- First release with an installer: installs to Program Files with Start menu shortcuts, and can optionally start when you sign in, as administrator. No .NET install needed.
- Licence agreement, an About window with third-party notices, and an optional "Support DazMode Monitor (tip)" link.

## 0.1 – 0.6 (November 2026)

The first development versions:

- Tray icons for CPU, memory, GPU, drives, Caps Lock and Num Lock.
- Hardware sensors from HWiNFO or the built-in reader.
- Loop sensors from aquasuite, with l/h or l/min for flow.
- The floating panel, and alerts with sound and a flashing icon.
- Internet checks with an outage log, an optional UniFi gateway, and volume.
- The Settings window, shared default settings for several PCs, and settings export / import.

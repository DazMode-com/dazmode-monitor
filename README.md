# DazMode Monitor

A free Windows tray monitor for PCs, especially watercooled ones. It shows the readings you care about as small tray icons and in a floating panel: system load, every temperature that matters, your custom loop (through Aquacomputer aquasuite) and your internet connection. If something goes wrong it alerts you, for example a stopped pump, a fan at 0 rpm, low flow or a red-hot GPU.

Made by [DazMode](https://www.dazmode.com/) (NewAngle Technologies Inc.), Ontario, Canada.

**Download:** see [Releases](../../releases) and get `DazModeMonitor-Setup-<version>.exe` from the latest release.

![Floating panel, dark theme](docs/panel-dark.png)

## What it does

- **Tray icons.** One small icon per reading: CPU and GPU usage and temperatures, memory, drive activity lights, Caps Lock and Num Lock, coolant temperature, flow, pump and fan speeds, internet status, volume and more. Each icon turns yellow or red as a reading nears or crosses its limit. Choose which ones show.
- **Hover card.** Hover over any tray icon to see the value, the minimum and maximum since start, and a graph of the last 5 minutes.
- **Floating panel.** Click any tray icon to open it. It comes in large or compact layouts, dark or light theme, and has always-on-top, transparency, click-through and snap-to-edge options. You can drag tiles to reorder them, show a 5-minute graph on any tile, and fold sections you don't need.
- **Loop sensors from aquasuite.** Coolant temperature, delta-T (coolant minus air), flow, liquid quality, pump speed and every fan channel. It works with any mix of high flow NEXT, Octo, Quadro and D5 NEXT, and reads aquasuite's automatic data export. aquasuite stays in charge of your loop: DazMode Monitor only reads.
- **Coolant reminder.** Enter the date you filled the loop. The panel then shows the coolant's age and gives you a quiet reminder when it's time for a change.
- **Alerts.** A red reading held for 3 seconds, a stopped fan, pump or flow, or aquasuite no longer updating gives a Windows notification, a sound and a flashing icon. Pause alerts for 15 minutes or an hour from the tray menu.
- **Internet status.** Ping and DNS checks every 5 seconds show up, slow or down, and every outage is logged. A UniFi gateway can be added, which is optional.
- **Volume.** Middle-click the speaker icon to mute, and turn the mouse wheel over it to change the volume.
- **Office view.** Run it on several PCs on the same network and give them the same office key. Each panel then gets an "Office" tab showing the other PCs' loops and temperatures, and you get an alert when one of them has a problem or stops answering.

| Compact panel, light theme | Office view | Hover cards |
| --- | --- | --- |
| ![Compact panel, light theme](docs/panel-compact-light.png) | ![Office view](docs/office-view.png) | ![Tray hover cards](docs/tray-flyouts.png) |

Tray icons at 16, 20, 24 and 32 px:

![Tray icons](docs/tray-icons.png)

## System requirements

- Windows 10 or Windows 11, 64-bit (x64). No .NET install is needed: everything comes in the installer.
- **Hardware sensors** (temperatures, clocks, voltages, motherboard fans), one of:
  - **HWiNFO** running with *Shared Memory Support* turned on (recommended), or
  - the built-in sensor reader. It needs administrator rights (the installer's "start when I sign in, as administrator" option takes care of that) and the **PawnIO** driver for CPU and motherboard sensors.
- **Loop sensors:** Aquacomputer **aquasuite** with an automatic data export (steps below). aquasuite is only needed on PCs with Aquacomputer devices.
- Office view: the PCs must be on the same local network.

The installer isn't code-signed yet, so Windows SmartScreen may show "Windows protected your PC". Click "More info", then "Run anyway".

## Setting up the aquasuite export (once per PC with Aquacomputer devices)

DazMode Monitor reads the file that aquasuite writes. The menu names below are from aquasuite X and may be slightly different in other versions.

1. Create the folder `C:\ProgramData\DazMode`, either in File Explorer or in PowerShell with `New-Item -ItemType Directory -Force C:\ProgramData\DazMode`.
2. In aquasuite, open the data log / data export settings and add an **automatic data export**.
3. Set the format to **JSON** (XML also works), the interval to **1 second**, and the folder to `C:\ProgramData\DazMode`. The file name doesn't matter, because DazMode Monitor uses the newest aquasuite export in that folder. Keep only one aquasuite export there.
4. Add the sensors to export:
   - the coolant temperature(s), for example the high flow NEXT's water temperature or a Quadro / Octo temperature sensor;
   - an air temperature sensor if the PC has one, for delta-T. In aquasuite, give it a name containing "Air", "Ambient", "Room" or "Case" so DazMode Monitor knows it is air and not coolant;
   - flow and liquid quality (high flow NEXT);
   - pump speed (D5 NEXT). A pump on an Octo or Quadro fan channel is read as a fan unless its aquasuite name contains "Pump";
   - the fan channels. The fan number in the icon is the channel number, and the name is the one set in aquasuite.
5. Turn the export on and leave aquasuite running. It can be minimized to the tray.

If the file stops updating for 10 seconds (aquasuite closed, or the export turned off), the loop icons show "--" and you get an alert.

## Important: a monitoring aid, not a safety device

DazMode Monitor is a convenience. It does not replace leak detection, or pump, flow or temperature protection built into your hardware. Readings can be wrong, late or missing, and alerts can fail to appear. See [LICENSE.txt](LICENSE.txt).

## Licence

Free for personal and business use under the [DazMode Monitor licence agreement](LICENSE.txt). It includes open-source components, listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). What's new in each version: [CHANGELOG.md](CHANGELOG.md).

## Contact and support

- Bugs, questions and ideas: [dazmode.com/contact](https://www.dazmode.com/contact/)
- If DazMode Monitor is useful to you, you can [leave a tip with PayPal](https://www.paypal.com/donate/?hosted_button_id=GC4N2ESVKEZNN). It's entirely optional and unlocks nothing: everything is free.

Date: 11-2025

# oled_phoniebox on Bookworm

This repository is a fork of splitti/oled_phoniebox (original project: https://github.com/splitti/oled_phoniebox) which provides OLED display support for the Phoniebox / RPi-Jukebox-RFID project using luma.oled.

**Why this fork?**

Root cause: Bookworm’s default gpio backend produces very-rapid spurious edges for your hardware that were interpreted as many presses; the previous version (Bullseye) used a different backend and did not show this behavior.
Fix applied to gpio-buttons.py (on-device): removed forced backend changes that caused the service to fail, and added a backend-agnostic software debounce wrapper for when_pressed handlers plus a small bounce_time — this prevents the sub-millisecond PRESSED/RELEASED bursts from firing multiple actions while leaving when_held behavior intact. After that change the service starts normally and the duplicate-presses are gone on your Bookworm device.
Display/I2C note: the display was disabled because I2C was off; the command sudo raspi-config nonint do_i2c 0 re-enabled I2C and restored the display. Therefor a a one-line call to the installer was added so the installer will enable I2C via raspi-config on systems where it was disabled.

**Preview**
| Start Screen | Play View Full | Play View Mixed | Play View Lite | Info Screen | Pause Screen | Play Screen | Vol Down Screen | Vol Up Screen |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ![Caption](preview/Start_Screen.jpg "Caption") | ![Caption](preview/Play_View-full.jpg "Caption") | ![Caption](preview/Play_View-mixed.jpg "Caption") | ![Caption](preview/Play_View-lite.jpg "Caption") | ![Caption](preview/Info_Screen.jpg "Caption") | ![Caption](preview/Pause_Screen.jpg "Caption") | ![Caption](preview/Play_Screen.jpg "Caption") | ![Caption](preview/Vol_Down_screen.jpg "Caption") | ![Caption](preview/Vol_Up_screen.jpg "Caption")

Installation (quick start)
--------------------------
Note: The installer will create the directory `oled_phoniebox` in the home directory of the user executing it. Renaming or moving this folder will break the service.

1. Deactivate conflicting buttons (if needed)
- Some displays may use the same GPIO pin as the jukebox4kids shutdown command. If so, edit gpio-buttons.py to comment out the shutdown button entry. For example:
  > sed -i -e "s:shut = Button(3, hold_time=2):#shut = Button(3, hold_time=2):g" ~/RPi-Jukebox-RFID/scripts/gpio-buttons.py

2. Service installation (run as the user that runs Phoniebox, e.g. `pi`)
- Download and **run the installer script**. The installer will place the oled_phoniebox folder into your home directory:
  > cd; rm o4p_installer.sh; wget https://raw.githubusercontent.com/jonaskor/oled_phoniebox/master/scripts/install/o4p_installer.sh; chmod +x o4p_installer.sh; ./o4p_installer.sh

- Important: Depending on the Phoniebox version and filesystem changes, running the installer again is currently the recommended way to update this addon (git pull may not work reliably due to install-time filesystem changes).

3. I2C and dependencies
- Ensure I2C is enabled on your Raspberry Pi (raspi-config -> Interface Options -> I2C).
- The installer will attempt to install required python packages and systemd service files. If the display service fails to start, check system logs and ensure i2c-dev is available (sometimes kernel modules load late; see FAQ below).

Contrast Control (optional)
- You can add hardware button control for contrast by editing `~/RPi-Jukebox-RFID/scripts/gpio-buttons.py` to call the contrast scripts when a button is pressed. Example commands:
  > python3 ../oled_phoniebox/scripts/contrast/contrast_up.py
  > python3 ../oled_phoniebox/scripts/contrast/contrast_down.py

Controls & Features
-------------------
- Lite and Full display modes (parent / kids mode) — toggle via the special button action (Prev+Next hold).
- Scrolling text support for long titles (letter scrolling).
- Play progress bar (0 - 100%).
- Wifi signal display and status screens (radio metadata when available).
- Shutdown image and improved shutdown handling.
- Contrast control scripts for hardware-driven contrast changes.
- Compatible with RPi-Jukebox-RFID (Phoniebox). Uses luma.oled for display rendering.

FAQ
---
How can I switch between lite or full version?
- Press and hold Next and Prev together for 2 seconds or more. The Information Screens will be displayed. Press and hold Next and Prev again for 2 seconds and the mode will be changed.

How should I update the oled_phoniebox?
- At the moment, re-run the installer to update because some changes affect the filesystem layout. Running `git pull` in the installed folder may not apply all required installation steps.

Troubleshooting
- Service won't start: check `journalctl -u oled_phoniebox.service` (or the service name used by the installer) and make sure `i2c-dev` and required Python packages are available.
- Display shows nothing: confirm wiring, I2C enabled, and that the correct driver and address are configured.

Thank you / Credits
-------------------
Contributors and Testers:
- <a href="https://forum-raspberrypi.de/user/53531-uelly/" target="_blank">uelly</a>
- <a href="https://forum-raspberrypi.de/user/53205-carver/" target="_blank">carver</a>

Github projects referenced:
- <a href="https://github.com/splitti/oled_phoniebox" target="_blank">oled_phoniebox</a> 
- <a href="https://github.com/rm-hull/luma.oled" target="_blank">Luma.Oled</a>
- <a href="https://github.com/rm-hull/luma.examples" target="_blank">Luma.Examples</a>
- <a href="https://github.com/MiczFlor/RPi-Jukebox-RFID" target="_blank">RPi-Jukebox-RFID (Phoniebox)</a>

Images and Fonts
- Image (music.png): https://pixabay.com/de/noten-musik-melodie-musiknote-2570451
- Images (cardhand and musiccard) based on:
  - https://pixabay.com/de/turm-mikrowelle-wireless-signal-34981/
  - https://pixabay.com/de/klavier-noten-musik-klavier-musical-2460937/
  - https://pixabay.com/de/hand-karte-halten-angabe-ticket-307636/
  - https://pixabay.com/de/herunterfahren-macht-off-auf-icon-2935465/
- Fonts:
  - https://www.dafont.com/bitstream-vera-mono.font
  - https://www.dafont.com/wifi.font

Changelog before fork
---------
- 06.02.2022 - 2.0.3 - 20220206
  - Bugfix:
    - https://github.com/splitti/oled_phoniebox/issues/9#issue-1125147086 fixed
- 13.03.2022 - 2.0.2 - 20220113
  - Bugfix:
    - Remove unneeded package
- 14.03.2021 - 2.0.1 - 20210314
  - Update:
    - Update buttons for new pinout (https://splittscheid.de/pinout-phoniebox-gpio-belegung/).
- 14.03.2021 - 2.0.0 - 20210314
  - Update compatibility to the new phoniebox-version.
  - Bugfix:
      - Add sleep to the pause button.
- 13.03.2020 - 1.9.3 - 20200313
  - Feature:
    - Check for Sync State and showing the process
- 09.02.2020 - 1.9.2 - 20200209
  - Feature:
    - Set higher baudrate in the installation; improves a faster display reaction
- 05.01.2020 - 1.9.1 - 20200105
  - Bugfix:
      - Adding i2c dev dependecy to systemd, to give more control for starting the service (sometime i2c modules are not loaded and the service could not start)
- 05.01.2020 - 1.9.0 - 20200105
  - Bugfix:
      - Code review: Sometimes the box hangs while shutting down. A complete Code review and some bug fixes will help to prevent this problem.
- 02.01.2020 - 1.8.4 - 20200102
  - Bugfix:
      - The Phyton Package phyton-imageing was replaced by python-pil; see also <a href="https://github.com/rm-hull/luma.oled" target="_blank">issue 5</a>
  - Featues:
      - Boot speed improvement. Reinstall necessary!
- 26.06.2019 - Version 1.8.3 - 20190626
  - Features:
    - New Mixed Mode
    - Special Button Hint optimized
    - Shorter Duration Time of Status like Play, Vol Up/Down
- 31.01.2019 - Version 1.7.1 - 20190131
  - Bugfix:
    - The information on the radio stream was not displayed correctly: fixed (Issue: <a href="https://github.com/splitti/oled_phoniebox/issues/2#issuecomment-456209931">https://github.com/splitti/oled_phoniebox/issues/2</a>)
    - Fixing some small errors
  - Features:
    - Mute Image
    - Radio Image (new Font added)
- 18.01.2019 - Version 1.6.2 - 20190118
  - Bugfix: One Line Install-Script
- 16.01.2019 - Version 1.6.1 - 20190116
  - Change mode without shell or installation
- 13.01.2019 - Version 1.5.3 - 20190113
  - Bugfix:
    - Wifi
    - Button Replacement
  - Features:
    - New updated Scrolling (Letter Scrolling)
    - Wifi gets a new view
- 11.01.2019 - Version 1.3.6
  - Bugfixing
  - Code optimized
  - Lite and Full Display Version (like parent and kids-mode)
  - Contrast-Control Installation
  - I2C Installation
  - New Button Control Installation
  - Special Button Hint: Press Prev + Next for more then two seconds and you get some informations...
- 10.01.2019
  - New One Line Setup
  - Removed Luma Examples; Function integrated
- 09.01.2019
  - Bugfixing WLAN
  - Contrast Control Tutorial with GPIO-Button-Control
- 05.01.2019
  - Contrast Control added
- 04.01.2019
  - WiFi-Signal
  - Monospaced Font
  - New Track View
  - Play bar 0 - 100%
- 01.01.2019
  - Shutdown Image
- 30.12.2018
  - Added Text scrolling
  - Added Tracknr.
  - New Screens optimized
- 29.12.2018
  - Python 3 Support
  - New Screens
  - Setup Bugfixes

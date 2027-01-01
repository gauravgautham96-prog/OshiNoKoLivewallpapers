# OshiNoKoLivewallpapers

OSHI NO KO CLOCK ULTRA  |  Version 7.5 / 3.0
Windows 10 / 11, 64-bit (x64)
Made by aquahehe_islarpinnnn

GET STARTED
1. Close any earlier OshiNoKoClock from its tray menu. If you had enabled
   its startup option, disable it before exiting so the apps do not compete.
2. Extract the ZIP to a permanent folder of your choice. Run
   OshiNoKoClockUltra.exe. No installation, administrator access, internet,
   browser, Python or wallpaper engine is required.
3. Select Ai, Aqua, Ruby or Kana. Choose Original, Black, White or Custom
   colour. For a custom colour, select Custom colour and click Choose.
4. Select the clock position and size. Smart placement uses the top-left
   for Ai and Kana, and the top-right for Aqua and Ruby. The default is
   bottom-right. The day/date is lavender (darker purple on light backgrounds)
   by default. You can change both text colours, show/hide the date or clock,
   and choose 12/24-hour time. The preview is live.
5. Click Apply. To launch when signing in, check Start with Windows and
   click Apply. Close the window or click Hide to tray to keep it running.
6. Click the small star icon near the Windows taskbar clock (possibly under
   the ^ hidden icons menu) to reopen settings. Right-click it to exit or
   restore your previous wallpaper.

HOW IT WORKS
The app is a native Win32 executable with a custom icon and built-in artwork.
It schedules a timer for the next minute boundary, renders the wallpaper
through Windows GDI/GDI+, and alternates between two JPEG cache files.
There is no constant animation loop or network access. If the clock is
hidden and settings are closed, the minute timer is disabled.
Settings and the two cache files live in %LOCALAPPDATA%\OshiNoKoClockUltra.
Startup is optional and uses a current-user Windows Run entry. To uninstall,
restore the old wallpaper if desired, uncheck startup and Apply (or restore),
then exit the tray app. Delete the executable and the above cache folder.

NOTES
This is an unsigned cross-compiled Windows executable. It has been checked
for its x64 GUI format, imports and icon resources, but has not been run on
Windows here. Windows SmartScreen may warn about an unsigned new app.
The current Windows wallpaper fit setting is retained; Fill is recommended
in Settings > Personalization > Background. The primary screen determines
wallpaper resolution; separate per-monitor layouts are not implemented.
Windows may briefly refresh the desktop each minute. Custom recolouring
uses masks prepared from the supplied images and may leave subtle edge
artifacts or affect a few dark details. Choose Original for unmodified art.

title = "SonicDE New Year's Release: Core 6.8.4, Frameworks 6.33.0, and System 26.12.0"
excerpt = "Ring in 2027 with the SonicDE New Year's Release: Core 6.8.4, Frameworks 6.33.0, and System 26.12.0 ship together with five new System apps, index-free file search, FreeBSD and GhostBSD support, and new Silver themes."
categories[] = "release-notes"
teaser = "images/sonicde-new-year-2027.jpg"
;;
Happy New Year from the SonicDE team!

As we count down to 2027, we are celebrating with the **SonicDE New Year's Release**, bringing
together **Core 6.8.4**, **Frameworks 6.33.0**, and **System 26.12.0** in one coordinated drop
for our pure-X11 desktop environment.

![SonicDE Happy New Year 2027 celebration featuring the SonicDE dragon with Linux, Vendefoul, FreeBSD, Gentoo, and Qt mascots under New Year fireworks](images/sonicde-new-year-2027.jpg)

## Highlights of the New Year's Release

- **Five new SonicDE System packages:** Sonic Connect, Sonic Text Editor (Kate and KWrite),
  Sonic Keyring Manager, Sonic Bookmarks Editor, and Sonic Partition Manager Core join the
  SonicDE System suite.
- **No more background file indexer:** `sonic-frameworks-file-search` (Baloo) is retired. Ecco
  and the application launcher now search files directly by name or content, accelerating
  automatically when `fd`, `ripgrep`, or `plocate` are installed, while file details and folder
  columns work everywhere without an index.
- **Fresh looks for 2027:** Two new global themes, **Silver Light - Apple Pie** and **Silver
  Dark - Apple Pie**, join updated Bottom Panel, Left Panel, Mobile, and TV Silver themes, plus
  in-titlebar application menus with built-in menu search, a unified **Transparency** settings
  page, and a new popup **Terminal** panel widget.
- **Mixed refresh rates and broader scaling:** Monitors with different refresh rates can now
  each run at their own speed under Sonic Win, and Display Configuration now supports global
  scaling down to 75%.
- **FreeBSD and GhostBSD support:** SonicDE now supports FreeBSD and GhostBSD across Core,
  Frameworks, and System, including native networking (`sonic-network-manager`), native `ipfw`
  and `pf` firewall management (`sonic-firewall`), ConsoleKit2 greeter sessions, and out-of-the-box
  screen unlocking.
- **Unified logging and IPC:** Components across all three release groups now log consistently
  through Sonic Logging, and internal desktop services communicate directly over Sonic IPC.

Below is the complete, component-by-component list of new features and bug fixes across Core
6.8.4, Frameworks 6.33.0, and System 26.12.0.

---

## Core 6.8.4

### Sonic Audio Applet (PulseAudio) (`sonic-audio-applet-pulse`)

- Renaming audio devices now applies the new names on systems without systemd too, and tells
  you when they take effect if the audio services cannot be restarted.
- Behind the scenes: logging moved to SonicDE's logging framework, build warnings were fixed,
  and unused code was removed.

### Sonic Breeze (`sonic-breeze`)

- The Breeze Dark global theme now uses the Breeze mouse cursors instead of replacing them with
  Silver's and showing a "theme components were replaced" message.
- In the Breeze desktop theme, the top and bottom bars of pop-ups, such as the application
  launcher's, are now as see-through as the rest of the pop-up.
- Menu transparency moved from Breeze's settings to the new Transparency page in System Settings
  (Colors & Themes), shared with the Silver style; existing settings carry over.

### Sonic Decoration (`sonic-decoration`)

- Window decoration themes can now show an application's menus (File, Edit, View, and so on)
  right in the titlebar in place of the Application menu button, alongside a search button that
  finds any menu item by name.

### Sonic Desktop Interface (`sonic-desktop-interface`)

- Text and icons on the lock screen are sharp again. The clock and date now have a stronger glow
  (on dark themes) or shadow (on light themes) while only the wallpaper shows, fading away when
  the unlock prompt and its blurred background appear.
- Quick Settings and Splash Screen now restore Silver Light - Bottom Panel and its splash screen
  as the defaults.
- The desktop, its widgets, and its settings pages now record their messages through SonicDE's
  unified logging system.
- The touchpad on/off key on most current laptops now toggles the touchpad properly.
- Removed the File Search settings page and the background file indexer it controlled; the
  application launcher's extra results now use the new index-free file search.
- System Settings now closes cleanly when the system asks it to, instead of ignoring the request.
- Behind the scenes: single-widget panels no longer accept extra widgets or offer Clone Panel,
  and widgets that defer shortcuts to their panel no longer show a Keyboard Shortcuts page. The
  keyboard layout widget builds cleanly on compilers that do not enable position-independent code
  by default (such as on FreeBSD). The emoji picker, date and time settings, and task manager
  build without warnings and locate the emoji font reliably. The desktop no longer writes
  icon-layout debug noise to the session log, shares the keyboard layout connection protocol with
  Sonic Win and the lock screen, preserves search shortcuts for programs with accented or
  non-Latin names, and cleans up plugin actions when the desktop context menu closes.

### Sonic Dr Robotnik (`sonic-dr-robotnik`)

- The crash window now directs users to SonicDE's issue tracker, translated into every language
  of the crash reporter.
- If the crash reporter cannot prepare the debugger, it now reports that the backtrace could not
  be created instead of running without its instructions.
- The crash reporter and its helpers now log through SonicDE's usual log files.
- Behind the scenes: crashes in the launcher's new file search are filed under the launcher,
  removed file-indexer entries, and fixed compiler warnings.

### Sonic File Search UI (`sonic-file-search-ui`)

- KRunner keeps the top result selected when results open under a resting mouse pointer so
  pressing Enter runs the expected item, while moving the mouse still selects the hovered item.
- Behind the scenes: the results list QML now passes the QML linter without warnings.

### Sonic Firewall (`sonic-firewall`)

- Firewall settings now work on FreeBSD and GhostBSD using native `ipfw` or `pf`: enable or
  disable the firewall, configure default policies, add, edit, and reorder rules, and inspect
  connections and logs.
- On GhostBSD, enabling the firewall preserves the ports opened by its standard firewall setup.

### Sonic GTK Theme Bridge (`sonic-gtk-theme-bridge`)

- Text in Java applications is now smoothed according to the anti-aliasing, hinting, and
  sub-pixel settings configured on the Fonts page in System Settings.
- Behind the scenes: fixed compiler warnings and moved logging to SonicDE's logging framework.

### Sonic Interface Libraries (`sonic-interface-libraries`)

- The top and bottom bars of pop-ups (such as the search bar and bottom buttons in the
  application launcher) are now as see-through as the rest of the pop-up in the Silver, default,
  and Breeze desktop themes.
- The Silver Light and Silver Dark desktop styles follow the new transparency settings for
  panels, pop-ups, tooltips, and desktop widgets.
- Window previews in taskbar tooltips now work under Vulkan and software OpenGL (such as in
  virtual machines) instead of falling back to only the application's icon.
- Settings pages and tools that load the desktop theme no longer crash when running headless
  without a display.
- Messages from panels, widgets, and pop-ups now go to SonicDE's usual log files.
- Behind the scenes: pop-ups can omit their background behind transparent widgets, and widgets
  can claim exclusive panels or defer keyboard shortcuts to their panel.

### Sonic Keybind Daemon (`sonic-keybind-daemon`)

- Desktop shell keyboard shortcuts (such as Meta+V for clipboard history and Alt+F1 for the
  launcher) work again after upgrading from 6.8.2.
- SonicDE now stores its keyboard shortcuts in its own settings file so changing them no longer
  affects KDE Plasma installed on the same machine. Existing shortcuts are migrated once, and
  SonicDE entries that 6.8.2 wrote to KDE Plasma's shortcut settings are cleaned up.
- Fixed a crash in the shortcut service when the desktop session ends.
- Behind the scenes: moved logging to SonicDE's logging framework and improved shutdown cleanup.

### Sonic Login Manager (`sonic-login-manager`)

- Apply Desktop Settings on the Login Screen settings page now works with icon themes that
  inherit from an uninstalled theme (such as Papirus inheriting from Breeze) instead of failing
  with "Selected theme is not installed".
- Apply Desktop Settings copies large icon themes from your home folder much faster, preventing
  timeouts.
- Login screen text and icons are sharp again, with a stronger glow (dark themes) or shadow
  (light themes) behind the clock and date while only the wallpaper is shown.
- The on-screen keyboard and keyboard layout buttons now appear alongside the rest of the login
  controls instead of floating over the clock while idle.
- On systems using `lib64` (such as Gentoo and Fedora), the login screen and its settings page
  now read the same system-wide defaults as the login manager under `/usr/lib/soniclogin`.
- The login manager now closes a running Plymouth boot splash before starting the display server
  under every init system, with an optional `PlymouthPath` override in `soniclogin.conf`.
- The login screen now finds the X server even after it moves to a different directory (for
  example after changing Gentoo's `suid` USE flag).
- On elogind systems, virtual console switching (`chvt`) works again from inside a desktop
  session while keeping sandboxed apps such as Steam and Lutris working.
- On FreeBSD and GhostBSD, the login screen now opens a ConsoleKit2 session for the greeter and
  synchronizes desktop themes cleanly.
- Behind the scenes: moved all login manager components to SonicDE's logging framework.

### Sonic Mobile Interface (`sonic-mobile-interface`)

- Added FreeBSD support (excluding cellular/modem and Bluetooth quick settings where those
  subsystems are unavailable).
- Restored the **Record Screen** quick setting, saving recordings to your Videos folder with a
  notification showing the saved path.
- Mobile sessions now keep their own theme (**Silver Light - Mobile** and **Silver Dark -
  Mobile**) independent of your desktop theme, with a new **Dark Mode** quick setting. Existing
  SonicDE Mobile Silver users are migrated automatically on next login.
- Fixed missing applications on the home screen and in the app drawer after first login.
- Fixed the task switcher opening from the navigation bar and prevented it from crashing the
  window manager when activities are disabled.
- Time zone selection in first-run setup now works on non-systemd distributions (such as Artix
  with `openrc-settingsd`) providing the standard timedate service.
- Behind the scenes: removed Waydroid leftovers, replaced deprecated Qt list-filtering APIs, and
  moved rotate-button logging to SonicDE's logging framework.

### Sonic Network Manager (`sonic-network-manager`)

- The Networks widget and Wi-Fi & Networking settings now work on FreeBSD via SonicDE's own
  network service, supporting wired networks (DHCP, static, IPv6), Wi-Fi connections, Wi-Fi
  hotspots, and per-connection traffic graphs.
- On FreeBSD, networks configured in `rc.conf` and `wpa_supplicant.conf` appear directly in the
  widget, and external changes (such as from GhostBSD's network tool) show up immediately.
- Added optional connectivity and captive-portal checking for FreeBSD administrators.

### Sonic Polkit Agent (`sonic-polkit-agent`)

- When a SonicDE settings page stops waiting for a password prompt, the authentication dialog
  now closes automatically and cancels the action instead of lingering open.

### Sonic Power Management (`sonic-power-management`)

- The dark mode toggle in the brightness widget now switches between Silver Light and Silver
  Dark by default instead of Breeze.

### Sonic Qt Theme Bridge (`sonic-qt-theme-bridge`)

- Fixed background crashes and crash dialogs when generating previews of web pages and web
  archives in the file manager.
- System tray icons no longer open their menu in a corner of the screen after being hidden and
  shown again.
- Behind the scenes: stopped writing portal colours into application settings and fixed
  deprecation warnings.

### Sonic Screen (`sonic-screen`)

- Removed the "Legacy applications (X11)" scaling option from Display Configuration, which had
  no effect in SonicDE's X11 session.
- Switching back from "Only use external screen" to an extended desktop now preserves the
  primary screen and its panel and restores the built-in display at its normal resolution.
- Global scale can now go down to 75% (taking effect immediately when supported by the graphics
  driver).
- On displays that do not report a refresh rate (such as some virtual displays), Display
  Configuration hides the refresh rate control and allows changing resolutions safely.
- Behind the scenes: removed layout log noise and retired the old separate monitor setup log.

### Sonic Screen Library (`sonic-screen-library`)

- Fixed a crash in the monitor service when the display server stops during monitor changes.
- Added support for scaling monitors below 100% by rendering larger and scaling down to fit.
- Displays that do not report a refresh rate no longer display `nan`.
- Applications now receive notifications when screens turn off and on, allowing features like
  the mobile shell's rotation sensor to pause while the screen is off and fixing
  `kscreen-doctor --dpms show`.
- Moved monitor service and `kscreen-doctor` logs to SonicDE's unified log files and removed
  `KSCREEN_LOGGING` and the separate monitor log.
- Behind the scenes: fixed compiler warnings.

### Sonic Screenies (`sonic-screenies`)

- Launching Screenies with a capture flag (such as `sonic-screenies -r`) now takes the
  screenshot immediately instead of waiting with nothing on screen.
- Pressing Esc closes Screenies again after taking a screenshot.
- Screenies now starts cleanly in sessions launched with `startx` from a text console.
- Fixed window capture when desktop compositing effects are disabled (for example while gaming).
- Behind the scenes: updated for current Qt and FFmpeg releases.

### Sonic Screenlocker (`sonic-screenlocker`)

- Presentation Mode and other screen-inhibition tools now keep working across power-management
  service restarts (such as after suspend/resume).
- Touchpad on/off keys work on the lock screen again.
- `Meta+L` locks the screen again on non-systemd distributions such as Artix and Gentoo with
  OpenRC.
- Waking from sleep no longer flashes the unlocked desktop: the system now waits until the lock
  screen is drawn before suspending.
- If the password checker behind the unlock screen exits unexpectedly (such as around suspend),
  the unlock screen restarts it automatically so password entry continues to work.
- Screen unlocking now works out of the box on FreeBSD and GhostBSD.
- Behind the scenes: eliminated startup log warnings in the unlock screen.

### Sonic Silver (`sonic-silver`)

- Added new **Silver Light - Apple Pie** and **Silver Dark - Apple Pie** global themes featuring
  a see-through top bar with global menu, system tray, and clock, a centered bottom dock,
  left-side Ark-style titlebar buttons, and translucent menus and titlebars.
- Updated Silver Light and Silver Dark Bottom Panel and Left Panel themes to show application
  menus in the titlebar with Fluent-style titlebar buttons (removing the On All Desktops button
  from the titlebar).
- Silver Light and Silver Dark Bottom Panel themes now use an icons-only taskbar with the file
  manager and web browser pinned by default.
- Switching away from Silver to another application style no longer leaves open applications'
  toolbars and menu bars fully transparent until restart.
- Added in-titlebar application menus and optional menu search to the Silver window decoration
  (configurable in System Settings, Window Decorations, Configure Titlebar).
- Moved menu transparency to the new shared Transparency page in System Settings (Colors &
  Themes), carrying over existing settings.
- Retired the plain "Silver" global theme in favor of Silver Light - Bottom Panel (migrating
  existing users automatically on login).
- Behind the scenes: Silver's window decoration now advertises translucent titlebar support so
  transparency restores cleanly when switching back to Silver.

### Sonic System Stats (`sonic-system-stats`)

- Fixed a memory leak in FreeBSD network sensors and ensured interface addresses remain visible.

### Sonic Theme SDK (`sonic-theme-sdk`)

- Behind the scenes: Theme Explorer no longer depends on the Qt 5 compatibility module.

### Sonic TV Interface (`sonic-tv-interface`)

- Fixed a bug where the TV session showed a black screen instead of its home screen.
- TV sessions now have their own independent themes (**Silver Light - TV** and **Silver Dark -
  TV**) with a new Dark Mode switch in Settings; existing Plasma Bigscreen users are migrated
  automatically on login.
- Added FreeBSD and GhostBSD build support (without the BlueZ Bluetooth settings page).

### Sonic Welcome Center (`sonic-welcome-center`)

- Cleaned up the Sonron welcome illustration so it blends seamlessly with the page.
- Behind the scenes: eliminated startup log errors when the usage-sharing settings page is not
  installed, and tidied embedded settings page code.

### Sonic Win (`sonic-win`)

- Applications querying or changing the keyboard layout now reflect the true active layout, and
  keyboard layout shortcuts no longer double-switch.
- Added the **Let each monitor use its own refresh rate** option in Compositor settings so mixed
  refresh-rate setups draw at the fastest monitor's rate instead of the slowest (working with
  XLibre's TearFree enabled by default).
- Fixed window sizing and content bounds for Java Swing and AWT applications (such as JetBrains
  IDEs).
- Switching to a window decoration without translucent titlebars (such as Breeze) now turns off
  translucent toolbars and menu bars automatically, and restores them when switching back to
  Silver.
- The Blur effect's "Blur menus" setting now applies immediately to all translucent menus,
  including Silver's.
- Added the "Application menu button style" selector (single button, always in titlebar, or on
  hover) and menu-search checkbox to Window Decorations' Configure Titlebar page.
- Fixed titlebar menu positioning in right-to-left languages and removed extra empty vertical
  space below titlebar buttons in Configure Titlebar.
- Moved titlebar transparency and per-application exceptions to the new Transparency page in
  System Settings (Colors & Themes).
- Clamped window resizing to screen bounds so GTK 4 applications no longer freeze when dragged
  larger than the screen.
- On multi-monitor setups, closing a window now returns focus to the previously used window
  across monitors (unless "Separate screen focus" is enabled).
- Dialogs requesting an explicit position outside their parent window are now placed where they
  ask.
- Moved window manager settings pages, desktop effects, and helper programs to SonicDE's unified
  logging system, removed unused systemd watchdog code, and fixed settings schema validation.

### Sonic Workspace (`sonic-workspace`)

- On non-systemd systems (such as Void Linux), the SonicDE session now launches a D-Bus session
  bus when the login manager does not provide one, keeping the system tray, Flatpak apps, and
  desktop services working.
- Fixed left-click and right-click interaction on Java application system tray icons (such as
  JDownloader) and fixed legacy system tray hover tooltips (showing the real app name instead of
  `JavaEmbeddedFrame`).
- The lock screen keyboard layout indicator now stays in sync with the active layout and
  switches layouts on click.
- Restored home-folder file and folder search in the application launcher without a background
  indexer, debouncing queries, leveraging `plocate` when fresh, and skipping hidden directories.
- Added the unified **Transparency** page under System Settings (Colors & Themes) controlling
  panels, pop-ups, tooltips, desktop widgets, menus, and titlebars with per-app exceptions and
  direct numeric input.
- Changing your login password in System Settings now updates your keyring password too when
  they matched, and cancels cleanly if the admin prompt times out.
- Restored compatibility with wallpaper tools, docks, and scripts built for KDE Plasma by
  answering to both shell names.
- Font anti-aliasing, hinting, and sub-pixel changes now apply immediately to newly launched GTK
  and Java applications without logging out.
- Upgrading SonicDE no longer writes SonicDE desktop shell shortcuts into KDE Plasma's shortcut
  settings.
- Added automatic login migrations from the retired plain "Silver", Plasma Bigscreen, and
  SonicDE Mobile Silver themes to the new Bottom Panel, TV, and Mobile Silver global themes.
- Global themes can now specify transparency defaults, Silver titlebar button icons, and
  titlebar application menu styles without overwriting user customizations.
- Moved the desktop shell, session start-up/shutdown tools, clipboard, settings pages, and
  helpers to SonicDE's unified logging system.
- Behind the scenes: prevented crashing when applying cursors without an X11 connection, updated
  theme repair for Sonic Win window switchers, and cleared build and schema warnings.

### Sonic Workspace Add-ons (`sonic-workspace-addons`)

- Added the new **Terminal** panel widget: a resizable popup running Sonic Terminal with tabs,
  split views, find, and color-scheme transparency/blur.
- Typing `exit` in the last tab of the Terminal Panel or Terminal widget now closes it cleanly
  with a fresh terminal ready for next time.
- Restricted Terminal Panel to Add Panel and enforced a single Terminal Panel or Terminal widget
  instance at a time.
- Moved keyboard light helpers and widgets to SonicDE's unified logging system and cleared build
  warnings in Color Picker and Comic Strip.

### Sonic Workspace Wallpapers (`sonic-workspace-wallpapers`)

- Updated the Sonic Eternal Dragon wallpaper artwork.

---

## Frameworks 6.33.0

### Retired: Sonic Frameworks File Search (`sonic-frameworks-file-search`)

- SonicDE's copy of Baloo has been retired. Nothing in SonicDE uses it any more: Ecco and the
  launcher search folders directly without a background indexer. Its final release was 6.31.0.1.

### Sonic Frameworks App Info (`sonic-frameworks-app-info`)

- App and file-type lookups now log through SonicDE's logging system, and rebuilding the app
  list keeps its own log file.
- Behind the scenes: fixed a build warning.

### Sonic Frameworks CMake Modules (`sonic-frameworks-cmake-modules`)

- Now strictly targets Qt 6 so SonicDE builds cleanly on systems that also have Qt 5 components
  installed (such as FreeBSD and GhostBSD).
- Source builds now pick up freshly built SonicDE interface components instead of system KDE
  copies and work cleanly on systems without KDE installed.

### Sonic Frameworks Color Scheme (`sonic-frameworks-color-scheme`)

- Behind the scenes: added support for translucent titlebars following the active window
  decoration and shared menu transparency across application styles.

### Sonic Frameworks Core Add-ons (`sonic-frameworks-core-addons`)

- Behind the scenes: developers now get immediate plugin rebuilds when only a plugin's metadata
  description file changes.

### Sonic Frameworks Data Views (`sonic-frameworks-data-views`)

- Behind the scenes: now publishes QML type information for full QML checking/compilation and
  writes logs through SonicDE's logging system.

### Sonic Frameworks DocTools (`sonic-frameworks-doctools`)

- Help manuals now use SonicDE's own manual settings even when KDE's DocTools are installed on
  the same system.
- Norwegian Bokmal manuals now display headings, notes, and page footers in Norwegian instead
  of English.
- Behind the scenes: cleared build warnings, added Ecco to shared manual entities, and added
  `docbook2markdown6` for generating SonicDE's API reference.

### Sonic Frameworks File Metadata (`sonic-frameworks-file-metadata`)

- Star ratings and saved e-mail senders are now stored under standard freedesktop.org extended
  attribute names while continuing to read legacy attributes and migrating them on edit.
- Moved file metadata logging to SonicDE's unified logging system.

### Sonic Frameworks Holidays (`sonic-frameworks-holidays`)

- Behind the scenes: fixed building with newer versions of `flex` (such as on Manjaro) and moved
  logging to SonicDE's logging system.

### Sonic Frameworks Icon Themes (`sonic-frameworks-icon-themes`)

- Missing icons in a chosen icon theme now fall back to Silver instead of showing a blank page
  placeholder (for example in the Emoji Selector sidebar).

### Sonic Frameworks Image Formats (`sonic-frameworks-image-formats`)

- Animated PNGs now play across SonicDE whether named `.apng` or `.png`.
- Behind the scenes: cleared compiler warnings and moved format plugins to SonicDE's logging
  system.

### Sonic Frameworks Init Info (`sonic-frameworks-init-info`)

- On FreeBSD and GhostBSD, SonicDE now detects ConsoleKit2 even before it is running and starts
  graphical sessions on virtual terminal 9 by default.

### Sonic Frameworks Internationalization (`sonic-frameworks-internationalization`)

- Behind the scenes: translated QML applications now write translation warnings to the SonicDE
  log.

### Sonic Frameworks IO (`sonic-frameworks-io`)

- Opening a remote file in an app without direct remote support now reliably hands the copy to
  the background helper instead of lingering for three minutes and prompting twice to upload.
- Fixed progress reporting when a new file operation starts immediately after another finishes.
- Rearranged entries in the Places panel (including drives and devices) now persist across
  restarts and synchronize across open windows.
- Removed indexer-dependent entries (Search For, Tags, Modified Today) from the Places panel and
  file dialogs even if KDE's indexer is installed, while keeping Recent Files and Recent
  Locations.
- Right-click menus now keep extra actions (such as Open Terminal Here and service menus)
  directly in the menu instead of collapsing them into an Actions submenu once more than four
  exist.
- Behind the scenes: moved the file access layer, workers, and helpers to SonicDE's logging
  system and removed a desktop portal registration warning.

### Sonic Frameworks IPC (`sonic-frameworks-ipc`)

- On FreeBSD and GhostBSD, SonicDE programs can now identify connected peer processes just as on
  Linux.
- Added on-demand single-instance activation for SonicDE background services so they start only
  when first needed instead of at session login.

### Sonic Frameworks Keyring (`sonic-frameworks-keyring`)

- The keyring can now follow login password changes made in System Settings when the passwords
  matched, and prompts once to re-sync (or keep separate) if the login password was changed
  elsewhere.
- Translated the wallet setup assistant into every language SonicDE ships, including 30
  languages that previously lacked translations.
- Sandboxed apps now receive an error when a secret cannot be delivered instead of a false
  success with an empty result.
- Moved keyring logging to SonicDE's unified logging system while keeping `kwallet-query
  --verbose` output on the terminal so secrets never reach log files.
- Behind the scenes: fixed compiler warnings including against current GPGME releases.

### Sonic Frameworks Logging (`sonic-frameworks-logging`)

- Added full FreeBSD and GhostBSD support, including supervised service output under runit, s6,
  and OpenRC.
- Recognized Linux services run under OpenRC's supervisor so messages go to the service's own
  log.

### Sonic Frameworks NetworkManager (`sonic-frameworks-networkmanager`)

- Added FreeBSD and GhostBSD build support.

### Sonic Frameworks Purpose (`sonic-frameworks-purpose`)

- Translated every Share menu entry across all supported SonicDE languages, refined Dutch
  clipboard wording, and clarified the Slovak Review Board entry.

### Sonic Frameworks Quick UI (`sonic-frameworks-quick-ui`)

- Behind the scenes: fixed log errors when opening or closing pages while toolbar menus load,
  and respected exclusive action groups inside toolbar overflow submenus.

### Sonic Frameworks Runner (`sonic-frameworks-runner`)

- Out-of-process search providers can now communicate with the launcher over Sonic IPC, start on
  demand, and debounce slower searches until you pause typing.

### Sonic Frameworks Settings Utils (`sonic-frameworks-settings-utils`)

- Settings pages embedded inside other apps (such as the Welcome Center) now load and save
  reliably for every kind of settings page.
- Moved settings pages and standalone settings launchers to SonicDE's logging system and removed
  per-open log warnings.

### Sonic Frameworks SVG (`sonic-frameworks-svg`)

- Behind the scenes: enabled desktop styles to follow desktop-wide transparency settings.

### Sonic Frameworks Syntax Highlighting (`sonic-frameworks-syntax-highlighting`)

- Fixed highlighting of Verilog and SystemVerilog numeric literals (signed, uppercase, unknown
  digits, and SystemVerilog fill values).
- Fixed syntax coloring for embedded languages (such as Markdown and HTML) when loaded from user
  syntax definitions.

### Sonic Frameworks Text Editor (`sonic-frameworks-text-editor`)

- Find All and Replace All now inform you when there are too many matches to highlight all at
  once.
- Switching between Find and Replace bars during Replace All keeps the Cancel button active and
  prevents overlapping Replace All runs from leaving unfinished edits.
- Undoing a replacement that removed lines now properly includes those lines in subsequent
  in-selection searches.
- Fixed match count display across Croatian, Farsi, Frisian, Gujarati, Hindi, Kurdish,
  Macedonian, Maithili, Malayalam, and Occitan.
- Behind the scenes: cleared build warnings, removed unused debug code, and moved to SonicDE's
  logging system.

### Sonic Frameworks Unit Conversion (`sonic-frameworks-unit-conversion`)

- Preserved translations for hertz frequency conversions across all languages and corrected
  British English plural wording.

### Sonic Frameworks WindowSystem (`sonic-frameworks-windowsystem`)

- Applications that also support Wayland (such as Tremotesf) can now build against SonicDE
  again while always running on X11.
- Behind the scenes: moved to SonicDE's logging system.

### Sonic Frameworks XML GUI (`sonic-frameworks-xml-gui`)

- Moved menu, toolbar, and shortcut logging to SonicDE's logging system and added QML checking
  support for the toolbar editor.

### Sonic Oxygen Icons (`sonic-oxygen-icons`)

- Used native 24-pixel symbolic action icons instead of scaling down 48-pixel artwork, and
  repaired the 16-pixel `find-in-project` symbolic icon so it loads reliably and follows the
  color scheme.

### Sonic Silver Icons (`sonic-silver-icons`)

- Fixed the Crashed Processes Viewer and crash reporter icons in Silver Dark so they switch to
  light strokes on dark backgrounds.

---

## System 26.12.0

### Sonic Accounts Integration (`sonic-accounts-integration`)

- Behind the scenes: fixed building online-accounts consumers against installed copies, cleared
  build warnings, and moved logging to SonicDE's logging system.

### Sonic Connect (`sonic-connect`) - New

- First SonicDE release, based on KDE Connect and tailored for SonicDE's X11 desktop to link
  phones and other devices with your desktop.

### Sonic Ecco (`sonic-ecco`)

- Named **Ecco** consistently across the application launcher, menus, settings, messages, and
  handbook in every supported language (while still launching via `dolphin` from a terminal and
  preserving existing settings).
- Updated help, handbook, About, and Report Bug links to point to SonicDE's documentation and
  Ecco's issue tracker.
- Replaced file-indexer search with direct file name and content search across any folder.
- Information panel, hover details, and metadata columns (image dimensions, duration, artist,
  rating, and more) now read files directly without a background indexer, while keeping ratings,
  tags, and comments editable.
- Pressing Tab in the embedded terminal panel completes commands and file names again instead of
  moving focus elsewhere in the window.
- Restored transparency and blur in the embedded terminal panel when enabled by the terminal
  color scheme.
- Updated the handbook for index-free search across English and all 15 translated languages, and
  moved Ecco's logs to SonicDE's unified logging system.

### Sonic Frameworks Bookmarks Edit (`sonic-frameworks-bookmarks-edit`) - New

- First SonicDE release, based on KEditBookmarks, providing SonicDE's bookmark organizer and
  editor.

### Sonic Frameworks IO Extras (`sonic-frameworks-io-extras`)

- File name search now runs much faster when `fd` is installed, and whole-system search answers
  near-instantly when a fresh `locate`/`plocate` database is available.
- Fixed network share monitoring when encountering a shared printer address.
- Fixed Proxy settings Reset and Defaults, removed thousands separators from port numbers,
  preserved manual proxy exceptions across mode switches, and fixed saving the shared proxy for
  all protocols.
- Behind the scenes: moved to SonicDE's logging system, silenced missing folder icon thumbnail
  noise, and cleared compiler warnings.

### Sonic Keyring Manager (`sonic-keyring-manager`) - New

- First SonicDE release, based on KWalletManager, for managing saved passwords, with complete
  translations for the wallet settings page.

### Sonic Partition Manager Core (`sonic-partition-manager-core`) - New

- First SonicDE release, based on KPMcore, providing the partition and filesystem management
  library behind Sonic Partition Manager.

### Sonic System Log (`sonic-system-log`)

- Behind the scenes: restored code formatting configuration and added support for developer code
  navigation tools.

### Sonic Terminal (`sonic-terminal`)

- Fixed Configure Toolbars so switching toolbars displays the chosen toolbar and dragging
  actions updates the lists immediately.
- Fixed the direction of the clear button in settings dialog text fields for right-to-left
  languages.
- Restored background blur for embedded terminals (such as Ecco's terminal panel) when enabled
  in the color scheme.
- Restored opening maximized with "Remember window size" enabled and frameless mode with
  "Remove window titlebar and frame" enabled.
- Restored dragging tabs along the tab bar to reorder them.
- Fixed tab bar alignment when opening a second tab so tabs stay aligned on the first draw
  instead of shifting upward briefly.
- Moved embedded terminal and standalone terminal logs to SonicDE's unified logging system,
  cleared compiler warnings, and updated the Hungarian translation.

### Sonic Text Editor (`sonic-text-editor`) - New

- First SonicDE release, based on Kate and KWrite, bringing both editors and their plugins into
  SonicDE System with Sonic Logging integration.

---

## Where to get it

Find installation instructions and packages for Arch Linux, Artix Linux, Gentoo Linux, Void
Linux, and FreeBSD on the [Installing SonicDE](https://sonicde.org/installing) page.

If you are building from source or packaging SonicDE for a distribution, see the
[build guide](https://sonicde.org/docs/developer/building) and our
[documentation](https://sonicde.org/docs).

Wishing everyone a smooth, rock-solid X11 desktop in 2027!

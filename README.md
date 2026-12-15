# Location Scout

<img src="icon.png" width="96" align="right">

**Find out why location isn't working on a Windows PC, and fix it.** Location Scout works for both Windows apps and websites.

Windows only tells you that location is "off" or "unavailable". Location Scout checks every layer that can block it. It lists the reasons most important first, explains each one in plain English, and offers a Fix button when there is a safe fix.

**[Download Location Scout 1.0.1 (LocationScout.exe)](https://github.com/Dialsoft/locationscout-releases/raw/main/v1.0.1/LocationScout.exe)**: a single portable file with no installer. It runs on Windows 10, Windows 11 and Windows Server 2016 or newer.

## What it checks
- **Policies.** Group Policy and Intune/MDM settings that turn location off. These usually explain why the switches in Windows Settings are grayed out.
- **The Geolocation Service.** It is often disabled by "privacy" or "debloat" tools.
- **The Windows switches.** This covers the PC-wide switch, "Let apps access your location" and "Let desktop apps access your location". Every web browser counts as a desktop app.
- **Hidden per-program blocks.** Windows Settings doesn't show these for desktop programs.
- **Browsers.** Chrome, Edge, Brave and Firefox are checked profile by profile: the location setting, sites saved as Blocked, and policy locks.
- **The website itself.** It checks whether the site uses https:// and whether its own headers switch location off.
- **What websites guess from your internet address.** This catches VPNs and business internet lines registered in another town.
- **Live tests.** It gets a real position from Windows, and runs a real website-style test in each installed browser.

## Turn On for Everyone
One button turns location on for the whole PC and every account on it, including accounts that aren't signed in and new accounts. It handles the Geolocation Service, local policies and browsers blocked in Windows, all with one administrator prompt. From the command line, use `LocationScout.exe -check -everyone`.

## No restart, no signing in as administrator
Location Scout starts with normal rights. When you change a PC-wide switch, Windows shows its usual administrator prompt, and on a standard account you type an administrator's name and password there. Nothing restarts and nobody is signed out.

## Command line for RMM tools
    LocationScout.exe -check [-live] [-fix] [-site example.com] [-out C:\Temp\location.txt]
Exit codes: 0 = working, 1 = partly blocked or working with problems, 2 = not working, 3 = the check failed.

Try it safely with `LocationScout.exe -demo`, which shows a made-up PC with several problems.

Location Scout updates itself: when a new version is out, it offers it on its Home page.

Copyright (c) 2026 Dialsoft LLC, Marc Frega, Wharton NJ.

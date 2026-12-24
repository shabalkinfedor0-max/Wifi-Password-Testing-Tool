# WiFi Password Testing Tool

A Windows PowerShell script for evaluating candidate Wi-Fi credentials against a selected wireless network. The script scans for nearby networks, generates or loads candidate passwords, attempts connections, and records progress and results.

## Important safety notice

Use this project only on a network you own or have explicit permission to assess. Testing credentials against networks without authorization may be illegal and can disrupt other users.

This script makes system and network changes while it runs. Its current implementation can disconnect the selected wireless adapter, remove saved Wi-Fi profiles, alter TCP settings, change the PowerShell process priority, and write logs and password results to disk. Review the source carefully before using it, and do not run it on a system or network where those changes are not acceptable.

## Project contents

- `Wifi Password testing tool.ps1` — the PowerShell script.

## Compatibility

The script targets Windows and relies on Windows networking commands and PowerShell modules such as `netsh wlan` and `NetAdapter`. Behavior can vary by Windows version, wireless adapter, driver, and system configuration. The source header mentions Windows 10 LTSC; other environments are not established as supported.

## Status

This repository contains a single script. No automated tests or formal release process are currently documented.

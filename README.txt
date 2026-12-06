MARINE CELESTIAL NAVIGATION - VERSION 13

Version 13 refinements based on Version 12:
- Position tab: Phone Date/Time, manual Local Time (LT), converted UTC display, side-by-side latitude/longitude inputs, and Phone Position button at the bottom. Removed location and vessel description fields.
- Azimuth tab: observation time in UTC from Position, observed body dropdown, heading input for relative bearing, Calculate button, true azimuth and altitude results.
- Compass tab: calculation results ordered Gyro Error, Compass Error, Deviation.
- Log Book tab: saves observation date/time (UTC), position, gyro heading, magnetic compass heading, variation, observed body, gyro bearing, true bearing, gyro error, compass error and deviation. Entries persist in this browser on this device using local storage.
- Preserves the 20-row celestial prediction, Sun/Moon events, offline PWA assets and Instructions tab.

Files:
index.html
manifest.webmanifest
sw.js
icon-192.png
icon-512.png
README.txt

To update GitHub Pages, upload and replace all six files in the repository root, commit to the main branch, then open the Pages website online once to refresh the service-worker cache.

For training and planning only. Not certified navigation software. Verify all calculations with approved nautical publications and vessel procedures.

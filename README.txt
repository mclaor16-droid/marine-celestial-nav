# Marine Celestial Nav PWA

An installable offline-capable web app for iPhone. It runs locally in Safari after the first hosted visit and caches its files for offline use.

## Important: first-time setup
A Progressive Web App must be opened from a secure HTTPS address for service-worker offline caching. Upload the contents of this folder to a static HTTPS host (for example GitHub Pages, Netlify, or another web host). Open the resulting HTTPS URL in Safari on iPhone, wait for it to load once, then Share → Add to Home Screen. Open the new Home Screen icon once while online so the cache is installed. It can then be used offline.

## Inputs and calculations
- Latitude/longitude in decimal degrees (south/west negative)
- Date and local ship time
- UTC offset in hours (e.g. +8, -4, +5.5)
- Sun, Moon, or 15 selected navigational stars
- Ship true heading and relative bearing
- Gyro bearing and magnetic compass bearing
- Variation (east positive, west negative)
- Custom celestial prediction table: user-selected local start time and interval, 20 rows (default 5-minute interval)

## Accuracy / operational caution
This is an educational prototype, not certified navigation software. Solar coordinates use a compact approximation; Moon uses a low-precision orbital model; star coordinates are approximate fixed J2000 values without precession/proper-motion correction. No atmospheric refraction, lunar parallax, semidiameter, dip, height-of-eye, sextant corrections or full Nautical Almanac reduction are included. Check all outputs against an approved Nautical Almanac and vessel procedures before any navigational use.

Gyro error = true azimuth minus gyro bearing; compass error = true azimuth minus magnetic compass bearing. East is positive, west negative. Deviation = compass error minus variation. Confirm sign conventions with your vessel's approved procedures.

Update v3: Latitude and longitude are entered as degrees + decimal minutes + hemisphere (N/S, E/W). Gyro, magnetic compass, true bearing, variation and ship heading inputs support up to one decimal place.

Update v4: Replaced the hourly table with a configurable 20-line celestial prediction. Default interval is 5 minutes; start time follows the Position tab local time when changed.

Update v8: Rebuilt the Gyro / Compass tab for fully manual inputs and the requested formulas:
- Gyro Error (Total Error) = True Bearing − Gyro Bearing
- Magnetic Bearing = True Bearing − Variation
- Compass Error = Gyro Bearing − Compass Bearing
- Deviation = Compass Error − Variation
East variation is positive and West variation is negative. Angular errors are displayed signed (East positive / West negative); magnetic bearing is normalized to 000.0°–359.9°.

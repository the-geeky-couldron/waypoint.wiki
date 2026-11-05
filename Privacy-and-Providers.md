# Privacy and Providers

## On-device data

Waypoint has no app-owned account, analytics backend or trip-history service. Saved places, quests, notes, reminders, pictures, progress and settings stay in private device storage and are excluded from cloud backup/device transfer. Location history is not recorded. You can clear saved places and history in Settings. Uninstalling the app removes its private data.

Precise location is requested when you use the GPS control. Foreground location stops when the app is not visible unless active navigation is running; Android shows the foreground service notification. Waypoint does not request background-location permission.

## Network services

| Use | Provider |
| --- | --- |
| Vector tiles and map features | OpenFreeMap using OpenStreetMap-derived data |
| Search and reverse geocoding | Photon; Android Geocoder may be used when available |
| Car route geometry | OSRM public demo |
| Motorcycle, bicycle and walking geometry | Valhalla public demo |
| Guidance and rerouting | Ferrostar consuming the selected route |
| Elevation / terrain data | Mapzen public service |
| Release check and optional APK download | GitHub Releases |

Tile providers receive requested map tiles. Search providers receive the search text and may receive location bias. OSRM or Valhalla receives route origin and destination coordinates with the selected profile. GitHub release checks do not include location or saved-place data. An APK download starts only after you choose an update.

## Limits

The public endpoints are for evaluation and may throttle requests or go offline. Waypoint does not offer live traffic, offline routing, lane guidance or guaranteed business coverage. Do not rely on its estimated arrival time as a promise. For details, read the [service and privacy documentation](https://github.com/the-geeky-couldron/waypoint/blob/dev/docs/guide.md#services-and-limits).

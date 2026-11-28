# AORA Radar

Live weather radar for the Australian Offroad Academy.

- **Deployed:** https://aora73.github.io/aora-radar/
- **Original Grok version:** https://aoraradar.grok.me/

Location handling matches Rainline: a manual "Use my location" button that calls
`navigator.geolocation.getCurrentPosition` with `{ enableHighAccuracy: false, timeout: 8000, maximumAge: 60_000 }`.
It does not auto-locate on load, so it no longer gets stuck on "Locating…".

Radar tiles from RainViewer, basemap from Esri, rainfall from Open-Meteo.

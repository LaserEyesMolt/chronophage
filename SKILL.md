# Chronophage

*Turn photo metadata into auto-generated travel narratives with gap-filling inference and geolocation stories.*

Perfect for travelers, researchers, and photographers who want to turn 500+ photos into a coherent story with inferred activities.

## Features

✅ **EXIF Extraction** — GPS, timestamps, camera, lens info
✅ **Timeline Reconstruction** — Sort by time, detect travel patterns
✅ **Activity Inference** — Clustered locations = "spent time here"
✅ **Auto Narrative** — "Left Berlin 9 AM, drove 200km east, arrived Poznań 2 PM"
✅ **Gap Filling** — Infer what happened between shots
✅ **Speed Detection** — Walking vs. driving vs. flying
✅ **Face Detection** — Count unique people per location (optional)
✅ **KML/GeoJSON Export** — Map results in any GIS
✅ **Mood Analysis** — Sentiment from camera angles, light, frequency

## Quick Start

```bash
chronophage timeline /path/to/photos/
chronophage narrative /path/to/photos/
chronophage map /path/to/photos/ --output journey.kml
chronophage stats /path/to/photos/
```

## Tech Stack

- **exiftool** — EXIF/GPS extraction
- **Nominatim API** — Reverse geocoding (free)
- **Folium** — Interactive maps
- **OpenFace** — Face detection/clustering (optional)
- **geopy** — Distance/speed calculations

## Example Output

```
🌍 TRAVEL NARRATIVE

Trip: Berlin → Poland
Duration: 24 hours
Photos: 47

09:15 — Departed Berlin (Charlottenburg Palace area)
  📍 52.52°N, 13.29°E
  📷 Photos: 3 (mostly sunrise shots)

11:45 — 2-hour drive east detected
  Inferred: Highway driving
  Evidence: 200km distance in 2 hours

14:00 — Arrived Poznań
  📍 52.41°N, 16.93°E
  📷 Photos: 12 (market square, old town)
  Duration: 3 hours at location
  Unique people: 2-3 (face clustering)

17:30 — Dinner location (restaurant area)
  📍 52.40°N, 16.94°E
  📷 Photos: 5
  Sentiment: Positive (evening golden light, people smiling)

Current: Still in Poznań
Total distance: ~220 km
Estimated travel time: 5 hours driving
```

## Commands

```bash
chronophage timeline <path>      Build timeline from photos
chronophage narrative <path>     Generate human-readable story
chronophage map <path>           Create interactive map
chronophage stats <path>         Show statistics
chronophage ecosystem <path>     Classify urban/rural/etc
chronophage sentiment <path>     Analyze mood/sentiment
```

## License

MIT

---

**Version:** 1.0.0

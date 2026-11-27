# pulseweb-data

Small, on-demand shards of [Overture Maps](https://overturemaps.org/) places for Great Britain and France, used by [PulseWeb](https://github.com/) to find local businesses that may not yet have a website.

**Release:** 2026-11-18.0  
**Theme:** places  

## License and attribution

- Overture Maps data is provided under the [Community Data License Agreement – Permissive, Version 2.0 (CDLA-Permissive-2.0)](https://cdla.dev/permissive-2-0/).
- Portions of Overture places may be derived from [OpenStreetMap](https://www.openstreetmap.org/copyright) and are © OpenStreetMap contributors, available under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/).
- Please keep this attribution wherever you use or redistribute these shards.

## Layout

- `index.json` — grid size, per-country counts, and the list of shard files.
- `GB/{lat}_{lon}.json.gz`, `FR/{lat}_{lon}.json.gz` — gzipped JSON arrays of places in a 0.25° cell. Only small-business categories are included. Places that already have their own website are omitted unless they also list a public email (so a merge can fill or skip a lead).

Each record uses short keys: `id`, `n` (name), `c` (category), `lon`, `lat`, `a` (address), `city`, `pc` (postcode), `ph` (phone), `w` (website), `e` (email), `s` (social), `k` (confidence).

PulseWeb fetches only the cells that cover the city being searched (via `raw.githubusercontent.com`), and caches them locally with a TTL. Nothing in this repository needs to be installed on the laptop in full.

Built for PulseWeb 1.4.39.

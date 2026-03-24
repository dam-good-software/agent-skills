---
name: dutch-public-transport-data
description: Guide for finding and working with Dutch public transport/transit data.
---

# Standards Ecosystems

Dutch public transport data is partitioned into sets of data corresponding to four standards ecosystems:

- GTFS: General Transit Feed Specification. More info: https://gtfs.org/
- Transmodel: Consisting primarily of the NeTEx and SIRI standards. More info: https://transmodel-cen.eu/
- InfoPlus: Developed internally at NS (Nederlandse Spoorwegen). More info: https://data.ndovloket.nl/docs/iff/
- BISON: Developed by various Dutch public-interest entities. More info: https://bison.dova.nu/

## Comparison

The availability of various types of data is different for each ecosystem:

| Standards Ecosystem | Current Schedule Data | Current Realtime Data | Historical Schedule Data | Historical Realtime Data | Train Data | Non-Train Data | Fares |
|---|---|---|---|---|---|---|---|
| GTFS | Yes | Yes | Yes | No | Yes | Yes | No |
| Transmodel | Yes | ? | Yes | ? | No | Yes | ? |
| InfoPlus | Yes | Yes | Yes | ? | Yes | No | ? |
| BISON | Yes | Yes | Yes | Yes| No | Yes | Yes |

On the basis of the above table, assist the user in choosing which ecosystem to obtain data for. Historical data generally goes back to 2012.

## Cross-Ecosystem Usage

As a general rule, a piece of data in a certain standards ecosystem works well with other data within the same ecosystem, but not necessarily with data in other ecosystems. There exists software that converts data from one standards ecosystem to another:

- https://github.com/MMTIS/badger (technical preview)

# GTFS

GTFS data can be obtained from two sources:

- https://gtfs.openov.nl/gtfs-rt/
- https://gtfs.ovapi.nl/nl/

The difference between the two is thus:

- openov.nl is used by Google and Apple
- openov.nl lacks data for DB (Deutsche Bahn), NMBS (Nationale Maatschappij der Belgische Spoorwegen), and European Sleeper. These were omitted by request from Google. ovapi.nl has data for those agencies.
- They have different licenses. openov.nl uses CC0 1.0 Universal. ovapi.nl uses a custom license: "You are free to use this data, but there is no service level agreement (best-effort) nor are you allowed to say you represent or impersonate any of the transit agencies listed here."
- ovapi.nl has an archive of static schedule data (in the archive directory) dating back to the beginning of the current year. openov.nl does not.

## Usage

Be sure to use the gtfs-realtime-OVapi.proto file for working with the .pb files. This .proto file will import the gtfs-realtime.proto file, which is also needed. Do not use the language bindings at https://github.com/MobilityData/gtfs-realtime-bindings because they did not use the gtfs-realtime-OVapi.proto file for generating the language bindings.

The .pb files at openov.nl appear to have a Last Modification date of 21-Jun-2018. But they are actually just symlinks that link to the same .pb files as ovapi.nl. So their actual Last Modification date should be identical to that of ovapi.nl.

When fetching data from either of the two sources, be sure to adhere to the following rules:

- Identify in the User-Agent header who the user is. This helps the provider contact the user if needed. The user can be identified by an email address.
- Implement HTTP headers such as If-Modified-Since and/or If-None-Match to check if the current files have changed. The .pb files change every minute.

Here is an overview of the available realtime files:

- alerts.pb - [Service Alerts](https://gtfs.org/documentation/realtime/feed-entities/service-alerts/)
- trainUpdates.pb - [Trip Updates](https://gtfs.org/documentation/realtime/feed-entities/trip-updates/) for trains only
- tripUpdates.pb - [Trip Updates](https://gtfs.org/documentation/realtime/feed-entities/trip-updates/) for non-trains only
- vehiclePositions.pb - [Vehicle Positions](https://gtfs.org/documentation/realtime/feed-entities/vehicle-positions/)

# Transmodel
# InfoPlus
# BISON
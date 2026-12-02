# Cities

Which cities publish the data the app needs: timetables (GTFS) and live data (GTFS-RT), where from and under what license.
What a city lacks decides which features work there: without live data its departures are scheduled times only.

| City     | In the app | Timetables (GTFS)                                  | Live data (GTFS-RT)                                                                    | License                                                         |
|----------|------------|----------------------------------------------------|----------------------------------------------------------------------------------------|-----------------------------------------------------------------|
| Łódź     | Release 1  | ZDiT Łódź, official                                | ZDiT Łódź, official: trip updates, vehicle positions, alerts                           | open data of the city, not named on the portal; credit the source |
| Lublin   | Release 2  | ZDiTM Lublin data converted by mkuran.pl           | none published; live departures only on the operator's website, without an API         | CC0 1.0                                                         |
| Warsaw   | candidate  | ZTM Warszawa data converted by mkuran.pl           | mkuran.pl: alerts and vehicle positions (from the City Hall); no trip updates          | ZTM Warszawa terms; alerts CC0 1.0; positions Warsaw open data terms |

## Sources

- Łódź: [otwarte.miasto.lodz.pl, transport](https://otwarte.miasto.lodz.pl/transport_komunikacja/)
- Lublin: [mkuran.pl/gtfs](https://mkuran.pl/gtfs/) (`lublin.zip`); live map of the operator: [sip.zdtm.lublin.eu](https://sip.zdtm.lublin.eu/)
- Warsaw: [mkuran.pl/gtfs](https://mkuran.pl/gtfs/) (`warsaw.zip`, `warsaw/alerts.pb`, `warsaw/vehicles.pb`); vehicle positions from [api.um.warszawa.pl](https://api.um.warszawa.pl)

Checked on 2026-12-01.

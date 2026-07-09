# rc-racemap-data

Öffentliche **Daten-Snapshots** für das WordPress-Plugin [RC RaceMap Club Calendar](https://github.com/CarstenSchneider/rc-racemap-club-calendar).

Diese Dateien stehen als Zwischenlösung, solange die echte RC-RaceMap-API noch nicht live ist. Struktur bewusst so gewählt, dass sie 1:1 dem späteren API-Vertrag entspricht:

```
GET /api/clubs/{myrcmOrgId}
```

liefert die (aus MyRCM + RCK zusammengeführten) Rennen **eines** Vereins plus Vereinsmeta:

```json
{
  "club":   { "myrcmOrgId": "…", "hostId": "…", "name": "…", "website": "…", "lat": …, "lng": … },
  "events": [ … ]
}
```

## Aktuell enthaltene Vereine (Test)

| MyRCM-Org-ID | Verein | Datei |
|---|---|---|
| 18244 | TSV Mariendorf 1897 RCCR | `api/clubs/18244` |
| 45925 | RC Speedracer e.V. | `api/clubs/45925` |

Datenquelle: `myrcm-rc-map` (Scraper für MyRCM + RCK). Snapshots sind eingefroren; der Live-Abgleich folgt mit der echten API.

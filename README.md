# Mali — OpenStreetMap places and cities

The named places and the cities of **Mali** (ML), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 48,467 places in 4 part(s) of this repository
- 19,110 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **40 cities**, **547 towns** and 18,523 smaller settlements, 19,110 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Ansongo | city | 15.6639 | 0.5068 |
| Bamako | city | 12.6493 | -8.0003 |
| Banamba | city | 13.5485 | -7.4465 |
| Bandiagara | city | 14.3505 | -3.6113 |
| Bankass | city | 14.0786 | -3.5187 |
| Bougouni | city | 11.4194 | -7.4834 |
| Bourem | city | 16.9575 | -0.3468 |
| Dioïla | city | 12.4864 | -6.7949 |
| Diré | city | 16.2678 | -3.3971 |
| Djenné | city | 13.9052 | -4.5549 |
| Douentza | city | 15.0069 | -2.9530 |
| Gao | city | 16.2788 | -0.0412 |
| Goundam | city | 16.4169 | -3.6636 |
| Gourma-Rharous | city | 16.8777 | -1.9253 |
| Kadiolo | city | 10.5540 | -5.7593 |
| Kangaba | city | 11.9418 | -8.4142 |
| Kati | city | 12.7389 | -8.0684 |
| Kayes | city | 14.4434 | -11.4379 |
| Kidal | city | 18.4408 | 1.4075 |
| Kita | city | 13.0408 | -9.4890 |
| Kolondièba | city | 11.0885 | -6.8931 |
| Koro | city | 14.0699 | -3.0807 |
| Koulikoro | city | 12.8646 | -7.5561 |
| Koutiala | city | 12.3870 | -5.4601 |
| Kéniéba | city | 12.8407 | -11.2322 |
| Mopti | city | 14.4877 | -4.1893 |
| Ménaka | city | 15.9167 | 2.4000 |
| Nara | city | 15.1682 | -7.2871 |
| Niafunké | city | 15.9310 | -3.9900 |
| Nioro du Sahel | city | 15.2304 | -9.5899 |
| San | city | 13.3043 | -4.8957 |
| Sikasso | city | 11.3165 | -5.6777 |
| Ségou | city | 13.4415 | -6.2682 |
| Tombouctou | city | 16.7719 | -3.0087 |
| Tominian | city | 13.2868 | -4.5902 |
| Ténenkou | city | 14.4548 | -4.9165 |
| Yanfolila | city | 11.1749 | -8.1523 |
| Youwarou | city | 15.3706 | -4.2615 |
| Yélimané | city | 15.1189 | -10.5728 |
| برج باجي مختار ⴱⵓⵔⵊ ⴱⴰⵊⵉ ⵎⵓⵅⵜⴰⵔ | city | 21.3303 | 0.9540 |
| Achibogo | town | 17.6373 | 2.5858 |
| Adiora | town | 16.0872 | -1.2639 |
| Agazragane | town | 16.0425 | 3.4320 |
| Aglal | town | 16.6177 | -2.6842 |
| Allahina | town | 15.2269 | -8.7405 |
| Andéramboukane | town | 15.4221 | 3.0225 |
| Anoumalane | town | 19.0449 | 0.6551 |
| Anuzagren | town | 15.6312 | 2.8924 |
| Aourou | town | 14.9647 | -11.5863 |
| Badinko | town | 12.9712 | -9.2194 |
| Badji Gourma | town | 15.6991 | 0.4326 |
| Badogo | town | 11.0312 | -8.2156 |
| Bafarara | town | 15.3764 | -11.4734 |
| Bafoulabé | town | 13.8089 | -10.8342 |
| Baguineda | town | 12.6167 | -7.7796 |
| Balamassala | town | 12.1867 | -8.7594 |
| Balandougou | town | 13.3565 | -9.5528 |
| Balandougou II | town | 11.9822 | -8.5121 |
| Balandougouba | town | 11.3255 | -8.4126 |
| Balandougouba | town | 11.3256 | -8.4103 |

The other 527 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.

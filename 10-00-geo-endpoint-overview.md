# Geo endpoints overzicht

De volgende geo-endpoints en hun resultaten zijn vereist voor DD API V4 Core.

| Endpoint                          | Stijl                     | Core/module | Doel                         | Input                             | Output                                                     |
|-----------------------------------|---------------------------|-------------|------------------------------|-----------------------------------|------------------------------------------------------------|
| `/v4/geo/measurementobjects`      | JSON-FG FeatureCollection | Core        | Meetobjecten zoeken          | Geo-queryparameters, zoals `bbox` | JSON-FG `FeatureCollection` van MeasurementObject features |
| `/v4/geo/measurementobjects/{id}` | JSON-FG Feature           | Core        | Specifiek meetobject ophalen | `{id}`                            | JSON-FG `Feature` van één MeasurementObject                |

Een implementatie die één of meer van deze endpoints niet aanbiedt, is niet DD API V4-conform.

Het collectie-endpoint `/v4/geo/measurementobjects` ondersteunt geo-specifieke query-parameters. Deze query-parameters zijn bedoeld voor kaart- en GIS-toepassingen en gebruiken geen OData-query-syntaxis.

De volgende query-parameters MOETEN worden ondersteund:

| Parameter     | Type    | Verplicht | Omschrijving                                                                                              |
|---------------|---------|-----------|-----------------------------------------------------------------------------------------------------------|
| `bbox`        | string  | Nee       | Bounding box als `minx,miny,maxx,maxy` in het CRS uit `Accept-Crs`. Zonder die header geldt ETRS89 voor JSON-FG en CRS84 voor GeoJSON. |
| `featureType` | string  | Nee       | Filtert op feature type uit de actieve feature type-definitie.                                            |
| `limit`       | integer | Nee       | Maximaal aantal features in de response.                                                                  |

De geo-endpoints gebruiken JSON-FG als primair uitwisselingsformaat.

## Geo-paginering

`limit` begrenst het aantal features per pagina. Als er meer resultaten zijn, **MOET** de server in de FeatureCollection een link met `rel: "next"` en de vervolg-URL in `href` opnemen in de array `links`. Op de laatste pagina **MOET** de vervolglink ontbreken. Dit geldt voor JSON-FG en GeoJSON.

De client **MOET** de aangeboden URL volgen en de oorspronkelijke waarden van `Accept-GeoFormat`, `Accept-Crs` en `DD-V4-Request-Semantics` opnieuw meesturen voor zover die headers in het eerste verzoek aanwezig waren. De server **MOET** de oorspronkelijke selectie, inclusief `bbox` en `featureType`, en de stabiele sorteervolgorde behouden, vanaf de bijbehorende paginapositie doorgaan en hetzelfde formaat, CRS en dezelfde definitie-set gebruiken.

### Geo-responsformaat

Om compatibiliteit met bestaande GeoJSON-clients, GIS-systemen en de Nederlandse API Design Rules Geo-module te vergroten, 
is de GeoJSON-compatible member `geometry` altijd verplicht.

Clients die JSON-FG niet of slechts gedeeltelijk ondersteunen, kunnen de response verwerken als een GeoJSON-achtige `Feature` 
of `FeatureCollection` door onbekende members zoals `featureType`, `place`, `coordRefSys` en `conformsTo` te negeren.

`Accept-Crs` bepaalt het CRS voor de interpretatie van `bbox` en voor de JSON-FG-geometrie in `place`. In `bbox` betekent x longitude of easting en y latitude of northing. De server levert `geometry` altijd in CRS84, met longitude vóór latitude. Als het effectieve CRS afwijkt van CRS84, geeft de server de geometrie in dat CRS terug in `place` en vermeldt het CRS in `coordRefSys` en `Content-Crs`.

### Toelichting bij pas toe of leg uit

DD API V4 gebruikt `Accept-Crs` en `Content-Crs` voor CRS-onderhandeling. DD geeft `Accept-Crs` daarnaast een rol bij de invoer: dezelfde header bepaalt hoe de server `bbox` interpreteert. Zo kan een client bijvoorbeeld een selectie in RD-meters opgeven en de geometrie in RD terugkrijgen met één CRS-keuze. OGC API – Features Part 2 gebruikt voor deze invoer een aparte parameter, `bbox-crs`. Een client die de DD Geo-endpoints aanroept, gebruikt daarvoor `Accept-Crs`. [Geonovum Geo-module](https://docs.geostandaarden.nl/api/API-Strategie-mod-geo/) · [OGC API – Features Part 2](https://docs.ogc.org/is/18-058r1/18-058r1.html)

De volgende lijst toont de minimaal ondersteunde coördinatenstelsels met hun EPSG-codes en eenheden, dus bij `Accept-Crs` en `Content-Crs`:

| Coördinatenstelsel | EPSG-code  | Eenheid |
|--------------------|------------|---------|
| ETRS89             | EPSG:4258  | Graden  |
| WGS84              | EPSG:4326  | Graden  |
| ETRS89/31N         | EPSG:25831 | Meters  |
| RD New             | EPSG:28992 | Meters  |

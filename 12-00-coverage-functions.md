# CoverageFunctions

Een implementatie die op `GET /v4/odata/observations` CoverageJSON-tijdreeksen aanbiedt in `result.coverageJSON`, **MOET** voor die reeksen CoverageFunctions ondersteunen, inclusief alle zeven aggregatiefuncties. Voor deze module heeft een tijdreeks een tijdas `t` en heeft elke andere as hoogstens één positie.

De implementatie **MOET** voor de betreffende data-aanbieding `CoverageFunctions` vermelden in het manifest en in `DD-V4-Capabilities`. Het OpenAPI-document **MOET** alle queryopties van de module beschrijven. De client kiest per verzoek of de server aggregeert. Zonder `aggregationfunction` en `aggregationduration` levert de server de afzonderlijke meetwaarden volgens de gevraagde selectie en paginering.

## Queryopties

De CoverageJSON-queryopties hebben geen `$`-prefix. De server verwerkt eerst de OData-query op de oorspronkelijke observaties, inclusief selectie, telling en paginering. Daarna past hij de CoverageJSON-opties toe op elke tijdreeks in de geselecteerde observaties. Observaties zonder CoverageJSON-resultaat blijven ongewijzigd. Een client die CoverageJSON-opties met `$select` combineert, **MOET** het CoverageJSON-resultaat selecteren.

| Optie | Waarde | Betekenis |
| ----------------------- | ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `slicebegin` | ISO 8601-datumtijd met UTC-offset | Begin van de selectie. Een meetpositie op dit tijdstip valt binnen de selectie. |
| `sliceend` | ISO 8601-datumtijd met UTC-offset | Einde van de selectie. Een waarde op dit tijdstip valt erbuiten. |
| `aggregationfunction` | `mean`, `median`, `min`, `max`, `sum`, `stddev`, `count` | Functie die per tijdvak en per numerieke meetrange wordt toegepast. |
| `aggregationduration` | Positieve ISO 8601-duur met vaste lengte | Duur van een tijdvak, bijvoorbeeld `PT5M`, `PT15M`, `PT1H` of `P1D`. Kalenderjaren en kalendermaanden zijn uitgesloten. Een dag telt als 24 uur. |
| `includecount` | Boolean, standaard `false` | Voeg per aggregaat het aantal meetwaarden toe dat meetelt. |
| `selectranges` | Door komma’s gescheiden lijst met namen van ranges | Selectie van ranges met hun bijbehorende parameters. |
| `selectaxes` | Door komma’s gescheiden lijst met asnamen | Selectie van assen. De tijdas `t` is verplicht. Een andere as mag worden weggelaten als die één positie heeft en het resterende domein geldig CoverageJSON blijft. |
| `limit` | Positief geheel getal | Maximumaantal tijdposities of aggregatietijdvakken per CoverageJSON-pagina. |
| `offset` | Niet-negatief geheel getal, standaard `0` | Aantal over te slaan tijdposities of aggregatietijdvakken na tijdselectie en eventuele aggregatie. |

De server past alleen de opgegeven tijdgrenzen toe. Als de client beide grenzen opgeeft, **MOET** `slicebegin` vóór `sliceend` liggen. De client **MOET** `aggregationfunction` en `aggregationduration` samen opgeven. Bij een ongeldige waarde, onbekende sleutel, ongeldige combinatie of een coverage waarop de opties niet kunnen worden toegepast, **MOET** de server `400 Bad Request` met het DD-foutobject teruggeven. Bij aggregatie **MOET** na toepassing van `selectranges` minstens één numerieke meetrange overblijven. De server laat kwaliteitsranges ook weg als de client ze bij aggregatie opneemt in `selectranges`.

## Tijdselectie en verwerking

1. Selecteer de oorspronkelijke meetposities op de tijdas `t` aan de hand van de opgegeven tijdgrenzen. Sorteer ze op tijd. Behoud bij gelijke tijdstippen de oorspronkelijke volgorde.
2. Groepeer de geselecteerde posities bij aggregatie in tijdvakken met de opgegeven duur. De tijdvakken sluiten het begin in en het einde uit. Bereken hun grenzen in UTC vanaf `1970-01-01T00:00:00Z`. Sla tijdvakken zonder geselecteerde posities over en gebruik het begin van elk ander tijdvak als tijdstip van het resultaat. Als de selectie midden in een tijdvak begint of eindigt, tellen alleen de geselecteerde meetwaarden mee.
3. Selecteer de gevraagde ranges en assen met `selectranges` en `selectaxes`. Verwijder de parameterbeschrijvingen van ranges die afvallen. Zorg dat het domein, de asverwijzingen en de ranges op elkaar blijven aansluiten. Als de client een van deze opties weglaat, blijven alle voor de uitvoer beschikbare ranges of assen behouden.
4. Bepaal met `offset` en `limit` welke tijdposities op de pagina komen. Gebruik diezelfde posities voor de tijdas en alle ranges op de pagina. Als er geen posities overblijven, **MOET** `result.coverageJSON` de lege CoverageJSON-collectie `{"type":"CoverageCollection","coverages":[]}` bevatten.

### Aggregatiefuncties

De server **MOET** de gevraagde functie voor elke numerieke meetrange per tijdvak uitvoeren. De functies slaan ontbrekende waarden (`null`) en waarden die volgens het gedocumenteerde kwaliteitsbeleid zijn uitgesloten over.

| Functie | Berekening | Als geen waarde meetelt | `dataType` |
| --------- | ------------------------------------------------------------------------------------------------- | ------------------------- | ---------------------------- |
| `mean` | Rekenkundig gemiddelde. Elke meetwaarde telt even zwaar, ook bij onregelmatige meetintervallen. | `null` | `float` |
| `median` | Middelste waarde na sortering. Bij een even aantal geldt het rekenkundig gemiddelde van de twee middelste waarden. | `null` | `float` |
| `min` | Kleinste meetwaarde. | `null` | Datatype van de meetrange. |
| `max` | Grootste meetwaarde. | `null` | Datatype van de meetrange. |
| `sum` | Som van de meetwaarden. | `null` | Datatype van de meetrange. |
| `stddev` | Populatiestandaardafwijking. Neem de vierkantswortel van het gemiddelde van de gekwadrateerde afwijkingen van het rekenkundig gemiddelde (deler N). Bij één meetwaarde is het resultaat `0`. | `null` | `float` |
| `count` | Aantal meetwaarden dat meetelt. | `0` | `integer` |

Voor `mean`, `median`, `min`, `max`, `sum` en `stddev` behoudt het resultaat de eenheid van de meetrange. Bij `count` geeft de parameter aan dat het om een telling gaat en vervalt de meeteenheid. De kolom ‘Als geen waarde meetelt’ geldt voor tijdvakken waarin wel tijdposities zijn geselecteerd maar geen meetwaarden meetellen.

Bij `includecount=true` **MOET** de server voor elke geselecteerde, geaggregeerde meetrange een telling toevoegen aan `parameters` en `ranges`. Gebruik de sleutel van de meetrange met het gereserveerde achtervoegsel `_count`. De telling gebruikt `dataType: "integer"` en volgt dezelfde assen, vorm en paginagrenzen als de meetrange. Ze heeft geen meeteenheid en telt precies de waarden die aan het aggregaat bijdragen. Bij `aggregationfunction=count` bevat de meetrange de telling al. Zonder aggregatie geeft `includecount=true` een `400 Bad Request`.

Bij een bekende meetfrequentie kan de afnemer het aantal vergelijken met het verwachte aantal meetwaarden. De telling maakt geen onderscheid tussen ontbrekende en op kwaliteit uitgesloten waarden. Tijdvakken zonder geselecteerde tijdposities blijven afwezig.

Bij aggregatie **MOET** de server kwaliteitsranges met het achtervoegsel `_qualityAssessment` en andere niet-numerieke ranges weglaten. De implementatie bepaalt of kwaliteitsoordelen invloed hebben op welke meetwaarden meetellen. Als de implementatie om die reden waarden uitsluit, **MOET** zij haar beleid documenteren, inclusief hoe zij omgaat met ontbrekende oordelen. Bij tijdselectie of paginering zonder aggregatie blijven de kwaliteitswaarden op dezelfde posities staan als de bijbehorende meetwaarden. Een ontbrekend oordeel blijft `null`.

De velden `phenomenonTime`, `resultTime` en `modifiedOn` behouden hun waarde uit de oorspronkelijke observatie. De CoverageJSON-tijdas geeft de tijdstippen in de geleverde selectie of pagina aan.

## Vervolgpagina's

De OData-link `@odata.nextLink` verwijst naar de volgende pagina met observaties. Die link **MOET** de CoverageJSON-queryopties van het oorspronkelijke verzoek behouden. Zijn er meer tijdposities binnen een tijdreeks, dan **MOET** de server in het CoverageJSON-object een link met `rel: "next"` en een URL in `href` opnemen. Die link staat in de array `links`, een DD-uitbreiding van CoverageJSON. Op de laatste pagina ontbreekt de vervolglink.

De CoverageJSON-vervolg-URL **MOET** dezelfde observatie selecteren en dezelfde tijdselectie, keuze van ranges en assen, en aggregatie toepassen. De server **MOET** de gebruikte paginagrootte opnemen in `limit` en `offset` verhogen met het aantal tijdposities op de huidige pagina. De response heeft de gebruikelijke vorm van een OData-collectie. De server kan bijvoorbeeld met een filter op `id` één observatie selecteren. De client volgt de link zoals aangeboden en stuurt `DD-V4-Request-Semantics` en `Accept-Crs` opnieuw mee als die in het oorspronkelijke verzoek stonden.

Deze vervolglink hoort bij een reeks met uurgemiddelden en twee tijdvakken per pagina.

```json
{
  "links": [
    {
      "rel": "next",
      "href": "/v4/odata/observations?$filter=id%20eq%20%27obs-123%27&aggregationfunction=mean&aggregationduration=PT1H&limit=2&offset=2"
    }
  ]
}
```

Hanteert de server een standaard- of maximumpaginagrootte, dan **MOET** de implementatie die in haar OpenAPI-document publiceren bij de queryparameter `limit` van `GET /v4/odata/observations`. Gebruik `schema.default` voor de standaardwaarde en `schema.maximum` voor het maximum. Een opgegeven `limit` boven het gepubliceerde maximum geeft `400 Bad Request`. Paginering met `offset` geeft dezelfde resultaten zolang de oorspronkelijke reeks gelijk blijft. Aan `modifiedOn` kan de client zien of de observatie tijdens het ophalen is gewijzigd.

## Conformiteit

Een implementatie met CoverageFunctions **MOET** voor minstens één numerieke tijdreeks aan de volgende tests voldoen.

- Een tijdpositie op `slicebegin` wordt opgenomen en een tijdpositie op `sliceend` wegvalt.
- Een aggregatie met waarden `[1, null, 3]` in één tijdvak, zonder kwaliteitsuitsluiting, respectievelijk `2`, `1`, `3`, `4` en `2` oplevert voor `mean`, `min`, `max`, `sum` en `count`.
- De mediaan van `[1, 2, 100]` gelijk is aan `2` en die van `[1, null, 4]` aan `2.5`, zonder kwaliteitsuitsluiting.
- De standaardafwijking van `[1, null, 3]` gelijk is aan `1`, die van `[1]` aan `0` en die van `[null]` aan `null`, zonder kwaliteitsuitsluiting.
- Een aggregatie geen kwaliteitsrange teruggeeft en een niet-geaggregeerde selectie de uitlijning tussen kwaliteitsrange en meetrange behoudt.
- `@odata.nextLink` de aggregatieopties behoudt en een CoverageJSON-vervolglink dezelfde observatie vervolgt zonder tijdposities over te slaan of te herhalen bij een ongewijzigde bronreeks.

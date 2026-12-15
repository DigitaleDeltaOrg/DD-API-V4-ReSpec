# **Virtuele** Datamodellen (Observation)

<aside class="advisement" title="Work-in-progress">
De specificatie is nog in ontwikkeling. Tot deze finaal is, zal de specificatie nog kunnen veranderen.
De principes staan echter vast. 

Specificaties van de onderliggende semantiek (eigenschappen die mogen worden gebruikt in de API)
kunnen los van deze (technische) specificatie veranderen. Die informatie is te vinden in de folders /definitions/<domein>/<yyyyMMdd>.
</aside>

<aside class="advisement" title="Virtueel model">
De modellen in dit hoofdstuk zijn virtueel. 
Ze beschrijven uitsluitend de structuur van de data zoals deze door de API wordt uitgewisseld. 
Een implementatie hoeft deze structuur intern niet als opslagmodel te gebruiken; de aanbieder is vrij in de keuze van database-technologie en mapt de eigen bronnen on-the-fly naar dit virtuele model.
</aside>

Dit hoofdstuk beschrijft het datamodel van DD API V4, gebaseerd op een subset van de OGC [[OM&S]] standaard.
De casing van de eigenschappen volgen in V4 de JSON-camelCase conventie.

Dit beschrijft de JSON-representatie van een observatie.

Het formaat dat DD API V4 gebruikt is een **technisch uitwisselingsformaat** in JSON encoding, met JSON Schema als normatieve specificatie. 
Dit betreft niveau 4 (fysiek/technisch datamodel) volgens het MIM-lagenmodel, wat expliciet buiten de scope van MIM valt. 
MIM is bedoeld voor conceptuele en logische informatiemodellen (niveau 1-3), niet voor REST API-berichtformaten.
Alle datum- en tijdgerelateerde eigenschappen zijn in ISO 8601 formaat, met datum, tijd en tijdzone.

Vet is verplicht.

## Observation
Observation beschrijft de omstandigheden en de resultaten van een observatie.

| Eigenschap         | Type                                                               | Omschrijving                                                                                                                                        |
|--------------------|--------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| **id**             | Edm.String                                                         | Unieke id van de observatie. Aangepast met casing t.o.v. V3                                                                                         |
| **resultTime**     | Edm.DateTimeOffset                                                         | Tijdstip waarop het resultaat in de bron beschikbaar kwam, als ISO 8601-datumtijd met UTC-offset. |
| **type**           | Edm.String                                                         | Beschrijft het type van `result`. Mogelijke waarden zijn: count, measure, truth, category, coverage.                                                |
| **phenomenonTime** | [Tm_Period](#Tm_Period_Closed)                                     | Periode waarin is gemeten/bemonsterd. Begin- en EndPosition zijn in ISO8601 met UTC-offset formaat.                                                                |
| validTime          | [Tm_Period](#Tm_Period_OpenEnd)                                    | Geldigheidsperiode (ISO 8601 met UTC-offset) van de data.                                                                                                                     |
| **foi**            | [FoI](#FoI)                                                        | Feature of Interest: altijd geolocatie van de observatie. Geeft aan _waar_ gemeten is.                                                              |
| **parameter**      | [SemanticPropertyBag("parameter")](06-00-semantic-property-bag.md) | Beschrijft de omstandigheden van de observatie: _wat_ en _waarmee_ er gemeten is.                                                                   |
| metadata           | [SemanticPropertyBag("metadata")](06-00-semantic-property-bag.md)  | Extra informatie over de observatie, ongeklassificeerd, zoals ordernummer.                                                                          |
| **result**         | [Result](#result)                                                  | Resultaat: de _uitkomst_ van de observatie.                                                                                                         |
| **modifiedOn**     | Edm.DateTimeOffset                                                  | Tijdstip van creatie of van de laatste inhoudelijke wijziging van de aangeboden observatie, als ISO 8601-datumtijd met UTC-offset. |

De server **MOET** `modifiedOn` bij creatie vastleggen en bijwerken zodra de inhoud van de aangeboden observatie verandert. Dat geldt bijvoorbeeld bij een correctie of toevoeging van een meetwaarde, een gewijzigd kwaliteitsoordeel of gewijzigde metadata. Bij een identieke herlevering **MOET** de server de bestaande waarde behouden. Clients kunnen gewijzigde observaties opvragen met `$filter=modifiedOn ge 2026-11-24T00:00:00Z` en opnieuw ontvangen observaties verwerken op basis van `id`. Bij een tijdreeks selecteert dit filter de gewijzigde observatie als geheel.

## Tm_Period_Closed

Beschrijft een periode met begin- en einddatum. Beide waarden zijn verplicht. De naamgeving is aangepast t.o.v. V4 en is meer in lijn met SensorThings API.

| Eigenschap | Type   | Omschrijving                                       |
|------------|--------|----------------------------------------------------|
| **begin**  | string | Begin van de periode in ISO8601 date-time formaat. |
| **end**    | string | Eind van de periode in ISO8601 date-time formaat.  |

## Tm_Period_OpenEnd

Beschrijft een periode met begin- en einddatum. Einddatum is niet verplicht. De naamgeving is aangepast t.o.v. V4 en is meer in lijn met SensorThings API.

| Eigenschap | Type   | Omschrijving                                       |
|------------|--------|----------------------------------------------------|
| **begin**  | string | Begin van de periode in ISO8601 date-time formaat. |
| end        | string | Eind van de periode in ISO8601 date-time formaat.  |

## FoI

FoI (Feature of Interest) is in DD API V3/V4 altijd een geolocatie.

| Eigenschap      | Type                                                                                      | Omschrijving                                                  |
|-----------------|-------------------------------------------------------------------------------------------|---------------------------------------------------------------|
| **id**          | Edm.String                                                                                | Uniek id van de meetlocatie. Aangepast met casing t.o.v. V3   |
| **code**        | Edm.String                                                                                | Code van de meetlocatie.                                      |
| **description** | Edm.String                                                                                | Beschrijving van de meetlocatie.                              |
| **geometry**    | Edm.Geometry                                                                              | GeoJSON behorende bij de meetlocatie. Hernoemd naar geometry. |
| identities      | [SemanticPropertyBag("foiIdentitiesForObservation")](06-00-semantic-property-bag.md)      | Identities van het meetobject in andere systemen.             |
| classifications | [SemanticPropertyBag("foiClassificationsForObservation")](06-00-semantic-property-bag.md) | Classificaties van het meetobject in andere systemen.         |
| networks        | Collection(Edm.String)                                                                    | Netwerken waar het meetobject bij hoort.                      |

> De FoI binnen een Observation wordt als ComplexType opgenomen; `/v4/odata/foi` is de OData-collectie voor meetobjecten.

## Parameter

Parameter volgens [[OM&S]] is een dictionary van key/value pairs.

In DD API V4 is value altijd een string, waarbij geldt dat de combinatie van key en value uniek is per observatie,
maar ook dat die combinatie **zoveel mogelijk** overeenkomt met de Aquo-termen, maar die combinatie moet ook voorkomen 
in de data in het parameter-endpoint.

De keys moeten altijd conform de specifieke semantiek (semantics.csv) zijn en beginnen met `parameter/`.


## Metadata

Metadata bevat alle extra informatie over de observatie, die niet gestandaardiseerd is, zoals ordernummer van een opdracht.

De keys moeten altijd conform de specifieke semantiek (semantics.csv) zijn en beginnen met `metadata/`.

## Result

Result is het resultaat van een observatie.

Het formaat van Result is afhankelijk van het type van de observatie.  

| Eigenschap | Type                  | Omschrijving                                                                              |
|------------|-----------------------|-------------------------------------------------------------------------------------------|
| **id**     | Edm.String            | Uniek Id van het resultaat (_mag_ gelijk zijn aan het Id van de observatie).              |
| _truth_    | Edm.String            | Wanneer het resultaat een waarheid representeert (waar/onwaar, true/false).               |
| _category_ | [Category](#category) | Wanneer het een `typering` volgens Aquo betreft.                                          |
| _count_    | Edm.Int64             | Pure 'telling', bijvoorbeeld onder een microscoop, altijd een heel getal, zonder eenheid. |
| _coverage_ | [[CoverageJSON]]      | Tijdreeksen of verwachtingen.                                                             |
| _measure_  | [Measure](#measure)   | Waarde/eenheid combinatie.                                                                |

#### Hulp bij interpretatie voor IM Metingen

IM Metingen hanteert een andere terminologie dan [[OM&S]]. Waar IM Metingen specifieke velden heeft voor typering en 
grootheid (en alfanumerieke waarde), zijn dat in [[OM&S]] verschillende soorten Result.  

##### Wanneer het een Aquo `Typering` betreft

  `parameter/category` bevat de *naam*  van de woordenlijst. De regel wordt dan dat óf `parameter/quantity` óf `parameter/category` aanwezig moet zijn. 
Gebruik type [Category](#category). De `code` (woord) wordt gelijk aan de alfanumerieke waarde die binnen die typering gebruikt kan worden.

##### Wanneer het een Aquo `Grootheid` betreft

- Wanneer het een fysieke telling betreft (dus gehele getallen), dan _mag_ het type `Count` worden gebruikt. Dit impliceert dat de eenheid volgens Aquo termen `N` (Aantal) is.
- Gebruik anders type [Measure](#measure).

## Measure

Gemeten waarde met eenheid.

| Eigenschap  | Type       | Omschrijving                                                |
|-------------|------------|-------------------------------------------------------------|
| **uom**     | Edm.String | Eenheid van de observatie. Waar mogelijk, een Aquo eenheid. |
| **value**   | Edm.Double | Waarde van de observatie.                                   |
| namespace   | Edm.String | Bron voor de definitie. Indien leeg, Aquo.                  |
| limitSymbol | Edm.String | Limietsymbool.                                              |

## Category

Onderwerp/waarde combinatie (classificatie).

| Eigenschap    | Type       | Omschrijving                      |
|---------------|------------|-----------------------------------|
| **nameSpace**      | Edm.String | Geeft aan binnen welk domein de parameter/characteristic valt. |
| **code**      | Edm.String | Domeinwaarde binnen de namespace. |

## CoverageJSON

Voor tijdreeksen wordt gebruik gemaakt van [[CoverageJSON]] formaat.
Voor DD API V4 worden aan het implementeren van correcte CoverageJSON de volgende eisen gesteld:

- Voor sensoren wordt aangeraden om een tijdreeks te hebben met de naam van een Aquo waarnemingssoort.
  Dit zorgt ervoor dat eenvoudig een selectie kan plaatsvinden.
- phenomenonTime/begin en phenomenonTime/end moeten overeenkomen met het datum-bereik van tenminste één van de tijdreeksen.
- Bij een selectie, aggregatie of pagina volgens [CoverageFunctions](#coveragefunctions) verwijst `phenomenonTime` naar de oorspronkelijke reeks. De teruggegeven tijdposities staan op de tijdas.
- Bij een tijdreeks **MOET** `resultTime` het tijdstip zijn waarop het resultaat van de reeks in zijn huidige vorm in de bron beschikbaar kwam. Bij toevoeging of correctie van een waarde geldt het tijdstip waarop de bijgewerkte reeks beschikbaar kwam. De tijdas bevat de meettijdstippen.

### Kwaliteitsoordeel per meetwaarde

Als de aanbieder een kwaliteitsoordeel per meetwaarde levert, **MOET** die dit opnemen in een afzonderlijke categorische range. Gebruik in zowel `parameters` als `ranges` de sleutel van de bijbehorende meetrange met het achtervoegsel `_qualityAssessment`.
Dit achtervoegsel is gereserveerd voor kwaliteitsranges.

De kwaliteitsrange **MOET** dezelfde `axisNames` en `shape` hebben als de meetrange. Elke positie bevat het oordeel voor de meetwaarde op dezelfde positie. `null` betekent dat voor die positie geen kwaliteitsoordeel beschikbaar is. `dataType` **MOET** `"string"` zijn.
De parameter **MOET** de gebruikte categorieën uit de Aquo-domeintabel **Kwaliteitsoordeel** declareren in `observedProperty.categories`, met de Aquo-code als categorie-ID. Elke waarde in de range die niet `null` is, **MOET** exact overeenkomen met zo’n categorie-ID. Bij deze kwaliteitsparameter **MOET** `categoryEncoding` ontbreken.
Leveranciers vertalen eigen codes naar de Aquo-codelijst voordat zij de reeks publiceren. `parameter/qualityAssessment` blijft het oordeel op het niveau van de observatie.

Dit fragment gebruikt de officiële Aquo-codes `"90"` en `"80"` als categorie-ID’s en als waarden in de kwaliteitsrange. [Aquo-domeintabel Kwaliteitsoordeel](https://www.aquo.nl/index.php/Id-1e17d9e6-4e0e-4f88-8fe5-c71f6a7931db)

```json
{
  "parameters": {
    "waterLevel": {
      "type": "Parameter",
      "observedProperty": {"label": {"nl": "Grondwaterstand"}},
      "unit": {"symbol": "m"}
    },
    "waterLevel_qualityAssessment": {
      "type": "Parameter",
      "observedProperty": {
        "label": {"nl": "Kwaliteitsoordeel"},
        "categories": [
          {"id": "90", "label": {"nl": "Afwijkende waarde na validatie goedgekeurd"}},
          {"id": "80", "label": {"nl": "Afgekeurde waarde op basis van trendbreuk"}}
        ]
      }
    }
  },
  "ranges": {
    "waterLevel": {
      "type": "NdArray", "dataType": "float",
      "axisNames": ["t"], "shape": [3], "values": [1.23, 1.18, 1.19]
    },
    "waterLevel_qualityAssessment": {
      "type": "NdArray", "dataType": "string",
      "axisNames": ["t"], "shape": [3], "values": ["90", "80", null]
    }
  }
}
```

## DD API V4 Observation UML

![Class diagram Observations](media/DD-API-V4-observations-model.svg)
<figure>
<figcaption>DD API V4 Observation Model - Illustratief diagram</figcaption>
</figure>


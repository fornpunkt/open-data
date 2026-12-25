---
name: fornpunkt
description: Hämta, söka, exportera och registrera data i FornPunkt (fornpunkt.se), en svensk tjänst för fornlämningar och andra kulturlämningar. Använd denna skill när användaren nämner FornPunkt eller vill arbeta med dess lämningar, taggar, kommentarer eller annoteringar via GeoJSON, JSON-LD, SPARQL, RSS, export- eller registrerings-API, samt vid matchning (reconciliation) i OpenRefine mot Kulturmiljöregistret (KMR), GeoNames eller Wikipedia via FornPunkt. Use for any task involving FornPunkt data or APIs, in any language.
---

# FornPunkt

FornPunkt innehåller dels lämningar som användare själva registrerat, dels sidor för lämningar i Kulturmiljöregistret (KMR). Dokumentation för människor finns på <https://fornpunkt.se/data/>.

## Välj tjänst

| Behov | Tjänst | Åtkomstnyckel |
| --- | --- | --- |
| En enskild resurs med alla detaljer | JSON-LD | Nej |
| En enskild lämning till karta eller GIS | GeoJSON | Nej |
| Lämningar inom ett mindre område | GeoJSON, `bbox` | Nej |
| Analys, filtrering och sammanställning över hela datamängden | SPARQL | Nej |
| Stora uttag eller egna data | Export-API | Ja, globala exporter kräver rollen "exportör" |
| Bevaka nya lämningar eller kommentarer | RSS | Nej |
| Registrera en ny lämning | Registrerings-API | Ja, med skrivrättigheter |
| Matcha en tabell mot KMR eller GeoNames | Reconciliation-API | Nej |
| Matcha en tabell mot Wikipedia | Reconciliation-API | Åtkomst ges via e-post |

JSON-LD är det primära och mest detaljrika formatet. Övriga format kan innehålla mindre information.

## Resurs-URIer

| Resurs | Mönster |
| --- | --- |
| Lämning registrerad i FornPunkt | `https://fornpunkt.se/lamning/{id}` |
| KMR-lämning | `https://fornpunkt.se/raa/lamning/{uuid}` |
| Kommentar | Lämningens URI följd av ett fragment, till exempel `#kommentarer-gRn6Vnd` |
| Tagg | `https://fornpunkt.se/tagg/{tagg}`, till exempel `fossil-akermark` |
| KMR-lämningstyp | `https://fornpunkt.se/raa/typer/{typ}`, till exempel `kolningsanlaggning` |
| Observationstyper | `https://fornpunkt.se/observationstyper` |

Citera alltid URLer i skalet. Många innehåller `&` eller `#`, som annars tolkas av skalet.

## Åtkomstnycklar

Export- och registrerings-API:erna kräver headern `Authorization: Token <access_token>`. Användaren hittar sina nycklar på <https://fornpunkt.se/installningar>. Nycklar med skrivrättigheter begärs via hej@fornpunkt.se.

Läs nyckeln från en miljövariabel, i exemplen `FORNPUNKT_TOKEN`, så att den inte hamnar i kod eller loggar.

## JSON-LD

Sätt `Accept`-headern på valfri resurs-URI:

```bash
curl -H "Accept: application/ld+json" "https://fornpunkt.se/lamning/ynB2enR"
```

Alternativt kan suffixet `.jsonld` läggas till på URIn, till exempel `https://fornpunkt.se/tagg/fossil-akermark.jsonld`. Suffixet fungerar inte på URIer med fragment, som kommentarer. Använd `Accept`-headern för dem.

## GeoJSON

En enskild lämning hämtas med suffixet `.geojson`:

```bash
curl "https://fornpunkt.se/lamning/KLVaVNm.geojson"
```

Lämningar inom ett område, med gränserna i WGS 84:

```bash
curl "https://fornpunkt.se/api/lamnings/bbox?south=57.54&east=18.51&north=57.69&west=18.15"
```

Mycket stora områden kan inte efterfrågas. Använd SPARQL eller export-API:et i stället.

I GeoJSON anges `observation_type` som `falt` (fältobservation), `fjarr` (fjärrobservation) eller `maskin` (maskinobservation).

## SPARQL

Endpoint: `https://sparql.fornpunkt.se/query` (SPARQL 1.1 Protocol). Ett gränssnitt med exempel och visualiseringar finns på <https://sparql.fornpunkt.se>.

- Innehåller samma information som JSON-LD-tjänsterna, men uppdateras bara en gång i veckan. Hämta resursen som JSON-LD om aktualitet är viktig.
- Frågor avbryts efter 20 sekunder. Avgränsa frågan och använd `LIMIT`.
- Klasser: `schema:CreativeWork`, `schema:Event`, `schema:Place`, `schema:GeoCoordinates`, `schema:GeoShape`, `schema:DefinedTerm`, `oa:Annotation` och `rdfs:Class`.
- Prefixen är `schema: <http://schema.org/>` (med `http`, inte `https`), `oa: <http://www.w3.org/ns/oa#>` och `rdfs: <http://www.w3.org/2000/01/rdf-schema#>`.

Egenskaperna är inte dokumenterade här. Undersök en exempelresurs innan du skriver en större fråga, i stället för att gissa:

```bash
curl -G "https://sparql.fornpunkt.se/query" \
  -H "Accept: application/sparql-results+json" \
  --data-urlencode 'query=SELECT ?p ?o WHERE { <https://fornpunkt.se/lamning/PN2ooL9> ?p ?o } LIMIT 100'
```

## Export-API

`GET https://fornpunkt.se/apis/export/{datatyp}`

| Datatyp | Innehåll | Nivå | Format |
| --- | --- | --- | --- |
| `lamnings` | Lämningar | global, användare | JSON-LD, TSV, GeoJSON |
| `comments` | Kommentarer | global, användare | JSON-LD |
| `accounts` | Konto | användare | JSON-LD |
| `tags` | Taggar | global | JSON-LD |
| `wikipedia-annotations` | Wikipedia-annoteringar | global | JSON-LD |
| `generic-annotations` | Generella annoteringar | global | JSON-LD |
| `kmr-lamning-types` | KMR-lämningstyper | global | JSON-LD |

Parametrar:

- `scope=all` ger en global export för datatyper som finns på båda nivåerna.
- `format` väljer format, till exempel `tsv`.
- `page` väljer sida. Varje sida har 1000 poster. Så länge det finns fler sidor finns länkar till dem i svarets `Link`-header, så följ den tills alla sidor är hämtade.

Otillåtna värden på `scope` och `format` ger inget fel, utan tjänsten faller tillbaka till ett annat värde. Kontrollera därför att svaret har den omfattning och det format du bad om.

```bash
curl -i -H "Authorization: Token $FORNPUNKT_TOKEN" \
  "https://fornpunkt.se/apis/export/lamnings?scope=all&format=tsv"
```

## Registrera en lämning

`POST https://fornpunkt.se/apis/create/v1/lamning`

Registreringen blir offentlig under CC0 på nyckelns konto och kan inte ändras eller raderas via API:et. Visa därför användaren exakt vad som ska skickas och få ett godkännande innan du gör anropet. Skicka inte testdata, och kontrollera om lämningen redan skapats innan du försöker igen efter ett avbrutet anrop.

Skicka en GeoJSON `FeatureCollection` med exakt en `Feature`. Geometrin ska vara `Point`, `LineString` eller `Polygon` i WGS 84, med longitud före latitud. Alla fält i `properties` är obligatoriska:

| Fält | Värde |
| --- | --- |
| `title` | Lämningens titel |
| `description` | Beskrivning av lämningen |
| `tags` | En sträng med kommaseparerade taggar, inte en lista. De görs om till gemener och skapas om de saknas. Avsluta en ensam tagg som innehåller mellanslag med ett kommatecken, `"fossil åkermark,"`, annars delas den upp |
| `observation_type` | `FO` (fältobservation), `RO` (fjärrobservation) eller `MO` (maskinobservation) |

```bash
curl -X POST "https://fornpunkt.se/apis/create/v1/lamning" \
  -H "Authorization: Token $FORNPUNKT_TOKEN" \
  -H "Content-Type: application/geo+json" \
  -d '{
    "type": "FeatureCollection",
    "features": [
      {
        "type": "Feature",
        "properties": {
          "title": "Stensättning vid åkerkant",
          "description": "Rund stensättning, cirka 5 meter i diameter.",
          "tags": "stensättning, grav",
          "observation_type": "FO"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [18.29, 57.64]
        }
      }
    ]
  }'
```

Vid statuskod `201` innehåller svaret den registrerade lämningen som en `Feature`. Ge användaren länken i `properties.uri`. Identifieraren finns i `properties.lamning_id`. I svaret är `tags` en lista och `observation_type` anges som `falt`, `fjarr` eller `maskin`, så svaret kan inte skickas tillbaka oförändrat.

| Statuskod | Betydelse |
| --- | --- |
| `400` | Ogiltig JSON, eller ett obligatoriskt fält saknas eller har ett otillåtet värde. Svaret innehåller ett felmeddelande i klartext |
| `403` | Nyckeln saknas, är ogiltig eller har inte tillräcklig behörighet |
| `405` | Annan metod än `POST` |

Det finns även ett API för att koppla annoteringar, till exempel artiklar och rapporter, till KMR-lämningar. Åtkomst ges via hej@fornpunkt.se.

## RSS

Lägg till suffixet `.rss`:

- Nya lämningar med en viss tagg: `https://fornpunkt.se/tagg/bro.rss`
- Kommentarer på en lämning: `https://fornpunkt.se/lamning/6jpqonp.rss` eller `https://fornpunkt.se/raa/lamning/{uuid}.rss`

## Reconciliation (OpenRefine)

Tjänsterna följer [Reconciliation API 0.2](https://reconciliation-api.github.io/specs/0.2/) och stödjer grundläggande matchning och förhandsvisning. Lägg till adressen som en reconciliation-tjänst i OpenRefine.

| Tjänst | Adress | Matchar |
| --- | --- | --- |
| KMR | `https://fornpunkt.se/apis/reconciliation/kmr` | Identifierare som kulturarvsdata-URIer, lämningsnummer och FMIS-nummer mot KMR:s UUIDn |
| GeoNames | `https://fornpunkt.se/apis/reconciliation/geonames` | Platser i fritext mot GeoNames |
| Wikipedia | Lämnas ut via hej@fornpunkt.se efter en beskrivning av projektet | Fritext och Wikipedia-URIer |

UUIDn från KMR-tjänsten kan användas i `https://fornpunkt.se/raa/lamning/{uuid}`.

## Övrigt

- **Skrapning:** läs den inbäddade Microdatan (Schema.org) i stället för HTML-strukturen, som kan ändras. JSON-LD är att föredra när all information behövs.
- **Sidkartor:** resurser listas i sidkartor som XML och TXT, främst avsedda för sökmotorer och aggregatorer. Åtkomsten är begränsad, kontakta hej@fornpunkt.se.
- **Datakatalog:** en maskinläsbar beskrivning av alla tjänster (DCAT, Turtle) finns på <https://fornpunkt.se/datasets>.

## SPARQL
### Wat wilde ik ophalen?
Ik wilde eigenlijk iets met wapens in het algemeen doen of met zwaarden / steekwapens / krissen. Waarom dat specifiek? Omdat er veel van is en omdat ik het indrukwekkende objecten vind. En collectiebreed leek mij erg moeilijk.

### Hoe heb ik het opgehaald?
Ik ben begonnen met de query uit de sparql-query channel van Slack. Daarin worden alle materiaalsoorten van alle wapens opgehaald.

```sql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

# tel de materiaalsoorten bij wapens
SELECT ?materialLabel (COUNT(?cho) AS ?choCount) WHERE {
  # selecteer soorten wapens
  <https://hdl.handle.net/20.500.11840/termmaster12445> skos:narrower* ?type .
  ?type skos:prefLabel ?typeLabel .

  # geef objecten van een soort wapen
  ?cho edm:object ?type .

  # geef het materiaal 
  ?cho dct:medium ?material .
  
  # geef het label van het materiaal
  ?material skos:prefLabel ?materialLabel .
}
GROUP BY ?materialLabel
ORDER BY DESC(?choCount)

```

Ik wilde niet de optelling van alle materiaalsoorten van de wapens hebben, maar ten eerste alle subcategorieën van alle wapens. Toen ben ik het trial and error proces in gegaan. Ik probeerde nog beter te begrijpen wat er nou in de query staat en wat vervolgens het resultaat is.

Toen kwam ik tot de volgende query:

```sql 
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

# tel de materiaalsoorten bij wapens
SELECT  ?type ?wapenCat (COUNT(?cho) AS ?choCount) WHERE {
  # selecteer soorten wapens
  <https://hdl.handle.net/20.500.11840/termmaster12445> skos:narrower ?type .
  ?type skos:prefLabel ?wapenCat .

  # geef objecten van een soort wapen
  ?cho edm:object ?type .

  # geef het materiaal 
  ?cho dct:medium ?material .
  ?cho dc:title ?title.
  
  # geef het label van het materiaal
  ?material skos:prefLabel ?materialLabel .
}
ORDER BY DESC(?choCount)
LIMIT 200
```

Nu sla ik de functie van het wapen op in wapenCat. Toen wilde ik graag zien of ik ook alle wapensoorten kon ophalen.
Dat is mij gelukt, maar dat is niet de uiteindelijke categorie die ik heb gebruikt. Dat zijn toch de wapenfuncties geworden omdat het met de terms van wapensoorten te gek werd. Dat kon ik voor nu niet meer overzien. De volgende query haalt alle wapensoorten op:

```sql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

# tel de materiaalsoorten bij wapens
SELECT  ?type ?subcat (COUNT(?cho) AS ?choCount) WHERE {
  # selecteer soorten wapens
  <https://hdl.handle.net/20.500.11840/termmaster12445> skos:narrower * ?type .
  ?type skos:prefLabel ?subcat .

  # geef objecten van een soort wapen
  ?cho edm:object ?type .

  # geef het materiaal 
  ?cho dct:medium ?material .
  ?cho dc:title ?title.
  
  # geef het label van het materiaal
  ?material skos:prefLabel ?materialLabel .
}
ORDER BY DESC(?choCount)
LIMIT 200
```

### Wat heb ik uiteindelijk opgehaald?
Uiteindelijk heb ik mijn query wat opgeschoond en heb ik ook geolocatie toegevoegd door middel van het voorbeeld van Ivo.
Toen ben ik tot de uiteindelijke query gekomen:

```sql

PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX gn: <http://www.geonames.org/ontology#>

# tel de materiaalsoorten bij wapens
SELECT ?title ?typeLabel ?long ?lat ?plaats (SAMPLE(?cho) as ?filtered)  (COUNT(?cho) AS ?choCount) WHERE {
  # selecteer soorten wapens
  <https://hdl.handle.net/20.500.11840/termmaster12445> skos:narrower ?type .
  ?type skos:prefLabel ?typeLabel .

  # geef objecten van een soort wapen
  ?cho dc:title ?title.
  ?cho edm:object ?type .
	
  
  ?plaats skos:exactMatch/wgs84:lat ?lat . #
  ?plaats skos:exactMatch/wgs84:long ?long .


}

LIMIT 10000`;
```

## Variabelen
Ik haal met de bovenstaande query objecten op met de volgende properties:

**title : is vanzelfsprekend de titel van het object**

**typeLabel: is de functie van het wapen, bijv. ceremonieel.**

**Lat en long: coördinaten (niet DMS format)**

**choCount : het aantal van het object (eigenlijk niet nodig)**

**plaats: deeplink naar plaats**




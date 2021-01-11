Struktur
--------

- **v441-owl.ttl** innehåller klasser, klasstaxonomi (rdfs:subClassOf) samt kodlistor med innehåll
  - Namespace-uri : http://rdf.vegdata.no/V440/v441-owl
  - Namespace-prefix : v441  
  - v441-owl.ttl importerar följande ontologier:
    - http://xmlns.com/foaf/spec/ (foaf)
    - http://purl.org/dc/terms (dcterms)
- Ontologin använder dessutom properties från vann (http://purl.org/vocab/vann) för metadata på ontologi-nivå

Principer för ontologin
-----------------------

### Generella egenskaper

#### Namn

Alla klasser och egenskaper har en unik URI. För att ge namn (på norska eller andra språk) använder vi egenskapen `rdfs:label` (t ex `rdfs:label "Skade"@no`).

#### Definitioner

För definitioner använder vi `rdfs:comment`. På samma sätt som med rdfs:label kan denna ges på flera språk genom normal språktaggning, t ex `rdfs:comment "Ved vurdering av skader inngår følgende:..."@en ;`.

#### v441-koder

För att bibehålla de koder som v441 anger för skadetyper mm så har vi definierat ett eget `owl:annotationProperty`:

```
:kode
  rdf:type owl:AnnotationProperty ;
  rdf:type owl:DatatypeProperty ;
  rdfs:comment "Code according to handbook V441"@en ;
  rdfs:comment "Kod enligt håndbok V441"@no ;
  rdfs:label "V441-kode"@no ;
  rdfs:label "v441 code"@en ;
```

Detta innebär att vi kan knyta koder till definitioner i ontologin. Ett exempel:
```
:Avflaking
  rdf:type :Skade_pa_slitelag_eller_fuktisolasjon ;
  :kode "75"^^xsd:int ;
  rdfs:label "Avflaking"@no ;
```

Dessa koder finns i ontologin överallt där en kod definierats i v441.

### Struktur i Ontologin

För att utveckla ontologin har vi använt UML (https://www.uml.org/).

#### Inspeksjon

Som start har vi beskrivit konceptet Inspeksjon på följande sätt:
![](https://github.com/buildingsmart-norway/maskinlesbar_V441/blob/master/700_bilder/Wiki/V441-Inspeksjon.png)

De typer av inspektioner som täcks in av ontologin är de som beskrivs i handbok V441, dvs:
* Enkelinspeksjon
* Hovedinspeksjon
* Spesialinspeksjon

Samtliga dessa har samlats under det gemensamma begreppet Inspeksjon_V441 vilket innebär att de kan beskriva både skador och sårbarheter.  
Till varje inspeksjon kan æven knytas beskrivelse, dokument, vem som utført inspeksjonen samt nær den utførts.

Relationen (som beskrivs med en pil i UML) mellan exempelvid Enkelinspeksjon och Inspeksjon_V441 är ett arv som i OWL beskrivs med hjälp av rdfs:subClassOf, t ex:
```
:Enkelinspeksjon
  rdf:type owl:Class ;
  rdfs:subClassOf :Inspeksjon_V441 ;
```
Formellt innebär detta att en instans av den specifika klassen (Enkelinspeksjom) också alltid, per definition, är en instans av den generellare klassen (Inspeksjon_V441).

#### Skadebeskrivelse

En skadebeskrivelse är definierad i UML på följande sätt:
![](https://github.com/buildingsmart-norway/maskinlesbar_V441/blob/master/700_bilder/Wiki/V441-Skade.png)

Det betyder att varje skadebeskrivelse kan beskrivas med:
* En primärskada
* Noll, en eller flera följdskador
* Dokument
* Bilder

Varje Skada beskrivs i sin tur av:
* Aktuelle oppmålinger och materialundersökelser (enligt vedlegg V2)
* Lokasjon (enligt separat struktur nedan)
* Skadetype (enligt kodeliste)
* Skadegrad (enligt kodeliste)
* Skadeutvikling (enligt kodeliste)
* Skadeårsak (enligt kodeliste)
* Skadekonsekvens
  * Konsekvenstype (enligt kodeliste)
  * Konsekvensgrad (enligt kodeliste)
* Beskrivelse
* Bilder
* Dokument
* Förslag till tiltak

Samtliga gröna UML-klasser (med stereotyp <<enumeration>>) är kodelister som i OWL beskrivs enligt avsnittet Kodelister nedan.

#### Lokasjon

Lokasjon beskrivs i UML på följande sätt:
![](https://github.com/buildingsmart-norway/maskinlesbar_V441/blob/master/700_bilder/Wiki/V441-Lokasjon.png)

Vi har infört en generell lokasjons-klass där syftet är att man, i separata ontologier och med Linking Rule Sets, ska kunna knyta in nya sätt att beskriva lokasjon. I ontologin har vi infört två specifika lokasjons-typer:
* En lokasjon kan beskrivas enligt V441, dvs med en kombination av att ange elementtype (enligt V440) och en lokasjonsbeskrivelse enligt V441. Lokasjonsbeskrivelsen enligt V441 är ännu inte detaljerat beskriven i ontologin och får utvecklas vidare i samband med interoperate-fasen.
* En typ av lokasjon där man kan referera direkt till ett element (en instans) i en BIM-modell

#### Sårbarhet

Som beskrivs ovan kan man till en inspeksjon även knyta sårbarheter. Sårbarheter beskrivs i UML på följande sätt:
https://github.com/buildingsmart-norway/maskinlesbar_V441/blob/master/700_bilder/Wiki/V441-s%C3%A5rbarhet.png

Varje sårbarhet beskrivs med:
* Beskrivelse
* Dokument
* Bilder
* Förslag till tiltak

Det finns dessutom olika typer av sårbarheter:
* Brann og explosjon
* Flom
* Skred
* Isgang
* Påkjørsel
* Framkommelighet
* Trafikksikkerhet
* Bæreevne

### Kodelister

Kodelister är listor av fördefinierade värden (eller koder), t ex för Skadetype. Alla kodelisteklasser har en gemensam basklass `v441:Kodeliste`och är utformade på samma sätt men med olika innehåll. Kodelisten som helhet är definierad som en klass, t ex:

```
:Skadetype
  rdf:type owl:Class ;
  :kode "-" ;
  rdfs:label "Skadetype"@no ;
  rdfs:subClassOf :Kodeliste ;
  owl:disjointUnionOf (
      :Annen_skade_eller_mangel
      :Skade_pa_tre
      :Skade_pa_betong
      :Mangel
      :Skade_pa_stein
      :Skade_i_grunnen
      :Skade_pa_slitelag_eller_fuktisolasjon
      :Materialuavhengig_skade
      :Skade_pa_stal
    ) ;
.
```

Varje kodeliste innehåller en angivelse av owl:disjointUnionOf, vilket innebär att kodelisten är en union av de klasser och koder som räknas upp i listan samt att varje klass eller kod som räknas upp i listan är skild från varje annan klass eller kod.
I fallet ovan är kodelisten Skadetype indelad i underlistor (klasser), t ex Mangel är skilt från Skade på stein.

Alla valbara värden (eller koder) är sedan definierade som instanser/medlemmar, i ontologin, av kodelisteklassen, t ex:

```
:Manglende_rengjoring
  rdf:type :Mangel ;
  :kode "81"^^xsd:int ;
  rdfs:label "Manglende rengjøring"@no ;
.
```

```
:Manglende_del
  rdf:type :Mangel ;
  :kode "82"^^xsd:int ;
  rdfs:label "Manglende del"@no ;
.
```

`Osv...`

Detta har fördelen att vi till varje fördefinierat värde (eller "kod") har möjlighet att knyta information som språkanpassade namn och definitioner eller länka mot andra system. Normalt sett bör man hänvisa till en kod i kodlistan genom sin unika URI, t ex `v441:Manglende_del` eftersom detta ger en definitiv hänvisning till korrekt definition som hittas i ontologin. Men som synes lagras även motsvarande sifferkod från v441 i ontologin.

### Egenskaper

I OWL finns det två typer av egenskaper: `owl:DatatypeProperty` och `owl:ObjectProperty`. `owl:DatatypeProperty` används när objektet i en trippel med detta property utgörs av en literal, dvs någon typ av värde (heltal, textsträng, datum etc). Allt som i UML redovisas som attribut, t ex `Beskrivelse:CharacterString` hanteras som owl:DatatypeProperty i owl.

`owl:ObjectProperty` används när objektet i en trippel med detta property utgörs av ett annat objekt (dvs en URI). Allt som i UML redovisas med associationer mellan klasser definieras i owl som owl:ObjectProperty.

Vi har använt `rdfs:domain` och `rdfs:range` för att koppla samman egenskapsklassen med objektklassen (`v440:Byggverk`). Detta görs konsekvent i ontologin. 

Restriktioner för kardinaliteter (dvs hur många objekt av en viss typ som får förekomma för samma subjekt) specificeras i domän-klassen på följande sätt:

```
v441:Inspeksjon
  rdfs:subClassOf [
      rdf:type owl:Restriction ;
      owl:minCardinality "1"^^xsd:nonNegativeInteger ;
      owl:onProperty :Inspeksjonsbeskrivelse ;
    ] ;
.
```

#### Enkla egenskaper

En enkel egenskap definieras med hjälp av owl:DatatypeProperty, t ex:

```
v440bd:Aksenummer
  rdf:type owl:DatatypeProperty ;
  rdfs:comment "Aksenummereringen skal normalt følge stigende kilometreringsretning på vegen og kan starte med 0 eller 1, men dersom oversiktstegning viser annen retning følges tegningen."@no ;
  rdfs:domain v440bd:Akse ;
  rdfs:label "Aksenummer"@no ;
  rdfs:range xsd:integer ;
.
```

Detta anger att egenskapen `v440:Aksenummer` ska ha ett heltalsvärde som objekt i en trippel eftersom `rdfs:range` hänvisar till `xsd:integer`.

Enkla egenskaper kan användas direkt från en objektklass eller direkt från en egenskapsklass på samma sätt som beskrivits ovan. Om vi för fallet ovan tittar på definitionen av `v440bd:Akse` så ser den ut så här:

```
v440bd:Akse
  rdf:type owl:Class ;
  v440:kapitel "7.9.6" ;
  rdfs:comment """Akser benyttes til å stedfeste beliggenheten av bruas hovedelementer og danner utgangspunktet for registrering av bæresystemets spennvidder. Akser må derfor angis slik at korrekte spennvidder blir registrert. Identifisering av akser skjer ved tildeling av et entydig aksenummer. Aksenummereringen skal normalt følge stigende kilometreringsretning på vegen og kan starte med 0 eller 1, men dersom oversiktstegning viser annen retning følges tegningen."""@no ;
  rdfs:label "Akse"@no ;
  rdfs:subClassOf v440bd:KompleksEgenskap ;
  rdfs:subClassOf [
      rdf:type owl:Restriction ;
      owl:cardinality "1"^^xsd:nonNegativeInteger ;
      owl:onProperty v440bd:Aksenummer ;
    ] ;
  rdfs:subClassOf [
      rdf:type owl:Restriction ;
      owl:cardinality "1"^^xsd:nonNegativeInteger ;
      owl:onProperty v440bd:Spennvidde ;
    ] ;
.
```

Eller i protege:

![image-20200310135500031](https://github.com/buildingsmart-norway/maskinlesbar_v440/blob/master/Pictures/image-20200310135500031.png)

Detta betyder alltså att en `v440bd:Akse` ska ha exakt en förekomst av `v440bd:Aksenummer` samt exakt en förekomst av `v440bd:Spennvidde`

#### Kodelister som egenskap

Att referera kodelister blir ingen skillnad mot ovan. För varje kodeliste (som är en klass, t ex `v440:Statisk_system`) så finns motsvarande owl:ObjectProperty (i detta fall `v440bd:StatiskSystem`). Eftersom det finns en mängd fördefinierade instanser av statiskt system så kan man referera någon av dessa, t ex:

```
:GrundegenskaperVanligBru_1
  rdf:type v440bd:GrundegenskaperVanligBru ;
  v440bd:StatiskSystem v440:Statisk_system_Kontinuerlig_system ;
.
```

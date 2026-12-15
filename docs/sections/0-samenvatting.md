Dit document beschrijft technische modelleerrichtlijnen voor het modelleren van de gebouwde omgeving conform linked data-standaarden. De richtlijnen zijn opgesteld door een expertwerkgroep en gevalideerd met een aantal grote partijen uit de ontwerp-, bouw- en technieksector (OBT).

Het document bevat:

* algemene richtlijnen voor het modelleren in linked data ([[[#algemene-richtlijnen]]]);
* richtlijnen voor het implementeren van een woordenboek in [[skos-reference|SKOS]] ([[[#richtlijnen-voor-woordenboek]]]);
* richtlijnen voor het implementeren van een ontologie in [[rdf-schema|RDFS]] + [[shacl|SHACL]] en het instantiëren daarvan als gegevensverzameling ([[[#richtlijnen-voor-een-ontologie-en-gegevensverzameling]]]);
* richtlijnen voor versiebeheer ([[[#richtlijnen-voor-versiebeheer]]]).

De richtlijnen zijn (vooralsnog) niet normatief; semantische definities en normatieve betekenissen liggen bij de standaarden. De richtlijnen geven sturing aan de technische modellering en implementatie van deze standaarden.

## Versiehistorie

| Versie   | Naam               | Toelichting                                                                       |
|----------|--------------------|-----------------------------------------------------------------------------------|
| 20260929 | Concept 02         | Eerste publieke conceptversie van dit document, op basis van het ReSpec-template. |
| 20261002 | Final 01           | Definitieve versie, aangepast op basis van de review van Concept 02.              |
| 20261216 | Patch correctie 01 | Onjuiste rdfs:Bag veranderd in rdfs:Container (in lijn met NEN2660-2)             |
| {.data}  |                    |                                                                                   |

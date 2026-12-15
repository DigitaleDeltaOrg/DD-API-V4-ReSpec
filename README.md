# DD API V4 ReSpec

Digitale Delta API V4 is een *READ-ONLY* RESTful API die toegang biedt tot water-gerelateerde observaties in Nederland, maar breder in te zetten is dan het waterdomein.
DD API V4 is een doorontwikkeling van DD API V3 en is ontworpen om ook _naast_ DD API V3 te kunnen bestaan.

Deze specificatie is ontworpen om ontwikkelaars te helpen bij het integreren van deze gegevens in hun toepassingen en diensten.

Het verenigt de [[OM&S]] standaard voor het modelleren en uitwisselen van observatiegegevens en een subset van [[OData]] voor het zoeken.

Zowel observaties vanuit waterstanden, stromingen, neerslag, grondwaterstanden en boeien (als tijdreeksen), als ecologische observaties vanuit visvangst, tellingen en laboratoria (als losse observaties) kunnen worden opgevraagd.
Ook verwachtingen en ensembles kunnen worden uitgewisseld.

V4 is momenteel nog work-in-progres en wordt voorlopig in delen opgeleverd.

[CoverageFunctions](12-00-coverage-functions.md) beschrijft de verplichte tijdselectie, aggregatie en paginering voor implementaties die CoverageJSON-tijdreeksen aanbieden. De optionele onderdelen Write en PubSub krijgen een eigen repository en worden na deze specificatie gepubliceerd.

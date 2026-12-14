# VÄGPILOT
En helsvensk, offline-navigator för bilar, svensk vägdata inbyggt

Kompetent navigator som har all svensk vägdata - alltså ALL svensk vägdata - inbyggt. Broar, tunnlar, vägtyp, parkeringsplatser, filer och alltihop. Ingen nedladdning, du kan stänga av mobildata helt om du vill.

Funktioner:
* GNSS. Så klart. Appen tollkar din position, placerar dig på rätt koordinat och räknar ut en rutt med hjälp av OSM-data, och allt som händer längs vägen - och grejers exakta position med Trafikverkets databas. Allt det där ligger lagrat lokalt i mobilen. Ingenting behöver någonsin hämtas.
* Allt är på svenska. Varför ska man behöva prata engelska för att använda en svensk app i Sverige?
* Vägledningsröster: Tre röster följer med: Hysteriska Berit som precis genomgått en livskris och egentligen borde vara sjukskriven, och den mellansvenske schamanen Tore som talar så långsamt att man somnar bakom ratten. Ibland är han för trött för att ge några instruktioner, då gäspar han bara. Slutligen en husar som flydde från trakterna kring Lützen, hittade en tidsmaskin och blev röstskådespelare. Han mäter allt i alnar och famnar och har inte riktigt fattat vad en "rondell" är eller varför de behövs. Kan vara en intressant upplevelse. "Om hundrade och femtijo famnar står Tullbommen. Här tages Tull af alla resande!", varnar han till exempel när man kör under trängselavgiftsbommen på väg in i Stockholm. Eller "Om hundrade famnar ären I framme. Den ort I söken ligger på wänstra handen.". Det är trevligt men ofta obegripligt eftersom ingen nu för tiden vet hur lång en famn är (1,78 meter för Stockholmsfamnen), reser du ned till Lund blir det Skånefamnen som appen räknar i istället.
* P-Skivefunktion håller parkeringstiden åt dig, och navigerar tillbaka till bilen.
* En höjdmätare håller reda på (trumvirvel) höjden! Har din mobil en lufttrycksmätare så kalibreras dess värde mot GNSS-höjden via en sinnrik algoritm (tio mätningar under en halvminut och medianvärdet av dem).
* Du kan skicka en QR-kod till en kompis (eller släkting) och denna kan skanna in den och se var du är och vart du är på väg. Samma app hos mottagaren krävs såklart.
* Katastrofläge. Vid en trafikolycka trycker du på "NÖDLÄGE" och får fram din exakta position i både SWEREF och WGS84, samt din position i klartext.
* Vägguppsvarnare. Trafikverket har i svår byråkratisk nit lagt in vartenda litet kommunalt fartgupp i sin nationella vägdatabas (om du undrat vart dina skattekronor går ...), så det utnyttjar vi såklart. Fartguppsvarnaren är igång som default, och varnar för nästa fartgupp, inklusive avståndet dit (räknat i famnar om du vill få avståndet uppläst från 1630-talet, eller så kan Berit skrika avståndet åt dig i meter).
* Tunnelvarnare. En del är rädda för tunnlar, andra älskar dem. De flesta bryr sig inte, men vi varnar ändå. Mer seriöst: Tunnlar får GNSS att sluta fungera, så det kan vara bra att veta att nu dör navigationen ett tag. Mest därför.
* Grusvägsvarnare. Om du ogillar landsbygd.
* Omkörningsförbud. Visar var du inte får köra om.
* Viltstängsel saknas. Igen: Skattefinansierad data. Klart vi ska använda den till något.
* Vägtull/Trängselavgift. Inte så mycket varning som information att nu blev du lite fattigare.
* Fartkameravarnare.

Dessutom, eftersom navigatorn kommer från skaparna av Svensk Hastighetsmätare m/26 har vi återanvänt koden därifrån. Appen visar alltså aktuell hastighet och aktuell hastighetsgräns. Såklart ingår en nattkörningsfunktion (allt blir rött), en funktion för siktlinjesindikering och möjligheten att få alla varningar som morsekod ifall du inte vill titta på skärmen hela tiden. Det där går att kombinera med antingen Hatiska Berit, Indolenta Tore eller galningen från 1632. När du sedan krockar finns det en svart-låda-funktion som skickar ett Excel-ark till dig som förklarar allt du behöver veta till ditt försäkringsbolag (FÖR ditt försäkringsbolag? ÅT? TILL? Svenska=svårt).

Appen finns bara på svenska, och SKA bara finnas på svenska. Kommer bara finnas på svenska.

Den är gratis också förstås. Helt gratis. Såklart.

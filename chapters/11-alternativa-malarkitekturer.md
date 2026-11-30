# 11. Alternativa målarkitekturer

En organisation kan behöva omfattande förändringar i sitt plattformslandskap utan att investera i nya datorhallar. En annan kan behöva etablera en egen inferensmiljö men behålla stora delar av sina befintliga data- och integrationsplattformar. Skillnaden ligger inte i hur långt organisationerna har kommit med AI, utan i vilka arbetslaster de behöver stödja och vilket ansvar de måste ta för dessa.

De fyra referensscenarierna från kapitel 2 kan nu omsättas i alternativa målarkitekturer. De beskriver olika kombinationer av tekniska förmågor och leveransansvar. De är inte färdiga referensdesigner eller fyra steg mot samma slutmål. A och B skiljer sig främst i integrationsbehov, C och D i omfattningen av den egna AI-beräkningen. En hanterad modellkörning kan ligga mellan profilerna; den bedöms utifrån den faktiska ansvarsfördelningen enligt kapitel 2. Syftet är att synliggöra vilka delar av IT-stacken som måste samverka för att ett visst alternativ ska fungera.

## A. Extern AI-konsumtion

Den enklaste arkitekturen ur ett infrastrukturperspektiv bygger på att organisationen konsumerar en färdig AI-applikation eller en extern modelltjänst för avgränsade uppgifter. En färdig applikation kan användas direkt av medarbetare, medan ett modell-API kan anropas från ett befintligt IT-stöd. Skillnaden påverkar vilka applikationsförmågor organisationen själv behöver tillhandahålla (se kapitel 2).

I detta alternativ ligger modellservering och den specialiserade beräkningsinfrastrukturen utanför organisationens eget driftansvar. Den egna arkitekturen behöver däremot möjliggöra åtkomst, informationsskydd och uppföljning av tjänsten. Om flera IT-stöd anropar externa modeller kan gemensamma anslutningar och en AI-gateway motiveras, men en gateway för API-trafik ger inte automatiskt kontroll över en separat SaaS-applikation.

En förutsättning är att informationen får behandlas av den valda tjänsten och att dess kvalitet, tillgänglighet och leveransvillkor är acceptabla. Om tjänsten har tillräckliga inbyggda kontroller kan ytterligare lokala AI-komponenter vara överflödiga. Om kontrollen däremot inte kan upprätthållas behöver tjänsten begränsas, kompletteras eller ersättas.

Detta alternativ kan ge en långtgående AI-användning utan ett direkt behov av egen modellkapacitet. En generell utbyggnad av datorhallar och acceleratorpooler är därför inte motiverad enbart av scenario A. Det viktiga är i stället att externa tjänster passar in i organisationens befintliga sätt att tillhandahålla och styra IT-stöd.

## B. Verksamhetsintegrerad AI med hybridarkitektur

När en AI-funktion ska använda organisationens egen information och vid behov anropa dess verksamhetssystem förändras målarkitekturen även om modellen fortfarande körs externt. Organisationen behöver hålla samman flera tekniska förmågor till en fungerande tjänst.

Tänk en frågetjänst som först hämtar behörighetskontrollerade dokumentutdrag ur den egna miljön och därefter skickar tillåtet underlag till en extern språkmodell. Applikationen tar emot modellens svar och presenterar det tillsammans med källreferenser. Om samma tjänst senare ska kunna utföra verksamhetsåtgärder tillkommer integrationer med berörda IT-stöd.

De kritiska beroendena ligger nu både inom och utanför organisationen. Informationshämtning, modellåtkomst och vid behov orkestrering behöver kunna kombineras utan att samma funktioner byggs separat i varje lösning. Data- och integrationsplattformarna behöver leverera användbar information och kontrollerade funktioner, medan applikationsplattformen behöver bära den egna tjänstens logik och drift. AI-specifika gemensamma förmågor enligt kapitel 8 kan införas där återanvändningen motiverar det.

En hybridarkitektur av detta slag förutsätter inte egen körning av huvudmodellen. Lokala stödmodeller, exempelvis för embeddings, kan dock behöva egen beräkningskapacitet. Gränsen mellan egen och extern behandling måste vara tydlig. Att sökindexet är lokalt betyder exempelvis inte att dokumentutdragen stannar i den egna miljön. Om extern bearbetning inte är tillåten för vissa uppgifter kan en lokal modell behövas för just dessa, medan övriga arbetslaster fortsätter använda den externa tjänsten.

Scenario B kan därför innebära större förändringar i befintliga plattformar än i den fysiska infrastrukturen. En investering i en större GPU-pool skulle inte lösa det primära problemet om det är informationsåtkomst och integrationer som begränsar tjänsten.

## C. Egen inferensmiljö

När organisationen behöver ta ansvar för själva modellkörningen tillkommer en teknisk leveranskedja. Modellen ska anskaffas med lämpliga användningsrättigheter, utvärderas, driftsättas och förvaltas. En fungerande inferenstjänst kräver en kompatibel körmiljö, tillräcklig kapacitet och en väg att distribuera och återställa modellartefakter.

Modellserveringen bör kunna erbjudas som en tjänst till de IT-stöd som behöver den. En sådan avgränsning gör det möjligt att använda en lokal eller hyrd modellmiljö utan att varje applikation behöver hantera modellvikter, inferensbibliotek och serverdimensionering. Befintliga plattformsförmågor för driftsättning, identitet, övervakning och resursstyrning kan återanvändas om de uppfyller kraven. Detta ligger i linje med CNCF:s beskrivning av interna plattformar som ett sätt att samla och tillgängliggöra gemensamma förmågor. [K034]

Kapacitetsbehovet kan variera kraftigt. En liten klassificeringsmodell kan passa i en befintlig servermiljö, medan en större språkmodell kan behöva en eller flera acceleratorer. Vid distribuerad inferens måste även kommunikationen mellan beräkningsresurserna beaktas (se kapitel 4–5). vLLM:s dokumentation beskriver exempel på modellfördelning inom och mellan noder. [K025] En egen inferensmiljö innebär alltså inte per definition ett specialiserat beräkningskluster.

Om organisationen hyr infrastrukturen kan den undvika att själv bygga ut datorhallen, men har fortfarande ett ansvar för att den avtalade kapaciteten motsvarar arbetslasten. Lokal placering kan däremot kräva anpassning av den fysiska miljön. Det avgörs av den faktiska installationen, inte enbart av behovet av egen inferens.

Egen inferens kan ge större kontroll över modellval, versioner och informationsflöden. Den ger samtidigt fler egna drift- och kompetensberoenden. Den är därför ett alternativ som behöver motiveras av krav på exempelvis rådighet, prestanda, tillgänglighet eller en arbetslast som är lämplig att tillhandahålla i egen drift.

## D. Omfattande egen AI-beräkning

När organisationen behöver storskalig inferens eller omfattande träning och finjustering blir samspelet mellan de lägre lagren i IT-stacken mer avgörande. Kapacitet, nätverk, lagringsåtkomst och resursplacering kan behöva dimensioneras som ett sammanhängande beräkningssystem snarare än som oberoende infrastrukturtjänster.

Det kan motivera en specialiserad resursmiljö med förutsägbara kapacitetsprofiler, ändamålsenlig intern kommunikation och lagring som kan försörja beräkningsarbetet. Om träning ingår behöver även datahantering, experimentmiljöer och bevarande av träningsartefakter omfattas av arkitekturen. Enbart omfattande inferens motiverar däremot inte hela träningsmiljön. Två storskaliga miljöer kan ha olika krav trots att båda använder många acceleratorer.

En sådan resursmiljö behöver inte vara en separat organisation eller ett parallellt IT-landskap. Den kan ha specialiserad teknisk resursstyrning men använda gemensamma tjänster för identitet, artefakthantering, övervakning och dataförsörjning. Datorhallens utformning blir en del av arkitekturvalet om resurserna placeras lokalt. Hyrd kapacitet kan vara ett alternativ till fysisk nyetablering, förutsatt att den uppfyller kraven på resursplacering och tillgänglighet.

Scenario D är motiverat först när verksamhetens behov av omfattande egen beräkning har etablerats. Det är inte en generell målbild för organisationer som vill öka sin AI-användning.

## Konsekvenser genom hela IT-stacken

Tabellen visar typiska behov i den egna organisationen, inte alla komponenter hos externa leverantörer. Varje kolumn är en självständig jämförelseprofil: C och D förutsätter inte att samtliga förmågor i B har etablerats. Befintliga förmågor kan räcka även när ett behov anges.

| Arkitekturområde | A. Extern konsumtion | B. Verksamhetsintegrerad | C. Egen inferens | D. Omfattande egen beräkning |
|---|---|---|---|---|
| Datorhall | Normalt befintlig kapacitet | Pröva egen tjänstebelastning | Pröva effekt och kyla vid lokal placering | Kan kräva fysisk anpassning vid lokal placering |
| Beräkning | Huvudmodell körs externt | Egna stödtjänster, eventuellt stödmodeller | CPU eller acceleratorer efter behov | Storskalig kapacitet, specialisering efter behov |
| Nätverk och lagring | Anslutning till tjänsten | Dataflöden och sökunderlag | Tillkommer modellartefakter och trafik till egen modellmiljö | Pröva samordnad höghastighetskommunikation och parallell åtkomst |
| Infrastruktur- och applikationsplattformar | Befintliga, vid behov anslutning | Körmiljö för sammansatta tjänster | Tillkommer resursstyrning för modeller | Vid behov specialiserade kapacitetsprofiler och schemaläggning |
| Dataplattform | Behovsstyrd tillgång till underlag | Behörighetsstyrd informationsförsörjning | Beror på tjänstens informationsbehov | Dataförsörjning; vid träning även träningsdata och deras livscykel |
| AI-plattform | Tjänsteåtkomst och uppföljning | Modellåtkomst, utvärdering och vid behov orkestrering | Modellservering, artefakter och utvärdering | Modellservering vid inferens; experiment- och träningsförmågor vid träning |
| Integration och IT-stöd | Åtkomst och eventuella API-anrop | Informationsåtkomst, vid behov verksamhetsfunktioner | Samma integrationsprinciper som i B när behov finns | Beror på hur resultaten konsumeras |

Säkerhet, robusthet och digital suveränitet gäller för alla alternativ. De är inte egenskaper som automatiskt ökar med mängden egen infrastruktur. De behöver bedömas utifrån hela tjänstekedjan enligt kapitel 10.

## En målarkitektur kan omfatta flera alternativ

Anta att en myndighet vill tillhandahålla en skrivassistent för material som får behandlas externt, en frågetjänst för interna styrdokument vars relevanta utdrag får behandlas externt och en dokumenttolkningstjänst för information som behöver behandlas i en egen avgränsad miljö. De tre tjänsterna kan motsvara A, B respektive C utan att myndigheten behöver etablera tre kompletta tekniska stackar.

En möjlig sammanhållande arkitektur är att återanvända identitetstjänster, befintliga plattformar och gemensamma integrationskontrakt. Skrivassistenten kan ha en egen godkänd SaaS-anslutning. Frågetjänsten kan använda gemensam dataförsörjning och en kontrollerad extern modellanslutning. Dokumenttolkningen kan använda den egna inferensmiljön och en avgränsad informationsväg. Tjänsterna behöver inte ha gemensamma data eller samma tillitszon för att kunna dra nytta av gemensamma förmågor. Där isoleringskrav hindrar delad drift kan samma kontrakt och standarder användas i separata instanser.

Om omfattande träning senare blir ett separat behov kan kapacitet för detta tillföras utan att hela den befintliga arkitekturen behöver bytas. Däremot kan nya beroenden göra det nödvändigt att komplettera gemensamma tjänster.

En viktig designprincip är att skilja mellan ett gemensamt sätt att konsumera förmågor och en gemensam teknisk implementation. Modeller och miljöer får kombineras där det är lämpligt; ett gemensamt gränssnitt ska inte innebära att information eller arbetslaster kan flyttas fritt mellan dem. Reservvägar måste också uppfylla tjänstens krav.

Målarkitekturen bör därför ange vilka förmågor som behöver erbjudas, var de får realiseras och vem som ansvarar för dem. Det skapar ett underlag för att skilja nödvändiga förändringar från sådant som bara blir aktuellt vid framtida behov. Hur dessa förändringar prioriteras och omsätts i investeringar behandlas i nästa kapitel.

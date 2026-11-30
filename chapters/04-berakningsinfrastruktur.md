# 4. Beräkningsinfrastruktur

En organisation som ska etablera egen modellkörning behöver inte börja med frågan om hur många GPU:er den ska köpa. Den behöver börja med frågan om vilken beräkningskapacitet som krävs för att utföra arbetet med acceptabel kvalitet, svarstid och tillgänglighet. Svaret kan vara allt från befintliga servrar till specialiserade beräkningssystem. Det som skiljer dimensioneringen från många traditionella servermiljöer är framför allt att processortyp, minnesarkitektur och programvara behöver betraktas som en helhet.

## Från generell till heterogen beräkningskapacitet

En traditionell server med en eller flera centralprocessorer (CPU:er) är utformad för att hantera många olika slags arbetsuppgifter. CPU:n lämpar sig bland annat för programlogik, operativsystem, kommunikation och uppgifter där exekveringen varierar beroende på resultatet av tidigare instruktioner. Moderna CPU:er har också funktioner för parallella numeriska beräkningar. Mindre modeller och arbetslaster med begränsade prestandakrav kan därför i vissa fall köras utan separat accelerator.

En grafikprocessor (GPU) är i högre grad utformad för att bearbeta många dataelement parallellt. Det passar de omfattande matrisoperationer som förekommer i många neurala nätverk. En accelerator kan därför utföra vissa delar av modellberäkningen snabbare än en CPU, men vinsten beror också på dataöverföringar och programvarustöd. Det finns också mer specialiserade acceleratorer, exempelvis Googles TPU:er, som är utformade för maskininlärningsberäkningar. [K019] [K020] Även klientdatorer kan ha en särskild neural processorenhet (NPU) för lokal AI-körning. [K024] Det kan avlasta centrala resurser för vissa uppgifter, men förutsätter stöd för den aktuella modellen och klientmiljön.

AI-infrastruktur innebär alltså inte att CPU:n ersätts. En acceleratorbaserad server behöver fortfarande resurser för bland annat operativsystem, dataförberedelse och kommunikation. En tjänst som bearbetar dokument kan exempelvis behöva CPU-kapacitet för att läsa dokumentformat och förbereda text, medan själva modellberäkningen sker på en accelerator. Om förberedelsen inte levererar data tillräckligt snabbt kan acceleratorn stå oanvänd trots att det finns en kö av dokument.

I ett heterogent beräkningslandskap finns flera resurstyper med olika egenskaper. För arkitekten innebär det att en generell serverstandard kan behöva kompletteras med ett begränsat antal kapacitetsprofiler för olika arbetslaster. Det motiverar inte automatiskt en separat serverpark: först behöver man fastställa vilka arbetslaster som inte kan hanteras tillräckligt effektivt med befintlig kapacitet.

## Minnet kan vara den avgörande begränsningen

Vid modellkörning behöver modellens parametrar och de data som används under beräkningen finnas tillgängliga. I en server med diskreta acceleratorer finns normalt både systemminne, som CPU:n använder, och lokalt acceleratorminne. Vissa acceleratorer har HBM (high bandwidth memory), en minnesteknik som ger hög bandbredd. [K020] Andra system kan använda en mer gemensam minnesarkitektur. Minnets placering och åtkomstväg påverkar hur snabbt beräkningsenheterna kan få tillgång till data. Överföringar mellan värdsystem och accelerator kan bli en flaskhals. [K019]

Minneskapacitet och minnesbandbredd löser olika problem. Kapaciteten avgör vad som kan hållas i minnet samtidigt. Bandbredden anger hur mycket data som kan överföras per tidsenhet. En större minnesmängd innebär inte i sig snabbare åtkomst, och en snabb accelerator hjälper begränsat om den väntar på data.

Som ett förenklat räkneexempel kan vi tänka oss en modell med åtta miljarder parametrar. Om varje parameter representeras med 16 bitar kräver själva parametervärdena 16 GB, räknat i decimala enheter. Vid 8 bitar blir motsvarande mängd 8 GB och vid 4 bitar 4 GB. Beräkningen förutsätter tätt packade värden med samma bitbredd. Den totala minnesåtgången kan även omfatta kvantiseringsmetadata, arbetsbuffertar och den KV-cache som introducerades i kapitel 1. [K003] En accelerator med 16 GB minne är därför inte automatiskt tillräcklig för modellen i 16-bitarsformat.

Kvantisering innebär här att modellvärden avbildas till en representation med färre möjliga värden, ofta med lägre bitbredd. Tekniken kan minska minnesbehov och mängden data som behöver flyttas, men kan också påverka modellresultatet. Lägre precision innebär inte alltid snabbare körning; hårdvara, programbibliotek och sättet att utföra beräkningarna påverkar utfallet. [K021] En modell som kvantiserats behöver därför utvärderas på de uppgifter den ska användas till. I en reglerad verksamhet kan en liten försämring av förmågan att tolka ett visst dokument vara mer betydelsefull än en stor minnesbesparing.

Under träning tillkommer i många fall minne för bland annat gradienter och optimeringstillstånd. Minnesprofilen för en träningsarbetslast kan därmed skilja sig kraftigt från inferens med samma modell. Hur stor skillnaden är beror på träningsmetod och implementation. [K022] Det är ytterligare ett skäl att inte använda ett gemensamt dimensioneringsmått för alla AI-arbetslaster.

## Större servrar eller fler servrar?

Det finns två principiellt olika skäl att använda flera acceleratorer. Det ena är att fler oberoende uppgifter ska kunna utföras samtidigt. Det andra är att en enskild uppgift eller modell kräver resurser som inte ryms eller inte kan levereras tillräckligt snabbt av en enda accelerator.

I det första fallet kan det ofta vara lämpligt att köra flera självständiga modellinstanser och fördela anropen mellan dem. I det andra fallet kan modellen eller beräkningen behöva delas över flera acceleratorer. PyTorch beskriver exempelvis olika former av parallellism och delning av modelltillstånd vid distribuerad träning. [K023] Även vid inferens kan en modell delas mellan acceleratorer, exempelvis genom att fördela beräkningar inom lager eller fördela hela lager. Programvaran måste då samordna de delar som behöver kommunicera. [K025]

Anta att en modell behöver 40 GB tillgängligt acceleratorminne. Två acceleratorer med vardera 24 GB ger sammanlagt 48 GB, men minnet fungerar inte nödvändigtvis som ett enda sammanhängande minne. Om modellen ska köras helt i acceleratorminnet måste den kunna delas så att respektive del, inklusive temporära data och eventuella replikerade strukturer, ryms. Kommunikationen mellan acceleratorerna måste dessutom fungera tillräckligt snabbt. I vissa fall kan en enda accelerator med större minne vara en enklare lösning än flera mindre, trots att den sammanlagda nominella kapaciteten är jämförbar.

Detta skiljer sig från en miljö där fler fristående servrar kan tillföras och tilldelas oberoende arbetsuppgifter. För en samordnad beräkningsarbetslast spelar även den fysiska placeringen av resurserna roll. Kapitel 5 behandlar de särskilda krav som då kan uppstå på kommunikation och lagring.

## Dimensionering efter levererad tjänst

När arbetslast och modell har identifierats enligt kapitel 2 bör alternativen jämföras på en representativ belastning. Det räcker inte att jämföra antal processorkärnor, mängd acceleratorminne eller teoretisk beräkningsprestanda. En angiven topprestanda gäller en viss typ av beräkning och numerisk precision; den beskriver inte hur snabbt en verklig AI-tjänst fungerar. Vid generativ inferens bör även de tokenbaserade mått som beskrevs i kapitel 1 användas där de är relevanta.

För en konkret anskaffning är följande mätningar särskilt användbara:

| Mätområde | Vad behöver mätas? |
|---|---|
| Tjänstekvalitet | Modellens resultat på representativa verksamhetsuppgifter. |
| Svarstid | Exempelvis en hög percentil av svarstiden vid realistisk samtidighet, inte bara medelvärdet. |
| Genomströmning | Antal godtagbara uppgifter som slutförs per tidsenhet under givna tjänstekrav. |
| Resursbegränsningar | CPU-belastning, acceleratorminne, minnesbandbredd och väntetider där de går att mäta. |
| Energieffektivitet | Hela beräkningssystemets energianvändning i relation till utfört arbete. |

MLPerf är ett exempel på standardiserad prestandajämförelse där modell, kvalitetskrav och belastningsscenario definieras. När MLPerf redovisar effekt eller energi baseras måtten på mätning av hela det testade beräkningssystemet vid dess elanslutning under det aktuella testet, inte bara acceleratorn eller hela datorhallen. [K004] Sådana resultat kan hjälpa till att välja vilka system som ska utvärderas, men ersätter inte mätningar med organisationens egna modeller och belastningsprofiler.

Anta exempelvis att en modellinstans på en viss server klarar 12 uppgifter per minut med acceptabel kvalitet och svarstid under en representativ belastning. Om tjänstens dimensionerande efterfrågan är 30 uppgifter per minut behövs i idealfallet minst tre sådana oberoende instanser. Om tjänsten också ska klara bortfall av en instans, behövs minst fyra, förutsatt att de återstående tre fortfarande kan leverera samma kapacitet. Detta är en förenklad beräkning: gemensamma flaskhalsar, variationer i arbetsmängd och köbildning kan ändra resultatet. Om flera instanser delar server eller annan kritisk resurs kan ett fel slå ut flera samtidigt. Dimensioneringen måste därför provas under belastningstoppar och mot de feldomäner tjänsten ska tåla.

## Nyttjandegrad och hårdvarans livscykel

Acceleratorer är inte alltid utbytbara. Skillnader i drivrutiner, beräkningsbibliotek, stödda modellformat och numeriska representationer kan begränsa vilka arbetslaster som kan flyttas mellan systemen. En organisation behöver därför bedöma det samlade hårdvaru- och programvarustödet, inte enbart den fysiska utrustningen.

Om olika utvecklingsteam anskaffar egna acceleratorservrar kan kapaciteten bli svår att använda effektivt. En gemensam kapacitetsbas kan jämna ut efterfrågan när arbetslasterna är kompatibla och får dela miljö. Däremot kan dedikerad kapacitet behövas vid särskilda krav på isolering, förutsägbar svarstid eller garanterad tillgång. Hur kapaciteten tilldelas och delas behandlas i kapitel 6.

Livscykeln bör planeras så att modeller och körmiljöer kan uppdateras utan att varje ändring automatiskt kräver ny hårdvara. Det kan exempelvis innebära att organisationen provar alternativa modellstorlekar, definierar kompatibilitetskrav för beräkningsbibliotek och väljer utbyggbara serverprofiler. Befintlig utrustning som inte längre räcker för den mest krävande modellen kan fortfarande vara användbar för mindre modeller eller andra uppgifter. Samtidigt kan för många generationer och varianter av acceleratorer öka underhållsbehovet. En avvägning behöver göras mellan återanvändning och en hanterbar teknisk variation.

## Vilka förändringar är motiverade?

För scenario A, extern AI-konsumtion, tillhandahålls själva modellberäkningen normalt av leverantören. Scenario B kan kräva lokal kapacitet för exempelvis dokumentbearbetning och embeddings, även om den huvudsakliga inferensen är extern. Pröva om befintlig CPU-kapacitet klarar dessa stöduppgifter innan ny accelererad kapacitet beställs.

För scenario C, egen inferens, är en begränsad och mätbar beräkningsmiljö ofta en rimlig start när behoven ännu är osäkra. Valet mellan CPU, enskilda acceleratorer och större servrar bör bero på modellens faktiska resursprofil och tjänstekraven. I scenario D kan specialiserade system med flera samverkande acceleratorer vara motiverade, men en större installation behöver även samordnas med nätverk, lagring och den fysiska kapacitet som beskrevs i kapitel 3.

Det strategiska vägvalet handlar inte om att standardisera hela IT-landskapet på en ny processortyp. Det handlar om att kunna tillhandahålla rätt kombination av beräkning, minne och programvarustöd där den tillför mätbar nytta, och att undvika att binda investeringar till arbetslaster vars omfattning ännu inte är känd.

# 5. Nätverk och lagring

En snabb accelerator kan vara en dålig investering om den tillbringar en betydande del av tiden med att vänta på data eller på andra beräkningsenheter. Nätverk och lagring behöver därför dimensioneras tillsammans med beräkningsinfrastrukturen. Men den slutsatsen innebär inte att all AI-användning kräver snabbare nätverk eller nya lagringssystem. Skillnaden ligger i vilka data som flyttas, hur ofta de flyttas och hur beroende arbetslasten är av att överföringarna blir färdiga i tid.

## Tre olika trafikslag

För att förstå nätverksbehovet är det användbart att skilja mellan tre typer av trafik. De kan förekomma samtidigt men har olika egenskaper.

| Trafikslag | Exempel | Dimensionerande egenskap |
|---|---|---|
| Tjänstetrafik | Anrop till modeller, svar, dokument och verktygsanrop. | Svarstid, samtidighet, tillgänglighet och datavolym. |
| Dataförsörjning | Läsning av träningsdata, modellfiler, index och skrivning av beräkningsresultat. | Genomströmning, åtkomstmönster och belastningstoppar. |
| Beräkningskommunikation | Utbyte av delresultat mellan acceleratorer och beräkningsnoder. | Bandbredd, latens, variation i latens och samordning mellan noder. |

Vid användning av en extern språkmodelltjänst är det främst tjänstetrafiken som passerar organisationens nätverk. Ett textbaserat anrop kan ha begränsad datavolym samtidigt som tjänsten är känslig för långa svarstider. Om en AI-funktion bearbetar stora mängder bilder, ljud eller dokument kan överföringsvolymen däremot bli betydande. Det är alltså inte modellens storlek hos leverantören som direkt avgör organisationens nätverksbehov.

En verksamhetsintegrerad AI-lösning kan dessutom hämta information från flera IT-stöd för att genomföra en enda uppgift. Då blir hela kedjans svarstid viktig: ett snabbare modell-API kompenserar inte nödvändigtvis för långsam informationshämtning. Innan nätverkskapaciteten utökas behöver man avgöra om väntetiden orsakas av överföringen, en långsam datakälla, modellkörningen eller av att flera anrop utförs efter varandra.

## När nätverket blir en del av beräkningssystemet

Skillnaden mellan självständiga modellinstanser och samordnad beräkning från kapitel 4 är avgörande även för nätverket. Självständiga modellinstanser behöver normalt inte utbyta modellens mellanresultat för varje anrop. När en gemensam beräkning fördelas mellan servrar kan däremot kommunikationen mellan dem ligga på beräkningens kritiska väg.

Vid synkron dataparallell träning kan olika deltagare bearbeta var sin del av träningsdata och sedan behöva kombinera gradienter. En vanlig kollektiv kommunikationsoperation är AllReduce, där deltagarnas värden kombineras och resultatet blir tillgängligt för alla deltagare. [K026] Om sådana utbyten återkommer ofta och inte helt kan överlappas med beräkning blir kommunikationstiden en begränsning för hur snabbt träningen kan gå vidare. Liknande beroenden kan uppstå vid distribuerad inferens, exempelvis när tensorparallellisering används för att dela modellberäkningar mellan noder. [K025]

Det räcker då inte att varje server har ett snabbt nätverkskort. Nätet behöver kunna bära många samtidiga överföringar mellan noder utan att delade länkar blir flaskhalsar. Topologi, kapacitet mellan switchar och variation i överföringstid får betydelse. En länk som ensam klarar en viss hastighet säger inte hur mycket hela klustret kan överföra samtidigt. Vid synkroniserade arbetsmoment kan en fördröjd deltagare dessutom försena de övriga.

Specialiserade klusternät kan använda InfiniBand eller högpresterande Ethernet. RDMA (Remote Direct Memory Access) är en teknik för dataöverföring mellan minnesområden på olika servrar med begränsad CPU-medverkan i själva dataöverföringen. RoCE är en metod för att använda RDMA över Ethernet. [K027] Teknikerna kan minska kommunikationskostnaden, men förutsätter kompatibel utrustning och programvara. Val av exempelvis RoCE behöver också omfatta hantering av trafikträngsel, paketförluster och övervakning av överföringarna. [K031] Det är inte tillräckligt att enbart köpa snabbare nätverkskort.

Ett särskilt beräkningsnät kan vara motiverat när samordnade arbetslaster behöver förutsägbar kommunikation och inte bör konkurrera med annan trafik. Det kan vara ett eget fysiskt nät eller en lämpligt dimensionerad och isolerad del av en gemensam nätmiljö. Avgörande är om kraven uppfylls även under samtidig belastning. Att etablera ett sådant nät för enstaka modellinstanser som klarar sig på befintligt Ethernet är däremot svårt att motivera.

## Lagring: åtkomstmönstret är viktigare än etiketten AI

AI-lagring omfattar flera olika typer av innehåll: ursprungliga data, bearbetade datamängder, modellartefakter, temporära filer och mellanresultat. De behöver inte ha samma lagringsteknik eller prestandanivå. En stor modellfil som läses vid uppstart ställer exempelvis andra krav än en datamängd som läses kontinuerligt från många beräkningsnoder.

Tre prestandaegenskaper behöver bedömas tillsammans: genomströmning i byte per sekund, antal in- och utmatningsoperationer per sekund (IOPS) samt fördröjning per operation. De påverkas bland annat av operationernas storlek och antalet samtidiga förfrågningar. [K032] Många små filer kan medföra mycket arbete för att öppna och hitta filer även om den sammanlagda datavolymen är måttlig. Stora sammanhängande läsningar kan i stället främst begränsas av tillgänglig genomströmning. Val av filformat, gruppering av data och sättet att läsa data kan därför vara minst lika viktiga som valet av lagringssystem. [K028]

Vid egen inferens behöver modellartefakter vara tillgängliga för de servrar som ska köra modellen. När nya instanser startar samtidigt kan modellhämtningen belasta både gemensam lagring och nätverk. Lokal cache, exempelvis på SSD, kan minska upprepade överföringar och korta starttiden när modellhämtningen är en flaskhals. [K033] Det förutsätter att rätt modellversion kan identifieras och att cachen kan återskapas från en tillförlitlig källa. En lokal kopia är inte i sig ett skydd mot förlust av den ursprungliga modellen.

Vid större träningsjobb kan många noder samtidigt behöva läsa träningsdata och skriva återstartspunkter (checkpoints). Det kan motivera parallella filsystem eller andra lagringslösningar som kan fördela läsning och skrivning över flera resurser. [K029] Ett alternativ är att hämta data från gemensam objektlagring till lokal lagring före körningen. Vilken lösning som är lämplig beror på datamängd, åtkomstmönster, återanvändning och hur lång förberedelsetid som kan accepteras. [K028] Det finns inget generellt krav på ett särskilt AI-filsystem.

## Dimensionera för belastningstoppar och återstart

Lagringens genomsnittliga belastning kan ge en missvisande bild av hur väl den stöder en AI-arbetslast. Anta att åtta servrar samtidigt behöver läsa var sin modellfil på 40 GB inom två minuter. Den sammanlagda datamängden är 320 GB. För att klara själva överföringen inom 120 sekunder krävs i idealfallet ungefär 2,67 GB/s i effektiv sammanlagd läshastighet, motsvarande 21,3 Gbit/s i nyttodatatrafik om allt passerar samma nätlänk (decimala enheter). Modellens initiering kan kräva ytterligare tid. Protokollöverhead, övrig trafik och begränsningar i lagring och mottagare tillkommer. Exemplet förutsätter att filerna faktiskt måste överföras separat; lokal cache eller en annan distributionsstrategi kan ändra behovet avsevärt.

På motsvarande sätt kan sparandet av återstartspunkter skapa kortvarig men hög skrivbelastning. Om en träningskörning behöver vänta på att en återstartspunkt skrivs färdigt minskar den tid som ägnas åt nyttig beräkning. Vissa implementationer kan överlappa skrivningen med fortsatt träning, men behöver fortfarande tillräcklig skrivkapacitet och kan kräva extra arbetsminne för mellanlagring. [K030] Mät därför både tiden för att spara tillstånd och tiden för att läsa tillbaka det vid återstart. Ett lagringssystem som klarar normal körning kan annars förlänga avbrott när många instanser återställs samtidigt.

För reglerade organisationer behöver dessutom tillfälliga kopior och härledda data omfattas av informationshanteringen. Det bör finnas en tydlig skillnad mellan återbildningsbar cache, tillstånd som måste bevaras och information som omfattas av särskilda krav på åtkomst eller bevarande. Att införa snabb lokal lagring får inte innebära att kopior hamnar utanför organisationens kontroll. De närmare skydds- och återställningskraven behandlas i kapitel 10.

## Vilka förändringar är motiverade?

I scenario A är stabil anslutning till den externa tjänsten och tillräcklig kapacitet för de faktiska in- och utdataflödena normalt viktigare än förändringar av datorhallens interna nät. I scenario B tillkommer informationshämtning och eventuell bearbetning av större dokumentmängder. Pröva först effektivare dataåtkomst och befintliga lagringstjänster. Den logiska dataförsörjningen behandlas i kapitel 7.

För scenario C bör dimensioneringen utgå från bland annat modellernas starttid, antal samtidiga instanser, åtkomst till indata och om en modell måste köras över flera noder. I scenario D kan dedikerade klusternät och mer specialiserad lagring behövas, men först när mätningar eller trovärdiga arbetslastkrav visar att den befintliga miljön inte räcker.

En lämplig förberedelse är att kunna mäta dataflöden och belastning mellan beräkning, nätverk och lagring som en helhet. Vid utbyggnad kan organisationen då välja mellan att optimera dataåtkomsten, utöka befintlig infrastruktur, etablera en specialiserad miljö eller konsumera den externt. Det viktiga är att undvika att dimensionera varje del för sig: den samlade förmågan avgörs av hur effektivt delarna samverkar.

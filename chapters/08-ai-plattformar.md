# 8. AI-plattformar

En organisation kan ha tillgång till både beräkningskapacitet och välfungerande dataplattformar utan att ha ett ändamålsenligt sätt att tillhandahålla AI. Om varje utvecklingsteam själv måste välja modeller, ordna åtkomst, hantera modellbyten och utvärdera resultat kan samma tekniska problem behöva lösas många gånger. Omvänt kan en omfattande central AI-plattform bli en dyr omväg för en organisation som endast behöver ett fåtal externa AI-tjänster.

AI-plattformens uppgift är att överbrygga avståndet mellan tillgängliga modeller och de IT-stöd som ska använda dem. Frågan är vilka delar av detta arbete som behöver hanteras gemensamt.

## En AI-plattform är inte en ny infrastrukturstack

Med AI-plattform avses här gemensamma tekniska förmågor för att tillhandahålla och hantera AI. Dessa kan realiseras genom en kombination av befintliga plattformar, specialiserade komponenter och externa tjänster. Det är alltså en logisk arkitekturell avgränsning, inte ett krav på ett särskilt produktpaket.

Kapitel 6 behandlade hur beräkningsresurser tilldelas och hur arbetslaster placeras och körs. Kapitel 7 behandlade hur information tillgängliggörs. AI-plattformen behöver använda dessa förmågor men har ett annat primärt ansvar: att göra modeller användbara som förvaltade tekniska tjänster och hantera deras särskilda livscykel.

| Förmåga | Primärt ansvar inom AI-plattformen |
|---|---|
| Modellkatalog och modellregister | Beskriva tillgängliga modeller och hålla reda på godkända versioner och användningsvillkor. |
| Modellservering | Tillgängliggöra modeller för inferens där organisationen ansvarar för modellkörningen. |
| AI-gateway | Förmedla och styra åtkomst till modelltjänster. |
| Utvärdering och livscykelhantering | Stödja jämförelse, införande, uppföljning och avveckling av modeller och modellbaserade tjänster. |
| Orkestrering | Vid behov erbjuda gemensamma mekanismer för sammansatta AI-arbetslaster. |
| Observerbarhet och skyddsmekanismer | Tillföra AI-specifik mätning och tekniska kontroller till befintliga drift- och säkerhetsförmågor. |

Indelningen är en analysmodell. Den säger inte att varje organisation behöver samtliga förmågor som separata komponenter. En vanlig applikationsplattform kan exempelvis redan erbjuda de arbetsflöden, loggtjänster och driftsättningsmekanismer som behövs.

## Från programversioner till modell- och tjänsteversioner

En modellkatalog kan göra godkända modeller och modelltjänster tillgängliga för utvecklingsteam med uppgifter om avsedda användningsområden, gränssnitt, begränsningar, ansvar och villkor för informationshantering. Ett modellregister har ett mer tekniskt syfte: att identifiera modellartefakter och versioner, exempelvis tillsammans med uppgifter om ursprung och utvärdering. MLflow visar hur registrerade modeller kan versionshanteras och nås via föränderliga alias. [K048] Ett alias kan därför peka på en ny modellversion utan att konsumentens kod ändras. För spårbarhet behöver den faktiskt använda versionen registreras när den kan identifieras.

Det är viktigt att skilja modellens identitet från den tjänst där den används. Samma modell kan tillhandahållas med olika körmiljöer, kvantiseringar och konfigurationer. En modellbaserad tjänst kan dessutom innehålla informationshämtning, instruktioner och verktygsanrop. En förändring av någon av dessa delar kan påverka resultatet trots att modellens vikter är oförändrade.

En ändamålsenlig livscykelhantering behöver därför kunna knyta en tjänsteversion till relevanta beroenden. För externa modeller behöver organisationen dokumentera vilken tjänst och modellversion som faktiskt kan identifieras, samt hur leverantörens förändringar hanteras. En extern tjänst ger inte alltid tillgång till en oföränderlig modellversion. Då är avtalade ändringsvillkor och möjligheten att återkommande testa tjänsten särskilt viktiga.

Organisationen behöver inte upprätta ett eget lager av modellvikter för modeller som uteslutande konsumeras externt. En katalog över godkända tjänster och deras användningsvillkor kan vara tillräcklig.

## Modellservering som förvaltad tjänst

En applikationsplattform kan starta en container med en modellserver, men det innebär inte automatiskt att modellen är tillgänglig som en fungerande tjänst. Modellservering omfattar bland annat att läsa in modellen, hantera inkommande förfrågningar, utnyttja beräkningsresurserna och göra resultaten tillgängliga via ett gränssnitt. Specialiserade körmiljöer kan exempelvis samordna förfrågningar som befinner sig i olika steg av genereringen för att förbättra resursutnyttjandet. KServe är ett exempel på hur modellservering kan byggas ovanpå en containerplattform och använda olika inferensmotorer. [K049]

Skillnaden mot den underliggande applikationsplattformen är att modellserveringen kan använda modellspecifika signaler för att styra driften. Den kan behöva veta när en modell är färdigladdad, när inkommande förfrågningar bör vänta och vilka belastningssignaler som motiverar fler modellinstanser. Infrastrukturplattformen behöver i sin tur kunna tillhandahålla resurserna för dessa instanser. Det senare behandlades i kapitel 6.

Om organisationen har en enda lokal modell med begränsad belastning kan en enkel modellserver vara tillräcklig. En gemensam tjänst för modellservering blir mer motiverad när flera team behöver modeller, när driftsättning sker återkommande eller när många konsumenter kan dela samma modellkapacitet. Extern inferens kan helt ersätta behovet av egen modellservering utan att ersätta behovet av modellförvaltning.

## AI-gateway: gemensam åtkomst utan falsk utbytbarhet

En traditionell API-gateway kan hantera exempelvis autentisering, trafikstyrning och gränser för antal anrop. Vid modellbaserade tjänster kan det även vara relevant att styra åtkomst utifrån modell, styra trafik mot olika tillåtna leverantörer och begränsa tokenförbrukning. Dokumentationen för Agent Router, tidigare Envoy AI Gateway, visar exempel på modellabstraktion och användningsbaserad trafikbegränsning. [K050]

En gemensam AI-gateway kan göra det möjligt för IT-stöd att använda en modell via ett logiskt tjänstenamn i stället för att bygga in en specifik leverantörsanslutning. Den kan också ge ett samlat underlag för uppföljning av förbrukning och förhindra att varje team behöver administrera egna leverantörsnycklar. Det förutsätter att anropen faktiskt passerar den gemensamma kontrollpunkten och att identitet och förbrukning kan hänföras till rätt konsument. En gemensam gateway blir samtidigt ett beroende vars tillgänglighet och kapacitet behöver motsvara tjänsternas krav.

Ett enhetligt API innebär däremot inte att modeller är funktionellt utbytbara. De kan skilja sig i kvalitet, språkförmåga, kontextlängd, verktygsstöd och beteende. Ett automatiskt modellbyte vid ett driftavbrott kan därför förändra både tjänstens resultat och hur information behandlas. Alternativa modeller och mottagare behöver vara prövade för uppgiften och de tillåtna informationsflödena. Kapitel 10 behandlar hur reservvägar och kontrollerade avbrott vägs mot varandra.

För en organisation med få modellanslutningar kan en utökning av befintlig API-hantering räcka. En specialiserad gateway är ett alternativ när AI-specifika trafikregler eller många anslutningar blir svåra att hantera i befintliga lösningar. Den behöver inte hantera all annan verksamhetsintegration, som behandlas i kapitel 9.

## Utvärdering behöver ingå i tjänstens livscykel

Traditionella tester av gränssnitt, prestanda och programfunktioner är fortfarande nödvändiga. För modellbaserade tjänster behöver de kompletteras med utvärdering av resultatens lämplighet för den avsedda uppgiften. NIST:s profil för generativ AI betonar provning före driftsättning och uppföljning under användning som delar av riskhanteringen. [K006]

En gemensam utvärderingsförmåga kan erbjuda stöd för versionshanterade testunderlag, jämförelse av modellalternativ och registrering av resultat. Verksamhets- och tjänsteansvariga behöver däremot definiera vilka fel som är acceptabla för den konkreta uppgiften. En modell som är lämplig för att sammanfatta offentlig information är inte därmed godkänd för alla andra uppgifter. En hög poäng på ett generellt modelltest är heller inte ett tillräckligt beslutsunderlag för en specifik tjänst.

Anta att en myndighet använder en extern modell för att föreslå klassificering av inkommande dokument. När en ny modellversion går att testa före bytet kan en kontrollerad jämförelse med tidigare version göras på representativa och tillåtna testfall. Det ger beslutsunderlag innan trafik styrs till den nya versionen. Förändringar i feltyper kan vara viktigare än förändringen i en genomsnittlig kvalitetspoäng.

MLOps och LLMOps är samlingsbegrepp för arbetssätt och tekniska förmågor som stödjer utveckling, driftsättning och förvaltning av modeller respektive språkmodellbaserade lösningar. De behöver inte bli separata processer vid sidan av etablerad programvaruförvaltning. Det väsentliga är att förändringshanteringen även omfattar modellberoenden, utvärdering och uppföljning.

## Orkestrering, observerbarhet och kontrollpunkter

Sammansatta AI-arbetslaster kan behöva tillstånd mellan flera modell- och verktygsanrop. Om arbetet ska kunna pausas och återupptas efter ett avbrott behöver relevant tillstånd bevaras. LangGraph dokumenterar exempelvis hur sparade återstartspunkter och beständig lagring kan användas för detta. [K051] Vanliga arbetsflödesmotorer kan vara tillräckliga för förutbestämda flöden; en AI-specifik orkestreringsförmåga blir mer relevant när flera lösningar behöver gemensamt stöd för modellstyrda arbetsförlopp. Verksamhetslogik och beslut om tillåtna åtgärder bör inte flyttas till plattformen enbart för att de använder AI. Sparat tillstånd garanterar inte att externa åtgärder utförs exakt en gång. Vid återförsök behöver exempelvis skrivande anrop kunna identifieras och dubbletter hanteras av berörda tjänster. [K053]

Driftövervakningen behöver kunna skilja mellan ett långsamt modellanrop, ett långsamt informationsuppslag och ett avbrott i ett verktyg. För språkmodeller kan exempelvis tokenförbrukning och tid till första token komplettera traditionella mätvärden. Det senare måttet kan bland annat fånga kötid och bearbetning av indata; mätpunkten måste vara känd vid jämförelser. OpenTelemetrys GenAI-konventioner beskriver sådana mätvärden; konventionerna utvecklas och behöver inte införas i en viss version för att principen ska vara användbar. [K052] Teknisk tillgänglighet är dock inte samma sak som resultatkvalitet. Uppföljning av den senare behöver knytas till utvärderingsförmågan.

Gemensamma skyddsmekanismer, ibland kallade guardrails, kan exempelvis kontrollera tillåtna modeller, begränsa förbrukning eller validera ett svars struktur. De kan minska risker men inte garantera korrekta svar eller ersätta behörighetskontroll i de IT-stöd som utför åtgärder. Loggning av hela modellförfrågningar är inte ett självklart krav; mätning och spårbarhet behöver anpassas till informationsskydd och bevarandevillkor. Kapitel 10 behandlar dessa avvägningar samlat.

## När motiveras en separat AI-plattform?

I scenario A kan en tjänstekatalog, befintlig API-hantering och förvaltning av leverantörstjänster vara tillräckliga. I scenario B blir återanvändbar modellåtkomst, utvärdering och gemensamma kontrollpunkter ofta mer värdefulla. Scenario C kan dessutom motivera en gemensam förmåga för modellservering. I scenario D kan egen tränings- och finjusteringsverksamhet kräva stöd för experiment, modellartefakter och deras koppling till träningskörningar. Dessa förmågor behöver inte ligga i samma tekniska miljö som inferensen.

En separat plattform kan motiveras när återkommande behov inte kan tillgodoses rimligt av befintliga plattformar eller externa tjänster och nyttan överstiger kostnaden för ytterligare en plattform. Ett lämpligt första steg kan vara att etablera en gemensam modellåtkomst och ett gemensamt sätt att pröva modellbyten. Utöka därefter förmågorna i takt med att konkreta behov uppstår. Det avgörande är att organisationen får kontroll över modellernas användning och förändring utan att samtidigt skapa en onödigt komplex parallell IT-stack.

# 2. AI-arbetslaster och driftsättningsalternativ

En myndighet vill använda AI för att tolka inkommande dokument, besvara frågor om interna styrdokument och stödja handläggare i arbetet med olika IT-stöd. Det kan låta som tre varianter av samma tekniska behov. Men dokumenttolkningen kan vara en schemalagd bearbetning av stora volymer, frågetjänsten kan behöva tillgång till aktuell information och handläggarstödet kan behöva anropa flera verksamhetssystem. Kraven på IT-landskapet blir olika även om lösningarna använder samma språkmodell.

För att förstå vilken infrastruktur som behöver etableras måste man skilja mellan två saker: vilket arbete som faktiskt utförs och var ansvaret för att utföra det ligger. En AI-arbetslast är här det beräknings- och dataarbete som utförs för en AI-funktion. Driftsättningsalternativet avgör vilka delar av det arbetet organisationen själv behöver tillhandahålla.

## Att träna, anpassa eller använda en modell

### Träning

Som beskrevs i kapitel 1 anpassas modellens parametrar vid träning. För moderna neurala nätverk innebär detta normalt upprepade beräkningar där modellens resultat används för att justera parametrarna. [K001] Vid träning av stora grundmodeller kan omfattningen bli så stor att arbetet fördelas över många acceleratorer och servrar som behöver samverka under lång tid.

Storskalig träning kan motivera specialiserad infrastruktur och, vid lokal placering, en anpassad datorhall. Träningen kräver tillgång till data och samordning av beräkningar. Genom att spara modellens och träningsprocessens tillstånd i återstartspunkter kan arbetet återupptas efter ett avbrott, förutsatt att nödvändiga tillstånd har sparats. [K012]

Träning är emellertid inte alltid storskalig. En organisation som utvecklar en mindre modell för prognoser eller klassificering kan mycket väl klara sig med befintliga resurser. En relevant dimensioneringsfråga är hur lång tid det får ta att träna en modell till en given kvalitetsnivå. MLCommons använder just tid till en fastställd kvalitetsnivå som centralt mått i sina träningsbenchmark. [K007]

Att använda en redan tränad grundmodell förutsätter inte att den egna organisationen kan genomföra motsvarande träning. Det finns därför inget skäl att dimensionera en generell AI-miljö för storskalig modellträning utan ett uttryckligt behov av sådan verksamhet.

### Finjustering

Finjustering (fine-tuning) innebär att en redan tränad modell anpassas genom ytterligare träning. Syftet kan vara att förbättra modellens beteende för en avgränsad uppgift, till exempel att följa ett särskilt svarsformat eller att klassificera en viss typ av handlingar.

Finjustering behöver inte innebära att samtliga parametrar uppdateras. Vid parametereffektiv finjustering kan exempelvis ett mindre antal tillkommande parametrar tränas medan grundmodellens parametrar lämnas oförändrade. Sådana metoder kan minska minnesbehovet under träning, bland annat genom att färre parametrars gradienter och optimeringstillstånd behöver hanteras. [K008]

Det gör det möjligt att skilja behovet av modellanpassning från behovet av omfattande träningsinfrastruktur. Om anpassningar utförs vid enstaka tillfällen kan tidsbegränsad kapacitet vara mer ändamålsenlig än en permanent reserverad miljö. Det behöver också finnas kontrollerade data för anpassning och utvärdering, samt ett sätt att hantera den anpassade modellen och dess beroende till grundmodellen.

Finjustering bör inte vara förstahandsvalet enbart för att modellen saknar tillgång till organisationens aktuella information. För sådan information är uppslag mot en separat informationskälla ofta en bättre utgångspunkt.

### Inferens

Inferens är användning av en tränad modell för att producera ett resultat, exempelvis en klassificering, en prognos, en bild eller en text. Till skillnad från träning syftar inferens inte till att uppdatera modellens parametrar.

Som kapitel 1 visade behöver interaktiv inferens och batchbearbetning dimensioneras olika. Vid interaktiv användning måste kapacitet finnas när anropen kommer. Batcharbete kan däremot ofta köas eller förläggas till perioder med ledig kapacitet, om sluttiden tillåter det. [K004]

En verksamhetskritisk inferenstjänst behöver dessutom fungera under hela den period då den är tillgänglig för verksamheten. Även en relativt liten modell kan därför motivera permanent kapacitet och redundans. Omvänt kan en större modell som används sällan vara lämplig att konsumera som en extern tjänst, förutsatt att övriga krav tillåter det.

## När modellkörningen bara är en del av arbetslasten

### RAG – tillför information vid användning

Retrieval-augmented generation (RAG) är ett sätt att kombinera en generativ modell med information som hämtas från en separat källa. Grundidén är att modellens svar ska kunna baseras på externt tillgängligt underlag, inte enbart på vad modellen har lärt sig under träningen. [K009]

En frågetjänst om organisationens styrdokument kan exempelvis söka fram relevanta avsnitt och tillföra dem till modellen inför ett svar. När ett styrdokument uppdateras kan sökunderlaget uppdateras utan att språkmodellen behöver tränas om.

När RAG bygger på ett separat sökindex uppstår två delvis skilda arbetslaster. Den första förbereder och håller informationsunderlaget aktuellt, exempelvis genom dokumentbearbetning och indexering. Den andra söker fram underlag när frågan ställs och anropar modellen. Om semantisk vektorsökning används kan även modeller som omvandlar innehåll till numeriska representationer, så kallade embeddings, behövas. Vektorsökning är dock inte ett villkor för RAG; traditionell textsökning kan också ge modellen relevant underlag. [K013] För strukturerade källor kan direkta uppslag vara ett alternativ. RAG förbättrar möjligheten att använda aktuellt underlag men garanterar inte att modellen återger det korrekt.

Den viktigaste konsekvensen är att en organisation kan behöva vidareutveckla sin dataförsörjning även när den inte driver språkmodellen själv. Vilken information får hämtas? Vilken version är aktuell? Vilka delar får lämna organisationens miljö? Dessa frågor är minst lika avgörande som valet av modell. Data- och analysplattformarnas roll behandlas i kapitel 7.

### Agentbaserade arbetslaster

En AI-agent kan använda en modell för att välja nästa åtgärd i en uppgift och anropa andra funktioner eller informationskällor. I denna bok skiljer vi mellan agentbaserat arbete, där modellen kan påverka arbetsgången, och ett förutbestämt arbetsflöde, där programkod styr vilka steg som ska utföras. Distinktionen används bland annat i Anthropics beskrivning av arkitekturmönster för agentbaserade system. [K010]

En agent som ska sammanställa ett ärende kan exempelvis behöva läsa ärendedata, hämta en handling, tolka innehållet och sedan kontrollera en uppgift i ytterligare ett system. Beroende på resultaten kan agenten behöva göra fler anrop. En uppgift för användaren motsvarar därmed inte nödvändigtvis ett modell- eller systemanrop.

För den tekniska miljön uppstår ett sammansatt kapacitetsbehov. Belastning kan hamna på modelltjänsten, den komponent som håller samman arbetsgången och de IT-stöd som anropas. Arbetsgången kan behöva begränsas, exempelvis genom ett tak för antalet steg, och hanteras vid avbrott. [K010] Tillgång till fler acceleratorer löser inte problem som uppstår därför att ett verksamhetssystem endast klarar ett begränsat antal anrop.

Agentbaserat arbete är alltså inte en alternativ form av modellträning eller inferens, utan ett sätt att kombinera inferens med annan funktionalitet. Arkitekturen behöver dimensioneras för hela arbetsförloppet. Integrationskonsekvenserna fördjupas i kapitel 9.

## Var ska arbetet utföras?

Valet av driftsättning är inte detsamma som valet av AI-teknik. En modell kan tillhandahållas av en tjänsteleverantör, driftas i hyrd infrastruktur eller köras i en egen datorhall. Molnmodellen skiljer bland annat mellan konsumtion av programvara, plattformstjänster och infrastruktur som tjänst. [K011] För AI behöver denna uppdelning kompletteras med en förståelse för vem som ansvarar för själva modellen och dess drift.

| Driftsättningsalternativ | Huvudsakligt tekniskt ansvar i den egna organisationen |
|---|---|
| Färdig extern AI-applikation (programvara som tjänst, SaaS) | Åtkomst, tjänsteintegration vid behov, informationshantering och uppföljning. Leverantören driver applikationen och modellmiljön. |
| Extern modelltjänst via API | Egna AI-funktioner, dataflöden och integrationer. Leverantören ansvarar för att tillhandahålla modellens körning enligt avtal. |
| Hanterad modellkörning i moln | Organisationen väljer en modell som driftsätts för dess räkning och konfigurerar tjänsten. Leverantören hanterar hela eller delar av körmiljön enligt avtal. |
| Egen modellkörning i hyrd infrastruktur | Modell, körmiljö, resursdimensionering och drift. Infrastrukturleverantören svarar för avtalad underliggande kapacitet. |
| Egen modellkörning i lokal miljö | Modell och körmiljö samt tillgång till underliggande infrastruktur och fysisk kapacitet; delar av driften kan vara utkontrakterade. |

Tabellen är en förenklad arkitekturell indelning, inte en standardiserad klassificering. Alternativen kan överlappa: både en hanterad modellkörning och en färdig modelltjänst kan exponeras via API. Ansvarsfördelningen måste alltid kontrolleras för den konkreta tjänsten. En hanterad modellkörning behöver bedömas utifrån vilka delar av modellens livscykel, drift och kapacitet som organisationen faktiskt ansvarar för, inte bara var den körs. Exempelvis kan en externt levererad tjänst ha dedikerade resurser, medan en lokal miljö kan tillhandahållas och administreras av en extern leverantör.

I en hybridarkitektur kombineras flera alternativ. En organisation kan ha egen informationshämtning och agentorkestrering men köpa inferens externt, eller använda lokal inferens för en typ av data och extern inferens för en annan. Hybrid betyder därför inte att varje AI-funktion måste kunna köras i både moln och egen datorhall. En sådan portabilitet kan i vissa fall vara motiverad, men den har också en kostnad.

För reglerade organisationer behöver beslutet utgå från informationens klassning, kraven på rådighet och de faktiska dataflödena. Lokal lagring av dokument innebär inte att hela informationshanteringen är lokal om dokumentutdrag skickas till en extern modell. På motsvarande sätt innebär egen modellkörning inte automatiskt att miljön uppfyller alla krav på skydd och tillgänglighet. Dessa krav behandlas samlat i kapitel 10.

## Fyra referensscenarier för IT-landskapet

Följande hypotetiska scenarier används som jämförelsegrund i bokens fortsatta resonemang. De är inte en mognadstrappa. En och samma organisation kan behöva flera av dem samtidigt.

| Scenario | Arbetslast och driftsättning | Trolig tyngdpunkt för teknisk förändring |
|---|---|---|
| A. Extern AI-konsumtion | Färdig AI-tjänst eller extern modelltjänst för avgränsade uppgifter. | Åtkomst, anslutning, informationshantering och tjänsteuppföljning. Inget direkt behov av egen modellkapacitet. |
| B. Verksamhetsintegrerad AI | Extern inferens kombinerad med egen dataförsörjning, exempelvis RAG, och vid behov agenter. | Data-, applikations- och integrationsplattformar samt styrning av sammansatta arbetslaster. |
| C. Egen inferens | Organisationen tillhandahåller modellkörning i egen eller hyrd infrastruktur, exempelvis för skyddsvärd information. | Tillhandahållande av modeller, resursstyrning och vid behov acceleratorer. Fysisk påverkan beror på placering och kapacitet. |
| D. Omfattande egen AI-beräkning | Storskalig inferens eller omfattande träning och finjustering i egen drift. | Pröva behovet av specialiserad beräkningsinfrastruktur, nätverk och lagring; vid lokal placering även datorhallens effekt och kylning. |

Det är först när ett scenario konkretiserats som investeringsbehovet går att bedöma. Scenario C kan exempelvis innebära en liten modell på en befintlig server eller en större modell på en dedikerad accelerator. Scenario B kan medföra omfattande plattformsutveckling utan att organisationen behöver köpa en enda GPU för språkmodellskörning.

## Från användningsbehov till dimensioneringsunderlag

Innan en ny teknisk miljö beställs bör en organisation kunna beskriva arbetslasten tillräckligt väl för att pröva befintliga alternativ. Ett användbart dimensioneringsunderlag behöver besvara följande frågor:

- Vilka uppgifter ska utföras, och vilken resultatkvalitet krävs?
- Krävs träning eller anpassning, eller räcker en färdig modell?
- Vilka modeller, informationsmängder och andra IT-stöd ingår i arbetsförloppet?
- Hur mycket arbete förväntas utföras, med vilken samtidighet, svarstid, variation över tid och typiska in- och utdatamängder?
- Vilka delar får köras externt och vilka måste stå under egen kontroll?

Svaret bör omsättas i representativa mätningar snarare än i en generell uppskattning av hur många GPU:er en organisation behöver. Kapacitet kan därefter planeras efter krav på genomströmning, svarstid, kvalitet och tillgänglighet. Om efterfrågan ännu är osäker kan en begränsad och utbyggbar miljö vara ett bättre första steg än en investering dimensionerad för ett hypotetiskt maximalt behov.

Om dimensioneringsunderlaget pekar på behov av lokal beräkningskapacitet måste också datorhallens förutsättningar prövas. Det är ämnet för nästa kapitel.

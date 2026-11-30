# 7. Data- och analysplattformar

En organisation kan ha ett välfungerande datalager för uppföljning och samtidigt sakna förutsättningar för AI att använda dess samlade information. En språkmodell som ska hjälpa till med handläggning behöver kanske aktuella ärendeuppgifter, styrdokument och tidigare beslut. Dessa finns inte nödvändigtvis i samma miljö, och det är inte säkert att de bör flyttas dit.

AI förändrar därför inte bara kraven på hur mycket data som kan lagras, utan också på hur information kan tillgängliggöras, förstås och användas under kontrollerade former. Den viktigaste förändringen är ofta en bredare dataförsörjningsförmåga, inte ett nytt centralt datalager.

## Från förutbestämd analys till varierande informationsbehov

Ett traditionellt datalager (data warehouse) är ofta utformat för strukturerade data, gemensamma definitioner och återkommande analys. För rapportering är det värdefullt att information har bearbetats, kvalitetssäkrats och sammanställts enligt etablerade modeller. Detta behov försvinner inte med AI. En språkmodell som ska förklara ett nyckeltal behöver fortfarande en tillförlitlig definition av vad nyckeltalet mäter.

Skillnaden är att nya informationsbehov inte alltid går att förutse. En AI-baserad tjänst kan behöva kombinera data från flera ämnesområden eller hitta ett samband i dokument som aldrig tidigare ingått i en rapport. Om varje nytt behov förutsätter en omfattande förändring av datalagrets informationsmodell och nya laddningsflöden kan dataförsörjningen bli en begränsning.

Det motiverar inte att kvalitetssäkringen tas bort. Däremot kan organisationen behöva skilja på att göra information tillgänglig och att bearbeta den för ett särskilt användningsområde. Gemensamma dataflöden, åtkomstgränssnitt och metadata kan minska behovet av att etablera en ny försörjningskedja för varje AI-tillämpning.

Tre olika informationsbehov är särskilt viktiga:

| Informationsbehov | Lämpliga egenskaper hos dataförsörjningen |
|---|---|
| Historisk analys och statistik | Stabila definitioner, kvalitetssäkrade data och reproducerbara beräkningar. |
| Aktuella verksamhetsuppgifter | Känd aktualitet, kontrollerad åtkomst och tillförlitliga uppslag mot relevanta källor. |
| Dokumentbaserad kunskap | Sökbart innehåll, information om ursprung och version samt åtkomstkontroll. |

Indelningen är ett sätt att analysera behov, inte tre obligatoriska tekniska plattformar. Samma information kan behövas i flera sammanhang, men kraven på aktualitet, struktur och åtkomst kan skilja sig.

## Bredare datatyper utan att förlora struktur

Många verksamhetsuppgifter finns i strukturerade tabeller. Andra finns i dokument, bilder, ljud eller meddelanden. Sådan ostrukturerad eller semistrukturerad information har länge kunnat lagras och bearbetas i IT-miljöer, men generativ AI gör fler av dessa källor användbara i automatiserade arbetsförlopp.

Det ställer krav på att dataförsörjningen kan hantera mer än tabellbaserade laddningar. Ett inskannat dokument kan behöva texttolkas, ett dokument med tabeller kan behöva strukturanpassad extraktion och en ljudinspelning kan behöva transkriberas. För sökning i långa dokument kan texten delas upp i mindre avsnitt som indexeras tillsammans med uppgifter om källdokumentet. [K041]

Den härledda informationen är inte identisk med originalet. Texttolkning kan ge fel, tabellstruktur kan gå förlorad och en textuppdelning kan skilja ett påstående från dess förutsättningar. En dataplattform behöver därför kunna bevara kopplingen mellan original, bearbetad information och den representation som används av en AI-tjänst. För en myndighet kan det exempelvis vara avgörande att kunna identifiera den handling och version som ett svar bygger på.

## Metadata och semantik blir mer betydelsefulla

Det är inte tillräckligt att en AI-tjänst kan läsa ett dataset. Den behöver också kunna använda uppgifterna i rätt betydelse och sammanhang. En kolumn med namnet `status` säger exempelvis inte om den avser ett ärendes handläggningsstatus, ett besluts giltighet eller en teknisk status i ett integrationsflöde.

Metadata bör därför beskriva bland annat innehåll, ansvarig källa, aktualitet, informationsklassning och användningsvillkor. En datakatalog kan hjälpa konsumenter att upptäcka tillgängliga dataset och datatjänster. W3C:s DCAT är ett exempel på ett standardiserat sätt att beskriva sådana resurser och deras metadata. [K042]

Semantik handlar om informationens betydelse. Gemensamma begrepp, kodlistor, enheter och definitioner gör det möjligt att använda data från olika källor utan att blanda ihop till synes likartade uppgifter. En AI-modell kan hjälpa till att tolka en fråga, men bör inte ges ansvaret att själv gissa organisationens definitioner. Befintliga informationsmodeller och semantiska lager för analys kan därför vara värdefulla även för AI. Där de saknas är det ofta mer motiverat att förbättra informationsbeskrivningen än att införa ännu en lagringsteknik.

## Aktualitet och kontroll över härledda data

För en månadsrapport kan nattliga laddningar vara tillräckliga. För en tjänst som ska beskriva nuläget i ett pågående ärende kan samma fördröjning vara oacceptabel. Vilken aktualitet som behövs måste bestämmas av uppgiften, inte av att AI används.

Direkta uppslag mot en auktoritativ källa kan ge tillgång till aktuella uppgifter utan ytterligare permanenta kopior, förutsatt att källans gränssnitt och kapacitet räcker. Ett separat läslager eller sökindex kan däremot avlasta källsystemet och möjliggöra andra sökningar. Då uppstår ett ansvar för att hålla kopian tillräckligt aktuell. Ändringar kan exempelvis fångas genom change data capture (CDC), där förändringar i en databas förmedlas till andra konsumenter. Debezium visar hur skapande, uppdatering och borttagning kan representeras som förändringshändelser. Mottagande system måste hantera dessa händelser korrekt; CDC garanterar inte att ett sökindex är aktuellt. [K043]

Det räcker inte att överföra nya uppgifter. När en handling ersätts, en behörighet upphör eller information ska tas bort måste även berörda härledda representationer hanteras enligt gällande bevarande- och åtkomstkrav. Fördröjningen mellan en förändring i källan och motsvarande förändring i sökindexet bör vara känd och följas upp. Behörigheten måste prövas innan information lämnas till modellen. Om indexets behörighetsuppgifter inte är tillräckligt aktuella kan kontroll mot en aktuell behörighetskälla behövas. Ett sökindex bör inte betraktas som auktoritativ källa bara för att det är snabbare att fråga.

## Sökning som gemensam dataförsörjningsförmåga

Vid RAG, som beskrivs i kapitel 2, behöver relevant information kunna hämtas till modellen. Traditionell fulltextsökning är användbar för exempelvis ärendenummer, exakta formuleringar och särskilda termer. Vektorsökning kan hitta innehåll som ligger nära en frågas numeriska representation även när samma ord inte förekommer. Hybridsökning kombinerar dessa metoder. [K013] [K044]

En innehållsvektor är en härledd representation, inte en kvalitetssäkrad faktauppgift. Likhet i vektorrummet innebär inte att informationen är sann, aktuell eller tillämplig. För ett exakt belopp eller beslutets aktuella status kan ett strukturerat uppslag därför vara lämpligare än semantisk sökning.

En gemensam sökförmåga kan motiveras när flera IT-stöd behöver använda samma dokumentmängder. Då kan dokumentbearbetning, indexering och uppdatering återanvändas. Detta innebär inte att alla dokument ska samlas i ett enda index. Olika skyddskrav, informationsägare och sökbehov kan motivera separata index eller åtkomst direkt till källan. Dokumentbaserad åtkomstkontroll kan exempelvis realiseras genom att behörighetsinformation följer dokumenten vid indexering och prövas vid sökning. [K045]

Valet av embeddingmodell och sättet att dela upp dokument påverkar den härledda representationen. Frågor och indexerade dokument måste representeras i kompatibla vektorrum. Vid byte till en inkompatibel embeddingmodell behöver normalt nya vektorer och ett motsvarande index tas fram. Ett parallellt index kan möjliggöra kontrollerad övergång och jämförelse av sökkvaliteten. [K047] Organisationen behöver kunna bedöma sökresultatens relevans, följa upp indexets aktualitet och återskapa det från behöriga källor med kända modell- och bearbetningsversioner. En separat vektordatabas är inte ett självändamål; vektorsökning kan också tillhandahållas av en befintlig sökplattform eller databas om dess funktioner och prestanda räcker.

## Behöver datalagret ersättas av ett lakehouse?

Ett datalager och en datalake löser delvis olika problem. Datalagret är vanligtvis inriktat på bearbetade, strukturerade data för analys. En datalake kan bevara större variation i format och bearbetningsgrad. Lakehouse är ett arkitekturkoncept som försöker förena datalakens lagringsmodell med datalagerliknande egenskaper, exempelvis transaktionshantering och effektiv tabellbaserad analys. [K046]

En sådan arkitektur kan vara motiverad om flera arbetslaster behöver återanvända samma data i olika bearbetningssteg och dagens uppdelning leder till kostsamma kopior, långa ledtider eller svårigheter att använda informationen. Men den löser inte automatiskt brister i informationsägarskap, semantik, dokumentförsörjning eller åtkomstkontroll. Även ett lakehouse kan behöva kompletteras med sökindex och tjänster för aktuell verksamhetsinformation.

Anta att en myndighet redan har ett datalager som fungerar väl för uppföljning men där nya data tar lång tid att tillgängliggöra. En ny AI-tjänst behöver både historiska nyckeltal och aktuella dokument. Ett första steg kan vara att behålla datalagrets kvalitetssäkrade nyckeltal, tillgängliggöra återanvändbara data tidigare i bearbetningskedjan och etablera en sökförmåga för dokumenten. Om flaskhalsen främst är väntan på beslut om åtkomst eller otydligt informationsägarskap hjälper inte ett plattformsbyte i sig.

## Vilken förflyttning är motiverad?

I scenario A kan befintliga informationskällor och kontrollerade överföringar räcka. Scenario B ställer ofta större krav på återanvändbar dataförsörjning, aktuell information och sökning, trots att modellkörningen är extern. Scenario C innebär inte automatiskt andra logiska datakrav; däremot kan information och härledda representationer behöva placeras så att den lokala tjänsten kan använda dem under rätt skyddsvillkor. Om scenario D omfattar modellträning eller finjustering kan det dessutom kräva förvaltade tränings- och utvärderingsdataset med kända versioner och ursprung. Infrastrukturens prestandabehov behandlades i kapitel 5.

Den strategiska frågan är således inte vilken dataplattform som är mest modern, utan om organisationen kan försörja olika arbetslaster med relevant, tillräckligt aktuell och begriplig information. Behåll fungerande analysförmågor, vidareutveckla de dataflöden och metadata som begränsar återanvändningen och etablera nya sök- eller bearbetningsförmågor där behovet kan påvisas. Först när de konkreta kraven inte kan tillgodoses rimligt med befintliga lösningar finns anledning att överväga en större förändring av dataplattformsarkitekturen.

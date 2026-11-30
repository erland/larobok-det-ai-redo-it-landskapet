# 1. Vad är egentligen annorlunda med AI?

En tjänst som beräknar en avgift utifrån en fastställd regel och en tjänst som tolkar innehållet i ett dokument kan båda anropas via samma slags API. För användaren kan skillnaden vara liten. För den underliggande IT-miljön kan den vara betydande. Den första tjänsten utför en uttryckligen programmerad beräkning. Den andra kan använda en tränad modell som måste hållas tillgänglig, tillföras information och ges resurser för att bearbeta dokumentet. Dessutom behöver resultatets kvalitet bedömas på ett annat sätt.

Det är inte beteckningen AI som avgör om infrastrukturen måste förändras, utan egenskaperna hos den konkreta lösningen. Maskininlärning har länge använts i exempelvis prognoser, bildanalys och klassificering. Generativ AI och stora språkmodeller har gjort vissa av dessa egenskaper mer framträdande, men många av arkitekturfrågorna har äldre motsvarigheter.

## Från enbart programmerade regler till tränade modeller

I traditionell regelbaserad programvara uttrycks en stor del av funktionaliteten i programkod och konfiguration. När reglerna ändras ändras också programmet eller dess konfiguration. En maskininlärningsmodell fungerar delvis annorlunda. Vid träning av exempelvis neurala nätverk anpassas modellens parametrar utifrån data och ett mål för träningen. Vid användning bearbetar den tränade modellen nya indata för att exempelvis klassificera, förutsäga eller generera innehåll. [K001]

Programkod försvinner alltså inte. Kod behövs fortfarande för att ta emot anrop, förbereda indata, köra modellen och hantera resultat. Men en del av systemets beteende bestäms nu av en separat modellartefakt eller en externt tillhandahållen modell. En förändring av modellen kan därmed ändra funktionen även om applikationens egen kod inte har ändrats.

Detta skapar ett ytterligare beroende i IT-landskapet. Modellen behöver kunna identifieras, tillhandahållas och vid behov ersättas. I en egen driftmiljö kan det innebära att modellfiler, tillhörande konfiguration och kompatibla körmiljöer hanteras som sammanhängande leverabler. Vid extern konsumtion ligger delar av detta ansvar hos leverantören, medan organisationen behöver förstå vilka förändringar som kan ske i tjänsten och hur de påverkar den egna lösningen.

Konsekvensen är inte att alla organisationer behöver en separat modellplattform. Däremot behöver de ha en ordnad hantering av modellberoenden, på samma sätt som de redan hanterar beroenden till programbibliotek, databaser och externa tjänster.

## En annan profil på beräkningarna

Många konventionella IT-stöd ägnar en stor del av sin exekvering åt att hantera transaktioner, tillämpa regler, kommunicera med andra system och läsa eller skriva data. Moderna neurala nätverk utför däremot omfattande numeriska beräkningar. Många av operationerna kan utföras parallellt, vilket gör grafikprocessorer (GPU:er) och andra acceleratorer attraktiva för vissa arbetslaster. [K002] [K003]

Det finns två skilda resursfrågor. Den ena är hur snabbt själva beräkningarna kan utföras. Den andra är om modellens parametrar och temporära data ryms i tillgängligt minne och kan förflyttas tillräckligt snabbt till beräkningsenheterna. Mer beräkningskapacitet hjälper inte nödvändigtvis om minneskapaciteten eller dataöverföringen är flaskhalsen.

En liten modell för dokumentklassificering kan ha en resursprofil som befintliga servrar hanterar väl. En större språkmodell som ska betjäna många samtidiga användare kan däremot behöva en annan kombination av beräkningskapacitet, minne och specialiserad hårdvara. Båda lösningarna använder AI, men det vore missvisande att ge dem samma infrastrukturella krav.

Traditionell kapacitetsplanering behöver därför ibland kompletteras: antal virtuella servrar, processorkärnor och mängd arbetsminne beskriver inte alltid behovet tillräckligt väl. Man behöver också förstå vilken modell som ska köras, hur den körs och vilken prestanda som faktiskt krävs. Kapitlen om den fysiska infrastrukturen återkommer till konsekvenserna av detta.

## Från en begäran till en varierande mängd arbete

Även traditionella IT-system har ojämn belastning. En databasfråga kan exempelvis vara avsevärt tyngre än en annan. För generativa språkmodeller blir variationen emellertid ofta en direkt följd av hur funktionen arbetar.

Text representeras i en språkmodell som token, ungefär ord, orddelar eller andra textenheter. En modell som genererar text stegvis använder tidigare innehåll när nästa token beräknas. Längden på underlaget och den genererade texten påverkar därför arbetsmängden. I många språkmodeller kan nyckel- och värderepresentationer av tidigare token sparas för återanvändning i en så kallad KV-cache (nyckel- och värdecache). Minnesbehovet för denna cache varierar bland annat med sekvenslängd och antalet samtidiga sekvenser. [K002] [K003]

Tänk dig en dokumenttjänst som ena gången tolkar en kort text och nästa gång sammanställer innehållet i en omfattande handling. Antalet anrop är detsamma, men resursbehovet kan vara mycket olika. Om tjänsten dessutom används samtidigt av många personer kan köbildning och konkurrens om minnesresurser uppstå.

Därför räcker det inte alltid att ange antal användare eller anrop per sekund. För en generativ texttjänst kan även mängden in- och utgående token, samtidighet, svarstid till första token och den efterföljande genereringshastigheten behöva beaktas. En interaktiv tjänst och en nattlig dokumentbearbetning kan behöva olika optimering, även om de använder samma modell. MLCommons skiljer i sina prestandatester mellan olika belastningsscenarier och mätetal, såsom svarstid och genomströmning. [K004]

Dimensioneringen bör alltså utgå från representativa arbetslaster och mätbara tjänstekrav snarare än enbart modellstorlek eller genomsnittlig trafik. Samma princip gäller vid extern konsumtion: ansvaret för modellens fysiska kapacitet ligger då hos leverantören, medan organisationen behöver bedöma tjänstens kvoter, svarstider, tillgänglighet och kostnadsmodell.

## Information blir en del av funktionens kvalitet

Information har alltid varit central i IT-stöd. För maskininlärning tillkommer att en tränad modells beteende påverkas av den information som användes för att utveckla den, samtidigt som dess resultat kan bero på informationen den får vid användning. En oförändrad modell kan därför ge sämre resultat om egenskaperna hos de data den möter förändras. Även skillnader i hur data bearbetas vid träning respektive användning kan försämra resultatet. [K005]

Det är viktigt att skilja information som påverkar modellens parametrar från information som endast tillförs vid ett anrop. Att skicka ett dokument till en färdig modell för tolkning innebär inte i sig att modellen tränas om. Om dokumentet sparas eller används i en senare träningsprocess är en separat fråga om hur tjänsten är utformad och vilka villkor som gäller.

För organisationer som vill använda AI tillsammans med sin egen information uppstår därför nya eller förstärkta krav på att hitta, välja ut och leverera relevant information vid rätt tidpunkt. Ett dokument kan behöva tillgängliggöras tillsammans med uppgifter om ursprung, version och åtkomstvillkor. Utan sådana uppgifter blir det svårare att bedöma om underlaget är aktuellt, behörigt och lämpligt för uppgiften.

Det innebär inte att all information behöver flyttas till en ny dataplattform. Befintliga informationskällor kan ofta återanvändas genom kontrollerade åtkomstvägar. Det avgörande är att de kan leverera användbart underlag med den kvalitet, aktualitet och åtkomstkontroll som funktionen behöver. Data- och integrationsplattformarnas uppgift blir att möjliggöra detta, inte att samla all information på ett ställe oavsett behov.

## Ett korrekt utfört anrop är inte alltid ett korrekt resultat

Ett traditionellt regelbaserat system kan vara felaktigt programmerat eller få felaktiga indata. Men för många av dess funktioner kan man specificera ett entydigt förväntat resultat för ett bestämt fall. En maskininlärningsmodell gör i stället en bedömning utifrån inlärda samband. En generativ språkmodell kan formulera ett övertygande men sakligt felaktigt svar. NIST beskriver fenomenet som konfabulering, ofta kallat hallucination. [K006]

En språkmodell som beräknar sannolikheter behöver inte göra ett slumpmässigt urval. Även om samma svar kan reproduceras under givna förutsättningar är det inte därmed sakligt riktigt. Reproducerbarhet och riktighet är två olika egenskaper.

För arkitekturen innebär detta att teknisk funktion och resultatkvalitet behöver skiljas åt. En tjänst kan svara inom avtalad tid och utan tekniska fel, men ändå leverera ett resultat som inte bör användas. För funktioner där felaktiga resultat kan få betydande konsekvenser behöver lösningen därför möjliggöra lämplig kvalitetskontroll, avvisning eller annan hantering av osäkra resultat. Det kan också finnas behov av att identifiera vilken modellversion och vilket underlag som användes, med hänsyn till informationsskydd och lagringsbegränsningar.

Hos en myndighet kan exempelvis en modell hjälpa till att tolka ett underlag utan att få avgöra om ett formellt villkor är uppfyllt. Där villkoret går att uttrycka exakt kan en befintlig regelmotor fortfarande utföra kontrollen. Kombinationen av modellbaserad tolkning och uttryckliga kontroller kan vara mer ändamålsenlig än att ersätta hela funktionen med en modell.

Det handlar därmed inte om att överge deterministiska IT-stöd, utan om att avgränsa vilka funktioner som behöver modellbaserat beteende och vilka som fortsatt bör styras av uttryckliga regler.

## Vad betyder detta för IT-landskapet som helhet?

De olika egenskaperna kan sammanfattas som fem förändringskrafter. Tabellen anger möjliga arkitekturkonsekvenser, inte obligatoriska nyinvesteringar.

| Egenskap | Möjlig förändring av IT-landskapet |
|---|---|
| Tränade modeller som funktionsberoende | Hantering av modellversioner, kompatibilitet och förändringar i externa modelltjänster. |
| Numeriskt intensiva beräkningar | Anpassad beräknings- och minneskapacitet när mätningar visar behov. |
| Varierande arbetsmängd per anrop | Mer detaljerad kapacitetsstyrning, köhantering och prestandamätning. |
| Beroende av relevant information | Kontrollerad och aktuell dataförsörjning från befintliga eller nya informationskällor. |
| Resultat vars kvalitet måste bedömas | Tekniska förutsättningar för utvärdering, spårbarhet och kontrollerad resultathantering. |

Modellberoenden och resultatkvalitet återkommer framför allt i kapitel 8 och 10, beräkningsprofil och varierande arbetsmängd i kapitel 3–6, och informationsberoendet i kapitel 7 och 9. De fem förändringskrafterna samverkar. En större modell kan exempelvis förbättra kvaliteten i en viss uppgift men samtidigt öka resursbehovet. Ett mer omfattande, relevant informationsunderlag kan förbättra svaret men också öka belastningen och ställa högre krav på åtkomstkontroll. Det är sådana beroenden som gör AI till en arkitekturfråga snarare än enbart en fråga om inköp av teknik.

Samtidigt är flera av de föreslagna åtgärderna välkända: lösa kopplingar, kapacitetsmätning, versionshantering, kontrollerad åtkomst och testning. Det nya är ofta vilka resurser som ska styras, vilka beroenden som behöver hanteras och vad som måste mätas. Befintliga arkitekturprinciper behöver inte överges bara för att de tillämpas på en ny typ av komponent.

Med AI-beredskap avses i denna bok förmågan att tillgodose faktiska AI-relaterade IT-krav. Den omfattar både möjligheten att använda befintliga resurser och att etablera eller konsumera nya förmågor när behoven motiverar det. För att avgöra vilka delar av IT-stacken som påverkas behöver man först skilja mellan olika AI-arbetslaster och hur de tillhandahålls. Det är utgångspunkten för nästa kapitel.

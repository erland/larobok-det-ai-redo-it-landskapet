# 6. Infrastruktur- och applikationsplattformar

Att en organisation har tillgång till acceleratorer innebär inte att utvecklingsteamen har tillgång till en användbar beräkningsmiljö. Utrustningen måste kunna tilldelas rätt arbetslast, förses med kompatibel programvara och återanvändas när arbetslasten avslutas. På motsvarande sätt kan en organisation använda AI omfattande utan egen accelererad infrastruktur, men ändå behöva vidareutveckla sina applikationsplattformar. Plattformarnas uppgift blir att omsätta de tekniska resurserna i förmågor som kan användas på ett kontrollerat och förutsägbart sätt.

## Gemensamma förmågor snarare än en gemensam körmiljö

I denna bok avser infrastrukturplattformen de förmågor som tillhandahåller och fördelar beräkning, nätverk och lagring. Applikationsplattformen tillhandahåller körmiljöer och gemensamma tjänster för att driftsätta och driva programvara. Gränsen är inte absolut: en containerplattform kan exempelvis omfatta båda områdena. AI-plattformens modellspecifika förmågor behandlas separat i kapitel 8.

En etablerad plattformsarkitektur kan ofta återanvändas. Hantering av identiteter, driftsättningar, konfiguration, hemligheter, loggning och övervakning behövs även för AI-relaterade komponenter. CNCF beskriver interna plattformar som sammansatta förmågor som erbjuds genom en sammanhängande användarupplevelse, exempelvis självservicegränssnitt och projektmallar. [K034] Det perspektivet är särskilt användbart när underliggande resurser har olika tekniska egenskaper.

Det kan vara lämpligt att erbjuda en gemensam väg till en körmiljö, även när själva körningen sker på olika typer av noder, i olika kluster eller hos en extern leverantör. En sådan plattform kan standardisera hur resurser beställs, hur arbetslaster identifieras och hur användningen följs upp utan att göra alla resurser tekniskt likvärdiga. Att etablera en gemensam förmåga är därför inte samma sak som att samla alla arbetslaster i ett enda kluster.

## Från generella resursklasser till heterogena kapacitetsprofiler

I en miljö med egen AI-beräkning behöver resursbeskrivningen ibland bli mer detaljerad än antal processorkärnor och mängd systemminne. De egenskaper som beskrevs i kapitel 4 behöver kunna uttryckas så att plattformen faktiskt kan välja en lämplig körmiljö.

En kapacitetsprofil kan exempelvis ange acceleratortyp, tillgängligt acceleratorminne, kompatibla programbibliotek och vilka resurser som behöver finnas nära varandra. Den kan även beskriva en tillåten placering eller en särskild isoleringsnivå. För en mindre modell kan en generell CPU-profil fortfarande vara tillräcklig.

Kubernetes är ett exempel på en applikationsplattform där specialiserad hårdvara kan göras tillgänglig som en schemaläggningsbar resurs genom enhetspluginer. Noder behöver lämpliga drivrutiner och arbetslaster kan placeras på noder med rätt typ av accelerator. [K035] En motsvarande funktion kan tillhandahållas på andra sätt, exempelvis genom särskilda virtuella maskiner eller en separat beräkningsmiljö.

En container paketerar programvara och ger en viss avskiljning mellan processer, men eliminerar inte beroendet av underliggande hårdvara och drivrutiner. Plattformen behöver därför kunna upprätthålla en begränsad uppsättning testade kombinationer av värdmiljö och körmiljö. Annars riskerar uppdateringar av drivrutiner eller bibliotek att påverka flera team samtidigt. Det kan motivera separata nodpooler med olika uppdateringstakt, utan att för den skull kräva helt separata plattformar.

## Kapacitet som gemensam och begränsad resurs

Om många team behöver acceleratorer kan det vara mer ändamålsenligt att fördela en gemensam kapacitetsbas än att reservera utrustning permanent för varje projekt. Resursstyrningen behöver då göra skillnad mellan reserverad kapacitet, faktisk användning och efterfrågan som ännu inte kunnat tillgodoses.

En kvot anger en gräns för resursdisposition enligt plattformens regler. Kubernetes kan exempelvis begränsa det sammanlagda antalet acceleratorenheter som får begäras inom en namnrymd (namespace). [K036] Kvoten innebär inte i sig att resurserna finns lediga när de efterfrågas. En schemaläggare måste dessutom hitta en genomförbar placering. För vissa parallella jobb behöver flera resurser bli tillgängliga samtidigt; att de tilldelas en i taget kan innebära att kapacitet binds utan att arbetet kan börja.

Anta att två servrar har fyra acceleratorer vardera. En arbetslast som kräver fyra acceleratorer på samma server kan inte starta om det bara finns två lediga på vardera servern, även om fyra enheter är lediga sammanlagt. Plattformen behöver kunna ta hänsyn till sådana placeringskrav. Topologibaserad schemaläggning kan även beakta krav på närhet mellan noder, exempelvis inom ett rack. [K040] Det hypotetiska exemplet visar varför en total nyttjandegrad inte ensam beskriver användbar kapacitet.

En gemensam miljö behöver också hantera konkurrerande behov. Delning av en pool betyder inte att flera arbetslaster måste använda samma accelerator samtidigt. Sådan samtidig delning behöver bedömas separat utifrån teknikstöd, isolering och förutsägbar prestanda. Interaktiv inferens kan behöva kapacitet som är tillgänglig direkt, medan ett träningsjobb kan tillåtas vänta i kö. Om ett tidskritiskt jobb alltid får avbryta andra jobb kan däremot mycket beräkningsarbete gå förlorat. Prioritering, reserverad kapacitet och möjligheten att återuppta avbrutna jobb behöver därför bedömas tillsammans.

Köbaserad resursstyrning finns bland annat i Kueue, som prövar arbetslasters tillträde utifrån kvoter för olika resursvarianter och prioriteringsregler. Ett sådant tillträdesbeslut är inte detsamma som att alla processer faktiskt har placerats och startats. [K037] Specialiserade beräkningsmiljöer kan också använda jobbschemaläggare som Slurm, där exempelvis acceleratorer kan anges som resurser för ett jobb. [K039] Dessa är exempel på mekanismer, inte krav på vilka produkter organisationen ska välja.

## Skalning behöver ske på rätt nivå

En applikationsplattform kan redan ha stöd för automatisk skalning. Vid AI-arbetslaster är frågan ofta inte om skalningsfunktionen behöver ersättas, utan om den reagerar på rätt signaler och om det går att tillföra den efterfrågade resursen tillräckligt snabbt.

Det är användbart att skilja mellan tre nivåer:

| Nivå | Vad förändras? | Möjlig begränsning |
|---|---|---|
| Applikation | Fler instanser av exempelvis ett API eller en dokumentbearbetare. | Underliggande modell-API eller annan tjänst kan redan vara fullt belastad. |
| Modellkörning | Fler instanser som tillhandahåller inferens. | Modellens starttid, acceleratorminne och tillgängliga resurser. |
| Infrastruktur | Fler noder eller mer reserverad beräkningskapacitet. | Fysisk kapacitet, leveranstid eller tillgång till rätt resurser hos leverantören. |

Vid modellkörning kan kölängd eller pågående arbete vara mer relevanta signaler än CPU-belastning. Kubernetes stöder exempelvis horisontell skalning baserad på egna mätvärden, förutsatt att de görs tillgängliga för skalningsfunktionen. [K038] Valet av mätvärde behöver dock utgå från den faktiska flaskhalsen. Fler applikationsinstanser kan i annat fall bara öka trycket på en redan överbelastad modelltjänst. När ytterligare kapacitet inte kan tillföras behövs kontrollerad överbelastningshantering, exempelvis genom att applikationen eller en gemensam tjänst begränsar inflödet, köar uppgifter eller avvisar anrop.

Skalning är inte heller momentan. Modellhämtning och initiering kan fördröja den tidpunkt då ny kapacitet kan ta emot anrop, som beskrevs i kapitel 5. En tjänst med strikta svarstidskrav kan därför behöva hålla en del kapacitet startklar, medan sällan använda arbetslaster kan tillåtas vänta. Plattformen bör stödja olika sådana strategier snarare än att tillämpa samma skalningspolicy på alla AI-tjänster.

## Självservice inom tydliga ramar

När AI-arbetslaster introduceras genom enskilda beställningar av servrar och specialkonfigurationer riskerar ledtiderna att bli långa och miljöerna svåra att förvalta. Självservice innebär här att ett team kan begära en godkänd kapacitetsprofil eller körmiljö genom ett etablerat gränssnitt, med regler som tillämpas i samband med beställningen. Det är en vidareutveckling av en befintlig plattformsförmåga, inte nödvändigtvis en ny AI-produkt. [K034]

En myndighet kan exempelvis erbjuda en utvecklingsmiljö med en mindre accelerator, begränsad giltighetstid och tillgång endast till godkända informationskällor. En produktionsmiljö med högre tillgänglighetskrav kan ha andra godkännanderegler och reserverade resurser. Båda kan erbjudas genom samma självservicegränssnitt. Självservice behöver således inte innebära att utvecklingsteam får obegränsad rätt att skapa resurser eller flytta information.

Det som bör standardiseras är främst gränssnittet till förmågan, tillåtna konfigurationer och hur ansvaret fördelas. Om varje projekt måste förstå och administrera hela acceleratorstacken försvinner en stor del av plattformens värde. Samtidigt bör specialiserade arbetslaster inte tvingas in i en generell mall som döljer nödvändiga tekniska egenskaper.

## När är en separat miljö motiverad?

Valet behöver göras utifrån arbetslastens krav, inte enbart utifrån att den klassificeras som AI. Fyra möjliga arkitekturalternativ är:

| Alternativ | När det kan vara lämpligt |
|---|---|
| Befintlig plattform oförändrad | Ordinarie applikationskomponenter, extern inferens eller lokala modeller, när befintliga resursprofiler och tjänsteegenskaper räcker. |
| Utökad befintlig plattform | Behov av nya kapacitetsprofiler, acceleratorer, köhantering eller anpassad skalning, men gemensamma drift- och skyddskrav. |
| Separat beräkningsmiljö | Särskilda krav på samordnad beräkning, teknisk kompatibilitet, isolering eller oberoende livscykel som inte kan tillgodoses rimligt i befintlig miljö. |
| Externt tillhandahållen körmiljö | Behov av kapacitet eller förmågor som inte motiverar egen etablering, förutsatt att tjänsten uppfyller organisationens krav. |

Alternativen kan kombineras. En befintlig applikationsplattform kan exempelvis köra verksamhetsnära komponenter medan en särskild miljö hanterar träning. Det gemensamma plattformsgränssnittet kan ändå ge teamen en sammanhängande väg till respektive förmåga. Hybrid drift behöver inte innebära en identisk teknisk stack överallt. Det som bör kunna återanvändas är i första hand relevanta gränssnitt, arbetslastbeskrivningar och principer för åtkomst, driftsättning och uppföljning. Fullständig portabilitet mellan miljöerna bör bara eftersträvas när den ger konkret nytta.

I scenario A är en ny lokal beräkningsplattform normalt inte motiverad av själva modellkörningen. I scenario B kan applikationsplattformens stöd för varierande belastning och sammansatta tjänster vara viktigare än acceleratorhantering. Scenario C kan motivera kompletterande resursprofiler i befintliga miljöer. I scenario D kan en specialiserad beräkningsmiljö vara det enklaste sättet att hantera stora samordnade jobb. För varje alternativ behöver krav på isolering och rådighet prövas; dessa fördjupas i kapitel 10.

Det viktiga är att inte förutsätta att alla arbetslaster kan beskrivas och fördelas med samma resursprofiler. Heterogen kapacitet är inte ny, men AI kan göra den mer betydelsefull för fler team. En organisation som redan har ändamålsenlig självservice, resursstyrning och stöd för varierande arbetslaster har en god utgångspunkt. När dessa förmågor räcker bör de återanvändas. En ny plattform bör väljas först när nyttan motiverar kostnaden och lösningen sammantaget är mer ändamålsenlig än att återanvända eller vidareutveckla befintliga plattformar.

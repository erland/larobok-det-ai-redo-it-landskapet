# 10. Säkerhet, robusthet och digital suveränitet

En AI-tjänst kan vara tekniskt tillgänglig, ha god beräkningskapacitet och ändå vara olämplig att använda. Den kan ge en obehörig aktör tillgång till information, lämna ett felaktigt beslutsunderlag eller vara beroende av en modell som leverantören plötsligt ändrar. Säkerhet och robusthet behöver därför bedömas för hela kedjan från användare och information till modell och mottagande IT-stöd, inte enbart för den miljö där modellen körs.

## Tillitsgränser förändras

Etablerade principer för informationsklassning, minsta privilegium, segmentering och autentisering gäller även för AI. NIST:s zero trust-arkitektur utgår från att nätverksplacering eller ägande inte ensamt är tillräckligt för att ge en aktör tillit. [K062] Att en modell körs i den egna datorhallen innebär följaktligen inte att den ska ha fri åtkomst till interna system.

Det som kan förändras är antalet och placeringen av tillitsgränser. En AI-lösning kan samla information från flera källor, överföra delar av den till en modelltjänst och därefter använda modellens resultat för att initiera andra anrop. Varje övergång behöver bedömas utifrån vilken information som får passera, vilken aktör som får använda den och vilka effekter som får uppstå.

En särskild risk med språkmodeller är att information som hämtas för bearbetning kan påverka modellens instruktioner. Så kallad indirekt promptinjektion kan exempelvis uppstå när innehållet i ett dokument förändrar hur modellen beter sig. Varken RAG eller finjustering eliminerar i sig denna risk. [K063] Ett dokument som får läsas behöver alltså inte vara betrott som källa till instruktioner.

Detta får konkreta konsekvenser för arkitekturen. Modellen bör inte vara den komponent som ensam avgör om information får lämnas ut eller en verksamhetsåtgärd får utföras. Sådana beslut måste verkställas av kontroller vars funktion inte är beroende av modellens tolkning. Skyddet behöver prövas även när modellen påverkas av opålitligt innehåll; ett filter eller en instruktion till modellen är inte en tillräcklig tillitsgräns. [K063] Kapitel 9 beskriver de integrationskontrakt och behörighetsmekanismer som behövs för detta.

## Skydd genom hela informationskedjan

Befintliga informationssäkerhetskrav behöver tillämpas även på de representationer och mellanresultat som AI-arbetslaster skapar. En informationsklassning av källdata är inte tillräcklig om det saknas kontroll över förfrågningar, sökresultat, modellresultat, cachar, agenttillstånd och loggar. Kombinationen av flera uppgifter kan dessutom vara mer skyddsvärd än de enskilda uppgifterna.

Organisationen behöver veta var information faktiskt behandlas, vilka komponenter som kan lagra den och vilka som kan få åtkomst. För externa tjänster behöver även leverantörens behandling, underleverantörer och villkor för eventuell användning av information för andra ändamål klarläggas. Vid egen drift behöver motsvarande kontroll omfatta exempelvis temporär lagring, modellservering och administrativ åtkomst. Samma klassningsmodell kan användas, men den måste tillämpas på de nya informationsflödena.

Kryptering under överföring och lagring är fortsatt viktig. Den löser däremot inte ensam frågan om vilken information en tjänst får behandla: en vanlig modell behöver kunna bearbeta en användbar representation av sina indata. Att organisationen förvaltar krypteringsnycklarna betyder därför inte automatiskt att leverantören saknar tillgång till information under körning. Bedöm även isoleringen mellan arbetslaster, exempelvis när flera team använder samma modellservering eller acceleratorpool. NCSC rekommenderar åtkomstkontroll och lämplig separation av miljöer med känslig information. [K068]

Anta att en myndighet använder en extern modell för att sammanfatta interna dokument. Ett alternativ är att tillåta endast dokument i en viss informationsklass och att minimera de uppgifter som skickas. Ett annat är att köra modellen i en mer avgränsad miljö. Vilket som är lämpligt avgörs av den faktiska behandlingen och skyddsbehovet, inte av att en lösning betecknas som lokal eller molnbaserad.

## Modeller blir en del av den tekniska leveranskedjan

AI tillför artefakter och beroenden som behöver omfattas av etablerad leveranskedjesäkerhet. Modellvikter, modellkonfigurationer, inferensbibliotek och data för finjustering kan ha olika ursprung och förändringstakt. NCSC:s internationellt framtagna riktlinjer för säker AI-utveckling betonar kontroll av leveranskedjan, dokumentation och skydd av både modeller och data. [K064]

En organisation som redan har en förmåga att godkänna och distribuera programvaruartefakter bör undersöka om denna kan användas även för modellartefakter. Den kan behöva kompletteras med metadata om ursprung, licens, användningsbegränsningar och koppling till utförd utvärdering. Kontroll mot en betrodd kryptografisk hash kan verifiera filens integritet, men inte modellens beteende eller användningsvillkor. Modeller och träningsdata behöver även skyddas mot obehöriga ändringar och, där de är skyddsvärda, mot åtkomst eller informationsutvinning via modellens gränssnitt. [K068]

Externa modelltjänster ger en annan ansvarsfördelning. Organisationen kan sakna möjlighet att själv inspektera eller återställa modellen. Då blir tillgänglig information om ändringar, leverantörens säkerhetsarbete och möjligheten att begränsa eller avbryta användningen viktiga. Kapitel 8 beskriver modellregistrets och utvärderingens roll. Det tvärgående kravet är att dessa förmågor ingår i organisationens förändrings- och incidenthantering, inte att en ny process byggs vid sidan av den befintliga.

## Spårbarhet utan onödig informationsspridning

När en modell föreslår en åtgärd som sedan verkställs i ett annat IT-stöd behöver det gå att följa kedjan. Traditionella revisionsloggar kan behöva kompletteras med uppgifter om vilken modellversion som användes, vilken tjänst som gjorde anropet, vilket underlag som refererades och vilka kontroller eller godkännanden som föregick åtgärden. När en extern tjänst inte exponerar exakt modellversion behöver denna begränsning vara känd.

NCSC lyfter övervakning av systembeteende och indata samt säker hantering av uppdateringar som delar av AI-systemets drift. [K065] Det innebär inte att allt innehåll bör kopieras till loggar. Fullständig loggning av förfrågningar och svar kan skapa en ny koncentration av känslig information. Tekniska mätvärden, referenser till skyddat underlag och selektiv innehållsloggning kan vara olika delar av en ändamålsenlig lösning. Behörigheter, bevarande och gallring behöver utformas för respektive typ av logg.

Spårbarhet ska heller inte förväxlas med möjligheten att exakt återskapa ett modellresultat. Modellversion, konfiguration och underlag kan ge bättre förutsättningar att förstå vad som inträffat, men ett nytt anrop behöver inte ge samma svar. Vid behov måste det faktiska resultat som låg till grund för en åtgärd kunna bevaras på ett kontrollerat sätt.

## Robusthet innebär mer än att modellen svarar

Etablerad kontinuitetsplanering utgår från verksamhetens behov av att återuppta funktioner och återställa information efter störningar. [K066] För AI-baserade tjänster behöver återställningen också omfatta de modellberoenden, informationskällor och externa funktioner som krävs för en användbar tjänst.

En AI-tjänst kan vara otillgänglig på grund av kapacitetsbrist, nätverksavbrott eller leverantörens anropsgränser. Den kan också fortsätta svara men ge resultat som inte längre uppfyller kvalitetskraven. Tekniska hälsokontroller räcker inte för att upptäcka alla sådana försämringar. Utvärderingsförmågan i kapitel 8 blir därför även en del av robustheten.

Gemensamma plattformstjänster kan förbättra kontrollen men samtidigt skapa gemensamma feldomäner. Två olika modeller bakom samma gateway kan exempelvis båda bli otillgängliga när gatewayen fallerar. Redundans behöver bedömas för hela tjänstekedjan, inklusive identitetstjänster, dataförsörjning och nätverk. En reservmodell behöver vara prövad för både uppgiften och informationsskyddet (se kapitel 8).

För en verksamhetskritisk tjänst kan det vara bättre att tillfälligt stänga av AI-funktionen och fortsätta med ett traditionellt arbetsflöde än att automatiskt byta till en oprövad modell. För mindre kritiska tjänster kan väntan eller begränsad funktion vara acceptabel. Dessa alternativ kan minska behovet av dyr duplicering av AI-infrastruktur.

Återställningsplanen behöver skilja på artefakter som kan hämtas eller återskapas och sådana som måste säkerhetskopieras. Ett sökindex kan ibland byggas upp från ursprunglig information, men tiden för omindexering måste då rymmas inom tjänstens återställningskrav. En egen finjusterad modell eller ett pågående agentflöde kan kräva att särskilda artefakter respektive tillstånd bevaras. För externa tjänster behöver motsvarande återställningsförmåga bedömas utifrån vad leverantören faktiskt tillhandahåller. Prova återställning av hela tjänsten mot verksamhetens mål för återställningstid och acceptabel informationsförlust, inte enbart att enskilda komponenter går att starta.

## Digital suveränitet som praktisk rådighet

Digital suveränitet används här i betydelsen organisationens förmåga att bestämma över sin information, sina tekniska beroenden och möjligheten att fortsätta verksamheten. Den är inte liktydig med att äga all hårdvara. En organisation kan äga servrarna men vara beroende av externa drivrutiner, licenser, modellvikter, uppdateringar eller specialistkompetens.

Tre frågor bör hållas isär:

- **Informationsrådighet:** Vem får behandla informationen, under vilka villkor och i vilka miljöer?
- **Operativ rådighet:** Kan organisationen övervaka, begränsa, ändra och vid behov avbryta tjänstens användning?
- **Strategisk rådighet:** Kan organisationen inom acceptabel tid och kostnad ersätta beroenden eller flytta tjänsten?

För svenska myndigheter behöver dessa bedömningar också omfatta tillämpliga krav på exempelvis sekretess, dataskydd och säkerhetsskydd. IMY beskriver att även åtkomst till personuppgifter lagrade inom EU/EES kan utgöra en tredjelandsöverföring. Det förutsätter enligt de kriterier IMY redovisar bland annat att en aktör vars behandling omfattas av GDPR gör uppgifterna tillgängliga för en annan personuppgiftsansvarig eller ett personuppgiftsbiträde i tredjeland (eller en internationell organisation). [K067] Datalagringens geografiska placering är därför inte den enda relevanta uppgiften. En konkret rättslig prövning av tjänsten kan inte ersättas av en teknisk arkitekturprincip.

Portabilitet bör bedömas på flera nivåer. Det kan vara möjligt att flytta programkoden men inte modellvikterna, eller att exportera dokument men behöva bygga om ett modellberoende sökindex. En praktisk exitplan bör därför identifiera vad som går att exportera, vad som måste återskapas, vilka rättigheter som krävs och hur en ersättande tjänst ska verifieras. För kritiska beroenden bör planen prövas i praktiken, inklusive tillgång till kompetens, installationsunderlag och nödvändiga licenser. Det är inte nödvändigt att hålla dubbla kompletta miljöer i drift för varje AI-tjänst.

## Anpassa skydd och rådighet efter behovet

I referensscenario A ligger tyngdpunkten på informationsflöden och kontroll av tjänsteleverantören. Scenario B kan medföra större krav på sammanhängande behörighetskontroll och spårbarhet, särskilt när verktyg kan förändra verksamhetsinformation. Scenario C innebär ett större eget ansvar för modellartefakter, körmiljö och återställning. I scenario D blir beroenden till specialiserad kapacitet mer betydelsefulla; vid omfattande träning tillkommer skydd och bevarande av träningsartefakter. Scenarierna säger inget i sig om informationens skyddsvärde eller tjänstens kritikalitet.

Det första steget är därför inte att etablera en separat säkerhetsplattform för AI. Det är att kontrollera om befintliga säkerhets-, kontinuitets- och styrningsförmågor täcker den nya kedjan av information, modeller och åtgärder. Där de inte räcker behöver kontrollpunkter, återställningsförmågor eller leverantörsvillkor kompletteras. Det är de faktiska riskerna och konsekvenserna av ett avbrott eller felaktigt resultat som ska avgöra förändringen.

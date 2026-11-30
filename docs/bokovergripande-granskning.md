# Bokövergripande kvalitetsgranskning – revision 28

Datum: 2026-11-30. Underlag: verifierad revision 27, godkänd bokplan, innehålls-canon, samtliga 13 textavsnitt, källregister och tidigare versionsbundna granskningsprotokoll.

## Samlad bedömning

Manuskriptet är internt redaktionellt godkänt för publiceringsförberedelser. Det behåller den strategiska faktaboksprofilen, målgruppen och avgränsningen (IT för AI, inte AI för IT eller verksamhetsutveckling). Ingen ny del, inre illustration eller teknikkatalog har införts. De fyra referensscenarierna är jämförelseprofiler, inte en mognadstrappa.

## Röd tråd och kapitelansvar

| Kapitel | Bedömning | Åtgärd |
|---|---|---|
| 0 | Syfte, målgrupp, avgränsning och läsanvisning stämmer; förtydligad tyngdpunkt och delrubriker. | Korrigerat och omgranskat |
| 1 | Fem förändringskrafter ger en tydlig grund; nytt samband mellan krafter och kapitel. | Korrigerat och omgranskat |
| 2 | Arbetslast skiljs från leveransmodell; RAG görs uttryckligen valfritt, hanterad drift placeras efter ansvar. | Korrigerat och omgranskat |
| 3 | Rack, effekt, kyla och PUE avgränsade; HPC förklaras, räkneexempel korrekta. | Korrigerat och omgranskat |
| 4 | CPU/GPU/minne, parallellitet och dimensionering; effekt-/energimätning preciserad. | Korrigerat och omgranskat |
| 5 | Tre trafikslag och lagringsmönster tydligt skilda från logisk dataförsörjning. Överföringsexempel korrekt; behålls. | Oförändrat |
| 6 | Resursprofiler, köer, kvoter och skalningsnivåer skiljs från modellservering. Placeringsexempel korrekt; behålls. | Oförändrat |
| 7 | Aktualitet, semantik, index och återanvändning täcker dataförsörjning utan plattformsproduktkrav. Behålls. | Oförändrat |
| 8 | Modellförvaltning, gateway, utvärdering och orkestrering; reservvägsresonemang koncentrerat till kapitel 10. | Korrigerat och omgranskat |
| 9 | API, MCP, identitet och verksamhetskontroller; återförsök behandlas utifrån integrationskonsekvenser, inte upprepning av orkestrering. Behålls. | Oförändrat |
| 10 | Skydd, kontinuitet, suveränitet och rättslig avgränsning kompletterar tidigare mekanismer; riktad återkontroll. Behålls. | Oförändrat |
| 11 | Matrisen täcker stacken; ansvar och placering särskiljs konsekvent. Inga nya standard- eller produktkrav. | Korrigerat och omgranskat |
| 12 | Krav, mätning, beslut, investeringshorisont och ekonomi knyts samman; kalkyl verifierad. | Korrigerat och omgranskat |

## Tematisk täckning

- Del I etablerar modellberoenden, numeriska beräkningar, varierande arbete, informationsberoende och resultatkvalitet. Kapitel 2 omsätter egenskaperna i arbetslaster och ansvarsfördelning.
- Del II skiljer fysisk placering, beräkning/minne och dataförflyttning. Del III skiljer resurs- och applikationsförmågor, logisk dataförsörjning, modellspecifik livscykel och kontrollerad systemintegration.
- Kapitel 10 äger säkerhets- och kontinuitetsavvägningar, kapitel 11 sammanför scenarierna och kapitel 12 omsätter identifierade begränsningar i beslut. Viss kort återkoppling till scenarierna i varje lager bevaras avsiktligt för läsning per arkitekturområde.
- Teknik- och leveransval är separata; befintlig förmåga prövas före nyetablering. Inga ogrundade generella krav på GPU, särskild AI-plattform, vektordatabas eller MCP.

## Källor och faktakontroll

Samtliga 70 registrerade källor används och är unika; inga saknade eller oanvända käll-ID. 66 faktaposter med tidigare verifieringsstatus; 72 URL-destinationer bevarade. Åtta särskilt relevanta källor återkontrollerade i denna omgång: K004, K025, K034, K060, K063, K067, K069, K070. Tidigare samma-dag-granskningar används för övriga; ingen påstådd ny fullständig extern granskning av alla 70. Se `faktakontroll.md` för åtkomst- och fulltextbegränsningar. K004 justerad för effekt/energi. Inga nya externa fakta eller källor.

Kontrollerade räkneexempel: 10 × 10 kW = 100 kW; 2 × 30 = 60 kW; PUE 130/100 = 1,3 och 240/200 = 1,2; parameterrepresentation 16/8/4 GB; 2 × 24 = 48 GB; 30/12 kräver minst 3 instanser (4 med bortfall av en); 320/120 ≈ 2,67 GB/s ≈ 21,3 Gbit/s; 4 lediga acceleratorer fördelade på två servrar kan inte uppfylla 4 på samma server; brytpunkt 600 000/(3−1) = 300 000 uppgifter, båda kostar 900 000 kr. Inga exempel framställs som marknadspris eller universell dimensionering.

## Avvägningar och kvarstående publiceringsarbete

- Endast nödvändiga språkliga, strukturella och semantiska korrigeringar. Terminologitabellen och källpolicyn har städats; källregistrets URL-destinationer är oförändrade.
- Delrubriker anges i inledningen för orientering; kapitelordning och exportstruktur bevaras. Tabellernas kolumnstruktur har kontrollerats, men läsbarheten hos den breda matrisen i kapitel 11 måste provas i PDF och EPUB.
- Omslag, faktisk export, navigations- och layoutgranskning samt länkprovning i exportfiler återstår. Inte oberoende faktagranskning eller juridisk prövning.

## Kontroller och omfattning

Textavsnitt före: 19 151 ord (enkel blankstegsbaserad räkning, inklusive rubriker/tabeller/hänvisningar). Efter: 19 341 ord. Källregistret räknas inte med.

Alla textavsnitt slutlästa; käll-ID, tabellkolumner, huvudrubriker och de angivna räkneexemplen kontrollerade programmatiskt. Ändrade kapitel omgranskas med versionsbundna protokoll; projektets deterministiska kontroller körs vid revisionscommit och efter ompaketering.

# 12. Att förbereda IT-landskapet för AI

Det svåraste strategiska valet är inte nödvändigtvis vilken AI-teknik organisationen ska investera i, utan vilka investeringar som bör göras innan behoven är fullt kända. Att vänta tills varje arbetslast är specificerad kan skapa långa ledtider. Att bygga en komplett AI-miljö i förväg kan i stället binda kapital och kompetens till förmågor som aldrig efterfrågas.

Ett AI-redo IT-landskap behöver därför inte vara färdigutbyggt. Det behöver kunna utvecklas i takt med att kraven blir tydligare, utan att varje nytt behov leder till ett separat tekniskt landskap.

## Börja med kravbilden, inte teknikvalet

Referensscenarierna A–D i kapitel 2 och 11 gör det möjligt att resonera om framtida behov utan att förutsätta att all AI ska köras på samma sätt. En organisation behöver bedöma vilka typer av arbetslaster som är sannolika, vilka som är strategiskt viktiga och vilka informationsflöden som är tillåtna. Krav på kvalitet, svarstid, tillgänglighet och maximal acceptabel kostnad behöver också beskrivas. Jämför först alternativ som uppfyller de bindande kraven. En högre kostnad kan vara motiverad av exempelvis kontinuitet eller rådighet; sådana värden försvinner om beslutet reduceras till en prisjämförelse.

Det är viktigt att skilja mellan ett behov som redan finns, en trovärdig framtida efterfrågan och en teknisk möjlighet som organisationen ännu inte har något användningsfall för. De tre kategorierna motiverar olika stora åtaganden. Ett krav på att viss information ska kunna bearbetas i egen avgränsad miljö kan exempelvis motivera egen inferens, men säger inte i sig något om behovet av omfattande träningskapacitet.

Kartlägg därefter befintliga förmågor mot jämförelsematrisen i kapitel 11 och identifiera de faktiska begränsningarna. Om informationsförsörjningen tar månader att etablera är det inte säkert att mer modellkapacitet kortar ledtiden. Om verksamhetsfunktioner endast är åtkomliga via användargränssnitt kan kontrollerad exponering av dessa funktioner ge större handlingsutrymme än att införa ett nytt verktyg för agentorkestrering.

För varje konstaterad begränsning bör beslutsunderlaget ange vilket krav som inte uppfylls, vilka arbetslaster som berörs och vilken mätning eller annan evidens bedömningen bygger på. Pröva om förmågan kan behållas, vidareutvecklas, nyetableras eller konsumeras externt. Om ett behov ännu inte kan beläggas kan beslutet vara att avvakta med anskaffningen och ange vad som skulle utlösa en ny prövning. Dokumentera även beroenden, ansvar och villkor för omprövning. På så sätt blir målarkitekturen ett underlag för prioritering i stället för en önskelista över teknik.

## Vad bör göras nu, förberedas eller avvakta?

Förändringar med nytta i flera realistiska scenarier är ofta lämpliga att prioritera. Det gäller särskilt sådant som har lång ledtid eller gör det lättare att byta leveransmodell senare. Men även en generell förbättring behöver vägas mot andra angelägna IT-behov. AI är inte i sig ett tillräckligt investeringsmotiv.

| Tidpunkt | Exempel på strategisk inriktning | Motiv och villkor |
|---|---|---|
| Nu | Förbättra kontrollerad informationsåtkomst, integrationskontrakt, identiteter och uppföljning där det finns konstaterade brister. | Användbart i flera scenarier och ofta även för andra IT-stöd. |
| Nu | Etablera en godkänd väg till behövda modelltjänster och en förmåga att bedöma kvalitet, kostnad och informationsskydd. | Gör det möjligt att pröva arbetslaster under kontrollerade former; återanvänd befintliga lösningar. |
| Förbered | Utred fysisk kapacitet, upphandlingsledtider, kompetens, möjliga körmiljöer och villkor för byte av leverantör. | Lång ledtid kan motivera tidig planering, utan att kapaciteten omedelbart anskaffas. |
| Förbered | Prova lokal eller hyrd modellkörning i begränsad omfattning där ett realistiskt behov finns. | Skapar underlag för dimensionering, driftansvar och kostnadsbedömning. |
| Avvakta | Stora acceleratorpooler, omfattande datorhallsanpassningar, fullständiga träningsmiljöer och parallella plattformar. | Genomför när efterfrågan, krav och alternativ ger ett tillräckligt starkt investeringsunderlag. |

Tidpunkterna är inte absoluta. Om en myndighet har ett nära förestående krav på egen behandling kan egen inferens vara den första prioriteringen, i lokal eller hyrd miljö beroende på kraven. Om elanslutning eller fysisk anpassning har en längre ledtid än det förväntade behovet kan även ett kapacitetsprojekt behöva starta tidigt. Förberedelser kan då bestå i att säkra handlingsalternativ i stället för att omedelbart köpa all beräkningsutrustning.

## Ekonomin förändras med leveransmodellen

En extern AI-tjänst kan ha kostnader per användare, anrop, token eller reserverad kapacitet. Hyrd beräkningsinfrastruktur kan debiteras efter exempelvis resurstid, lagring och trafik. Egen infrastruktur har kostnader för bland annat utrustning, anläggning, energi, licenser, drift och kompetens. FinOps Foundation beskriver hur dessa olika kostnadsformer kan ingå i samma ekonomiska uppföljning av AI. [K069]

Det är missvisande att jämföra priset för en extern modelltjänst med enbart inköpspriset för en GPU. Jämförelsen bör avse totalkostnaden över en gemensam tidsperiod och en likvärdig tjänst, inklusive dataförsörjning, integration, säkerhetsåtgärder, reservkapacitet, förvaltning och avveckling. För befintliga resurser behöver man dessutom skilja mellan redan tagna kostnader och de kostnader som faktiskt förändras genom beslutet. Vid fleråriga investeringar behöver anskaffning, återanskaffning och löpande kostnader jämföras över samma kalkylperiod, med hänsyn till när kostnaderna uppstår och eventuellt restvärde. Att använda ledig kapacitet kan vara fördelaktigt men kan också tränga undan andra arbetslaster.

Ett användbart komplement till totalkostnaden är kostnaden per resultat som uppfyller tjänstens kvalitetskrav. Tokenpris och kostnad per inferensanrop kan ge tekniskt värdefulla mått, men är inte tillräckliga om olika modeller kräver olika antal anrop eller ger olika andel användbara svar. FinOps Foundations vägledning om enhetsekonomi skiljer mellan resursbaserade och verksamhetsorienterade kostnadsmått. [K070] Kostnaden för godkända resultat behöver omfatta även misslyckade försök, återförsök och eventuell kompletterande bearbetning inom den valda systemgränsen. [K069]

### Ett hypotetiskt investeringsbeslut

Anta att två alternativ uppfyller samma krav på kvalitet, informationsskydd och tillgänglighet. För en förenklad jämförelse antas den externa tjänsten ha en tillkommande kostnad på 3 kronor per slutförd uppgift. Egen inferens antas ha en årlig fast tillkommande kostnad på 600 000 kronor och en rörlig kostnad på 1 krona per slutförd uppgift. Med slutförd uppgift avses här ett resultat som uppfyller de gemensamma kvalitetskraven; kostnaden för eventuella misslyckade försök antas ingå i beloppen. Den fasta kostnaden avser en jämförbar årskostnad inklusive nödvändiga kapacitetsinvesteringar, och den externa tjänsten antas sakna fasta tillkommande kostnader. Kostnader som är identiska för alternativen har utelämnats. Beloppen är konstruerade och representerar inte marknadspriser.

Vid 100 000 uppgifter per år blir kostnaderna 300 000 respektive 700 000 kronor. Vid 400 000 uppgifter blir de 1,2 miljoner respektive 1 miljon kronor. Den matematiska brytpunkten är 300 000 uppgifter per år, eftersom prisskillnaden på 2 kronor per uppgift då täcker den fasta kostnaden.

Det innebär inte att egen inferens alltid blir billigare över denna volym. Exemplet förutsätter att den egna kapaciteten räcker för hela belastningen utan ytterligare investeringar, att de rörliga kostnaderna är konstanta och att priser och kvalitetsnivåer är oförändrade samt att uppgifternas resursbehov är jämförbart över volymintervallet. I verkligheten kan kapacitetsbehovet öka i steg. Belastningstoppar, krav på redundans och förändrade modeller kan förskjuta brytpunkten. En ekonomisk analys behöver därför omfatta låg, förväntad och hög efterfrågan samt konsekvensen av att antagandena inte infrias.

## Energi och nyttjandegrad som beslutsparametrar

Egen beräkningskapacitet innebär att organisationen behöver bedöma både effektbehov och energi över tid. Effekt avgör bland annat om en installation ryms inom befintliga fysiska begränsningar. Energianvändningen påverkas av hur resurserna belastas över tid och av annan IT-utrustning, såsom nätverk och lagring, samt stödutrustning för exempelvis kylning. IEA:s rapport Energy and AI beskriver dessa delar av datorhallens energianvändning. [K014]

En lägre energiförbrukning per uppgift kan samtidigt kombineras med en högre total energiförbrukning när antalet uppgifter ökar. Följ därför både total energi och energi per godkänt resultat, med jämförbara systemgränser och mätperioder, inklusive energin för misslyckade försök. Vid extern konsumtion kan energidata vara svårare att få på motsvarande detaljnivå. En utebliven uppgift ska inte tolkas som noll energianvändning.

Nyttjandegraden måste också bedömas i relation till tjänstekraven. Kapacitet som ser outnyttjad ut kan vara en avsiktlig reserv för belastningstoppar eller fel. Målet är inte högsta möjliga nyttjandegrad utan en rimlig balans mellan resurskostnad, kvalitet och robusthet.

## En stegvis förflyttning med beslutspunkter

En möjlig förflyttningsordning är att först etablera en krav- och förmågebild, därefter undanröja hinder i det befintliga landskapet och sedan verifiera en begränsad tjänstekedja. Resultatet av verifieringen används för att avgöra om gemensamma plattformsförmågor behöver utökas eller om ytterligare kapacitet är motiverad.

En provmiljö bör ge beslutsunderlag även utanför den rena modellprestandan. Mät exempelvis svarstid under representativa belastningsmönster, kvalitet, informationsflöden, tillgänglighet vid fel, kostnad och driftarbete. MLPerf Inference använder definierade belastningsscenarier och kvalitetsmål för att möjliggöra jämförbara prestandamätningar. [K004] Sådana benchmarkresultat kan stödja ett urval av alternativ men ersätter inte provning av organisationens faktiska tjänstekedja. Jämför samma benchmarkscenario och kvalitetskrav; ett genomströmningsvärde för satsvis inferens säger inte i sig vilken svarstid en interaktiv tjänst kan ge.

Inför större åtaganden bör det finnas tydliga villkor för nästa investering. En gemensam AI-förmåga kan motiveras när flera IT-stöd har samma verifierade behov och en gemensam lösning ger rimlig nytta jämfört med förvaltningskostnaden. En större inferensmiljö kan motiveras när nuvarande eller förväntad belastning inte kan hanteras till acceptabla villkor. En specialiserad träningsmiljö behöver i sin tur motiveras av konkreta träningsbehov. Pröva först om en begränsad utökning, hyrd kapacitet eller extern tjänst kan möta kraven. När flera investeringar konkurrerar bör den begränsning som hindrar prioriterade arbetslaster väga tyngre än antalet nya tekniska förmågor som kan införas.

Besluten behöver också omprövas. Ett tillfälligt pilotarrangemang ska inte automatiskt bli permanent, och gemensamma förmågor som inte längre används bör kunna avvecklas. Namngivna ansvariga, uppföljningsbara krav och en tidpunkt för omprövning gör det lättare att undvika att teknikval stelnar till långsiktiga beroenden. Förändringar kan behöva genomföras parallellt när ledtiderna kräver det; ordningen är ett beslutsstöd, inte en universell projektplan.

## Ett AI-redo landskap är en förmåga att förändras

Det är inte mängden ny teknik som avgör om ett IT-landskap är redo för AI. Avgörande är om organisationen kan tillhandahålla de tekniska förmågor som olika arbetslaster behöver, med acceptabel kvalitet, säkerhet, kostnad och rådighet.

För många behov är det viktigaste att göra befintlig information och funktionalitet tillgänglig på ett kontrollerat sätt. För andra är specialiserad beräkningskapacitet eller egen modellkörning en nödvändig del av arkitekturen. Det strategiska arbetet består i att skilja dessa behov åt, bevara det som fungerar och investera där en förändring faktiskt undanröjer en begränsning.

En hållbar målbild är därför inte en färdig och oföränderlig AI-stack. Det är ett sammanhängande IT-landskap som kan ta emot nya arbetslaster, anpassa sina förmågor och ompröva tidigare vägval utan att varje förändring kräver en ny teknisk grund.

# 3. Datorhallar, energi och kylning

En datorhall kan ha gott om lediga rackplatser men ändå sakna möjlighet att ta emot ett nytt beräkningskluster. Begränsningen kan vara hur mycket el som kan levereras till ett enskilt rack, hur snabbt värmen kan föras bort eller vilken last golvet tål. Omvänt kan en organisation införa omfattande AI-funktionalitet utan att behöva bygga om sin datorhall alls.

För att förstå skillnaden behöver man bedöma den fysiska konsekvensen av de arbetslaster som faktiskt ska placeras i hallen. Det är inte antalet AI-tjänster i verksamheten som avgör datorhallens utformning.

## Från ledig rackplats till användbar kapacitet

I datorhallar har man länge behövt planera för såväl utrymme som el och kylning. AI introducerar inte dessa frågor, men tätt installerade acceleratorservrar kan göra effekt och värme till de dominerande begränsningarna. IEA beskriver i rapporten *Energy and AI* från 2025 hur ökad användning av accelererade servrar bidrar till högre effekttäthet och hur utbyggnaden av elförsörjningen kan ha längre ledtider än själva datorhallsutbyggnaden. [K014]

Ett enkelt hypotetiskt exempel visar varför det spelar roll. Anta att en hall har tio lediga rackplatser. På varje plats kan elförsörjningen leverera 10 kW IT-effekt och kylningen föra bort motsvarande värme. En ny installation behöver 60 kW, fördelat på två rack om 30 kW vardera.

Hallen har då på papperet tillräckligt med rackplatser och en sammanlagd lokal kapacitet på 100 kW, men kan inte utan vidare ta emot de två racken. Kapaciteten finns på fel plats. Om utrustningen tillåter det skulle en jämnare fördelning över sex rack kunna vara ett alternativ. Om beräkningssystemet måste installeras i två integrerade rack behövs i stället en förändring av infrastrukturen eller en annan placering. Exemplet förutsätter att hallens gemensamma el- och kylsystem också har tillräckliga marginaler; siffrorna är inte rekommenderade dimensioneringsvärden.

Den praktiska frågan blir därför hur mycket effekt och kylkapacitet som är användbar på en viss plats, under givna drifts- och redundanskrav. En sammanlagd kapacitetsuppgift för hela hallen räcker inte. Även rackdjup, kabeldragning, vikt och möjligheten att transportera utrustningen till installationsplatsen kan begränsa en tät installation. [K015]

## Elförsörjning – dimensionera hela kedjan

Effekt, mätt i kilowatt (kW), anger hur snabbt energi används. Energi, mätt i kilowattimmar (kWh), anger hur mycket som används över en tidsperiod. En hall kan ha låg årlig energianvändning men ändå sakna kapacitet för en kortvarig belastningstopp. Både varaktig belastning och snabba effektvariationer behöver därför bedömas.

Elförsörjningen behöver bedömas som en kedja: från nätanslutning och eventuell transformator till ställverk, avbrottsfri kraftförsörjning (UPS), lokal eldistribution och rack. Reservkraftens förmåga behöver också ingå om arbetslasten kräver fortsatt drift vid avbrott. Det hjälper inte att uppgradera eldistributionen vid racken om den gemensamma matningen inte kan leverera den efterfrågade effekten.

Särskilt för stora samordnade beräkningsjobb kan belastningen förändras snabbt när många acceleratorer går mellan olika faser i arbetet. Sådana samtidiga effektförändringar kan ställa andra krav på elsystemet än arbetslaster där individuella servrars belastningsvariationer till stor del jämnar ut varandra. ASHRAE lyfter detta som en särskild fråga vid modernisering för tät infrastruktur för AI och högpresterande beräkningar (HPC). [K015] Det är däremot inte en egenskap som ska förutsättas för varje AI-arbetslast.

Uppgifter om nominell effekt behöver därför kompletteras med utrustningens elektriska krav och representativa belastningsprofiler. Ett medelvärde över en längre period kan dölja korta toppar. Begränsning av effektuttag eller förskjutning av flexibla batchjobb kan ibland vara ett sätt att använda befintlig kapacitet bättre. Det förutsätter att åtgärden inte försämrar prestanda eller tillgänglighet under den nivå verksamheten behöver. Sådana styrmöjligheter ersätter inte elektrisk dimensionering och skyddskoordination.

Vid en eventuell utbyggnad är det viktigt att tidigt undersöka vilka kapacitetsökningar fastighetsägaren och elnätsägaren kan tillhandahålla, och med vilken framförhållning. En större nätanslutning bör dock inte beställas bara med hänvisning till den allmänna tillväxten av AI. Det krävs ett lokalt behovsunderlag.

## Kylning – från luft till kombinerade lösningar

Nästan all elektrisk effekt som IT-utrustningen förbrukar i datorhallen måste hanteras som värmeavgivning. Ju högre effekt som koncentreras till en begränsad yta, desto svårare kan det bli att föra bort värmen med befintlig luftkylning. Begränsningen kan uppstå både i själva servern, i racket och i hallens gemensamma kylsystem.

En traditionell luftkyld hall leder sval luft till utrustningens intag och för bort uppvärmd luft. Genom att separera till- och frånluftsflöden och undvika att varm luft återcirkulerar kan en befintlig hall ofta användas bättre. Högre effekttäthet innebär inte automatiskt att vätskekylning behövs; utrustningens kylkrav och den faktiska kapaciteten avgör.

När luftkylningen inte räcker eller blir olämplig finns flera lösningar. ASHRAE beskriver bland annat följande tekniker för tät beräkningsinfrastruktur. [K016]

| Kylprincip | Vad förändras? |
|---|---|
| Luftkylning | Värmen förs bort med luft. Befintliga luftflöden kan optimeras eller förstärkas. |
| Bakdörrsvärmeväxlare | Värmen från rackets utgående luft överförs till en vätska vid racket. |
| Direkt vätskekylning (direct-to-chip) | Kylplattor leder värme från exempelvis processorer och acceleratorer till en cirkulerande vätska. |
| Immersionskylning | Kompatibel utrustning placeras i en elektriskt isolerande vätska som tar upp värmen. |

Vätskekylning av processorer innebär inte nödvändigtvis att all luftkylning kan avvecklas. Andra komponenter kan fortfarande avge värme till luften. En kombination av luft- och vätskekylning kan därför vara ändamålsenlig när en befintlig hall ska anpassas till vissa tätare installationer. [K015]

En vätskekyld installation behöver dessutom betraktas som ett sammanhängande system. I många lösningar används en kylvätskedistributionsenhet (CDU, coolant distribution unit) för att överföra värme mellan utrustningens kylkrets och en annan kylkrets. Vätskan behöver cirkuleras och övervakas. Rör, kopplingar, avstängningsmöjligheter, läckagedetektering och underhåll behöver hanteras. [K016] Värmen måste sedan föras bort från byggnaden eller nyttiggöras på annat sätt. Att installera en vätskekyld server löser alltså inte i sig hallens kylbehov.

För kritiska IT-stöd behöver tillräcklig kylkapacitet finnas även när komponenter fallerar eller tas ur drift för underhåll, i enlighet med miljöns tillgänglighetskrav. En ny kylkrets får inte bli en gemensam felpunkt som samtidigt slår ut den nya beräkningskapaciteten och befintlig IT-drift. Det behöver prövas tillsammans med elförsörjningen, inte som ett separat utrustningsinköp.

## Energi, vatten och värmeåtervinning

Ett vanligt mått på datorhallens energieffektivitet är PUE (power usage effectiveness): hallens totala energianvändning dividerad med IT-utrustningens energianvändning under samma period och med jämförbara mätgränser. [K017]

Om IT-utrustningen använder 100 MWh och hallen totalt använder 130 MWh är PUE 1,3. Om IT-användningen senare ökar till 200 MWh och den totala användningen blir 240 MWh sjunker PUE till 1,2. Hallens stödsystem använder mindre energi per enhet IT-energi, men deras absoluta energianvändning har i exemplet ökat från 30 till 40 MWh. Även den totala energianvändningen har ökat. Ett lägre PUE innebär därför inte nödvändigtvis lägre energiförbrukning eller effektivare AI-beräkningar.

För att bedöma en AI-installation behöver energimåtten också relateras till den nytta som beräkningarna levererar, till exempel antal godtagbara dokumentbearbetningar vid en given kvalitetsnivå. En snabbare server med högre momentant effektuttag kan i vissa fall använda mindre energi för att slutföra samma arbete. Det måste mätas, inte antas.

Klimatet på installationsplatsen och vald metod för värmeavgivning påverkar möjligheterna till frikyla, vattenbesparing och värmeåtervinning. En sluten vätskekrets vid servern betyder inte automatiskt att hela anläggningen har låg vattenförbrukning; den yttre värmeavgivningen kan fortfarande använda avdunstning. Omvänt kan torr kylning minska det direkta vattenbehovet, men valet kan påverka elbehov och kylkapacitet beroende på klimat och driftsförhållanden. Högre användbar temperatur på överskottsvärmen kan underlätta värmeåtervinning om det finns en mottagare med passande temperaturkrav och efterfrågan. [K016]

Värmeåtervinning är alltså en möjlighet, inte ett givet resultat av vätskekylning. Valet av lösning behöver bedömas utifrån lokala förutsättningar. Samlad ekonomi och investeringsprioritering behandlas i kapitel 12.

## När behöver den egna datorhallen förändras?

De fyra referensscenarierna från kapitel 2 ger olika utgångspunkter för beslut om fysisk infrastruktur.

| Scenario | Datorhallens huvudsakliga konsekvens |
|---|---|
| A. Extern AI-konsumtion | Modellberäkningens fysiska kapacitet tillhandahålls externt. Normalt inget direkt behov av en AI-specifik ombyggnad i den egna hallen. |
| B. Verksamhetsintegrerad AI | Egna komponenter för information och integration kan öka behovet av vanlig IT-kapacitet. Lokalt utförda stöduppgifter, exempelvis dokumentindexering, kan också kräva ytterligare beräkningskapacitet. |
| C. Egen inferens | Pröva om befintlig el, kylning och rackkapacitet räcker för de konkreta modellerna och tjänstekraven. Omfattningen varierar. |
| D. Omfattande egen AI-beräkning | Vid placering i egen hall behöver tätare installationer, effektprofil och expansionsmöjligheter särskilt undersökas. En specialiserad zon eller annan anläggning kan vara motiverad. |

Även en reglerad myndighet som behöver egen kontroll över modellkörningen kan överväga hyrd fysisk kapacitet, om informationsskydd och andra krav tillåter det. Egen inferens och ägande av en datorhall är två skilda beslut.

För en befintlig hall bör den första åtgärden vara att kartlägga faktiskt tillgänglig effekt och kylning per rack och zon, inklusive kvarvarande kapacitet vid de fel- och underhållssituationer som redundansen ska täcka. Det behöver kopplas till förväntade arbetslaster och utrustningens tekniska specifikationer. Om en begränsning finns kan den hanteras genom omplacering, utökad eldistribution, riktade kylåtgärder eller genom att placera den aktuella arbetslasten i en annan miljö. ASHRAE:s vägledning om modernisering och integrerad design betonar samordning mellan el, kyla och byggnadens fysiska förutsättningar. [K015] [K018]

En större förändring kan motiveras när den befintliga anläggningen inte kan utökas på ett säkert och ändamålsenligt sätt. Då är det ofta mer relevant att jämföra en avgränsad högdensitetszon, hyrd kapacitet och nybyggnad än att förutsätta att hela hallen ska byggas om. Om framtida efterfrågan är osäker kan man reservera utrymme och utbyggnadsvägar för el och kyla utan att installera all utrustning redan nu. Vid arbete i en befintlig produktionsmiljö måste ändringen också kunna genomföras utan oacceptabel påverkan på den drift som redan finns.

Det förändrade synsättet består framför allt i att knyta datorhallens kapacitetsplanering närmare planeringen av de faktiska beräkningssystemen. För att göra det behöver man förstå hur servrar, acceleratorer och minne kan kombineras för att uppnå den efterfrågade kapaciteten. Det behandlas i nästa kapitel.

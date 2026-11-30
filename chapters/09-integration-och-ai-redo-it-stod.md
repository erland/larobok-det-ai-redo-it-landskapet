# 9. Integration och AI-redo IT-stöd

Ett IT-stöd kan vara väl integrerat med andra system utan att vara lätt att använda från en AI-agent. Det kan exempelvis ha ett gränssnitt som förutsätter att anropen kommer i en bestämd ordning, att den anropande applikationen känner till verksamhetens regler och att varje integration har konstruerats för ett på förhand känt ändamål.

När en modell i stället kan påverka vilka funktioner som anropas och i vilken ordning behöver vissa av dessa förutsättningar omprövas. Det betyder inte att den befintliga integrationsarkitekturen är föråldrad. Tvärtom blir flera etablerade principer viktigare.

## Från förutbestämda integrationer till återanvändbara funktioner

I en traditionell systemintegration kan ett utvecklingsteam på förhand bestämma vilka anrop som behövs i ett arbetsflöde. Med en AI-agent kan en del av valet av funktion och nästa steg göras under körning. Det mottagande systemet kan då inte utgå från att varje anrop följer en på förhand verifierad sekvens.

Skillnaden är inte absolut. Traditionella system kan också erbjuda dynamisk funktionalitet, och en AI-baserad lösning kan använda ett helt förutbestämt arbetsflöde. Förändringen blir framför allt betydelsefull när samma funktion ska kunna användas i flera sammanhang som inte är kända när integrationen etableras.

Ett IT-stöd blir mer användbart i sådana sammanhang om det erbjuder avgränsade funktioner med tydlig betydelse. En funktion för att hämta status för ett ärende är exempelvis lättare att återanvända än ett gränssnitt som kräver att konsumenten först återskapar flera steg i ett användargränssnitt. En funktion för att registrera en komplettering kan på motsvarande sätt kapsla in kontroller som annars måste utföras av varje anropande system.

Lös koppling innebär här inte att konsumenten är oberoende av gränssnittets betydelse. Den innebär att IT-stödet kan förändra sin interna implementation utan att konsumenten måste anpassas, så länge överenskommet beteende bevaras. En agent behöver fortfarande förstå vad funktionen gör och vilka konsekvenser ett anrop har.

## API:er som grund för AI-integration

Befintliga API:er är en naturlig utgångspunkt. Ett väldefinierat HTTP-API kan exempelvis beskrivas med OpenAPI, som tillhandahåller en maskinläsbar beskrivning av operationer, parametrar, datatyper och säkerhetskrav. [K054] En sådan beskrivning ger en grund för att bygga verktyg som en AI-lösning kan använda, men upprätthåller inte i sig säkerhetskraven.

För modellbaserade konsumenter räcker det emellertid inte alltid att gränssnittet är tekniskt väldefinierat. Betydelsen av varje funktion måste också framgå: vilket verksamhetsobjekt den avser, när den är lämplig att använda, vilka förutsättningar som gäller och om anropet förändrar något i omvärlden.

Det är därför ofta lämpligt att exponera verksamhetsnära funktioner i stället för att tillgängliggöra alla interna API-operationer för en agent. En befintlig tjänst för ärendehantering kan behöva ett smalare verktygsgränssnitt för en viss uppgift, utan att dess underliggande API förändras.

Förmågan att hitta, förstå och återanvända godkända gränssnitt blir också viktigare. En organisation som redan har en fungerande API-katalog, tydliga ägare och versionshanterade kontrakt har goda förutsättningar. En komplettering kan vara att beskriva vilka operationer som får erbjudas som AI-verktyg och under vilka villkor. Att automatiskt publicera alla API:er som verktyg är däremot inte ett ändamålsenligt mål.

## MCP som kompletterande integrationsmekanism

Model Context Protocol (MCP) är ett protokoll för kommunikation mellan AI-nära klienter och servrar som tillhandahåller bland annat verktyg. Protokollet beskriver hur en klient kan få information om tillgängliga verktyg och anropa dem med strukturerade argument. [K055]

En MCP-server kan exempelvis exponera ett verktyg för att hämta ärendestatus genom att använda ett befintligt ärende-API. Varje AI-lösning behöver då inte utveckla en egen adapter till det underliggande API:et; anpassningen finns i MCP-servern. Samma MCP-server kan, om dess kontrakt och behörighetsmodell passar, användas av flera klienter.

MCP och API:er konkurrerar alltså inte nödvändigtvis om samma ansvar. API:et kan vara det förvaltade gränssnittet till verksamhetsfunktionen, medan MCP blir ett kompletterande sätt att göra funktionen tillgänglig för AI-lösningar. En organisation kan också använda vanliga API-anrop direkt om den redan har ändamålsenliga verktygsadaptrar.

MCP standardiserar delar av kommunikationen, inte verksamhetssemantiken. Två verktyg som båda hämtar ärendestatus kan fortfarande använda olika definitioner av status. MCP ställer krav på bland annat validering och åtkomstkontroll, men avgör inte vilka ärenden en användare får läsa eller vilka verksamhetsvillkor som gäller. [K055] Dessa frågor måste hanteras i den faktiska integrations- och säkerhetsarkitekturen.

En gemensam förmåga att förvalta och tillgängliggöra MCP-servrar kan vara motiverad när flera team behöver återanvända samma verktyg. För ett fåtal avgränsade integrationer kan en enklare adapter räcka. Återanvänd befintlig API-hantering där den fyller samma behov. Stöd för MCP behöver inte innebära en ny fullständig integrationsplattform.

## Behörighet och kontroll där åtgärden utförs

En agent som bara sammanställer information har andra konsekvenser än en agent som kan ändra ett ärende, skicka ett meddelande eller initiera en betalning. Skillnaden behöver synas i de funktioner som exponeras, inte bara i instruktionerna till modellen.

Anta att en myndighet vill erbjuda en assistent som hjälper handläggare att förbereda kompletteringar i ärenden. Ett lämpligt integrationskontrakt kan ge assistenten tillgång till att hämta tillåtna ärendeuppgifter och lämna ett utkast till komplettering. En separat funktion registrerar den slutliga kompletteringen efter att relevanta villkor och eventuellt godkännande kontrollerats. Det mottagande IT-stödet upprätthåller sina egna verksamhetsregler även om ett modellgenererat anrop är felaktigt.

En syntaktiskt korrekt begäran är inte samma sak som en tillåten åtgärd. OWASP:s vägledning för AI-agenter betonar avgränsade behörigheter, kontroll av modellgenererade anrop och oberoende validering av åtgärder. [K056] Även kontroller som implementeras i integrationslagret måste utformas så att de inte kan kringgås genom en alternativ anropsväg. Vid konsekvensrika åtgärder kan ett godkännande behöva knytas till den aktuella aktören, operationen, objektet och parametrarna. Den utförande komponenten behöver kontrollera att godkännandet fortfarande gäller och inte kan återanvändas för en annan åtgärd. [K056]

Agentidentitet handlar om att kunna identifiera den tekniska aktör som anropar ett system och vid behov den person eller organisation som aktören företräder. En assistent som arbetar för en inloggad handläggare behöver inte ha samma åtkomst som en självständigt körd tjänst. I det första fallet kan delegerad behörighet behövas, i det andra en avgränsad tjänsteidentitet med eget mandat.

Befintlig identitetsinfrastruktur kan ofta återanvändas. OAuth-tokenutbyte enligt RFC 8693 är ett exempel på en mekanism som kan stödja delegering och token för en mottagande tjänst. [K057] Det kräver stöd och lämpliga policyer i den aktuella miljön; tokenutbyte innebär inte automatiskt att behörigheten blir korrekt avgränsad. MCP:s auktorisationsspecifikation för HTTP förbjuder att servern vidarebefordrar klientens token till ett bakomliggande API. Om servern använder OAuth mot det bakomliggande API:et behöver den en separat token avsedd för detta. [K058] [K060] Det väsentliga är att behörigheten begränsas till avsedd mottagare och uppgift samt att det går att härleda vem eller vad som agerat.

## Händelser som komplement till funktionsanrop

En AI-arbetslast behöver inte initieras av en användares fråga. En verksamhetshändelse kan exempelvis signalera att ett dokument tillkommit eller att ett ärende har ändrat status. En konsument kan då initiera analys utan att det publicerande IT-stödet behöver känna till vilken AI-modell eller applikation som utför den.

Händelsedriven integration är inte ny. En befintlig händelseplattform kan ofta återanvändas. CloudEvents är ett exempel på en gemensam beskrivning av händelsedata som underlättar interoperabilitet mellan olika producenter och konsumenter. [K059] Den fastställer inte verksamhetsregler för en händelse eller vilka åtgärder en konsument får vidta.

Händelser lämpar sig särskilt väl för att signalera att något har inträffat. Ett API eller ett verktyg kan i sin tur användas för att hämta aktuella uppgifter eller begära en avgränsad åtgärd. De två integrationssätten kan därför komplettera varandra. En händelse som levereras flera gånger får inte oavsiktligt medföra att samma verksamhetsåtgärd upprepas. CloudEvents gör det möjligt att identifiera dubbletter genom kombinationen av händelsens källa och identifierare, men förhindrar inte i sig dubbel bearbetning. [K061] Vid behov måste mottagande funktioner hantera upprepade anrop så att avsedd verksamhetseffekt inte upprepas; se även kapitel 8 om återförsök.

## Vad behöver förändras i integrationslandskapet?

För referensscenario A kan befintliga gränssnitt vara tillräckliga om den externa tjänsten inte ska nå verksamhetssystem. Scenario B kan däremot motivera gemensam verktygsexponering, förbättrade API-kontrakt och delegerad åtkomst. Scenario C och D medför inte i sig ytterligare krav på dessa förmågor: en lokalt körd modell som endast analyserar tilldelade data kan ha mindre integrationsbehov än en extern agent med omfattande systemåtkomst.

En lämplig förflyttning kan därför börja med de verksamhetsfunktioner som flera konsumenter behöver använda. Om de redan har ändamålsenliga API:er och tillräcklig behörighetskontroll kan de behållas. Om semantik, åtkomst eller konsekvenser är otydliga behöver kontrakten och vid behov de verkställande kontrollerna vidareutvecklas. En gemensam verktygskatalog eller MCP-förmåga kan etableras när återanvändning motiverar det.

Den avgörande egenskapen hos ett AI-redo IT-stöd är inte att det har en AI-modell eller ett MCP-gränssnitt. Det är att information och funktionalitet kan användas av nya typer av konsumenter utan att verksamhetsregler, behörighet och ansvar förloras. Det är också en egenskap som har värde för IT-landskapet oberoende av AI.

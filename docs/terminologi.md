# Terminologi

| Term | Definition/avgränsning | Primärt kapitel |
|---|---|---|
| AI-beredskap | Förmåga att tillgodose faktiska AI-relaterade IT-krav; inte liktydigt med egen AI-infrastruktur. | 1 |
| AI-arbetslast | Beräknings- och dataarbete som utförs för en AI-funktion. | 2 |
| Inferens | Användning av en tränad modell för att generera resultat. | 2 |
| AI-plattform | Gemensamma tekniska förmågor för att tillhandahålla och hantera AI. | 8 |
| Token | Textenhet i modellens representation, exempelvis ord eller orddel. | 1 |
| KV-cache | Sparade nyckel- och värderepresentationer från uppmärksamhetsberäkningar för återanvändning under modellkörning (nyckel- och värdecache). | 1 |
| Konfabulering | Generering av felaktigt eller ogrundat innehåll; ofta kallat hallucination. | 1 |
| Finjustering | Anpassning av en tränad modell genom ytterligare träning. | 2 |
| RAG | Generering med information som hämtas från separat källa. | 2 |
| Embedding | Numerisk representation av innehåll, exempelvis för semantisk sökning. | 2 |
| AI-agent | I boken: modellbaserad funktion som kan påverka arbetsgången och välja verktygsanrop. | 2 |
| Batchinferens | Modellkörning för en mängd uppgifter där genomströmning och sluttid kan prioriteras framför interaktiv svarstid. | 2 |
| Effekttäthet | Koncentration av effektuttag per rack eller yta; i kapitel 3 främst kW per rack. | 3 |
| HPC | High-performance computing; högpresterande beräkningar. | 3 |
| PUE | Förhållandet mellan anläggningens totala energianvändning och IT-utrustningens energianvändning för samma period och mätgränser. | 3 |
| CDU | Kylvätskedistributionsenhet som hanterar cirkulation och ofta värmeöverföring mellan kylkretsar. | 3 |
| Heterogen beräkningsinfrastruktur | Beräkningsmiljö med olika resurstyper, exempelvis CPU och acceleratorer. | 4 |
| HBM | High bandwidth memory; minnesteknik med hög bandbredd. | 4 |
| Kvantisering | Avbildning av modellvärden till färre möjliga värden, ofta med lägre bitbredd för att minska minnesbehov. | 4 |
| NPU | Neural processing unit; specialiserad beräkningsenhet för AI-arbetslaster, exempelvis i klientdatorer. | 4 |
| TPU | Tensor processing unit; Googles specialiserade accelerator för maskininlärning. | 4 |
| AllReduce | Kollektiv kommunikationsoperation där deltagarnas värden kombineras och resultatet blir tillgängligt för samtliga deltagare. | 5 |
| RDMA | Remote Direct Memory Access; överföring mellan minnesområden på olika servrar med begränsad CPU-medverkan i dataöverföringen. | 5 |
| RoCE | RDMA over Converged Ethernet; teknik för RDMA över Ethernet. | 5 |
| IOPS | Antal in- och utmatningsoperationer per sekund. | 5 |
| Infrastrukturplattform | Förmågor för att tillhandahålla och fördela beräkning, nätverk och lagring. | 6 |
| Applikationsplattform | Körmiljöer och gemensamma tjänster för driftsättning och drift av programvara. | 6 |
| Kapacitetsprofil | Beskrivning av en resurskombination och relevanta egenskaper eller placeringsvillkor. | 6 |
| Kvot | Gräns för tillåten resursdisposition; inte garanti för ledig fysisk kapacitet. | 6 |
| Självservice | Kontrollerad åtkomst till godkända plattformsförmågor via etablerade gränssnitt. | 6 |
| Data warehouse | Datalager främst avsett för strukturerad, bearbetad information för analys. | 7 |
| Datalake | Lagringsarkitektur som kan hantera data i varierande format och bearbetningsgrad. | 7 |
| Lakehouse | Arkitektur som kombinerar datalakens lagringsmodell med datalagerliknande hantering och analys. | 7 |
| CDC | Change data capture; fångst och förmedling av förändringar i källdata. | 7 |
| Hybridsökning | Kombination av text- och vektorsökning i kapitlets exempel. | 7 |
| Modellkatalog | Förteckning över tillgängliga modeller och modelltjänster, användningsvillkor och ansvar. | 8 |
| Modellregister | Teknisk förteckning över modeller och deras identifierbara versioner. | 8 |
| Modellservering | Tillgängliggörande av en modell som körbar inferenstjänst. | 8 |
| AI-gateway | Förmedling och styrning av anrop till modelltjänster. | 8 |
| MLOps/LLMOps | Arbetssätt och tekniska förmågor för utveckling, driftsättning och förvaltning av modeller respektive språkmodellbaserade lösningar. | 8 |
| Guardrails | Tekniska kontrollmekanismer för att begränsa oönskade beteenden eller användning; inte en garanti för korrekta resultat. | 8 |
| MCP | Model Context Protocol; protokoll för att bland annat beskriva och anropa verktyg från AI-nära klienter. | 9 |
| Agentidentitet | Identifierbar teknisk aktör och vid behov den part som aktören företräder. | 9 |
| Delegerad behörighet | Avgränsad befogenhet att agera för en annan part enligt tillämplig policy. | 9 |
| Tillitsgräns | Övergång där tillit, åtkomst eller behandling behöver bedömas och kontrolleras. | 10 |
| Indirekt promptinjektion | När externt innehåll som modellen bearbetar påverkar dess beteende på ett oavsiktligt eller oönskat sätt. | 10 |
| Digital suveränitet | I denna bok informationsmässig, operativ och strategisk rådighet över digitala beroenden. | 10 |

Definitionerna överensstämmer med boktextens avgränsningar efter bokövergripande granskning.

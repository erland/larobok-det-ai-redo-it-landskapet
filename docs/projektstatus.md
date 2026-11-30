# Projektstatus

Det AI-redo IT-landskapet – Erland Lindmark – version 0.1

Fas: manuskriptet bokövergripande granskat och korrigerat i revision 28. Inledningen och kapitel 1–12 godkända för fortsatt publiceringsarbete; omslag godkänt och infört i revision 29; export och verifiering av PDF/EPUB återstår.

| Kapitel | Titel | Status |
|---|---|---|
| 0 | Inledning | approved_auto |
| 1 | Vad är egentligen annorlunda med AI? | approved_auto |
| 2 | AI-arbetslaster och driftsättningsalternativ | approved_auto |
| 3 | Datorhallar, energi och kylning | approved_auto |
| 4 | Beräkningsinfrastruktur | approved_auto |
| 5 | Nätverk och lagring | approved_auto |
| 6 | Infrastruktur- och applikationsplattformar | approved_auto |
| 7 | Data- och analysplattformar | approved_auto |
| 8 | AI-plattformar | approved_auto |
| 9 | Integration och AI-redo IT-stöd | approved_auto |
| 10 | Säkerhet, robusthet och digital suveränitet | approved_auto |
| 11 | Alternativa målarkitekturer | approved_auto |
| 12 | Att förbereda IT-landskapet för AI | approved_auto |
| 99 | Källregister | Granskat (70 källor) |

Omslag godkänt och infört; inre illustrationer avstängda. Inledningen och kapitel 1–12 är internt redaktionellt godkända. Källorna för respektive kapitel har återkontrollerats; två kompletterande källor tillkom vid granskningen av kapitel 2 en vid granskningen av kapitel 4 och tre vid granskningen av kapitel 5 och en vardera vid granskningen av kapitel 6, 7 och 8 samt två vid granskningen av kapitel 9 och en vid granskningen av kapitel 10.

Nästa steg: exportera och verifiera PDF/EPUB. Bokövergripande granskning och riktad slutlig källkontroll dokumenteras i `docs/bokovergripande-granskning.md` samt `docs/faktakontroll.md`. K004, K014, K069 och K070 återkontrollerade vid granskningen av kapitel 12; kalkyl och jämförelsevillkor preciserade. Inga nya källor. Kapitel 11 bygger på referensscenarier A–D och tidigare källregister; K034 och K025 återkontrollerade vid granskningen. Inga nya käll-ID. K062–K067 återkontrollerade och K068 tillagd vid granskningen av kapitel 10. K054–K059 återkontrollerade; K060–K061 tillagda. K006 och K048–K052 återkontrollerade; K053 tillagd för återförsök och idempotens. K013 och K041–K046 återkontrollerade vid granskningen av kapitel 7; K047 tillagd för migrering av embeddingmodell. K034–K039 återkontrollerade vid granskningen av kapitel 6; K040 tillagd för topologibaserad schemaläggning. Endast färdiga eller pågående boktextfiler läggs i exportordningen; planerade kapitel finns i kapitelplanen.

Inledningen har genomgått en korrigeringsomgång och slutläsning. Versionsbundet granskningsprotokoll: `docs/reviews/00-inledning.json`.

Kapitel 1 har genomgått en korrigeringsomgång och slutläsning. Versionsbundet granskningsprotokoll: `docs/reviews/01-vad-ar-annorlunda-med-ai.json`.

Kapitel 2 har genomgått en korrigeringsomgång och slutläsning. Versionsbundet granskningsprotokoll: `docs/reviews/02-ai-arbetslaster-och-driftsattningsalternativ.json`.

Kapitel 3 har genomgått en korrigeringsomgång och slutläsning. Versionsbundet granskningsprotokoll: `docs/reviews/03-datorhallar-energi-och-kylning.json`.

Kapitel 4 har genomgått en korrigeringsomgång och slutläsning. Versionsbundet granskningsprotokoll: `docs/reviews/04-berakningsinfrastruktur.json`.

Kapitel 5 har genomgått en korrigeringsomgång och slutläsning. Versionsbundet granskningsprotokoll: `docs/reviews/05-natverk-och-lagring.json`.

Kapitel 6 har genomgått en korrigeringsomgång och slutläsning. Versionsbundet granskningsprotokoll: `docs/reviews/06-infrastruktur-och-applikationsplattformar.json`.

Kapitel 7 har genomgått en korrigeringsomgång och slutläsning. Versionsbundet granskningsprotokoll: `docs/reviews/07-data-och-analysplattformar.json`.

Kapitel 8 har genomgått en korrigeringsomgång och slutläsning. Versionsbundet granskningsprotokoll: `docs/reviews/08-ai-plattformar.json`.

Kapitel 9 har genomgått en korrigeringsomgång och slutläsning. Versionsbundet granskningsprotokoll: `docs/reviews/09-integration-och-ai-redo-it-stod.json`.

Kapitel 10 har genomgått en korrigeringsomgång och slutläsning. Versionsbundet granskningsprotokoll: `docs/reviews/10-sakerhet-robusthet-och-digital-suveranitet.json`.

Kapitel 11 har genomgått en korrigeringsomgång och slutläsning. Versionsbundet granskningsprotokoll: `docs/reviews/11-alternativa-malarkitekturer.json`.

Kapitel 12 har genomgått en korrigeringsomgång och slutläsning. Versionsbundet granskningsprotokoll: `docs/reviews/12-att-forbereda-it-landskapet-for-ai.json`.

Revision 28: kapitel 0, 1, 2, 3, 4, 8, 11 och 12 har korrigerats och godkänts på nytt; övriga fem textkapitel är oförändrade. Källregistret har fått korta länkar med oförändrade destinationer.

Revision 29: användarens godkända omslagsbild har införts byte för byte utan ny bildgenerering eller bildbearbetning.

Revision 30 (PUB-01): överfört korrigeringar från Modern dataarkitektur (PR #2–4) för fontconfig, TeX Gyre Pagella, PDF-rubriknumrering och innehållsförteckning, EPUB-rubriker och exportvalidering. EPUB-kontrollen kräver exakt kapitel 1–12. Build Preview körs även vid pull request; Inkscape installeras i båda byggflödena. Manuskript, källregister, granskningsprotokoll och omslag oförändrade. GitHub-bygge och visuell publiceringskontroll återstår.

Revision 31 (PUB-02): horisontella radavskiljare, tonad rubrikrad och luftigare tabeller i PDF och EPUB. PDF behåller Pandocs longtable och upprepade tabellrubriker; breda tabeller får mindre text och svensk avstavning. Manuskript, källregister, granskningsprotokoll och omslag oförändrade. Ordinarie GitHub-bygge och visuell slutkontroll återstår.

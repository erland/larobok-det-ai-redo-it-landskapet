# Kvalitetschecklista

## Gemensamt
- [x] Språk, ton och nivå/djup är konsekventa.
- [x] Begrepp och fakta motsäger inte canon.
- [x] Onödiga upprepningar och luckor är hanterade.

## Lärobok (`textbook`)
- [ ] Förkunskaper respekteras.
- [ ] Lärandemål och övningar matchar innehållet när boktypen kräver dem.
- [ ] Begrepp och svårighetsgrad utvecklas i rimlig ordning.

## Faktabok (`factbook`)
- [x] Ämnestäckning och faktadjup passar målgruppen.
- [x] Fakta, tolkning och osäkerhet hålls isär.
- [x] Käll- och faktakontroll är tillräcklig för ämnet.
- [x] Tidskänsliga uppgifter kontrollerade under kapitelarbetet och riktat vid helhetsgranskning samma datum; ny kontroll vid senare publicering.
- [x] Engagerande förenklingar är fortfarande sakligt korrekta.

## Teknik
- Ej tillämpligt: inga kodexempel i boktexten.
- [x] Versioner och antaganden är dokumenterade.

## Export (faktiska PDF-/EPUB-filer återstår)
- [x] `book.yaml` är komplett och kapitelordningen stämmer.
- [ ] Canonical markdown är validerad.
- [ ] Arbetsnoteringar från `docs/` exporteras inte av misstag.

## Gransknings- och godkännandegrind
Efter kapitelskrivning väljs manuell eller automatisk granskning. Vid automatisk granskning krävs dokumenterat resultat för: `language`, `structure`, `consistency`, `audience`, `sources`, `facts`, `illustrations`, `editorial`. Varje kontroll märks `passed`, `failed` eller `not_applicable` med motivering för käll- och faktakontroll som ej tillämpliga. Blockerande brister tillåter inte automatiskt godkännande. Gör högst två korrigeringsomgångar och rapportera kvarstående hinder.
Granskningsprotokoll finns i `docs/reviews/`, och `scripts/chapter_review.py` kontrollerar godkännandestatus mot kapitlets SHA-256. Kontrollera projektintegriteten efter revisionsuppdatering. Ett internt automatiskt godkännande är inte likvärdigt med oberoende faktagranskning.

## Projektspecifik redaktionell grind

1. Förklara grundbegrepp en gång i kapitel 1–2; hänvisa kort senare.
2. Ge varje frågeställning ett primärt kapitel. Kapitel 10 äger tvärgående säkerhet och robusthet; kapitel 12 äger samlad ekonomi och investeringsstrategi. Lokala konsekvenser behandlas där de behövs för förståelsen.
3. Beskriv traditionell teknik endast för att förklara skillnader och kontinuitet.
4. Härled varje förändringsbehov från en konkret egenskap eller arbetslast. Redovisa villkor och alternativ.
5. Förklara när befintlig infrastruktur och arkitektur räcker. Undvik att likställa AI-beredskap med egen GPU-infrastruktur.
6. Undvik produktkataloger, installationsanvisningar och versionsberoende detaljer som snabbt blir gamla.
7. Undvik utfyllnad, obligatoriska sammanfattningar och återkommande standardfraser. Ingen övnings- eller quizstruktur.
8. Skilj etablerade fakta, leverantörspåståenden, tekniska möjligheter och författarens arkitekturbedömningar.
9. Använd konkreta, korta hypotetiska scenarier där de tillför förståelse. Inga påståenden om en specifik myndighets interna IT-miljö utan belägg.
10. Granska varje nytt kapitel mot redan skrivna kapitel med avseende på upprepningar, terminologi och ansvarsfördelning. Stryk hellre än att fylla ut.

# Innehålls-canon

Svenska; strategisk teknisk faktabok; övergripande till medeldjup.

Ge läsaren insikt i vad som kan behöva förändras IT-mässigt för att möjliggöra AI-användning, varför och under vilka förutsättningar. Utgå inte från att AI kräver en ny teknisk stack: pröva om befintliga lösningar räcker. Förklara främst varför, sedan vad och endast i nödvändig omfattning hur.

AI-egenskaper → förändrade krav → påverkan på IT-landskapet → arkitekturalternativ → strategiska vägval.

Skilj på behålla, vidareutveckla, nyetablera, konsumera externt och avvakta. Klassificeringen är ett analysstöd, inte ett krav på identiska avsnitt i varje kapitel. Skilj också tekniska behov från val av leveransmodell: en ny förmåga kan tillhandahållas internt eller externt.

## Redaktionella regler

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

## Avgränsning

Prompt engineering, AI-assisterad programmering, AIOps, AI-assisterad drift, verksamhetsutveckling med AI, förändringsledning och utveckling av enskilda AI-applikationer ingår inte annat än som korta kravställande exempel. Driftbarhet hos AI-arbetslaster ingår däremot. Inga inre illustrationer; tabeller kan användas sparsamt när de ger bättre informationsdensitet.

## Referensscenarier från kapitel 2

- A. Extern AI-konsumtion: färdig tjänst eller externt modell-API för avgränsade uppgifter.
- B. Verksamhetsintegrerad AI: extern inferens med egen dataförsörjning, exempelvis RAG, och vid behov agenter.
- C. Egen inferens: modellkörning i egen eller hyrd infrastruktur.
- D. Omfattande egen AI-beräkning: storskalig inferens eller omfattande träning/finjustering i egen drift.

Scenarierna är hypotetiska jämförelsefall, inte en mognadstrappa eller ömsesidigt uteslutande kategorier. Använd dem vid behov för att villkora förändringskraven i kapitel 3–12 utan att upprepa definitionerna. Egen drift innebär inte nödvändigtvis egen fysisk datorhall.

# Källpolicy

## Syfte
Beskriv vilken källnivå boken behöver. Policyn används särskilt för faktaböcker och för aktuellt/omstritt innehåll.

## Grundkrav
- Primärkällor prioriteras när det är praktiskt och relevant.
- Aktuella påståenden ska verifieras nära skriv-/publiceringstillfället.
- Statistik ska ha källa, årtal och tydlig definition.
- Om trovärdiga källor skiljer sig ska skillnaden beskrivas sakligt.
- Osäkerhet får inte skrivas om till säker fakta.

## Projektets val
- Kravnivå: hög.
- Synliga referenser i boktext och gemensamt källregister: ja.
- Referensstil: stabila K-ID med korta klickbara länkar i källregistret.
- Tidskänsliga uppgifter kontrolleras nära publicering; daterade källor kan användas för beständiga mekanismer och historiska uppgifter.
- Prioritera primärkällor, tekniska standarder, myndighetsvägledning och dokumentation från ansvariga projekt. Leverantörsdokumentation används för mekanismer, inte som oberoende bevis för ekonomiska eller prestandamässiga fördelar.

## Anteckning
Källarbetsmaterial hör normalt hemma i `docs/faktakontroll.md` och ska inte exporteras som boktext av misstag.

## Gemensamt referensregister
- Använd bokövergripande käll-ID som `K001`, `K002` osv. Ett ID ska betyda samma källa i hela boken.
- Placera ett gemensamt register sist i boken och lista det i `book.yaml`; exempelvis `chapters/99-kallregister.md`.
- Formatera poster som `- **[K001]** Organisation, titel, datum. [Källa](https://...)` och hänvisa med `[K001]` i kapiteltext.
- Projektvalideringen flaggar saknade och dubblerade käll-ID. Kort, klickbar länktext föredras framför utskrivna långa adresser.
- Källreservationen ska vända sig till läsaren: ange tidsavgränsning och att analysen är författarens tolkning. Låt redaktionella instruktioner ligga kvar i `docs/`.

## Fastställda projektspecifika krav

Hög källnivå, synliga korta källhänvisningar och gemensamt källregister med stabila K-ID. Prioritera primärkällor och tekniska standarder, verifiera konkreta källor under skrivningen och ange datum/version för tidskänsliga fakta. Exempel på kandidater: ASHRAE, Uptime Institute, CNCF, NIST, MLCommons, IEA och relevanta leverantörers tekniska referensarkitekturer. Kandidaterna är inte verifierade bokreferenser ännu. Leverantörskällor ska kontextualiseras och jämföras vid behov.

# Příloha 4 — Klasifikační rozhodovací strom

Pomůcka k zařazení AI systému dle čl. 7 směrnice SM-AI-01 (verze 2.0). Výstupem je režim použití a soubor povinností. V pochybnostech rozhoduje Komise pro AI; platí nejpřísnější dotčený režim a **konzervativní přístup** — nejasný systém se posuzuje jako ZP, resp. jako vysoce rizikový.

## Krok 0 — Varování NÚKIB

> Jde o produkt/službu **DeepSeek**, nebo dochází k předávání dat do **ČLR / Hongkongu / Macaa** či ke vzdálené správě odtud?
> - **DeepSeek →** STOP (zákaz dle čl. 12.6; výjimka jen pro lokální open-source model bez komunikace se servery, mimo režim A, po schválení Komisí).
> - **ČLR →** v režimech A a B a pro osobní údaje STOP; jinak hodnocení rizik s úrovní hrozby „Vysoká" a rozhodnutí Komise.
> - **NE →** pokračuj na Krok 1.

## Krok 1 — Zakázané praktiky (čl. 5 Aktu o AI)

> Spadá systém mezi **zakázané praktiky** (manipulace, zneužití zranitelnosti, sociální scoring, rozpoznávání emocí na pracovišti, biometrická kategorizace, nekonsenzuální intimní obsah…)?
> - **ANO →** STOP. Pořízení/provoz **zakázán**.
> - **NE →** pokračuj na Krok 2.

## Krok 2 — Je to zdravotnický prostředek?

> Naplňuje **určený účel stanovený výrobcem** definici ZP/IVD (diagnostika, prevence, monitorování, predikce, prognóza, léčba, zmírnění nemoci…)? Posuzuje se podle **MDCG 2019-11 rev. 1**; dodavatel dodá písemné prohlášení.
> - **ANO →** režim **ZP** (Krok 3). Třída podle **pravidla 11** přílohy VIII MDR: software poskytující informace pro diagnostická/terapeutická rozhodnutí je nejméně **IIa**; může-li rozhodnutí způsobit vážné zhoršení zdraví nebo chirurgický zákrok **IIb**; smrt nebo nevratné zhoršení **III**; monitorování fyziologických procesů IIa, životních funkcí s bezprostředním ohrožením IIb.
> - **NEJISTÉ →** postupuj jako u ZP; vyžádej stanovisko výrobce, popř. SÚKL.
> - **NE →** režim **ne-ZP** (Krok 5).

## Krok 3 — Má ZP posouzenou shodu?

> Má AI ZP **označení CE** + prohlášení o shodě a (třída IIa+, IVD B+) platný certifikát oznámeného subjektu a odpovídá zamýšlené použití určenému účelu?
> - **ANO →** **Režim A** (čl. 8). Ověřit RZPRO/ISZP, český návod, instruktáž, lokální verifikaci, lidský dohled, záznamy, ISMS.
> - **NE, vlastní vývoj →** pouze **in-house režim** podle čl. 5 odst. 5 MDR/IVDR (čl. 10.6) se schválením ředitele.
> - **NE →** použití u pacientů jen v **Režimu B** (čl. 9): klinická zkouška / studie funkční způsobilosti (povolení či ohlášení SÚKL, etická komise, písemný informovaný souhlas, pojištění). Jinak STOP (přestupek dle zák. č. 375/2022 Sb.: až 5 mil. Kč za použití nevyhovujícího prostředku, až 30 mil. Kč u přestupků výrobce a zadavatele zkoušky).
> - **Zamýšlené použití mimo určený účel →** STOP (off-label zakázán; jen individuálně § 42 zák. č. 375/2022 Sb., čl. 8.3).

## Krok 4 — Riziko a termíny dle Aktu o AI

> **AI jako ZP/IVD podléhající oznámenému subjektu** → **vysoce rizikový** systém (čl. 6 odst. 1, příloha I); požadavky použitelné od **2. 8. 2028**. Třída MDR/IVDR se nemění (MDCG 2025-6). In-house MDAI podle MDCG 2025-6 pod čl. 6 odst. 1 nespadá (sledovat další pokyny).
>
> **Ne-ZP systém** zařaď:
> - **Vysoce rizikový dle přílohy III** (použitelné od **2. 12. 2027**) — např. třídění tísňových volání a pacientů v urgentní péči, hodnocení nároku na veřejné služby včetně zdravotních, nábor, řízení a monitorování zaměstnanců, biometrie → FRIA, plné povinnosti zavádějícího subjektu (čl. 26), přísná podoba režimu D nebo A.
> - **Omezené riziko (čl. 50; použitelné od 2. 8. 2026)** — chatbot, generování syntetického obsahu → informování o AI, označování.
> - **Minimální riziko** → zjednodušené schválení (čl. 18.3).
>
> Požadavky na vysoce rizikové systémy uplatňuje poskytovatel **jako vnitřní standard ihned**.

## Krok 5 — Role poskytovatele

> Vyvíjí nemocnice systém sama, podstatně jej mění, mění určený účel nebo jej uvádí pod svým jménem?
> - **ANO →** **Režim C** (čl. 10); nemocnice je **poskytovatelem AI systému** (čl. 25 Aktu o AI), u ZP **výrobcem** (in-house). Schvaluje ředitel.
> - **NE →** nemocnice je **zavádějícím subjektem**.

## Krok 6 — Používá se generativní AI / LLM?

> - **ANO →** navíc **Režim E** (čl. 12): zákaz vkládání citlivých/pacientských dat do neschválených nástrojů, povinné lidské ověření, žádný neověřený obsah do zdravotnické dokumentace, označování dle čl. 50.

## Krok 7 — Význam pro kybernetickou bezpečnost

> Je plnění dodavatele významné pro kybernetickou bezpečnost regulované služby?
> - **ANO →** **významný dodavatel** (§ 9 vyhl. č. 409/2025 Sb.): evidence, písemné informování, smluvní doložky dle přílohy č. 5, hodnocení rizik před smlouvou, pravidelná kontrola.
> - **NE →** doložky čl. 13.5 se přesto vyžadují směrnicí.

## Krok 8 — Společné povinnosti (vždy)

1. Posouzení dodavatele před pořízením (čl. 13, Příloha 2).
2. Ochrana dat: právní titul, minimalizace, DPIA, přenosy do třetích zemí (čl. 14); FRIA u vysokého rizika (čl. 6.10).
3. Zařazení do ISMS a hodnocení rizik (čl. 15).
4. Lidský dohled, provozní záznamy, dokumentace (čl. 5, 8.8, 17).
5. Informování pacienta, kde je třeba (čl. 16).
6. Schválení Komisí a zápis do Registru AI (čl. 18, Příloha 1).
7. Školení a instruktáž před použitím, opakování min. 1× ročně (čl. 19).
8. Periodická revize a hlášení incidentů (čl. 20).

---

## Orientační příklady klasifikace

Převzato z přílohy 1 metodického pokynu MZd (Věstník č. 13/2026). Tabulka je **orientační**; rozhoduje určený účel konkrétního systému.

| Oblast | Příklad funkce | ZP? | Třída MDR/IVDR | Akt o AI |
|---|---|---|---|---|
| Převod řeči na text / „scribe" | přepis hlasu na text | ne, pokud bez klinické interpretace | není ZP | obvykle ne vysoké riziko |
| Převod řeči na text / „scribe" | přepis + návrh diagnóz či dávek | ano (MDSW) | pravidlo 11, typicky IIa/IIb | vysoké riziko, podléhá-li posouzení shody |
| Doporučené postupy / RAG | fulltextové vyhledávání | ne | není ZP | obvykle ne vysoké riziko |
| Doporučené postupy / RAG | doporučení pro konkrétního pacienta | ano | pravidlo 11, typicky IIa/IIb | vysoké riziko |
| Modul NIS/EHR | časová osa, souhrn bez závěrů | ne | není ZP | obvykle ne vysoké riziko; pozor na implicitní interpretace |
| Modul NIS/EHR | lékové interakce, dávky, výstrahy | ano | pravidlo 11 | vysoké riziko |
| Obrazová AI | detekce, „druhé čtení" | ano | pravidlo 11; až III | vysoké riziko |
| Monitoring vitálních funkcí | alarmy, analýza signálů | ano | pravidlo 11 | vysoké riziko |
| Třídění | objednávání dle kalendáře | ne | není ZP | ne vysoké riziko |
| Třídění | urgentní triáž pacienta | často ano | obvykle pravidlo 11 | vysoké riziko (příloha III) |
| Chatbot | FAQ, organizační informace | ne | není ZP | ne vysoké riziko; čl. 50 |
| Chatbot | kontrola příznaků | ano | pravidlo 11; IIa/IIb | vysoké riziko |
| OCR / překlad | OCR, anonymizace, překlad | ne | není ZP | ne vysoké riziko |
| Logistika / plánování sálů | lůžka, sály, zásoby | ne | není ZP | obvykle ne; vysoké riziko jen spadá-li do přílohy III |

---

### Rychlá tabulka

| Otázka | ANO | NE |
|---|---|---|
| Varování NÚKIB (DeepSeek, ČLR)? | STOP / hodnocení rizik | dál |
| Zakázaná praktika dle Aktu o AI? | STOP (zákaz) | dál |
| Je to ZP (nebo je to nejisté)? | Krok 3 | Krok 4 |
| ZP má CE a odpovídá určenému účelu? | Režim A | Režim B, in-house, nebo STOP |
| Vysoké riziko dle Aktu o AI? | FRIA + povinnosti čl. 26 | čl. 50 / minimální |
| Vlastní vývoj / úprava / vibe coding? | Režim C; role poskytovatele AI / výrobce | zavádějící subjekt |
| Generativní AI / LLM? | + Režim E | — |
| Významný dodavatel? | příloha č. 5 vyhl. č. 409/2025 Sb. ze zákona | doložky čl. 13.5 směrnicí |

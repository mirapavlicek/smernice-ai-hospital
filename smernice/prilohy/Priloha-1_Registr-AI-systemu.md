# Příloha 1 — Registr AI systémů

Závazná evidence všech AI systémů poskytovatele dle čl. 18 směrnice SM-AI-01 (verze 2.0). Vede a aktualizuje Komise pro AI. Každý záznam se reviduje min. 1× ročně a při každé změně verze, modelu, dodavatele nebo účelu. Evidují se i AI systémy pouze nainstalované či dostupné, AI funkce vestavěné v přístrojích a softwaru a výzkumné a vyvíjené systémy.

## Struktura záznamu

### 1. Identifikace

| Pole | Popis | Povinné |
|---|---|---|
| ID | Jednoznačné pořadové označení (např. AI-2026-001) | ano |
| Název systému | Obchodní/interní název | ano |
| Verze SW / modelu | Verze, na kterou se vztahuje posouzení shody; u řešení nad obecným modelem i označení a verze modelu a jeho poskytovatele | ano |
| Dodavatel / výrobce | Název, IČO, sídlo, kontakt; distributor/dovozce | ano |
| Určený účel | Dle dokumentace výrobce (doslovně) | ano |
| Pracoviště a okruh uživatelů | | ano |
| Režim dle směrnice | A / B / C / D / E (může být více) | ano |
| Typ nasazení | on-premise / cloud / SaaS / modul NIS/PACS / vestavěná AI | ano |

### 2. Klasifikace (čl. 7, Příloha 4)

| Pole | Popis | Povinné |
|---|---|---|
| Status ZP | ZP (MDR) / IVD (IVDR) / in-house (čl. 5 odst. 5) / ne-ZP + písemné prohlášení dodavatele o kvalifikaci | ano |
| Označení CE | ano/ne + č. certifikátu + oznámený subjekt + platnost do | je-li ZP |
| Riziková třída ZP | I / IIa / IIb / III, popř. IVD třída A–D; použité pravidlo (např. pravidlo 11) | je-li ZP |
| Registrace RZPRO/ISZP, UDI | odkaz / č. záznamu / zdůvodnění | je-li ZP |
| Kategorie rizika dle Aktu o AI | zakázané / vysoké (příloha I) / vysoké (příloha III, bod) / omezené (čl. 50) / minimální | ano |
| Datum použitelnosti požadavků Aktu o AI | 2. 8. 2026 (čl. 50) / 2. 12. 2027 (příloha III) / 2. 8. 2028 (příloha I) / 2. 8. 2030 (dříve uvedené systémy) | je-li relevantní |
| Role poskytovatele dle Aktu o AI | zavádějící subjekt / poskytovatel AI systému (vlastní vývoj, čl. 25) | ano |
| Registrace v databázi EU | č. registrace systému (výrobce) / registrace používání (čl. 49 odst. 3) | je-li vysoké riziko |

### 3. Data a soukromí (čl. 14)

| Pole | Popis | Povinné |
|---|---|---|
| Zpracování osobních údajů | ano/ne; kategorie; právní titul | ano |
| DPIA | provedena / nevyžadována (odkaz, datum) | ano |
| FRIA | provedena / nevyžadována (odkaz, datum) | je-li vysoké riziko |
| Lokalita zpracování dat | EU/EHP / třetí země (která) + záruky dle kap. V GDPR | ano |
| Trénink na datech poskytovatele | smluvně vyloučen ano/ne | ano |

### 4. Kybernetická bezpečnost a dodavatel (čl. 13, 15)

| Pole | Popis | Povinné |
|---|---|---|
| Zařazení do ISMS | aktivum č. + odkaz na hodnocení rizik (datum) | ano |
| Významný dodavatel (vyhl. č. 409/2025 Sb.) | ano/ne; datum písemného informování dodavatele | ano |
| Varování / opatření NÚKIB | prověřeno dne; výsledek (DeepSeek, ČLR, jiné) | ano |
| Země poddodavatelů a vzdálené správy | seznam | ano |
| Black box | ano/ne | ano |
| Certifikace a normy dodavatele | ISO/IEC 27001 (+ rozsah: vývoj/nasazení), ISO 27799, ISO 13485, ISO 14971, IEC 62304, IEC 82304-1, IEC 81001-5-1, ISO 25237, ISO/IEC 42001, EN 18286 | ano |
| Smlouva | odkaz; splnění doložek čl. 13.5 (příloha č. 5 vyhl. č. 409/2025 Sb., čl. 28 GDPR) | ano |
| Pojištění odpovědnosti | doloženo ano/ne; limit | ano |
| Podpora a bezpečnostní aktualizace | garantováno do (datum) | ano |
| Checklist dodavatele (Příloha 2) | datum, výsledek; datum poslední roční kontroly | ano |

### 5. Provoz, dohled a dokumentace (čl. 8, 17, 19)

| Pole | Popis | Povinné |
|---|---|---|
| Lidský dohled | způsob a jmenovitě určené osoby / funkce | ano |
| Provozní a auditní záznamy | co se zaznamenává, kde, doba uchování (min. 6 měsíců) | ano |
| Záznam do zdravotnické dokumentace | způsob (čl. 17.7); ZP třídy IIb/III → povinný záznam | je-li A |
| Informování pacienta | způsob (čl. 16.2); přímá interakce s pacientem ano/ne | je-li A/E |
| Klinická validace / lokální verifikace | odkaz na protokol a výsledky | je-li A/B |
| Etická komise / SÚKL | stanovisko / povolení / ohlášení; druh klinické zkoušky | je-li B |
| Školení / instruktáž | datum prvního školení; termín opakování; kdo školil | ano |
| Náhradní postup při výpadku | odkaz | je-li A |
| Incidenty a off-label použití | evidence (odkaz) | ano |

### 6. Životní cyklus

| Pole | Popis | Povinné |
|---|---|---|
| Odpovědná osoba | jméno, role | ano |
| Datum schválení Komisí | DD.MM.RRRR | ano |
| Datum nasazení | DD.MM.RRRR | ano |
| Datum poslední revize / příští revize | DD.MM.RRRR | ano |
| Vyhodnocení přínosů a rizik | výsledek poslední roční revize | ano |
| Stav | navržen / schválen / podmínečně / provoz / pozastaven / odstaven / vyřazen | ano |
| Poznámky | omezení, podmínky | ne |

## Vzorová tabulka registru (přehled)

| ID | Název | Verze | Dodavatel | Režim | Status ZP / třída | CE | Akt o AI | Role | Os. údaje | Lokalita dat | Význ. dodavatel | NÚKIB prověřeno | Stav | Posl. revize |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AI-2026-001 | | | | | | | | | | | | | | |
| AI-2026-002 | | | | | | | | | | | | | | |

# Směrnice pro používání umělé inteligence (AI) ve zdravotnickém zařízení

Kompletní vnitřní směrnice poskytovatele zdravotních služeb pro používání umělé inteligence, navržená tak, aby **plně odpovídala platné legislativě ČR a EU** a vydaným standardům **MZ ČR / NCEZ**, **SÚKL** a **NÚKIB**, a aby byla **přísná vůči dodavatelům i z hlediska ochrany zdraví pacientů**.

**Aktuální verze směrnice: 2.0** (stav předpisů a standardů ke dni 8. 12. 2026).

## Obsah repozitáře

| Dokument | Popis |
|---|---|
| [`smernice/SM-AI-01_Smernice_pouziti_AI.md`](smernice/SM-AI-01_Smernice_pouziti_AI.md) | Hlavní směrnice (22 článků) |
| [`smernice/prilohy/Priloha-1_Registr-AI-systemu.md`](smernice/prilohy/Priloha-1_Registr-AI-systemu.md) | Registr AI systémů |
| [`smernice/prilohy/Priloha-2_Checklist-dodavatele.md`](smernice/prilohy/Priloha-2_Checklist-dodavatele.md) | Akceptační checklist / dotazník dodavatele |
| [`smernice/prilohy/Priloha-3_Zadost-o-schvaleni-AI.md`](smernice/prilohy/Priloha-3_Zadost-o-schvaleni-AI.md) | Žádost o schválení nasazení AI |
| [`smernice/prilohy/Priloha-4_Klasifikacni-strom.md`](smernice/prilohy/Priloha-4_Klasifikacni-strom.md) | Klasifikační rozhodovací strom a příklady klasifikace |
| [`smernice/prilohy/Priloha-5_Prehled-standardu-MZCR-NUKIB-EU.md`](smernice/prilohy/Priloha-5_Prehled-standardu-MZCR-NUKIB-EU.md) | Přehled vydaných standardů a předpisů MZ ČR, NÚKIB a EU (závaznost, termíny, odkazy) |
| [`smernice/prilohy/Priloha-6_Deset-pravidel-pro-uzivatele.md`](smernice/prilohy/Priloha-6_Deset-pravidel-pro-uzivatele.md) | Deset základních pravidel používání AI (karta pro uživatele) |

## Pokryté druhy / režimy použití AI

- **Režim A — Zdravotní péče (diagnostika a léčba):** pouze ZP s posouzenou shodou (CE dle MDR/IVDR), jinak klinická zkouška nebo in-house režim.
- **Režim B — Výzkum a klinické zkoušky:** SÚKL, etická komise, písemný informovaný souhlas, poskytování dat (anonymizace, EHDS).
- **Režim C — Vývoj AI a „vibe coding":** vlastní vývoj, AI-generovaný kód, data ve vývoji, status ZP, in-house výrobce.
- **Režim D — Provoz a administrativa (THP zaměstnanci):** ekonomika, HR, logistika, dokumenty, reporting.
- **Režim E — Generativní AI / LLM (průřezově):** přísná pravidla pro veřejné i interní LLM, dokumentační AI, označování obsahu.

## Legislativní a normativní ukotvení

Směrnice zapracovává vydané standardy v pořadí **MZ ČR → NÚKIB → EU** (podrobně [Příloha 5](smernice/prilohy/Priloha-5_Prehled-standardu-MZCR-NUKIB-EU.md)):

- **MZ ČR / NCEZ / SÚKL:** metodický pokyn MZd k AI pro klinickou praxi v2.0 (Věstník MZd č. 13/2026), metodický pokyn k využívání AI v administrativní praxi (Věstník MZd č. 9/2025), resortní strategie AI 2026–2029, [FAQ k AI ve zdravotnictví](https://ncez.mzcr.cz/cs/ai-inovativni-digitalni-technologie-ve-zdravotnictvi/casto-kladene-otazky-faq), standardy elektronického zdravotnictví, pokyn SÚKL ZP-23.
- **NÚKIB:** zákon č. 264/2025 Sb., o kybernetické bezpečnosti, vyhlášky č. 408, 409 a 410/2025 Sb., varování k produktům DeepSeek a k předávání dat do ČLR, minimální požadavky na kryptografické algoritmy, situační report k frontier modelům AI.
- **EU:** Akt o AI (2024/1689) ve znění nařízení (EU) 2026/1744, pokyny Komise a kodexy zásad, EN 18286, MDR (2017/745), IVDR (2017/746), pokyny MDCG (2025-6, 2019-11, 2019-16, 2023-1), GDPR a stanovisko EDPB 28/2024, CRA (2024/2847), směrnice o odpovědnosti za vadné výrobky (2024/2853), EHDS (2025/327).
- **ČR:** zák. č. 372/2011 Sb., vyhl. č. 444/2024 Sb., zák. č. 375/2022 Sb., zák. č. 325/2021 Sb., zák. č. 110/2019 Sb., zák. č. 89/2012 Sb.
- **Normy:** ISO/IEC 27001, ISO 27799, ISO 13485, ISO 14971, IEC 62304, IEC 82304-1, IEC 81001-5-1, ISO 25237, ISO/IEC 42001, EN 18286.

Metodické pokyny MZd jsou doporučující; směrnice je přejímá jako vnitřně závazné minimum a u každého zdroje rozlišuje, zda jde o zákonnou povinnost, nebo o doporučení.

## Klíčové principy

1. **Primát pacienta a zdraví** — AI je vždy jen podpůrný nástroj; rozhoduje zdravotnický pracovník (lege artis).
2. **Zákonnost** — žádné použití AI nesmí uhnout z legislativy; v rozporu vždy platí zákon.
3. **Přísnost vůči dodavatelům** — povinné posouzení před pořízením, smluvní doložky podle přílohy č. 5 vyhlášky č. 409/2025 Sb., vyloučení řešení dotčených varováním NÚKIB; bez doložené shody, bezpečnosti a odpovědnosti se nenasazuje.
4. **Žádné ZP bez posouzené shody v péči** — přestupek podle zák. č. 375/2022 Sb. (až 5 mil. Kč za použití nevyhovujícího prostředku, až 30 mil. Kč u přestupků výrobce a zadavatele klinické zkoušky).
5. **Zákaz off-label použití** — s jedinou výjimkou § 42 zák. č. 375/2022 Sb.
6. **Dohledatelnost** — provozní záznamy a záznam do zdravotnické dokumentace, je-li výstup AI významným podkladem rozhodnutí.

> **Použití:** Dokumenty obsahují zástupné texty v hranatých závorkách `[…]` (název poskytovatele, režim podle zákona o kybernetické bezpečnosti, data, lhůty, kontakty). Před vydáním je nutné je doplnit a nechat schválit statutárním orgánem. Směrnice je interní řídicí akt; nenahrazuje individuální právní posouzení.

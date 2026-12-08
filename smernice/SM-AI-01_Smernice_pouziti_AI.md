# SM-AI-01 — Vnitřní směrnice pro používání umělé inteligence (AI) ve zdravotnickém zařízení

| Údaj | Hodnota |
|---|---|
| **Označení dokumentu** | SM-AI-01 |
| **Název** | Směrnice pro používání umělé inteligence (AI) |
| **Typ dokumentu** | Vnitřní řídicí akt (směrnice) |
| **Vydavatel** | [Doplňte: název poskytovatele zdravotních služeb] |
| **Garant dokumentu** | Pověřenec pro AI (AI Officer) / Komise pro AI (viz čl. 6) |
| **Schválil** | Ředitel/ka (statutární orgán) |
| **Verze** | 2.0 |
| **Stav předpisů a standardů ke dni** | 8. 12. 2026 |
| **Datum nabytí účinnosti** | [DD. MM. RRRR] |
| **Platnost do** | do odvolání / nejbližší revize |
| **Cyklus revize** | min. 1× ročně a vždy při změně legislativy nebo standardů MZ ČR, NÚKIB a EU |
| **Klasifikace** | Interní |

> **Upozornění k aktuálnosti:** Směrnice vychází ze stavu předpisů a vydaných standardů **ke dni 8. 12. 2026** (přehled včetně závaznosti a termínů je v **Příloze 5**). Rámec se dále vyvíjí — zejména prováděcí akty a pokyny k nařízení (EU) 2024/1689 (Akt o AI) ve znění nařízení (EU) 2026/1744, český adaptační zákon k Aktu o AI, transpozice směrnice (EU) 2024/2853 o odpovědnosti za vadné výrobky a prováděcí předpisy k zákonu č. 264/2025 Sb., o kybernetické bezpečnosti. Garant je povinen sledovat věstníky a metodiky **MZ ČR / NCEZ**, **SÚKL** a **NÚKIB** a Úřední věstník EU a směrnici bezodkladně uvádět do souladu. Tato směrnice **nikdy nesmí být vykládána v rozporu s platnou legislativou**; v případě rozporu má vždy přednost zákon a přímo použitelné předpisy EU.

### Historie verzí

| Verze | Změna |
|---|---|
| 1.0 | První vydání (vazba na FAQ MZ ČR / NCEZ k AI). |
| 2.0 | Zapracovány vydané standardy v pořadí **MZ ČR → NÚKIB → EU**: metodické pokyny MZd k AI (Věstník MZd č. 9/2025 a č. 13/2026), resortní strategie AI, zákon č. 264/2025 Sb. a vyhlášky č. 408–410/2025 Sb., varování a doporučení NÚKIB, Akt o AI ve znění nařízení (EU) 2026/1744, pokyny Komise a MDCG, EN 18286, směrnice (EU) 2024/2853, CRA, EHDS. Opraveny zastaralé odkazy (zákon č. 181/2014 Sb., stažený návrh směrnice o odpovědnosti za AI, termíny CRA, kvantově odolná kryptografie) a zpřesněny sankce podle zákona č. 375/2022 Sb. Doplněny Přílohy 5 a 6. |

---

## Obsah

1. [Účel a předmět směrnice](#1-účel-a-předmět-směrnice)
2. [Působnost](#2-působnost)
3. [Pojmy a zkratky](#3-pojmy-a-zkratky)
4. [Legislativní a normativní rámec](#4-legislativní-a-normativní-rámec)
5. [Základní (kogentní) zásady používání AI](#5-základní-kogentní-zásady-používání-ai)
6. [Řízení AI (governance), role a odpovědnosti](#6-řízení-ai-governance-role-a-odpovědnosti)
7. [Klasifikace AI systémů a režimy použití](#7-klasifikace-ai-systémů-a-režimy-použití)
8. [Režim A — AI ve zdravotní péči (diagnostika a léčba)](#8-režim-a--ai-ve-zdravotní-péči-diagnostika-a-léčba)
9. [Režim B — AI ve výzkumu a klinických zkouškách](#9-režim-b--ai-ve-výzkumu-a-klinických-zkouškách)
10. [Režim C — Vývoj AI a „vibe coding"](#10-režim-c--vývoj-ai-a-vibe-coding)
11. [Režim D — Provozní a administrativní AI (THP zaměstnanci)](#11-režim-d--provozní-a-administrativní-ai-thp-zaměstnanci)
12. [Režim E — Generativní AI a velké jazykové modely (LLM)](#12-režim-e--generativní-ai-a-velké-jazykové-modely-llm)
13. [Požadavky na dodavatele (přísný režim)](#13-požadavky-na-dodavatele-přísný-režim)
14. [Ochrana osobních a zdravotních dat](#14-ochrana-osobních-a-zdravotních-dat)
15. [Kybernetická bezpečnost](#15-kybernetická-bezpečnost)
16. [Informovaný souhlas a práva pacienta](#16-informovaný-souhlas-a-práva-pacienta)
17. [Odpovědnost, dokumentace a řešení rozporu AI vs. člověk](#17-odpovědnost-dokumentace-a-řešení-rozporu-ai-vs-člověk)
18. [Schvalovací proces a registr AI systémů](#18-schvalovací-proces-a-registr-ai-systémů)
19. [Vzdělávání a kompetence](#19-vzdělávání-a-kompetence)
20. [Kontrola, audit, hlášení incidentů a sankce](#20-kontrola-audit-hlášení-incidentů-a-sankce)
21. [Přechodná a závěrečná ustanovení](#21-přechodná-a-závěrečná-ustanovení)
22. [Přílohy](#22-přílohy)

---

## 1. Účel a předmět směrnice

1.1 Účelem této směrnice je stanovit **závazná, jednotná a přísná pravidla** pro pořizování, schvalování, zavádění, provoz, vývoj a vyřazování systémů a nástrojů využívajících umělou inteligenci (dále jen „**AI systém**") u poskytovatele zdravotních služeb (dále jen „**poskytovatel**" nebo „**nemocnice**").

1.2 Směrnice sleduje tři rovnocenné a nadřazené cíle:
- a) **Bezpečnost a zdraví pacienta** — žádné použití AI nesmí ohrozit bezpečí, zdraví ani práva pacienta;
- b) **Soulad s legislativou** — veškeré použití AI musí být plně v souladu s platnými právními předpisy ČR a EU a s vydanými standardy a metodikami MZ ČR / NCEZ, SÚKL a NÚKIB;
- c) **Důvěryhodnost a kontrola dodavatelů** — žádný dodavatel ani AI systém nesmí být nasazen bez prokázání shody, bezpečnosti a doložené odpovědnosti.

1.3 Směrnice provádí a doplňuje obecně závazné předpisy; **v žádném bodě je nenahrazuje ani neomezuje**. Pokud by jakékoli ustanovení této směrnice bylo v rozporu s pozdější legislativou, použije se přednostně legislativa a garant je povinen směrnici neprodleně upravit.

1.4 **Převzetí doporučení jako vnitřně závazných.** Metodické pokyny MZd k AI (čl. 4.2) mají doporučující charakter a nejsou právním předpisem. Poskytovatel je touto směrnicí **přejímá jako vnitřně závazný minimální standard**; kde směrnice stanoví pravidlo přísnější, platí pravidlo směrnice. Tím není dotčeno rozlišení mezi zákonnou povinností a doporučením, které je vyznačeno v Příloze 5.

---

## 2. Působnost

2.1 **Osobní působnost:** Směrnice je závazná pro všechny zaměstnance v pracovněprávním vztahu, lékaře a nelékařské zdravotnické pracovníky, THP (technicko-hospodářské) zaměstnance, vědecké a vývojové pracovníky, IT pracovníky, studenty, stážisty, dobrovolníky, externí spolupracovníky, dodavatele a jejich pracovníky, kteří v prostorách nebo v systémech poskytovatele používají nebo zavádějí AI.

2.2 **Věcná působnost:** Směrnice se vztahuje na **všechny** AI systémy bez ohledu na způsob jejich pořízení, vývoje nebo provozování a bez ohledu na formu nasazení (lokálně, on-premise, cloud, SaaS, mobilní aplikace, modul NIS/PACS, samostatný software, vestavěný software ve zdravotnickém prostředku, veřejně dostupný online nástroj). Vztahuje se i na AI systémy vyvinuté vlastními silami (in-house) a na AI systémy, které jsou u poskytovatele pouze nainstalovány nebo dostupné, i když nejsou aktivně používány (shodně s působností metodického pokynu MZd, Věstník č. 13/2026).

2.3 **Místní působnost:** Všechna pracoviště, datová centra a vzdálené přístupy poskytovatele.

2.4 Z působnosti **nelze vyjmout** žádné použití AI, které pracuje s pacientskými, osobními či citlivými provozními daty poskytovatele, nebo které může ovlivnit zdravotní péči.

2.5 **Výzkumné systémy.** AI systémy vyvíjené a uváděné do provozu výhradně pro účely vědeckého výzkumu a vývoje, které nejsou určeny pro reálnou klinickou praxi, stojí mimo působnost metodického pokynu MZd i Aktu o AI (čl. 2 odst. 6). Na takové systémy se přesto vztahuje tato směrnice v rozsahu čl. 9, 10, 14 a 15 (ochrana dat, kybernetická bezpečnost, evidence) a **nesmí být použity k rozhodování o péči o konkrétního pacienta**.

---

## 3. Pojmy a zkratky

| Pojem / zkratka | Význam |
|---|---|
| **AI systém** | Strojový systém ve smyslu čl. 3 bodu 1 nařízení (EU) 2024/1689 (Akt o AI), který na základě vstupů generuje výstupy (predikce, doporučení, rozhodnutí, obsah). Výklad viz pokyny Komise k definici systému AI (2025). |
| **AI Act / Akt o AI** | Nařízení Evropského parlamentu a Rady (EU) 2024/1689 o umělé inteligenci, **ve znění nařízení (EU) 2026/1744** („digitální omnibus k AI"). |
| **Zavádějící subjekt (deployer)** | Osoba používající AI systém v rámci své pravomoci (čl. 3 bod 4 Aktu o AI). **Nemocnice je zpravidla zavádějícím subjektem.** |
| **Poskytovatel AI systému (provider)** | Osoba, která AI systém vyvíjí nebo nechává vyvinout a uvádí jej na trh nebo do provozu pod svým jménem (čl. 3 bod 3 Aktu o AI). Nezaměňovat s „poskytovatelem" = poskytovatelem zdravotních služeb. Nemocnice se jím stává při vlastním vývoji nebo v případech čl. 25 Aktu o AI. |
| **GPAI** | Obecný model AI (general-purpose AI model), např. velký jazykový model. |
| **ZP** | Zdravotnický prostředek. |
| **MDR** | Nařízení (EU) 2017/745 o zdravotnických prostředcích. |
| **IVDR** | Nařízení (EU) 2017/746 o diagnostických zdravotnických prostředcích in vitro. |
| **MDSW / SaMD** | Software jako zdravotnický prostředek. |
| **MDAI** | Zdravotnický prostředek obsahující nebo tvořený AI (Medical Device AI; pojem dle MDCG 2025-6). |
| **In-house prostředek** | Prostředek vyráběný a používaný pouze v rámci zdravotnického zařízení za podmínek čl. 5 odst. 5 MDR/IVDR. |
| **Off-label** | Použití prostředku způsobem, který není v souladu s určeným účelem / návodem k použití. |
| **CE** | Označení shody prostředku/produktu s požadavky příslušných předpisů EU. |
| **MDCG** | Koordinační skupina pro zdravotnické prostředky (vydává výkladové pokyny k MDR/IVDR). |
| **SÚKL** | Státní ústav pro kontrolu léčiv. |
| **MZd / MZ ČR, NCEZ** | Ministerstvo zdravotnictví; Národní centrum elektronického zdravotnictví. |
| **NÚKIB** | Národní úřad pro kybernetickou a informační bezpečnost. |
| **ZoKB** | Zákon č. 264/2025 Sb., o kybernetické bezpečnosti (transpozice NIS2). |
| **VKB** | Vyhláška č. 409/2025 Sb. (režim vyšších povinností); pro režim nižších povinností vyhláška č. 410/2025 Sb. |
| **Významný dodavatel** | Dodavatel, jehož plnění je významné z hlediska zajištění kybernetické bezpečnosti regulované služby (§ 2 písm. h) VKB). |
| **GDPR** | Nařízení (EU) 2016/679 o ochraně osobních údajů. |
| **DPIA** | Posouzení vlivu na ochranu osobních údajů (čl. 35 GDPR). |
| **FRIA** | Posouzení dopadů na základní práva (čl. 27 Aktu o AI). |
| **ISMS / SŘBI** | Systém řízení bezpečnosti informací (ISO/IEC 27001; § 3 VKB). |
| **NIS2** | Směrnice (EU) 2022/2555; v ČR provedena ZoKB. |
| **CRA** | Nařízení (EU) 2024/2847 o kybernetické odolnosti. |
| **EHDS** | Nařízení (EU) 2025/327 o evropském prostoru pro zdravotní data. |
| **PLD** | Směrnice (EU) 2024/2853 o odpovědnosti za vadné výrobky. |
| **PQC** | Postkvantová (kvantově odolná) kryptografie. |
| **FUTURE-AI** | Mezinárodní rámec zásad důvěryhodné AI ve zdravotnictví (spravedlnost, univerzálnost, sledovatelnost, použitelnost, robustnost, vysvětlitelnost), na který odkazuje metodický pokyn MZd. |
| **RZPRO / ISZP** | Registr zdravotnických prostředků / Informační systém zdravotnických prostředků (SÚKL). |
| **DPO / pověřenec** | Pověřenec pro ochranu osobních údajů. |
| **MKB** | Manažer kybernetické bezpečnosti. |
| **THP** | Technicko-hospodářští pracovníci (provoz, administrativa, ekonomika, HR, právní, technika). |
| **„Vibe coding"** | Vývoj softwaru za vydatné asistence generativní AI, kdy člověk popisuje záměr přirozeným jazykem a AI generuje kód; pro účely této směrnice forma vývoje AI/SW (viz čl. 10). |
| **Lege artis** | Postup na náležité odborné úrovni. |
| **Black box** | AI řešení bez transparentního vnitřního fungování pro uživatele/provozovatele. |

---

## 4. Legislativní a normativní rámec

Směrnice je vázána na předpisy a standardy uvedené níže. Při jejich novelizaci se použije aktuální znění. Úplný přehled s daty vydání, závazností, termíny použitelnosti a vazbou na články této směrnice je v **Příloze 5**.

### 4.1 Hierarchie a závaznost

Pro výklad platí toto pořadí:
1. **přímo použitelné předpisy EU a zákony ČR** (závazné);
2. **prováděcí předpisy a akty vydané na základě zákona** (vyhlášky NÚKIB, vyhláška o zdravotnické dokumentaci, standardy elektronického zdravotnictví, varování NÚKIB, která je povinná osoba povinna zohlednit v řízení rizik) — závazné v rozsahu zákonného zmocnění;
3. **metodické pokyny a doporučení** (MZd, SÚKL, NÚKIB, Komise, MDCG, EDPB) — právně nezávazné, avšak touto směrnicí přejaté jako vnitřní standard (čl. 1.4);
4. **technické normy** — dobrovolné, není-li na ně odkázáno právním předpisem; harmonizované normy zakládají předpoklad shody.

### 4.2 Standardy a metodiky MZ ČR, NCEZ a SÚKL

| Dokument | Závaznost | Co z něj směrnice přejímá |
|---|---|---|
| **Metodický pokyn poskytovatelům zdravotních služeb k problematice umělé inteligence pro klinickou praxi, verze 2.0** (Věstník MZd č. 13/2026 z 22. 10. 2026; navazuje na verzi 1.0, Věstník č. 20/2025) | doporučující | zásady FUTURE-AI; povinné posouzení dodavatele před pořízením; transparentnost vůči uživatelům a pacientům; pravidla off-label; provozní a auditní záznamy; záznam ve zdravotnické dokumentaci; AI Officer; FRIA; AI jako ZP včetně in-house; školení; hlášení incidentů; „Deset základních pravidel" (čl. 5, 6, 8, 12, 16, 17, 19, 20; Přílohy 4 a 6) |
| **Metodický pokyn pro poskytovatele zdravotních služeb k využívání umělé inteligence** (administrativní praxe; Věstník MZd č. 9/2025 z 25. 6. 2025) | doporučující | pravidla pro administrativní AI, zákaz zadávání osobních údajů do neposouzených nástrojů, zákaz automatizovaného rozhodování bez lidské kontroly, nepoužívání administrativní AI k hodnocení zaměstnanců, školení, vícefaktorová autentizace, používání nemocničních zařízení (čl. 11, 12, 19) |
| **Resortní strategie AI ve zdravotnictví 2026–2029** (MZd) | strategický dokument | směr vývoje: jednotné minimum AI governance u poskytovatelů, rámec bezpečného klinického použití, AI v oborových doporučených postupech (čl. 21.3) |
| **Časté dotazy (FAQ) MZ ČR / NCEZ k AI a inovativním digitálním technologiím** | výkladová pomůcka | status ZP, odpovědnost, informovaný souhlas, kybernetická bezpečnost dodavatelů |
| **Standardy elektronického zdravotnictví** vydávané MZd podle § 38 odst. 2 písm. c) zákona č. 325/2021 Sb. (zveřejňované ve Věstníku MZd a na ncez.mzcr.cz) | závazné v rozsahu zákona | AI systém, který vytváří nebo zpracovává strukturované záznamy, musí respektovat závazné datové struktury, formáty a číselníky (čl. 8.11) |
| **Pokyn SÚKL ZP-23** (plnění povinností při používání ZP u poskytovatelů zdravotních služeb, verze 2) | výkladový pokyn dozorového orgánu | evidence, instruktáže a používání ZP včetně zdravotnického softwaru (čl. 8, 19) |
| Generická bezpečnostní dokumentace a technická doporučení NCEZ ke kybernetické bezpečnosti ve zdravotnictví | doporučující | vzory politiky řízení dodavatelů a hodnocení dodavatelů (čl. 13, 15) |

### 4.3 Předpisy a standardy NÚKIB

| Dokument | Závaznost | Co z něj směrnice přejímá |
|---|---|---|
| **Zákon č. 264/2025 Sb., o kybernetické bezpečnosti** (účinný od 1. 11. 2025; nahradil zákon č. 181/2014 Sb.) | závazný | registrace regulované služby, bezpečnostní opatření, hlášení incidentů (§ 15–16), povinnost zohlednit varování (§ 22), protiopatření, bezpečnost dodavatelského řetězce |
| **Vyhláška č. 408/2025 Sb.**, o regulovaných službách | závazná | poskytovatel zdravotních služeb je v režimu **vyšších** povinností, je-li velkým podnikem, a v režimu **nižších** povinností, je-li středním podnikem; zdravotnická záchranná služba je vždy v režimu vyšších povinností |
| **Vyhláška č. 409/2025 Sb.** (režim vyšších povinností) a **č. 410/2025 Sb.** (režim nižších povinností) | závazné dle režimu | řízení rizik, **řízení dodavatelů (§ 9 a příloha č. 5)**, akvizice, vývoj a údržba (§ 12), zaznamenávání událostí, aplikační bezpečnost, kryptografie (§ 25) |
| **Vyhláška č. 334/2025 Sb.**, o Portálu NÚKIB | závazná | způsob hlášení incidentů a komunikace s NÚKIB |
| **Varování NÚKIB z 10. 7. 2025** — produkty společnosti DeepSeek | povinnost zohlednit v řízení rizik (hrozba na úrovni „Vysoká") | zákaz dle čl. 12.6 a 13.8 |
| **Varování NÚKIB z 3. 9. 2025** — předávání dat do ČLR (včetně Hongkongu a Macaa) a vzdálená správa z těchto území | povinnost zohlednit v řízení rizik (hrozba na úrovni „Vysoká") | omezení dle čl. 13.8 a 14.5 |
| **Minimální požadavky na kryptografické algoritmy**, v4.1 (4. 3. 2026), včetně přílohy „Kvantová hrozba a kvantově odolná kryptografie" | doporučení, které povinná osoba zohledňuje (§ 25 vyhl. č. 409/2025 Sb., § 13 vyhl. č. 410/2025 Sb.) | čl. 15.7 |
| Situační report NÚKIB k novým „frontier" modelům AI (18. 6. 2026); Průvodce řízením dodavatelů; Průvodce pro etické a odpovědné využívání AI ve veřejné správě a Desatero (Úřad vlády za účasti NÚKIB, 15. 6. 2026) | doporučující | zrychlené řízení zranitelností a záplatování (čl. 15.8), řízení dodavatelů (čl. 13) |

> Varování vydaná podle zákona č. 181/2014 Sb. se podle přechodných ustanovení ZoKB považují za varování vydaná podle ZoKB. NÚKIB dosud nevydal samostatný závazný bezpečnostní standard výhradně pro AI; požadavky na AI plynou z obecných povinností ZoKB a prováděcích vyhlášek.

**Režim poskytovatele podle ZoKB:** [Doplňte: režim vyšších / nižších povinností / mimo regulaci]. Není-li poskytovatel povinnou osobou nebo je-li v režimu nižších povinností, uplatní požadavky vyhlášky č. 409/2025 Sb. na dodavatele AI systémů **přiměřeně jako vnitřní standard** této směrnice.

### 4.4 Předpisy a standardy EU

| Dokument | Závaznost / použitelnost | Co z něj směrnice přejímá |
|---|---|---|
| **Nařízení (EU) 2024/1689 (Akt o AI)** ve znění **nařízení (EU) 2026/1744** | přímo použitelné; náběh viz čl. 7.1 písm. B | zakázané praktiky (čl. 5), gramotnost v oblasti AI (čl. 4), povinnosti zavádějících subjektů (čl. 26), FRIA (čl. 27), transparentnost (čl. 50), vysoce rizikové systémy (čl. 6, přílohy I a III) |
| Pokyny Komise: k zakázaným praktikám (4. 2. 2025), k definici systému AI (2025), k obecným modelům AI (2025), **k transparentnosti podle čl. 50 (20. 7. 2026)**; **Kodex zásad pro označování obsahu generovaného AI (10. 6. 2026)**; Kodex zásad pro obecné modely AI (10. 7. 2025) | výkladové / dobrovolné | čl. 5.11, 12 |
| **Nařízení (EU) 2017/745 (MDR)** a **(EU) 2017/746 (IVDR)** | přímo použitelné | AI s určeným účelem ZP; in-house výjimka (čl. 5 odst. 5); klinické zkoušky; vigilance |
| **MDCG 2025-6** (souběh MDR/IVDR a Aktu o AI), **MDCG 2019-11 rev. 1** (kvalifikace a klasifikace softwaru), **MDCG 2019-16 rev. 1** (kybernetická bezpečnost ZP), **MDCG 2023-1** (in-house prostředky) | výkladové pokyny | čl. 7, 8, 10, 13 |
| **Nařízení (EU) 2016/679 (GDPR)**; stanovisko **EDPB 28/2024** k modelům AI | přímo použitelné / výkladové | čl. 14 |
| **Směrnice (EU) 2022/2555 (NIS2)** | provedena ZoKB | čl. 15 |
| **Nařízení (EU) 2024/2847 (CRA)** | hlášení zranitelností a incidentů výrobci od 11. 9. 2026, plná použitelnost od 11. 12. 2027; **nevztahuje se na výrobky v působnosti MDR/IVDR** | požadavky na dodavatele softwaru, který není ZP (čl. 13.3, 15.5) |
| **Směrnice (EU) 2024/2853 (PLD)** | transpozice do 9. 12. 2026; vztahuje se na výrobky uvedené na trh nebo do provozu po tomto datu; software včetně AI je výrobkem | čl. 13.5, 17.5 |
| **Nařízení (EU) 2025/327 (EHDS)** | obecně použitelné od 26. 3. 2027; klíčové části od 26. 3. 2029 a 26. 3. 2031 | sekundární využití zdravotních dat pro výzkum a trénování AI (čl. 9.5) |
| Nařízení (EU) 2023/2854 (akt o datech), nařízení (EU) 2022/868 (akt o správě dat) | přímo použitelná | přístup k datům z připojených prostředků, přenositelnost a změna poskytovatele cloudových služeb (čl. 13.5) |
| **EN 18286:2026** (systém řízení kvality AI) — první harmonizovaná norma k Aktu o AI (prováděcí rozhodnutí Komise (EU) 2026/2274) | dobrovolná; předpoklad shody s čl. 17 Aktu o AI | požadavek na dodavatele vysoce rizikových AI (čl. 13.2) |

### 4.5 Další právní předpisy ČR
- **Zákon č. 372/2011 Sb.**, o zdravotních službách (zejména § 28, § 31 a násl., § 34, § 45; zdravotnická dokumentace, práva pacienta, informovaný souhlas, lege artis).
- **Vyhláška č. 444/2024 Sb.**, o zdravotnické dokumentaci.
- **Zákon č. 375/2022 Sb.**, o zdravotnických prostředcích a diagnostických zdravotnických prostředcích in vitro (zejména § 38–42 používání prostředku a instruktáž, část desátá — přestupky).
- **Zákon č. 325/2021 Sb.**, o elektronizaci zdravotnictví.
- **Zákon č. 110/2019 Sb.**, o zpracování osobních údajů.
- **Zákon č. 89/2012 Sb.**, občanský zákoník (odpovědnost za újmu), a **zákon č. 262/2006 Sb.**, zákoník práce.
- **Zákon č. 134/2016 Sb.**, o zadávání veřejných zakázek (požadavky čl. 13 se promítají do zadávacích podmínek).

### 4.6 Technické normy
- **ČSN EN ISO/IEC 27001** — ISMS; **ISO 27799** — bezpečnost informací ve zdravotnictví.
- **ČSN EN ISO 13485** — systém managementu kvality pro ZP; **ČSN EN ISO 14971** — řízení rizik ZP.
- **IEC 62304** — procesy životního cyklu softwaru ZP; **IEC 82304-1** — zdravotnický software, požadavky na bezpečnost produktu; **IEC 81001-5-1** — bezpečnost zdravotnického softwaru v životním cyklu; **IEC 62366-1** — použitelnost. (IEC 62304 a IEC 81001-5-1 představují uznávaný stav techniky; nejsou-li harmonizovány k MDR, nezakládají samy o sobě předpoklad shody.)
- **ISO 25237** — pseudonymizace zdravotních informací.
- **ISO/IEC 42001** — systém managementu AI; **ISO/IEC 23894** — řízení rizik AI; **EN 18286** — viz čl. 4.4.
- **ČSN EN ISO 15189** — zdravotnické laboratoře (podmínka in-house IVD).

### 4.7 Předpisy v přípravě (dosud nezávazné — sledovat)
- **Český adaptační zákon k Aktu o AI** — návrh schválen vládou 9. 11. 2026, dosud nepřijat Parlamentem; předpokládá dozor ČTÚ (jednotné kontaktní místo), ČNB a ÚOOÚ. Akt o AI se používá přímo bez ohledu na stav adaptace.
- **Novela občanského zákoníku transponující PLD** (sněmovní tisk 295) — v legislativním procesu.
- **Pokyny Komise ke klasifikaci vysoce rizikových systémů AI** — návrh z 19. 5. 2026, konečné znění dosud nevydáno; do vydání se klasifikace provádí konzervativně (čl. 7.4).
- Akty v přenesené pravomoci podle čl. 2 odst. 13 Aktu o AI (omezení požadavků u výrobků podle přílohy I oddílu A, tj. i MDR/IVDR) — Komise přijme do 2. 8. 2027.
- Další pokyny MDCG a Rady pro AI k in-house MDAI (avizovány v MDCG 2025-6).
- Prováděcí předpisy k ZoKB týkající se strategicky významných služeb a bezpečnosti dodavatelského řetězce.
- Připravovaná národní úprava správy a sekundárního využití zdravotních dat (v návaznosti na EHDS).
- **Návrh směrnice o odpovědnosti za AI byl Komisí v říjnu 2025 stažen**; odkazy na něj se nepoužijí.

---

## 5. Základní (kogentní) zásady používání AI

Následující zásady jsou **nepřekročitelné**. Jejich porušení je závažným porušením pracovních povinností.

5.1 **Primát pacienta a zdraví.** AI je vždy jen **podpůrný nástroj**. Konečné klinické rozhodnutí (diagnóza, léčba) vždy činí příslušný zdravotnický pracovník v kontextu celkového stavu pacienta a všech dostupných informací, postupem lege artis. AI nikdy nesmí samostatně a bez lidského dohledu rozhodovat o zdravotní péči; **kritická rozhodnutí nesmí být plně automatizována**.

5.2 **Zákonnost.** Jakékoli použití AI musí mít právní základ a být v souladu s GDPR, MDR/IVDR, Aktem o AI, zákonem o zdravotních službách a zákonem o kybernetické bezpečnosti.

5.3 **Žádné necertifikované ZP v péči.** Pro poskytování zdravotní péče smí být použit **výhradně** AI systém, který má charakter ZP **s platným označením CE** (posouzenou shodou dle MDR/IVDR), nebo in-house prostředek splňující všechny podmínky čl. 5 odst. 5 MDR/IVDR (čl. 10.6). AI systém bez posouzené shody smí být u pacientů použit **pouze v rámci klinické zkoušky / studie funkční způsobilosti** v režimu čl. 9. Použití prostředku nesplňujícího MDR/IVDR při poskytování zdravotních služeb je přestupkem podle zákona č. 375/2022 Sb. (§ 38 odst. 2; pokuta poskytovateli až 5 mil. Kč); nejzávažnější přestupky výrobce a zadavatele klinické zkoušky — do jejichž role poskytovatel vstupuje při vlastním vývoji nebo neschválené zkoušce — jsou postihovány pokutou **až 30 mil. Kč**. Vždy se vyvozuje osobní odpovědnost.

5.4 **Určený účel a zákaz off-label.** AI systém smí být používán výhradně k **určenému účelu** dle dokumentace výrobce a v souladu s návodem k použití. Použití mimo určený účel (off-label) je **zakázáno**. Jedinou výjimkou mimo klinickou zkoušku je postup lékaře podle **§ 42 zákona č. 375/2022 Sb.** za podmínek čl. 8.3 této směrnice. Samotné informování pacienta off-label použití nelegalizuje.

5.5 **Lidský dohled (human oversight).** U každého AI systému musí být určen způsob lidského dohledu a osoba, která jej vykonává a má k tomu potřebnou způsobilost, odbornou přípravu a pravomoc; musí být zachována možnost člověka výstup přezkoumat, odmítnout a přepsat. Rozhodnutí administrativní AI s dopadem na osoby schvaluje před provedením odpovědná osoba.

5.6 **Transparentnost.** Uživatelé musí být informováni, že pracují s AI, a seznámeni s účelem systému, jeho přínosy, omezeními, riziky, způsobem ověřování výstupů a postupem při chybě. Výstupy AI musí být jednoznačně rozpoznatelné jako výstupy AI. **AI systém nesmí vytvářet dojem, že jeho výstupy pocházejí od člověka.**

5.7 **Minimalizace dat.** Do AI systému se vkládá pouze nezbytně nutný rozsah údajů. Přednostně se používají **anonymizovaná** data; pokud anonymizace není možná, pseudonymizovaná data s odpovídajícím právním základem.

5.8 **Zákaz vkládání pacientských/citlivých dat do neschválených nástrojů.** Vkládání pacientských, osobních nebo citlivých provozních dat do veřejných či neschválených AI nástrojů (zejména veřejných LLM) je **přísně zakázáno** (viz čl. 12).

5.9 **Dohledatelnost a logování.** Provoz AI systémů, které ovlivňují péči nebo zpracovávají osobní údaje, musí být zaznamenáván tak, aby bylo možné zpětně rekonstruovat, který systém a v jaké verzi vygeneroval jaký výstup, kdy, z jakých vstupů a kdo s ním pracoval (čl. 17.6).

5.10 **Přísnost vůči dodavatelům.** Žádný AI systém nesmí být pořízen ani nasazen bez posouzení dodavatele a splnění požadavků čl. 13. V pochybnostech platí princip předběžné opatrnosti — systém se nenasadí.

5.11 **Zákaz zakázaných praktik AI (čl. 5 Aktu o AI).** Je zakázáno pořizovat, vyvíjet a používat AI systémy, které zejména:
- a) používají podprahové, manipulativní nebo klamavé techniky nebo zneužívají zranitelnosti osob (věk, zdravotní postižení, sociální situace) — včetně ovlivňování pacientů k podstoupení zbytných výkonů;
- b) provádějí sociální scoring;
- c) odvozují emoce osob na pracovišti (s výjimkou použití ze zdravotních či bezpečnostních důvodů, které musí být ZP nebo schváleno Komisí);
- d) provádějí biometrickou kategorizaci podle citlivých znaků nebo necílené vytěžování snímků obličejů;
- e) generují nebo upravují realistická intimní či sexuálně explicitní zobrazení identifikovatelné osoby bez jejího výslovného souhlasu nebo materiál zobrazující sexuální zneužívání dětí (zákazy doplněné nařízením (EU) 2026/1744, použitelné od 2. 12. 2026).

Při výkladu se postupuje podle pokynů Komise k zakázaným praktikám.

5.12 **Zásady důvěryhodné AI (FUTURE-AI).** Při výběru, hodnocení a provozu AI se posuzuje **spravedlnost** (absence diskriminace a zkreslení vůči skupinám pacientů), **univerzálnost** (přenositelnost na populaci a prostředí poskytovatele), **sledovatelnost**, **použitelnost**, **robustnost** a **vysvětlitelnost**.

5.13 **Deset základních pravidel.** Každý uživatel je povinen znát a dodržovat „Deset základních pravidel používání AI ve zdravotnictví" podle metodického pokynu MZd (**Příloha 6**).

---

## 6. Řízení AI (governance), role a odpovědnosti

6.1 **Vrcholné vedení (ředitel / statutární orgán)** nese celkovou odpovědnost za používání AI u poskytovatele, schvaluje tuto směrnici, zajišťuje zdroje, rozhoduje o vstupu poskytovatele do role výrobce (čl. 10.6) a v rozsahu ZoKB plní povinnosti vrcholného vedení (§ 4 vyhlášky č. 409/2025 Sb.), včetně prokazatelného absolvování školení.

6.2 **Komise pro AI** (dále „Komise") je zřízena jako poradní a schvalovací orgán ředitele a plní funkci **mezioborové pracovní skupiny** doporučené metodickým pokynem MZd. Složení (minimálně):
- vedoucí lékař / náměstek pro léčebnou péči (předseda v klinických otázkách),
- Pověřenec pro AI (AI Officer; garant směrnice),
- pověřenec pro ochranu osobních údajů (DPO),
- manažer kybernetické bezpečnosti / vedoucí IT,
- biomedicínský inženýr / správce zdravotnických prostředků,
- právník,
- zástupce vědy a výzkumu,
- zástupce nelékařských zdravotnických pracovníků,
- dle potřeby zástupce etické komise, klinický farmaceut a zástupce zaměstnanců.

6.3 **Pravomoci Komise:**
- schvaluje/zamítá pořízení a nasazení každého nového AI systému,
- vede a kontroluje **Registr AI systémů** (Příloha 1),
- posuzuje klasifikaci dle čl. 7,
- schvaluje výjimky pouze v mezích zákona,
- pravidelně (min. 1× ročně) vyhodnocuje přínosy a rizika provozovaných AI systémů,
- iniciuje stažení/odstavení AI systému při riziku.

6.4 **Pověřenec pro AI (AI Officer)** je osoba určená poskytovatelem k dohledu nad souladem AI systémů s právními a vnitřními předpisy, etickými standardy a technickými požadavky. Odpovídá za výklad a aktualizaci směrnice, sledování legislativy a standardů (MZ ČR/NCEZ, SÚKL, NÚKIB, EU), koordinaci hodnocení rizik, vzdělávání uživatelů, evidenci a vyhodnocování incidentů AI a přípravu interního auditu AI. **AI Officer nenahrazuje manažera kybernetické bezpečnosti ani pověřence pro ochranu osobních údajů** a jeho ustanovením není dotčena odpovědnost vedení ani zdravotnických pracovníků. Funkci nelze slučovat s rolí, která by zakládala střet zájmů (např. s vedením projektu, který AI zavádí).

6.5 **DPO** odpovídá za posouzení souladu s GDPR, posuzuje nutnost a obsah DPIA a předávání dat (včetně do třetích zemí). Žádný AI nástroj nesmí zpracovávat osobní údaje bez kladného stanoviska DPO.

6.6 **Manažer kybernetické bezpečnosti (MKB)** odpovídá za zařazení AI systému do ISMS, hodnocení rizik včetně zohlednění varování NÚKIB, určení, zda je dodavatel významným dodavatelem, schválení síťového zapojení, dohled nad black-box řešeními a hlášení kybernetických bezpečnostních incidentů.

6.7 **Správce ZP / biomedicínský inženýr** ověřuje status ZP, platnost CE a certifikátů, registraci v RZPRO/ISZP, vede evidenci ZP a instruktáží a zajišťuje vigilanci vůči výrobci a SÚKL.

6.8 **Vedoucí pracovišť** odpovídají za to, že podřízení používají pouze schválené AI systémy, k určenému účelu a po proškolení; vedou evidenci účasti na školeních.

6.9 **Každý uživatel** odpovídá za dodržování této směrnice, za kritické ověření a správnou interpretaci výstupů AI, za ochranu přístupových údajů a za to, že do AI nevkládá nepovolená data.

6.10 **Posouzení dopadů na základní práva (FRIA).** Před uvedením do provozu vysoce rizikového AI systému podle čl. 6 odst. 2 a přílohy III Aktu o AI provede poskytovatel jako subjekt poskytující veřejné služby **FRIA podle čl. 27 Aktu o AI**. FRIA je samostatnou povinností odlišnou od DPIA; lze v ní odkázat na příslušné části DPIA (čl. 27 odst. 4 ve znění nařízení (EU) 2026/1744). Povinnost se podle Aktu o AI uplatní od 2. 12. 2027; **poskytovatel ji touto směrnicí zavádí jako vnitřní standard ihned** a přiměřeně ji uplatní i na vysoce rizikové MDAI. FRIA zpracovává AI Officer s DPO, právníkem a odborným garantem; schvaluje Komise.

6.11 **Interní audit AI** se provádí min. 1× ročně (čl. 20.1).

---

## 7. Klasifikace AI systémů a režimy použití

7.1 Před pořízením a nasazením musí být každý AI systém klasifikován ve čtyřech osách (postup viz **Příloha 4**):

**A) Dle vztahu ke zdravotnickému prostředku:**
- (ZP) AI s určeným účelem zdravotnického prostředku → režim MDR/IVDR (CE povinné, popř. in-house režim);
- (ne-ZP) AI bez určeného účelu ZP (administrativa, provoz) → režim Aktu o AI + GDPR + ISMS.

Rozhodující je **určený účel stanovený výrobcem**. Kvalifikace a klasifikace softwaru se provádí podle **MDCG 2019-11 rev. 1** a pravidla 11 přílohy VIII MDR (software poskytující informace pro diagnostická či terapeutická rozhodnutí je nejméně třídy IIa; podle závažnosti možného dopadu IIb nebo III). **Dodavatel musí vždy písemně sdělit, zda je software kvalifikován jako ZP/IVD, v jaké třídě a proč** (čl. 13.1). I AI implementovaná jako modul NIS/PACS může být ZP.

**B) Dle rizika podle Aktu o AI (ve znění nařízení (EU) 2026/1744):**
- **nepřípustné riziko** — zakázané praktiky (čl. 5; použitelné od 2. 2. 2025, doplněné zákazy od 2. 12. 2026);
- **vysoce rizikové**:
  - podle čl. 6 odst. 1 a přílohy I — AI, která je ZP nebo jeho bezpečnostní komponentou **a** podléhá posouzení shody oznámeným subjektem (typicky ZP třídy IIa a vyšší, IVD třídy B a vyšší); požadavky použitelné od **2. 8. 2028**; riziková třída podle MDR/IVDR se Aktem o AI nemění (MDCG 2025-6);
  - podle čl. 6 odst. 2 a přílohy III — mj. AI pro hodnocení nároku na základní veřejné služby včetně zdravotních, **třídění tísňových volání a třídění pacientů v urgentní péči**, AI v oblasti zaměstnanosti a řízení pracovníků, biometrie; požadavky použitelné od **2. 12. 2027**;
- **omezené riziko** — povinnosti transparentnosti podle čl. 50 (chatboti, syntetický obsah, rozpoznávání emocí); použitelné od **2. 8. 2026**;
- **minimální riziko**.

> **Přechodná období nejsou důvodem k odkladu.** Poskytovatel uplatňuje požadavky na vysoce rizikové systémy (lidský dohled, záznamy, používání dle návodu, monitorování, informování dotčených osob) **jako vnitřní standard ihned**, bez ohledu na odložené termíny použitelnosti. U vysoce rizikových systémů určených pro orgány veřejné moci uvedených na trh před datem použitelnosti musí být soulad zajištěn nejpozději do 2. 8. 2030 (čl. 111 odst. 2).

**C) Dle role poskytovatele podle Aktu o AI:**
- **zavádějící subjekt** (běžný stav) — povinnosti dle čl. 4, 26, 27, 50;
- **poskytovatel AI systému** — vyvine-li nemocnice AI systém a uvede jej do provozu pro vlastní potřebu pod svým jménem, nebo pokud u vysoce rizikového systému provede podstatnou změnu, změní jeho určený účel nebo jej opatří svým jménem (čl. 25 Aktu o AI). **Úprava určeného účelu, podstatná změna nebo „rebranding" pořízeného AI systému jsou bez schválení ředitele na návrh Komise zakázány.**

**D) Dle významu pro kybernetickou bezpečnost:** MKB určí, zda je dodavatel **významným dodavatelem** ve smyslu vyhlášky č. 409/2025 Sb., a zda se systému týká některé varování NÚKIB.

7.2 Podle výsledku klasifikace se použije příslušný **režim použití**:

| Režim | Oblast | Článek |
|---|---|---|
| **A** | Zdravotní péče — diagnostika a léčba | 8 |
| **B** | Výzkum a klinické zkoušky | 9 |
| **C** | Vývoj AI a „vibe coding" | 10 |
| **D** | Provoz a administrativa (THP) | 11 |
| **E** | Generativní AI / LLM (průřezově) | 12 |

7.3 Jeden AI systém může spadat do více režimů; pak platí **nejpřísnější** z dotčených požadavků.

7.4 **Konzervativní přístup v pochybnostech.** Nelze-li status jednoznačně určit, postupuje se, jako by šlo o ZP, resp. o vysoce rizikový AI systém. Poskytovatel si vyžádá stanovisko výrobce a v případě potřeby SÚKL. Systém, který ovlivňuje diagnostiku, léčbu, triáž nebo monitoring pacienta, se **nikdy** neklasifikuje jako „pouze administrativní".

---

## 8. Režim A — AI ve zdravotní péči (diagnostika a léčba)

8.1 **Podmínka nasazení:** AI systém s charakterem ZP smí být v péči použit **pouze** pokud:
- a) nese **označení CE**, výrobce vydal **EU prohlášení o shodě** dle MDR/IVDR a — vyžaduje-li to třída — existuje platný **certifikát oznámeného subjektu**;
- b) je používán **k určenému účelu** a v souladu s návodem k použití a pokyny výrobce (§ 39 zákona č. 375/2022 Sb.);
- c) je ověřitelný v **RZPRO/ISZP** (popř. doloženo prohlášení o shodě, je-li systém z objektivních důvodů neuveden);
- d) splňuje požadavky dalších účinných předpisů (Akt o AI podle čl. 7.1 písm. B, ZoKB, GDPR);
- e) byl posouzen dodavatel (čl. 13) a systém prošel schvalovacím procesem (čl. 18);
- f) je k dispozici **návod k použití v českém jazyce** (§ 39 odst. 2 zákona č. 375/2022 Sb.);
- g) uživatelé absolvovali školení dle čl. 19 a — stanovil-li to výrobce v návodu k použití — **instruktáž** podle § 41 zákona č. 375/2022 Sb.; informace o instruktážích se uchovávají po celou dobu používání prostředku a 1 rok po jeho vyřazení;
- h) je vedena dokumentace používaných prostředků a uchovávána jejich jedinečná identifikace (UDI) v rozsahu § 39 odst. 4 a 5 zákona č. 375/2022 Sb.

8.2 **Zákaz** použití AI systému bez posouzené shody (bez CE, s neplatným certifikátem) v reálné péči mimo klinickou zkoušku / studii funkční způsobilosti (čl. 9) a mimo in-house režim (čl. 10.6). Postih dle čl. 5.3.

8.3 **Off-label použití AI ZP.** Použití mimo určený účel je zakázáno. Výjimečně smí **lékař** postupovat podle **§ 42 zákona č. 375/2022 Sb.**, a to pouze při současném splnění všech podmínek:
- a) je ohrožen život nebo zdraví pacienta;
- b) není k dispozici jiný prostředek potřebných vlastností;
- c) takový způsob použití je klinicky ověřen u podobného typu prostředku;
- d) pacient (zákonný zástupce, opatrovník) je předem informován o této skutečnosti, důvodech, možných důsledcích a rizicích a je vyžádán jeho souhlas; neumožňuje-li to zdravotní stav pacienta, učiní tak lékař neprodleně, jakmile to bude možné (§ 42 odst. 2);
- e) lékař provede záznam do zdravotnické dokumentace (postup, důvody, podaná informace);
- f) lékař případ bez zbytečného odkladu oznámí AI Officerovi; Komise případy vyhodnocuje.

Opakované nebo plánované off-label používání je nepřípustné; vyžaduje změnu určeného účelu výrobcem nebo klinickou zkoušku.

8.4 **Klinická autonomie a lege artis.** Riziková třída ZP **sama o sobě nezavazuje** lékaře řídit se výstupem AI. Lékař se řídí určeným účelem prostředku, léčebnými postupy a protokoly a vždy posuzuje celkový stav pacienta. **Konečnou diagnózu a léčbu určuje lékař.** Lékaři musí znát indikace a limity konkrétního AI systému.

8.5 **Postup při rozporu AI vs. lékař.** Liší-li se výstup AI od úsudku lékaře, postupuje se dle čl. 17; vždy se pořídí řádný záznam zdůvodnění do zdravotnické dokumentace a v indikovaných případech se zajistí konzultace dalšího specialisty.

8.6 **Black-box řešení v péči.** AI fungující jako black box připojený do sítě nemocnice smí být nasazen pouze po posouzení MKB (čl. 15) a musí u něj být doloženy požadavky na přesnost, spolehlivost a kybernetickou bezpečnost po celý životní cyklus (MDR/IVDR, MDCG 2019-16, Akt o AI).

8.7 **Validace a verifikace.** Před nasazením do klinické praxe musí být doložena posouzená shoda a provedena **lokální verifikace** v prostředí poskytovatele (vstupní data, integrace, výkonnost na místní populaci, zkreslení vůči skupinám pacientů dle zásad FUTURE-AI). Výsledky se zaznamenají do Registru AI.

8.8 **Povinnosti při provozu (čl. 26 Aktu o AI, uplatňované ihned jako vnitřní standard):**
- a) používání v souladu s návodem k použití;
- b) určení fyzických osob vykonávajících lidský dohled;
- c) zajištění, že vstupní data jsou relevantní a dostatečně reprezentativní vzhledem k určenému účelu, pokud je poskytovatel má pod kontrolou;
- d) průběžné monitorování provozu; při podezření na riziko **pozastavení používání** a informování výrobce/dodavatele a příslušného orgánu;
- e) uchovávání automaticky generovaných protokolů (logů) po dobu **nejméně 6 měsíců**, nestanoví-li jiný předpis nebo čl. 17.6 dobu delší;
- f) informování zaměstnanců a jejich zástupců před zavedením vysoce rizikového AI na pracovišti;
- g) informování osob, o nichž vysoce rizikový AI systém rozhoduje nebo při rozhodování napomáhá (čl. 16).

8.9 **Aktualizace a změny verzí.** Každá aktualizace AI systému, která může ovlivnit jeho používání nebo výkonnost, podléhá řízení změn (čl. 15), novému ověření v rozsahu určeném Komisí a doškolení uživatelů; verze se zapisuje do Registru AI. Kontinuálně se učící systémy smějí být nasazeny jen tehdy, je-li změna chování kryta posouzením shody výrobce.

8.10 **Vestavěná AI.** AI vestavěná v přístroji (akvizice, rekonstrukce obrazu, segmentace, měření) je součástí ZP a podléhá jeho režimu; samostatně se do dokumentace pacienta nezaznamenává, eviduje se však v Registru AI.

8.11 **Strukturovaná data a standardy elektronického zdravotnictví.** AI systém, který vytváří nebo předvyplňuje záznamy předávané do centrálních služeb elektronického zdravotnictví, musí respektovat závazné standardy elektronického zdravotnictví vydané MZd (datové struktury, formáty, číselníky).

8.12 **Monitoring po nasazení a vigilance.** Pracoviště průběžně sleduje výkonnost a bezpečnost AI; chyby, anomálie a podezření na nežádoucí příhodu hlásí dle čl. 20.

---

## 9. Režim B — AI ve výzkumu a klinických zkouškách

9.1 **Použití AI ZP bez posouzené shody u pacientů k diagnostice/péči je možné výhradně v rámci klinické zkoušky / studie funkční způsobilosti** provedené v souladu s MDR/IVDR a zákonem č. 375/2022 Sb. Systémy ve fázi vývoje smějí být jinak učeny, testovány a validovány pouze na **oddělených a anonymizovaných datech**, bez vlivu na péči.

9.2 **Druhy klinických zkoušek ZP (MDR):**
- a) klinická zkouška k prokázání shody (čl. 62 MDR) — **vyžaduje povolení SÚKL**;
- b) následné klinické sledování po uvedení na trh (PMCF) prostředku s CE v rámci určeného účelu (čl. 74 MDR) — zahrnuje-li dodatečné invazivní nebo zatěžující postupy, **ohlášení SÚKL nejméně 30 dnů předem**;
- c) jiné klinické zkoušky (čl. 82 MDR, § 22 zákona č. 375/2022 Sb.) — **ohlášení SÚKL 60 dnů před zahájením** prostřednictvím ISZP; SÚKL může zahájení nepovolit;
- u IVD studie funkční způsobilosti podle čl. 57 a násl. IVDR.

Zařazení zkoušky určuje Komise s právníkem a správcem ZP; v pochybnostech se vyžádá stanovisko SÚKL. Provádění klinické zkoušky v rozporu s čl. 62 MDR nebo jiné klinické zkoušky v rozporu s čl. 82 MDR je přestupkem s pokutou až 30 mil. Kč.

9.3 **Informovaný souhlas:** Subjekt hodnocení musí udělit **písemný informovaný souhlas**; jeho text je součástí dokumentace předkládané SÚKL a etické komisi.

9.4 **Etická komise:** Bez kladného stanoviska příslušné etické komise se zkouška nezahájí. Pro celou dobu zkoušky musí být sjednáno pojištění.

9.5 **Poskytování dat externím subjektům pro výzkum/vývoj:**
- a) **preferovaná cesta = anonymizovaná data** při dodržení ISO 25237 a posouzení reziduálního rizika identifikace;
- b) jinak je nezbytný souhlas pacienta, resp. jiný zákonný titul podle čl. 6 a čl. 9 GDPR;
- c) každé poskytnutí dat schvaluje DPO a Komise; uzavírá se smlouva vymezující účel, rozsah, dobu, zabezpečení, zákaz reidentifikace a zákaz dalšího předání;
- d) **model natrénovaný na osobních údajích pacientů se nepovažuje automaticky za anonymní** (stanovisko EDPB 28/2024); dokud není doloženo, že pravděpodobnost extrakce osobních údajů z modelu je zanedbatelná, nakládá se s modelem jako s osobními údaji;
- e) od použitelnosti kapitoly IV **EHDS** (26. 3. 2029, u některých kategorií 26. 3. 2031) se sekundární využití elektronických zdravotních dat řídí též tímto nařízením (povolení k přístupu, zabezpečené prostředí zpracování); do té doby se postupuje podle písm. a) až d).

9.6 **Reziduální riziko anonymizace:** Vždy se hodnotí kvalita a účinnost anonymizace a dostupnost „dodatečných informací" u příjemce, které by umožnily zpětnou identifikaci. Při nezanedbatelném riziku se data neposkytnou.

9.7 **Testování v reálných podmínkách** vysoce rizikového AI podle čl. 60 Aktu o AI mimo regulační sandbox je přípustné jen za podmínek tam stanovených a se schválením Komise; nenahrazuje klinickou zkoušku podle MDR/IVDR.

9.8 Veškeré výzkumné použití se eviduje v Registru AI a v evidenci výzkumných projektů.

---

## 10. Režim C — Vývoj AI a „vibe coding"

10.1 **Působnost:** Vlastní vývoj AI/SW poskytovatelem, společný vývoj s partnery a vývoj s asistencí generativní AI („vibe coding").

10.2 **Klíčové pravidlo statusu ZP:** Vyvíjí-li se SW/AI, jehož **určený účel naplní definici ZP**, vztahují se na něj MDR/IVDR a takový SW **nesmí být použit v reálné péči** bez posouzení shody (CE) nebo bez splnění všech podmínek in-house režimu (čl. 10.6); do té doby smí být ověřován pouze v režimu čl. 9. Vývojový stav ≠ povolení k použití v péči.

10.3 **Data a prostředí ve vývoji a testování:**
- pro vývoj/testování se primárně používají **anonymizovaná nebo syntetická data**;
- použití reálných pacientských dat vyžaduje právní titul, DPIA a kladné stanovisko DPO;
- **provozní, vývojové, testovací, zálohovací a administrátorské prostředí musí být oddělena** a data v nich chráněna (§ 12 vyhlášky č. 409/2025 Sb.);
- bezpečnostní požadavky se stanoví předem a zahrnou do zadání vývoje; významné změny podléhají řízení změn.

10.4 **„Vibe coding" — zvláštní pravidla:**
- a) **žádná reálná pacientská/osobní/citlivá data, tajemství, přístupové údaje, klíče ani bezpečnostní konfigurace se nesmí vkládat do generativních AI nástrojů**, které nejsou schváleny Komisí a smluvně ošetřeny (čl. 12 a 13); nástroje dotčené varováním NÚKIB (čl. 12.6) jsou zakázány;
- b) veškerý AI-generovaný kód podléhá **povinnému lidskému review**, bezpečnostnímu přezkumu (SAST/DAST, kontrola závislostí a jejich původu, vedení soupisu komponent — SBOM), licenční kontrole a testování před nasazením;
- c) za AI-generovaný kód a jeho důsledky **odpovídá vývojář a poskytovatel** — odpovědnost nelze přenést na nástroj;
- d) vede se evidence, které části kódu vznikly za asistence AI, jaký nástroj a verze byly použity;
- e) AI kódovací agenti nesmějí mít přístup k produkčním systémům, produkčním datům ani k oprávněním pro nasazení do produkce; nasazení schvaluje člověk;
- f) generativní AI **nesmí** být použita k vygenerování klinického rozhodovacího kódu, který by obešel režim ZP (čl. 8) — takový výstup by byl nelegálním ZP;
- g) vzhledem k tomu, že pokročilé modely AI zkracují dobu mezi zveřejněním a zneužitím zranitelnosti (situační report NÚKIB z 18. 6. 2026), musí mít každý vyvíjený SW určen proces přijímání a řešení hlášených zranitelností a rychlého záplatování.

10.5 **Bezpečný vývojový životní cyklus (SDLC):** Uplatní se řízení rizik (ISO 14971), procesy životního cyklu softwaru (IEC 62304), bezpečnost zdravotnického SW (IEC 82304-1, IEC 81001-5-1), QMS (ISO 13485, je-li ZP), aplikační bezpečnost a kryptografie dle ZoKB (čl. 15) a u AI ISO/IEC 42001, ISO/IEC 23894, popř. EN 18286.

10.6 **Vlastní AI naplňující definici ZP — in-house režim (čl. 5 odst. 5 MDR/IVDR).** Poskytovatel se stává **in-house výrobcem**. AI smí být používána pouze při splnění všech podmínek, zejména:
- a) prostředek **není převeden jinému právnímu subjektu** (subjektu s jiným IČO) a není vyráběn v průmyslovém měřítku;
- b) výroba a používání probíhají v rámci vhodného systému řízení kvality;
- c) je písemně odůvodněno, že specifické potřeby cílové skupiny pacientů nelze uspokojit (nebo na odpovídající úrovni účinnosti) rovnocenným prostředkem dostupným na trhu;
- d) prostředek splňuje **obecné požadavky na bezpečnost a účinnost (příloha I MDR/IVDR)**;
- e) je vypracováno a zveřejněno prohlášení a vedena dokumentace (výrobní proces, návrh, účinnost, určený účel);
- f) jsou vyhodnocovány zkušenosti z klinického používání a přijímána nápravná opatření;
- g) SÚKL jsou na vyžádání poskytnuty informace o prostředku (§ 38 odst. 3 zákona č. 375/2022 Sb.); u IVD laboratoř splňuje ČSN EN ISO 15189.

Vstup do in-house režimu schvaluje **výhradně ředitel** na návrh Komise po právním posouzení; postupuje se podle MDCG 2023-1. In-house MDAI není podle MDCG 2025-6 vysoce rizikovým systémem podle čl. 6 odst. 1 Aktu o AI, neboť nepodléhá posouzení oznámeným subjektem; poskytovatel přesto uplatní požadavky čl. 8.8 a sleduje avizované doplňující pokyny.

10.7 **Dodání vlastního AI/SW třetím osobám** (uvedení na trh) je možné pouze po splnění povinností výrobce podle MDR/IVDR (je-li ZP), poskytovatele AI systému podle Aktu o AI a — nejde-li o ZP — výrobce podle CRA. Schvaluje ředitel.

10.8 **Vlastní AI, která není ZP** (např. interní asistent postavený na obecném modelu): poskytovatel je **poskytovatelem AI systému** ve smyslu Aktu o AI; systém se klasifikuje dle čl. 7, eviduje a schvaluje dle čl. 18 a podléhá povinnostem transparentnosti podle čl. 50.

---

## 11. Režim D — Provozní a administrativní AI (THP zaměstnanci)

11.1 **Působnost:** AI pro administrativu, ekonomiku, HR, nákup, logistiku, správu budov, plánování směn, reporting, právní agendu, zpracování dokumentů, převod řeči na text, překlady, generování textů, obrazu a videa apod. (typicky **ne-ZP**).

11.2 **Pouze schválené systémy.** I provozní AI podléhá schválení Komisí (zjednodušený režim dle čl. 18.3) a evidenci v Registru AI.

11.3 **Ochrana dat:** Platí GDPR, minimalizace dat a DPIA tam, kde je třeba. Do nástrojů, které nebyly kladně posouzeny DPO, je zakázáno zadávat osobní údaje, zejména zvláštní kategorie údajů.

11.4 **Personální agenda:**
- a) **Používání administrativní AI k hodnocení zaměstnanců je zakázáno** (metodický pokyn MZd, Věstník č. 9/2025);
- b) AI pro nábor, výběr, rozhodování o pracovních podmínkách, přidělování úkolů na základě chování či osobních rysů a monitorování pracovníků je **vysoce rizikovým systémem** (příloha III bod 4 Aktu o AI) a smí být zavedena jen na základě zvláštního rozhodnutí ředitele po FRIA, DPIA a projednání se zástupci zaměstnanců;
- c) AI nesmí být jediným základem rozhodnutí s právními nebo obdobně významnými účinky vůči osobě (čl. 22 GDPR);
- d) rozpoznávání emocí zaměstnanců je zakázáno (čl. 5.11).

11.5 **Zákaz automatizovaného rozhodování bez lidské kontroly.** Rozhodnutí navržená administrativní AI schvaluje před provedením odpovědná osoba.

11.6 **Zákaz „stínové AI":** Zaměstnanci nesmí pořizovat ani používat neschválené AI nástroje (včetně bezplatných online služeb, rozšíření prohlížeče a AI funkcí zapnutých v jinak schváleném softwaru bez posouzení) pro pracovní agendu s daty poskytovatele.

11.7 **Bezpečné používání:** K AI se přistupuje ze **zabezpečených zařízení poskytovatele, nikoli ze soukromých přístrojů**; kde je to možné, použije se **vícefaktorová autentizace**; přístupové údaje se nesdílejí.

11.8 **Transparentnost vůči adresátům:** Komunikuje-li AI navenek (např. chatbot, hlasový automat), musí být osoba informována, že komunikuje s AI (čl. 50 Aktu o AI); vždy musí být dostupný kontakt na člověka.

11.9 **Logistická a plánovací AI s dopadem na péči** (plánování operačních sálů, lůžek, objednávání pacientů, třídění) se posuzuje podle čl. 7.4; třídění pacientů v urgentní péči je vysoce rizikové a podléhá režimu A přiměřeně.

---

## 12. Režim E — Generativní AI a velké jazykové modely (LLM)

12.1 Tento režim platí **průřezově** pro jakékoli použití generativní AI / LLM ve všech ostatních režimech a má **přednost svou přísností**.

12.2 **Absolutní zákazy:**
- vkládání pacientských, osobních, zdravotních a citlivých provozních dat, přístupových údajů, klíčů, neanonymizovaných snímků či dokumentace do **veřejných / neschválených** generativních AI nástrojů;
- spoléhání na výstup generativní AI jako na klinické rozhodnutí bez ověření kvalifikovaným pracovníkem;
- **zařazení neověřeného AI-generovaného obsahu do zdravotnické dokumentace**;
- vydávání AI-generovaného obsahu za ověřený bez kontroly (riziko „halucinací");
- používání obecného LLM k diagnostice, návrhu léčby nebo dávkování u konkrétního pacienta, není-li systém ZP s odpovídajícím určeným účelem.

12.3 **Povolené použití** generativní AI je možné pouze:
- s nástroji **schválenými Komisí**, provozovanými v režimu, který smluvně vylučuje trénink na vložených datech a zaručuje zpracování dat v souladu s GDPR a čl. 13 a 14;
- pro účely, kde nedochází ke zpracování nepovolených dat;
- s povinným lidským ověřením výstupu před použitím; za obsah odpovídá ten, kdo jej použil.

12.4 **Dokumentační AI** (převod řeči na text, „AI scribe", sumarizace, návrhy zpráv, vyhledávání nad dokumentací — RAG):
- a) před pořízením se posoudí, zda určený účel nenaplňuje definici ZP (Příloha 4); nástroj pouze přepisující či formálně upravující text zpravidla ZP není, nástroj odvozující klinické závěry ZP být může;
- b) zdravotnický pracovník výstup **vždy zkontroluje, opraví a autorizuje**; odpovědnost za záznam nese on;
- c) nahrávání rozhovoru s pacientem vyžaduje informování pacienta a právní titul dle stanoviska DPO; nahrávky se neuchovávají déle, než je nezbytné;
- d) systém musí zaznamenávat, že text vznikl s využitím AI (čl. 17.6).

12.5 **Označování a transparentnost (čl. 50 Aktu o AI, použitelný od 2. 8. 2026):**
- osoby komunikující s AI systémem musí být informovány, že jde o AI;
- syntetický zvukový, obrazový, video a textový obsah musí být poskytovatelem AI systému strojově čitelně označen; poskytovatel pořizuje jen nástroje, které tuto povinnost plní;
- „deepfake" obsah a AI-generované texty zveřejňované za účelem informování veřejnosti o záležitostech veřejného zájmu se označují jako uměle vytvořené, ledaže prošly lidskou kontrolou s redakční odpovědností;
- postupuje se podle pokynů Komise k čl. 50 a Kodexu zásad pro označování obsahu generovaného AI.

12.6 **Varování NÚKIB — DeepSeek.** Používání produktů, aplikací, řešení, webových a API služeb společnosti DeepSeek (a společností s ní propojených) je **zakázáno** na všech zařízeních poskytovatele a zařízeních přistupujících k jeho systémům i pro jakákoli data poskytovatele. Lokální nasazení open-source modelu bez jakékoli komunikace se servery této společnosti, na které se varování nevztahuje, je možné jen na základě hodnocení rizik MKB a schválení Komise a nikdy ne v režimu A.

12.7 **Výběr modelu a poskytovatele GPAI.** Při výběru se zohledňuje, zda poskytovatel obecného modelu plní povinnosti kapitoly V Aktu o AI (použitelné od 2. 8. 2025), zda přistoupil ke Kodexu zásad pro obecné modely AI, kde jsou data zpracovávána, a zda se ho týká varování NÚKIB (čl. 13.8).

12.8 **AI komunikující přímo s pacientem** (chatbot, hlasový asistent, generované informace pro pacienta): pacient musí být jasně informován, že službu poskytuje AI, a postupuje se podle čl. 16.3. Poskytuje-li systém individuální zdravotní doporučení, posuzuje se jako ZP.

12.9 **Klinické LLM** jsou-li ZP, podléhají režimu A; jinak režimu D a tomuto článku, vždy s lidským dohledem.

---

## 13. Požadavky na dodavatele (přísný režim)

> Tento článek je **kogentní**. Posouzení dodavatele je **povinné před pořízením** každého AI systému (regulatorní soulad, správa dat, ochrana osobních údajů, kybernetická bezpečnost) a smluvně musí být upravena odpovědnost, zabezpečení dat a nakládání s výstupy AI. Bez splnění všech relevantních bodů nesmí být dodavatel vybrán ani AI systém nasazen. V pochybnostech se uplatní **princip předběžné opatrnosti** — nenasazovat. Požadavky se promítají do zadávacích podmínek veřejných zakázek v souladu se zákonem č. 134/2016 Sb.

13.1 **Doklady o shodě a statusu ZP:**
- a) **písemné prohlášení dodavatele, zda je software kvalifikován jako ZP/IVD**, v jaké rizikové třídě, podle kterého pravidla a s jakým určeným účelem (MDCG 2019-11 rev. 1); tvrzení „nejde o ZP" musí být odůvodněno;
- b) platné **označení CE** a **EU prohlášení o shodě** dle MDR/IVDR;
- c) **certifikát oznámeného subjektu** (u tříd IIa a vyšších, IVD třídy B a vyšších) s ověřenou platností a rozsahem;
- d) **návod k použití v českém jazyce**;
- e) doložení **registrace v RZPRO/ISZP** (nebo zdůvodnění + prohlášení o shodě);
- f) informace o verzi softwaru, na kterou se posouzení shody vztahuje, a závazek oznamovat změny verzí předem;
- g) údaje o klinickém hodnocení a výkonnosti (populace, na které byl systém validován; známá omezení a zkreslení).

13.2 **Soulad s Aktem o AI:**
- a) vymezení role dodavatele (poskytovatel AI systému, dovozce, distributor) a klasifikace systému dle rizika s odůvodněním;
- b) u **vysoce rizikových** systémů doložení plnění požadavků čl. 8–15 Aktu o AI (řízení rizik, správa dat, technická dokumentace, automatické zaznamenávání událostí, transparentnost a návod k použití, lidský dohled, přesnost, robustnost, kybernetická bezpečnost), systém řízení kvality (čl. 17; přednostně podle **EN 18286**), EU prohlášení o shodě a registrace v databázi EU — nejpozději od data použitelnosti; **do té doby závazný harmonogram dosažení shody** jako smluvní povinnost;
- c) zpřístupnění automaticky generovaných protokolů (logů) poskytovateli v rozsahu potřebném pro plnění čl. 8.8 a 17.6;
- d) u systémů podle čl. 50 doložení plnění povinností transparentnosti (informování o interakci s AI, strojově čitelné označení syntetického obsahu);
- e) u řešení postavených na obecném modelu AI identifikace modelu, jeho poskytovatele a verze, doložení plnění povinností kapitoly V Aktu o AI a opatření proti manipulaci se vstupy (prompt injection), otravě dat a úniku dat;
- f) součinnost při FRIA a DPIA.

13.3 **Kybernetická bezpečnost dodavatele (přísně):**
- a) platný certifikát **ISO/IEC 27001** **výrobce i dodavatele**; v rozsahu certifikace musí být **explicitně zahrnut vývoj a nasazování SW**;
- b) soulad s **ISO 27799**;
- c) u zdravotnického SW **IEC 82304-1**, **IEC 62304** a **IEC 81001-5-1**; u ZP **ISO 13485** a **ISO 14971** a doložení kybernetické bezpečnosti podle **MDCG 2019-16 rev. 1**;
- d) pro anonymizaci/pseudonymizaci **ISO 25237**;
- e) **ISO/IEC 42001** (u dodavatelů vysoce rizikových AI vyžadováno, není-li doložena EN 18286; jinak doporučeno);
- f) u softwaru a produktů s digitálními prvky, které nejsou ZP, soulad s **CRA** od dat jeho použitelnosti (čl. 15.5);
- g) **dostupnost bezpečnostních aktualizací po celou dobu životního cyklu**, proces přijímání a řešení zranitelností se závaznými lhůtami, soupis softwarových komponent (SBOM);
- h) kryptografické algoritmy v souladu s doporučením NÚKIB (čl. 15.7);
- i) vícefaktorová autentizace a řízení privilegovaných přístupů při vzdálené správě; vzdálený přístup dodavatele pouze přes prostředky určené poskytovatelem, zaznamenávaný a časově omezený;
- j) seznámení dodavatele s bezpečnostními pravidly poskytovatele a závazek je plnit (§ 9 vyhlášky č. 409/2025 Sb.).

13.4 **Ochrana dat (smluvně):**
- a) **smlouva o zpracování osobních údajů** dle čl. 28 GDPR;
- b) jasné vymezení **lokality zpracování a uložení dat**; zpracování zdravotních údajů přednostně v EU/EHP; přenos do **třetích zemí** jen při splnění kap. V GDPR, po schválení DPO a s ohledem na čl. 13.8 a 14.5;
- c) **zákaz tréninku, dolaďování a zlepšování modelů na datech poskytovatele** (včetně vstupů, výstupů a metadat) bez výslovného právního titulu a písemného souhlasu;
- d) zákaz využití dat k jinému účelu, minimalizace, šifrování při přenosu i uložení;
- e) součinnost při výkonu práv subjektů údajů a při porušení zabezpečení.

13.5 **Smluvní ujednání (přísně).** Smlouva s dodavatelem AI musí obsahovat alespoň následující ujednání; u **významného dodavatele** musí smlouva obsahovat relevantní ujednání podle **přílohy č. 5 vyhlášky č. 409/2025 Sb.** (písm. a) až r)) ze zákona (§ 9 odst. 1 písm. f) vyhlášky), u ostatních dodavatelů AI je poskytovatel vyžaduje touto směrnicí:
- a) zajištění důvěrnosti, integrity a dostupnosti včetně **mlčenlivosti**;
- b) oprávnění poskytovatele užívat data; vlastnictví dat a výstupů AI náleží poskytovateli;
- c) autorství a licence k programovému kódu;
- d) **právo zákaznického auditu** u dodavatele (poskytovatelem nebo třetí stranou);
- e) **řetězení dodavatelů** — poddodavatelé (včetně poskytovatelů cloudu a modelů) jsou vázáni ve stejném rozsahu; změna poddodavatele jen se souhlasem;
- f) povinnost dodržovat bezpečnostní politiky poskytovatele;
- g) **řízení změn** — oznamování změn verzí, modelu a funkcionality předem;
- h) soulad s právními předpisy (MDR/IVDR, Akt o AI, GDPR, ZoKB);
- i) **povinnost bez zbytečného odkladu informovat** o kybernetických bezpečnostních incidentech, o způsobu řízení rizik a zbytkových rizicích, o **významné změně ovládání dodavatele nebo vlastnictví zásadních aktiv**, o **žádostech cizích orgánů o přístup k datům** a o osobách s přístupem k důvěrným informacím;
- j) **exit strategie** a přenositelnost;
- k) řízení kontinuity činností;
- l) **SLA** (dostupnost, doby reakce, řešení incidentů, bezpečnostní aktualizace);
- m) pravidla bezpečného vývoje;
- n) formát předání dat po ukončení;
- o) likvidace dat;
- p) **právo jednostranně odstoupit / ukončit smlouvu** při významné změně kontroly nad dodavatelem;
- q) **sankce** za porušení povinností;
- r) zpřístupnění dat cizímu orgánu jen po přezkumu zákonnosti, s vynaložením úsilí tomu zabránit a v minimálním rozsahu;
- s) převzetí **odpovědnosti výrobce** za bezpečnost, účinnost a vady prostředku a za újmu způsobenou vadou výrobku; **pojištění odpovědnosti** v adekvátní výši; zákaz smluvního vyloučení nebo nepřiměřeného omezení odpovědnosti za újmu na zdraví;
- t) povinnost hlásit poskytovateli **závažné nežádoucí příhody, závažné incidenty AI a bezpečnostní nápravná opatření** a poskytovat součinnost při vigilanci;
- u) doložení **transparentnosti** modelu v rozsahu nezbytném pro lidský dohled a zajištění školení uživatelů výrobcem/dodavatelem před zahájením používání a při aktualizacích.

13.6 **Hodnocení rizik a průběžná kontrola.** Před uzavřením smlouvy (v rámci zadávacího řízení) provede MKB hodnocení rizik souvisejících s plněním. Významní dodavatelé se evidují a jsou o svém zařazení písemně informováni. Plnění smluv a bezpečnostních opatření se **pravidelně přezkoumává (min. 1× ročně)**; zjištěné nedostatky se řeší bez zbytečného odkladu.

13.7 **Subdodavatelé:** Dodavatel ručí za soulad všech subdodavatelů s touto směrnicí a předloží jejich úplný seznam včetně zemí zpracování.

13.8 **Vyloučení a omezení z důvodu varování NÚKIB a bezpečnosti dodavatelského řetězce:**
- a) AI systém, u něhož dochází k **předávání systémových nebo uživatelských dat do ČLR (včetně Hongkongu a Macaa) nebo subjektům tam usídleným**, anebo ke **vzdálené správě z těchto území**, **nesmí být použit v režimech A a B ani pro zpracování osobních údajů**; v ostatních případech jen po hodnocení rizik s úrovní hrozby „Vysoká" a schválení Komise;
- b) produkty a služby DeepSeek dle čl. 12.6 jsou zakázány;
- c) dodavatel musí písemně prohlásit, zda se na něj nebo jeho poddodavatele některé varování či opatření NÚKIB vztahuje, a oznámit každou změnu;
- d) MKB sleduje nová varování, opatření a mechanismus prověřování bezpečnosti dodavatelského řetězce podle ZoKB a navrhuje Komisi opatření.

13.9 **Akceptační kritéria:** Splnění bodů 13.1–13.8 se vyhodnotí pomocí **Přílohy 2**; výsledek schvaluje Komise.

---

## 14. Ochrana osobních a zdravotních dat

14.1 Údaje o zdravotním stavu jsou **zvláštní kategorií** osobních údajů (čl. 9 GDPR) s nejvyšší úrovní ochrany.

14.2 **Právní titul** zpracování musí být určen před zahájením; pro každé nasazení AI zpracovávající osobní údaje se posoudí nutnost **DPIA** (čl. 35 GDPR) — u AI zpracovávající zdravotní údaje ve velkém rozsahu a u vysoce rizikových AI je DPIA povinná. DPIA a FRIA (čl. 6.10) se zpracovávají koordinovaně.

14.3 **Anonymizace/pseudonymizace** dle ISO 25237; preferuje se anonymizace. Hodnotí se reziduální riziko reidentifikace. Pro modely AI platí čl. 9.5 písm. d).

14.4 **Minimalizace** — vkládá se jen nezbytný rozsah údajů k zajištění funkčnosti.

14.5 **Přenosy do třetích zemí:**
- přípustné jen při dodržení kap. V GDPR a po schválení DPO;
- i u anonymizovaných dat se hodnotí kvalita anonymizace a riziko zpětné identifikace;
- pro ČLR (včetně Hongkongu a Macaa) platí čl. 13.8;
- hodnotí se riziko přístupu cizích orgánů k datům (čl. 13.5 písm. i) a r)).

14.6 **Práva subjektů údajů** (přístup, oprava, výmaz, námitka, práva při automatizovaném rozhodování) musí zůstat zajištěna i při použití AI. Osoba dotčená rozhodnutím založeným na výstupu vysoce rizikového AI systému podle přílohy III má právo na vysvětlení úlohy AI v rozhodovacím procesu (čl. 86 Aktu o AI).

14.7 **Zdravotnická dokumentace:** AI-generované výstupy zařazené do dokumentace podléhají vyhlášce č. 444/2024 Sb. a právu pacienta na informace a přístup (čl. 16 a 17).

14.8 **Zpracování zvláštních kategorií údajů pro zjišťování a nápravu zkreslení** vysoce rizikových AI systémů (čl. 4a a čl. 10 Aktu o AI) je přípustné jen v nezbytně nutném rozsahu, za záruk tam uvedených a se schválením DPO.

14.9 Garant a DPO sledují stanoviska a pokyny **EDPB** a **ÚOOÚ** k AI (ÚOOÚ dosud samostatnou metodiku ke generativní AI nevydal; EDPB v roce 2026 předložil ke konzultaci pokyny k anonymizaci a ke stahování dat pro generativní AI).

---

## 15. Kybernetická bezpečnost

15.1 Každý AI systém se **zařadí do systému řízení bezpečnosti informací** (ISO/IEC 27001, ISO 27799; § 3 vyhlášky č. 409/2025 Sb.), eviduje se jako aktivum a podrobí **hodnocení rizik** před pořízením, při významné změně a pravidelně min. 1× ročně.

15.2 Politika informační bezpečnosti se **neomezuje pouze na pacientská data**, ale komplexně na všechna informační aktiva.

15.3 **Zákon č. 264/2025 Sb. (ZoKB).** Poskytovatel plní povinnosti podle svého režimu (čl. 4.3). Pro AI systémy se uplatní zejména:
- řízení dodavatelů (§ 9 a příloha č. 5 vyhlášky č. 409/2025 Sb.) — čl. 13;
- akvizice, vývoj a údržba (§ 12) — bezpečnostní požadavky v zadání, oddělení prostředí, bezpečnostní aktualizace po dobu životního cyklu;
- řízení změn — nasazení a aktualizace AI systému a změna modelu jsou změnou, která se hodnotí;
- řízení přístupu, správa identit a vícefaktorová autentizace;
- zaznamenávání událostí a jejich vyhodnocování;
- aplikační bezpečnost; kryptografie; řízení kontinuity (postup při výpadku AI — čl. 15.9);
- **zohlednění varování NÚKIB** v hodnocení rizik (§ 22 ZoKB).

15.4 **Black-box AI v síti:** Připojení vyžaduje doložení přesnosti, spolehlivosti a kybernetické bezpečnosti, segmentaci sítě, řízení přístupů, monitoring a opatření proti manipulaci se vstupy/daty. AI systém nesmí mít širší oprávnění, než je nezbytné; AI agenti nesmějí samostatně provádět nevratné operace v klinických a produkčních systémech.

15.5 **CRA.** Software a produkty s digitálními prvky, které **nejsou ZP ani IVD** (na ty se CRA nevztahuje), musí od **11. 12. 2027** splňovat základní požadavky CRA a nést označení CE; výrobci od **11. 9. 2026** hlásí aktivně zneužívané zranitelnosti a závažné incidenty. Poskytovatel tyto požadavky vyžaduje smluvně (čl. 13.3). Kybernetická bezpečnost ZP se řídí MDR/IVDR a MDCG 2019-16.

15.6 **Hrozby specifické pro AI:** manipulace se vstupy (prompt injection), otrava trénovacích dat, únik dat přes výstupy modelu, krádež modelu, zneužití identity a syntetického obsahu (deepfake) k sociálnímu inženýrství, kompromitace dodavatelského řetězce modelu a knihoven. Seznam hrozeb se vytváří v kontextu organizace s využitím materiálů NÚKIB; zahrnuje i fyzické hrozby.

15.7 **Kryptografie.** Šifrování dat v přenosu i v klidu s využitím pouze aktuálně odolných algoritmů podle **doporučení NÚKIB „Minimální požadavky na kryptografické algoritmy"** (v4.1). Poskytovatel se **již nyní připravuje na přechod ke kvantově odolné kryptografii**: vede přehled použité kryptografie, u nově pořizovaných systémů vyžaduje kryptografickou agilitu a plán přechodu a u ustanovení klíčů chránících údaje s dlouhodobou potřebou důvěrnosti (zdravotní a genetická data) postupuje podle termínů doporučených NÚKIB (podle přílohy doporučení z 5. 2. 2025 přechod pro informace kritické úrovně důvěrnosti do konce roku 2030). Dlouhodobá citlivost zdravotních dat činí hrozbu „ulož nyní, dešifruj později" aktuální již dnes.

15.8 **Řízení zranitelností.** S ohledem na zrychlení zneužívání zranitelností pokročilými modely AI (situační report NÚKIB z 18. 6. 2026) poskytovatel stanoví priority a zkrácené lhůty pro záplatování, proces přijímání hlášení zranitelností a bezpečnostní kontrolu softwaru před nasazením.

15.9 **Kontinuita.** Pro každý AI systém v režimu A musí existovat postup pro případ výpadku nebo odstavení (náhradní pracovní postup bez AI), který je uživatelům znám a pravidelně ověřován.

15.10 **Hlášení kybernetických bezpečnostních incidentů** — čl. 20.2.

---

## 16. Informovaný souhlas a práva pacienta

16.1 **Použití AI ZP bez posouzené shody** (v rámci klinické zkoušky) **vyžaduje písemný informovaný souhlas** (čl. 9).

16.2 **Informování pacienta o použití certifikovaného AI.** V souladu s metodickým pokynem MZd (Věstník č. 13/2026):
- a) pacienta není nutné informovat o každém technickém nebo podpůrném využití AI (např. vestavěná rekonstrukce obrazu);
- b) pacient **musí být informován**, pokud AI **přímo komunikuje s pacientem**, pokud je výstup AI **předáván přímo pacientovi**, pokud je výstup **významným podkladem klinického rozhodnutí**, nebo pokud může **významně ovlivnit další postup**;
- c) je-li informace o využití AI **relevantní pro rozhodnutí pacienta**, je součástí poučení před udělením souhlasu s poskytnutím zdravotních služeb (§ 31 a § 34 zákona č. 372/2011 Sb.);
- d) využití AI **samo o sobě nezakládá povinnost samostatného informovaného souhlasu**; poskytovatel však informaci o využití AI zařazuje do informačních materiálů a informovaných souhlasů u výkonů, kde je AI významným podkladem rozhodnutí;
- e) pacientovi se vždy sdělí, že AI je **pouze podpůrný nástroj** a konečné rozhodnutí činí zdravotnický pracovník.

16.3 **Přímá interakce AI s pacientem a off-label použití.** Pokud AI systém přímo komunikuje s pacientem nebo je použit postupem podle čl. 8.3, musí být pacient informován a musí být získán jeho **souhlas**, přičemž musí být jasně uvedeno, že službu poskytuje AI (u off-label použití při ohrožení života nebo zdraví se postupuje podle § 42 odst. 2 zákona č. 375/2022 Sb.). Samotné informování off-label použití nelegalizuje (čl. 5.4).

16.4 **Právo odmítnout.** Požádá-li pacient o posouzení bez využití AI, vyhoví se mu, je-li to proveditelné bez ohrožení kvality a bezpečnosti péče; jinak je pacient poučen o důsledcích. Žádost a postup se zaznamenají.

16.5 **Přístup k dokumentaci:** Pacient má právo na veškeré informace shromážděné ve zdravotnické dokumentaci včetně výstupů AI, které jsou její součástí.

16.6 **Komunikace s pacientem** o AI musí být srozumitelná, nezavádějící a zdůrazňovat odpovědnost zdravotnického pracovníka. AI se nesmí vydávat za člověka.

---

## 17. Odpovědnost, dokumentace a řešení rozporu AI vs. člověk

17.1 **Odpovědnost poskytovatele.** Poskytovatel nese **plnou odpovědnost za řádné poskytování zdravotních služeb podle § 45 zákona č. 372/2011 Sb. i při využití AI**. Použití AI nezbavuje poskytovatele ani zdravotnické pracovníky odpovědnosti za postup lege artis.

17.2 **Odpovědnost za prostředek:** Za bezpečnost, účinnost a shodu AI ZP odpovídá **výrobce**; poskytovatel odpovídá za použití v souladu s určeným účelem, návodem a pokyny výrobce.

17.3 **Klinická odpovědnost:** Konečnou odpovědnost za diagnostické a léčebné rozhodnutí nese **zdravotnický pracovník** (nikoli AI systém).

17.4 **Postup při rozporu (AI pozitivní × lékař negativní a obráceně):** Vždy se:
1. zajistí **řádná dokumentace rozhodovacího procesu** včetně **zdůvodnění**, proč byl výstup AI vyhodnocen jinak;
2. uplatní **interní postup pro rozpory**, včetně možnosti **konzultace dalšího specialisty**;
3. pacient **informuje** dle čl. 16;
4. opakované nebo systematické rozpory hlásí AI Officerovi jako podnět k přezkumu systému.

17.5 **Odpovědnost za újmu — stav právní úpravy.** Návrh směrnice o odpovědnosti za AI byl Komisí stažen. Odpovědnost se řídí občanským zákoníkem a nově **směrnicí (EU) 2024/2853 o odpovědnosti za vadné výrobky**, podle níž je **software včetně AI výrobkem** a která se použije na výrobky uvedené na trh nebo do provozu po 9. 12. 2026 (česká transpozice v legislativním procesu). Důsledky pro poskytovatele: a) smluvně zajistit odpovědnost výrobce a dohledatelnost verzí; b) při vlastním vývoji, podstatné změně nebo úpravě AI může poskytovatel nést odpovědnost výrobce; c) uchovávat důkazy o používání v souladu s návodem.

17.6 **Provozní a auditní záznamy.** U AI systémů ovlivňujících péči se uchovávají záznamy umožňující zpětně zjistit: **označení a verzi systému, čas použití, vstupy a výstupy, zásahy uživatele (přijetí, úprava, odmítnutí) a chyby**. Doba uchování: nejméně 6 měsíců (čl. 26 Aktu o AI); u záznamů vztahujících se ke konkrétnímu pacientovi po dobu odpovídající době uchování zdravotnické dokumentace, nestanoví-li Komise s DPO jinak.

17.7 **Záznam ve zdravotnické dokumentaci (vyhláška č. 444/2024 Sb.).**
- a) Je-li výstup AI **významným podkladem** pro klinické rozhodování, diagnostiku nebo léčbu, zaznamená se tato skutečnost a relevantní výstup (popis či souhrn) do zdravotnické dokumentace.
- b) Záznam se provede **vždy**, pokud AI **změnila diagnostický nebo terapeutický postup**, **vyvolala diagnostickou nejistotu**, **významně ovlivnila rozhodnutí**, nebo byla použita **off-label**.
- c) Záznam musí **vždy obsahovat finální zhodnocení a rozhodnutí zdravotnického pracovníka**.
- d) Je-li při poskytování zdravotních služeb použit **zdravotnický prostředek rizikové třídy IIb nebo III** (tedy i AI software této třídy), je záznam o jeho použití ve zdravotnické dokumentaci **zákonnou povinností** (§ 39 odst. 3 zákona č. 375/2022 Sb.).
- e) Vestavěná AI (čl. 8.10) se jinak samostatně nezaznamenává.
- f) Neověřený výstup AI se do dokumentace nezařazuje (čl. 12.2).

17.8 **Důkazní hodnota AI:** Výstup AI může být v řízení posuzován jako jeden z podkladů rozhodnutí; klíčové je, zda zdravotnický pracovník postupoval lege artis.

---

## 18. Schvalovací proces a registr AI systémů

18.1 **Žádný AI systém nesmí být pořízen ani nasazen bez schválení.** Žadatel (vedoucí pracoviště / projektu) podá **Žádost o schválení AI** (Příloha 3) **před zahájením nákupu, pilotu nebo bezplatného zkušebního provozu**.

18.2 **Kroky schválení:**
1. **Klasifikace** (čl. 7, Příloha 4): ZP/ne-ZP, riziko a role dle Aktu o AI, význam pro kybernetickou bezpečnost.
2. **Posouzení dodavatele** (čl. 13, Příloha 2) včetně kontroly varování NÚKIB.
3. **Posouzení ochrany dat** (DPO): právní titul, DPIA, přenosy.
4. **Posouzení kybernetické bezpečnosti** (MKB): zařazení do ISMS, hodnocení rizik, významný dodavatel, síťové zapojení.
5. **Klinické posouzení** (u režimu A/B): účel, validace, lokální verifikace, způsob lidského dohledu, způsob dokumentace, etická komise/SÚKL kde je třeba.
6. **FRIA** (čl. 6.10), je-li systém vysoce rizikový.
7. **Právní posouzení**: smlouvy (čl. 13.5), odpovědnost, pojištění, zadávací řízení.
8. **Rozhodnutí Komise**: schválit / podmínečně / zamítnout.
9. **Zápis do Registru AI** (Příloha 1), určení odpovědné osoby, osob vykonávajících lidský dohled a plánu monitoringu.
10. **Školení a instruktáž** uživatelů před zahájením používání (čl. 19).
11. Je-li to Aktem o AI vyžadováno (čl. 49 odst. 3), **registrace používání vysoce rizikového systému v databázi EU** — posoudí právník.

18.3 **Zjednodušený režim** lze uplatnit u jednoznačně ne-ZP, nízkorizikové provozní AI nezpracovávající osobní ani citlivá data; i tak je nutná evidence v Registru AI, kontrola varování NÚKIB a stanovisko DPO, pokud jsou zpracovávány osobní údaje.

18.4 **Periodická revize** každého zapsaného systému min. 1× ročně (přínosy, rizika, incidenty, výkonnost, plnění smlouvy) a při změně účelu, verze, modelu, dodavatele, vlastnické struktury dodavatele nebo legislativy.

18.5 **Odstavení:** Komise nařídí okamžité odstavení AI systému při zjištění rizika pro pacienta, ztrátě CE/shody, závažném incidentu, vydání relevantního varování či opatření NÚKIB nebo porušení této směrnice. V naléhavém případě může systém odstavit AI Officer, MKB nebo vedoucí pracoviště s následným oznámením Komisi.

---

## 19. Vzdělávání a kompetence

19.1 **Gramotnost v oblasti AI (čl. 4 Aktu o AI ve znění nařízení (EU) 2026/1744).** Poskytovatel přijímá opatření na podporu rozvoje gramotnosti v oblasti AI u svých zaměstnanců a dalších osob, které AI jeho jménem provozují a používají, s ohledem na jejich znalosti, zkušenosti, vzdělání a kontext použití.

19.2 Každý uživatel AI musí být **proškolen před prvním použitím**; rozsah dle role (klinický uživatel, vývojář, THP, administrátor, vedení). Obsahem je vždy tato směrnice, Deset základních pravidel (Příloha 6), zásady FUTURE-AI, ochrana dat a kybernetická bezpečnost.

19.3 **Diagnostické a terapeutické AI (ZP):** před zahájením používání **školení od výrobce nebo dodavatele**; stanovil-li výrobce v návodu k použití povinnost instruktáže, provede ji osoba oprávněná podle § 41 zákona č. 375/2022 Sb. Uživatelé jsou poučeni podle § 39 odst. 1 písm. c) téhož zákona. Školení zahrnuje určený účel, indikace a limity, interpretaci výstupů, postup při chybě a rozporu (čl. 17) a způsob dokumentace.

19.4 Školení se opakuje **min. 1× ročně a vždy při aktualizaci nebo upgradu AI systému**, který ovlivňuje jeho používání.

19.5 Školení o kybernetické bezpečnosti zahrnuje rizika AI (únik dat do veřejných nástrojů, deepfake, sociální inženýrství) v souladu s požadavky vyhlášky č. 409/2025 Sb. na rozvoj bezpečnostního povědomí; vrcholné vedení absolvuje školení prokazatelně.

19.6 O školeních a instruktážích se vede evidence (vedoucí pracovníci; u ZP po dobu dle čl. 8.1 písm. g)); **bez doloženého školení nesmí pracovník daný AI systém používat**.

---

## 20. Kontrola, audit, hlášení incidentů a sankce

20.1 **Kontrola a audit.** Dodržování směrnice kontrolují Komise, AI Officer a vedoucí pracovišť průběžně; **interní audit AI min. 1× ročně** (soulad Registru AI se skutečností, dodržování určeného účelu, záznamy, školení, smlouvy s dodavateli). AI systémy jsou zahrnuty do auditu kybernetické bezpečnosti.

20.2 **Hlášení — co, komu a v jakých lhůtách:**

| Událost | Interně | Externě |
|---|---|---|
| **Jakákoli podezřelá situace, chybný výstup AI, anomálie** (i drobná) | ihned přímému nadřízenému, MKB a AI Officerovi; eviduje se | — |
| **Závažná nežádoucí příhoda AI ZP / podezření na vadu** | správce ZP, AI Officer; prostředek se zajistí | **výrobci a SÚKL** (vigilance dle MDR/IVDR a zákona č. 375/2022 Sb.) bez zbytečného odkladu; výrobci a SÚKL se poskytne součinnost a dokumentace |
| **Kybernetický bezpečnostní incident** | MKB | prvotní hlášení **bez zbytečného odkladu, nejpozději do 24 hodin** od zjištění prostřednictvím Portálu NÚKIB (režim vyšších povinností → NÚKIB; nižších → Národní CERT); u incidentu s významným dopadem **oznámení do 72 hodin** a **závěrečná zpráva do 30 dnů** (§ 15–16 ZoKB) |
| **Porušení zabezpečení osobních údajů** | DPO | **ÚOOÚ do 72 hodin** (čl. 33 GDPR); subjektům údajů dle čl. 34 GDPR |
| **Závažný incident nebo riziko vysoce rizikového AI systému** | AI Officer; používání se pozastaví | poskytovateli AI systému (výrobci), dovozci/distributorovi a příslušnému orgánu dozoru nad trhem (čl. 26 odst. 5 a čl. 73 Aktu o AI) |
| **Off-label použití dle čl. 8.3** | AI Officer | — |

Jedna událost může zakládat více hlášení současně. Každé hlášení se eviduje a vyhodnocuje; AI Officer předkládá Komisi souhrn min. 1× ročně.

20.3 **Sankce a postih:**
- **zákon č. 375/2022 Sb.:** použití prostředku nesplňujícího MDR/IVDR při poskytování zdravotních služeb, nezajištění používání v souladu s pokyny výrobce — pokuta poskytovateli **až 5 mil. Kč**; obsluha prostředku osobou bez předepsané instruktáže — až 2 mil. Kč; nejzávažnější přestupky výrobce (včetně in-house) a zadavatele klinické zkoušky — **až 30 mil. Kč**;
- **Akt o AI (čl. 99):** zakázané praktiky — až 35 mil. EUR nebo 7 % celosvětového ročního obratu; porušení povinností zavádějících subjektů a dalších provozovatelů — až 15 mil. EUR nebo 3 %; konkrétní pravidla a dozorové orgány stanoví český adaptační zákon;
- **ZoKB a GDPR:** sankce podle těchto předpisů;
- porušení směrnice je posuzováno jako porušení pracovních povinností se všemi pracovněprávními důsledky;
- tím nejsou dotčeny případné občanskoprávní a trestní následky.

20.4 **Princip předběžné opatrnosti:** Při pochybnostech o souladu, bezpečnosti nebo důvěryhodnosti se AI systém nenasadí, resp. se odstaví.

---

## 21. Přechodná a závěrečná ustanovení

21.1 **Inventarizace stávajících AI:** Do [např. 60 dnů] od účinnosti provedou vedoucí pracovišť soupis všech používaných, nainstalovaných a dostupných AI systémů (včetně AI funkcí v již provozovaném softwaru a přístrojích) a předají jej Komisi k zařazení do Registru AI a posouzení. AI systémy, které neprojdou posouzením, budou odstaveny. Stávající smlouvy s dodavateli AI se do [např. 12 měsíců] uvedou do souladu s čl. 13.5; u významných dodavatelů ve lhůtách podle ZoKB.

21.2 **Kalendář regulatorních milníků** (stav k 8. 12. 2026):

| Datum | Milník |
|---|---|
| 2. 2. 2025 | Akt o AI: zakázané praktiky, gramotnost v oblasti AI |
| 2. 8. 2025 | Akt o AI: obecné modely AI, správa |
| 1. 11. 2025 | účinnost zákona č. 264/2025 Sb. a prováděcích vyhlášek |
| 2. 8. 2026 | Akt o AI: transparentnost (čl. 50), vymáhání |
| 11. 9. 2026 | CRA: hlášení zranitelností a incidentů výrobci |
| 2. 12. 2026 | Akt o AI: doplněné zakázané praktiky |
| 9. 12. 2026 | PLD: lhůta transpozice; použití na nové výrobky |
| 26. 3. 2027 | EHDS: obecná použitelnost |
| 2. 8. 2027 | Akt o AI: lhůta pro akty Komise podle čl. 2 odst. 13; národní regulační sandboxy |
| 2. 12. 2027 | Akt o AI: vysoce rizikové systémy podle přílohy III (včetně povinností zavádějících subjektů a FRIA) |
| 11. 12. 2027 | CRA: plná použitelnost |
| 2. 8. 2028 | Akt o AI: vysoce rizikové systémy podle přílohy I (AI jako ZP/IVD) |
| 26. 3. 2029 / 26. 3. 2031 | EHDS: klíčové části pro primární a sekundární využití dat |
| 2. 8. 2030 | Akt o AI: soulad dříve uvedených vysoce rizikových systémů určených orgánům veřejné moci |
| konec 2030 | doporučený termín NÚKIB pro přechod ke kvantově odolnému ustanovení klíčů u informací kritické úrovně důvěrnosti |

21.3 **Aktualizace:** Garant sleduje zdroje uvedené v čl. 4 a v Příloze 5 (zejména Věstník MZd, úřední desku a Portál NÚKIB, Úřední věstník EU, pokyny Komise a MDCG, SÚKL, ÚOOÚ/EDPB) a směrnici aktualizuje bez zbytečného odkladu; přehled v Příloze 5 reviduje min. 1× za 6 měsíců.

21.4 **Výklad:** Závazný výklad podává garant; sporné otázky řeší Komise. V případě rozporu směrnice se zákonem platí zákon.

21.5 **Účinnost:** Tato směrnice nabývá účinnosti dnem [DD. MM. RRRR].

21.6 **Zrušovací ustanovení:** Touto směrnicí se ruší verze 1.0 směrnice SM-AI-01 [a dřívější úprava, pokud existuje].

---

## 22. Přílohy

- **Příloha 1** — Registr AI systémů (`prilohy/Priloha-1_Registr-AI-systemu.md`)
- **Příloha 2** — Akceptační checklist / dotazník dodavatele (`prilohy/Priloha-2_Checklist-dodavatele.md`)
- **Příloha 3** — Žádost o schválení nasazení AI (`prilohy/Priloha-3_Zadost-o-schvaleni-AI.md`)
- **Příloha 4** — Klasifikační rozhodovací strom (ZP / riziko dle Aktu o AI) (`prilohy/Priloha-4_Klasifikacni-strom.md`)
- **Příloha 5** — Přehled vydaných standardů a předpisů MZ ČR, NÚKIB a EU (`prilohy/Priloha-5_Prehled-standardu-MZCR-NUKIB-EU.md`)
- **Příloha 6** — Deset základních pravidel používání AI (karta pro uživatele) (`prilohy/Priloha-6_Deset-pravidel-pro-uzivatele.md`)

---

*Dokument je interním řídicím aktem poskytovatele. Slouží k zajištění souladu s legislativou; nenahrazuje právní posouzení konkrétního případu, které je v případě nejasností nutné provést individuálně s ohledem na kontext.*

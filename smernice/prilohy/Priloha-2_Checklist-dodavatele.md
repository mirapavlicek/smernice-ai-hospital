# Příloha 2 — Akceptační checklist / dotazník dodavatele

Slouží k povinnému posouzení dodavatele a AI systému **před pořízením** dle čl. 13 směrnice SM-AI-01 (verze 2.0). **Bez kladného vyhodnocení relevantních bodů nesmí být dodavatel vybrán ani systém nasazen.** V pochybnostech platí princip předběžné opatrnosti — nenasazovat. Kontrola se opakuje min. 1× ročně a při změně verze, modelu, poddodavatele nebo vlastnické struktury dodavatele.

Označení: **A** = splněno / doloženo, **N** = nesplněno, **N/A** = neaplikovatelné (s odůvodněním). Body označené **(K)** jsou **kritické** — hodnocení „N" blokuje nasazení.

Sloupec „Zdroj" uvádí, z jakého předpisu či standardu požadavek vychází (MZd = metodický pokyn MZd, Věstník č. 13/2026; VKB = vyhláška č. 409/2025 Sb.).

## 0. Vylučovací kritéria (kontrola jako první)

| # | Požadavek | A/N | Zdroj | Doklad |
|---|---|---|---|---|
| 0.1 **(K)** | Systém **nespadá mezi zakázané praktiky** AI | | čl. 5 Aktu o AI | |
| 0.2 **(K)** | Nejde o produkt či službu **DeepSeek** (ani jako součást řešení) | | varování NÚKIB 10. 7. 2025 | |
| 0.3 **(K)** | Nedochází k **předávání dat do ČLR / Hongkongu / Macaa** ani ke **vzdálené správě** z těchto území (pro režimy A, B a osobní údaje vylučující; jinak hodnocení rizik) | | varování NÚKIB 3. 9. 2025 | |
| 0.4 **(K)** | Písemné prohlášení dodavatele, zda se na něj či poddodavatele vztahuje varování / opatření NÚKIB | | § 22 ZoKB; čl. 13.8 | |
| 0.5 **(K)** | Dodavatel předložil **úplný seznam poddodavatelů** (cloud, model, podpora) včetně zemí zpracování | | VKB příl. 5 písm. e) | |

## 1. Status zdravotnického prostředku

| # | Požadavek | A/N/N/A | Zdroj | Doklad |
|---|---|---|---|---|
| 1.1 **(K)** | **Písemné prohlášení, zda je SW kvalifikován jako ZP/IVD**, třída, pravidlo, určený účel; tvrzení „není ZP" odůvodněno | | MZd; MDCG 2019-11 rev. 1 | |
| 1.2 **(K)** | Platné označení **CE** a **EU prohlášení o shodě** | | MDR/IVDR | |
| 1.3 **(K)** | **Certifikát oznámeného subjektu** (ZP třídy IIa+, IVD třídy B+) — ověřena platnost a rozsah | | MDR/IVDR | |
| 1.4 **(K)** | **Návod k použití v českém jazyce** | | § 39 odst. 2 zák. č. 375/2022 Sb. | |
| 1.5 | **Registrace v RZPRO/ISZP**, UDI | | zák. č. 375/2022 Sb. | |
| 1.6 **(K)** | Určený účel **pokrývá zamýšlené použití** u poskytovatele (žádné off-label) | | § 39, § 42 zák. č. 375/2022 Sb. | |
| 1.7 | Verze SW, na kterou se posouzení shody vztahuje; závazek oznamovat změny verzí předem | | čl. 13.1 | |
| 1.8 | Klinické hodnocení: validační populace, výkonnost, známá omezení a zkreslení | | MZd (FUTURE-AI) | |
| 1.9 | Plán **PMS / vigilance**; kontakt pro hlášení příhod | | MDR/IVDR | |
| 1.10 | Stanovil výrobce povinnost **instruktáže**? Zajištění instruktáže a školení | | § 41 zák. č. 375/2022 Sb.; MZd | |

## 2. Soulad s Aktem o AI (nařízení (EU) 2024/1689 ve znění 2026/1744)

| # | Požadavek | A/N/N/A | Zdroj | Doklad |
|---|---|---|---|---|
| 2.1 **(K)** | Role dodavatele (poskytovatel AI systému / dovozce / distributor) a **klasifikace rizika s odůvodněním** | | čl. 6, přílohy I a III | |
| 2.2 | (Vysoké riziko) systém řízení rizik a **správa dat** (kvalita, reprezentativnost, zkreslení) | | čl. 9, 10 | |
| 2.3 | (Vysoké riziko) **technická dokumentace** | | čl. 11 | |
| 2.4 **(K)** | (Vysoké riziko) **automatické zaznamenávání událostí** a zpřístupnění logů poskytovateli | | čl. 12, 26 odst. 6 | |
| 2.5 **(K)** | (Vysoké riziko) **návod k použití** a informace pro zavádějící subjekt | | čl. 13 | |
| 2.6 **(K)** | (Vysoké riziko) opatření umožňující **lidský dohled** | | čl. 14 | |
| 2.7 | (Vysoké riziko) **přesnost, robustnost, kybernetická bezpečnost** v životním cyklu | | čl. 15 | |
| 2.8 | (Vysoké riziko) **systém řízení kvality** — přednostně podle **EN 18286** | | čl. 17 | |
| 2.9 | (Vysoké riziko) EU prohlášení o shodě, registrace v databázi EU; do data použitelnosti **závazný harmonogram shody** | | čl. 47, 49, 113 | |
| 2.10 | (Čl. 50) informování o interakci s AI; **strojově čitelné označení syntetického obsahu** | | čl. 50; pokyny Komise 20. 7. 2026 | |
| 2.11 | (GPAI) identifikace modelu, jeho poskytovatele a verze; plnění kap. V; přistoupení ke Kodexu zásad pro obecné modely AI | | kap. V | |
| 2.12 | Opatření proti **manipulaci se vstupy, otravě dat a úniku dat** (prompt injection, data poisoning) | | čl. 15 | |
| 2.13 | Součinnost při **FRIA** a **DPIA** | | čl. 27 | |
| 2.14 | Systém **nevytváří dojem, že výstup pochází od člověka** | | MZd | |

## 3. Kybernetická bezpečnost a normy

| # | Požadavek | A/N/N/A | Zdroj | Doklad |
|---|---|---|---|---|
| 3.1 **(K)** | **ISO/IEC 27001** výrobce | | FAQ MZ ČR/NCEZ | |
| 3.2 **(K)** | **ISO/IEC 27001** dodavatele | | FAQ MZ ČR/NCEZ | |
| 3.3 **(K)** | V rozsahu certifikace **explicitně zahrnut vývoj a nasazování SW** | | FAQ MZ ČR/NCEZ | |
| 3.4 | **ISO 27799** | | | |
| 3.5 | **IEC 82304-1**, **IEC 62304**, **IEC 81001-5-1** (zdravotnický SW) | | stav techniky | |
| 3.6 | **ISO 13485** a **ISO 14971** (ZP) | | MDR/IVDR | |
| 3.7 | Kybernetická bezpečnost ZP doložena podle **MDCG 2019-16 rev. 1** | | MDR příl. I | |
| 3.8 | **ISO 25237** (pseudonymizace) | | | |
| 3.9 | **ISO/IEC 42001** (vyžadováno u vysoce rizikových AI, není-li EN 18286) | | čl. 13.3 | |
| 3.10 **(K)** | **Bezpečnostní aktualizace po celou dobu životního cyklu** | | § 12 VKB | |
| 3.11 **(K)** | Proces přijímání a řešení **zranitelností** se lhůtami; **SBOM** | | NÚKIB report 18. 6. 2026; CRA | |
| 3.12 | Kryptografie dle **doporučení NÚKIB** (v4.1); kryptografická agilita a plán přechodu na PQC | | § 25 VKB | |
| 3.13 **(K)** | **Vícefaktorová autentizace**, řízení privilegovaných přístupů; vzdálený přístup jen určeným způsobem, zaznamenávaný | | VKB | |
| 3.14 | (ne-ZP SW / produkty s digitálními prvky) soulad s **CRA** od 11. 12. 2027; hlášení zranitelností od 11. 9. 2026 | | (EU) 2024/2847 | |
| 3.15 | Dodavatel seznámen s bezpečnostními pravidly poskytovatele a zavázán je plnit | | § 9 VKB | |
| 3.16 | Hodnocení rizik plnění provedeno MKB před uzavřením smlouvy | | § 9 odst. 2 VKB | |
| 3.17 | Určeno, zda jde o **významného dodavatele**; dodavatel písemně informován | | § 9 odst. 1 VKB | |

## 4. Ochrana dat (GDPR)

| # | Požadavek | A/N/N/A | Zdroj | Doklad |
|---|---|---|---|---|
| 4.1 **(K)** | **Smlouva o zpracování osobních údajů** | | čl. 28 GDPR | |
| 4.2 **(K)** | Jasná **lokalita zpracování a uložení dat** (přednostně EU/EHP) | | čl. 13.4 | |
| 4.3 **(K)** | Přenos do **třetích zemí** jen dle kap. V GDPR (záruky doloženy) | | kap. V GDPR | |
| 4.4 **(K)** | **Zákaz tréninku, dolaďování a zlepšování modelů** na datech poskytovatele (vstupy, výstupy, metadata) | | čl. 13.4 | |
| 4.5 **(K)** | **Šifrování** v přenosu i v klidu | | čl. 32 GDPR | |
| 4.6 | **Minimalizace dat**; zákaz využití k jinému účelu | | čl. 5 GDPR | |
| 4.7 | Podpora **práv subjektů údajů** a součinnost při porušení zabezpečení | | GDPR | |
| 4.8 | Doložena **kvalita anonymizace**; u modelu trénovaného na osobních údajích doloženo, zda je anonymní | | ISO 25237; EDPB 28/2024 | |

## 5. Smluvní ujednání (čl. 13.5; příloha č. 5 vyhlášky č. 409/2025 Sb.)

U **významného dodavatele** jsou relevantní ujednání podle písmen a)–r) povinná ze zákona (§ 9 odst. 1 písm. f) vyhlášky); u ostatních dodavatelů AI je vyžaduje směrnice. Písmena s)–u) vyžaduje směrnice vždy.

| # | Ujednání | A/N/N/A | Doklad (článek smlouvy) |
|---|---|---|---|
| 5.a **(K)** | Důvěrnost, integrita, dostupnost; **mlčenlivost** | | |
| 5.b **(K)** | Oprávnění užívat data; vlastnictví dat a výstupů AI | | |
| 5.c | Autorství kódu a licence | | |
| 5.d **(K)** | **Právo zákaznického auditu** | | |
| 5.e **(K)** | **Řetězení dodavatelů** — vázanost poddodavatelů; změna jen se souhlasem | | |
| 5.f | Dodržování bezpečnostních politik poskytovatele | | |
| 5.g **(K)** | **Řízení změn** — oznamování změn verzí, modelu a funkcionality předem | | |
| 5.h | Soulad s právními předpisy (MDR/IVDR, Akt o AI, GDPR, ZoKB) | | |
| 5.i **(K)** | **Informační povinnost**: incidenty, řízení rizik a zbytková rizika, **změna ovládání / vlastnictví**, **žádosti cizích orgánů o přístup k datům**, osoby s přístupem | | |
| 5.j **(K)** | **Exit strategie** a přenositelnost | | |
| 5.k | Řízení kontinuity činností | | |
| 5.l **(K)** | **SLA** (dostupnost, reakce, incidenty, bezpečnostní aktualizace) | | |
| 5.m | Pravidla bezpečného vývoje | | |
| 5.n | Formát předání dat po ukončení | | |
| 5.o **(K)** | Likvidace dat | | |
| 5.p | Právo odstoupit / ukončit smlouvu při významné změně kontroly nad dodavatelem | | |
| 5.q **(K)** | **Sankce** za porušení povinností | | |
| 5.r **(K)** | Zpřístupnění dat cizímu orgánu jen po přezkumu zákonnosti, v minimálním rozsahu | | |
| 5.s **(K)** | **Odpovědnost výrobce** za bezpečnost, účinnost, vady a újmu způsobenou vadou výrobku, bez nepřiměřeného omezení odpovědnosti za újmu na zdraví; **pojištění odpovědnosti** v adekvátní výši | | |
| 5.t **(K)** | Hlášení **závažných nežádoucích příhod, závažných incidentů AI a nápravných opatření**; součinnost při vigilanci | | |
| 5.u | **Transparentnost modelu** pro lidský dohled; **školení uživatelů** před zahájením a při aktualizacích | | |

## Souhrnné vyhodnocení

- Splněno bodů: ____ / aplikovatelných ____
- Nesplněné kritické body **(K)** (blokují nasazení): _______________________
- Doporučení hodnotitele: ☐ schválit ☐ podmínečně schválit (podmínky a termíny níže) ☐ zamítnout
- Podmínky: _______________________
- Termín příští kontroly dodavatele (max. za 12 měsíců): __________

| Role | Jméno | Datum | Podpis |
|---|---|---|---|
| Manažer KB | | | |
| DPO | | | |
| Správce ZP | | | |
| Právník | | | |
| Pověřenec pro AI (AI Officer) | | | |
| Rozhodnutí Komise | | | |

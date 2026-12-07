# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 91 | 100 |
| WAVE (Errors a Contrast Errors) | 2 chyby (titulek, odkaz) | 0 Errors, 0 Contrast Errors |
| Test klávesnicí | Překryv cíle kotvy a nefunkční e-mailový odkaz | Plně průchozí (`Tab`, `Shift+Tab`, `Enter`), fokus vždy viditelný |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Nedostatečný kontrast barvy odkazů při testování barevných variant | WAVE / ruční kontrola kontrastu | `d528f76` | 1.4.3 |
| Výchozí zástupný text `TODO` v `<title>`, český `aria-label` v anglickém dokumentu a chybějící `mailto:` u e-mailu | Lighthouse / W3C Validator / klávesnice | `5b0d89e` | 2.4.2, 2.4.4, 3.1.2 |
| Chybějící odsazení při skoku na kotvu (`scroll-padding-top`), prvek se zaostřením mohl být těsně u horního okraje okna | Test klávesnicí | `22e0ae8` | 2.4.11 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Pozadí stránky a karet se přepnulo do tmavě modrošedé, text zůstal světlý a kontrastní, posuvníky se přizpůsobily tmavému režimu. | Ano |
| prefers-contrast: more | Kontrast textu a pozadí se zvýšil na úroveň AAA (21:1), okraje karet a tlačítek zesílily na 2 px, odkazy se podtrhly a zmizel přechod na pozadí. | Ano |
| prefers-reduced-motion: reduce | Vstupní animace karet, barevné přechody odkazů i plynulé rolování se vypnuly a stránka reagovala okamžitě bez pohybu. | Ano |
| prefers-reduced-transparency: reduce | Poloprůhledné pozadí a rozostření (`backdrop-filter`) u hlavičky a karet se nahradilo plnou neprůhlednou barvou. | Ano |
| forced-colors: active | Karty, odkazy i obrys fokusu se vykreslily systémovými barvami vysokého kontrastu (`Canvas`, `CanvasText`, `LinkText`, `Highlight`) s viditelnými okraji. | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

U každého kritéria nahraďte TODO. Ve sloupci Stav ponechte jedno ze tří slov:

- **Splněno**: do posledního sloupce napište, kde a jak (například „všechny obrázky mají alt“).
- **Nevztahuje se**: do posledního sloupce napište, proč (například „na stránce není video“).
- **Nesplněno**: kritérium opravte a stav změňte. V odevzdané verzi nesmí zůstat žádné
  Nesplněno ani TODO.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky projektů (`res/*.png`) mají výstižný atribut `alt` popisující jejich obsah. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádný čistě zvukový ani čistě obrazový záznam. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není žádné předtočené video se zvukem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce se nevyskytují žádná synchronizovaná multimédia ani video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje žádné živé audio ani video vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není žádné předtočené video vyžadující audiokomentář. |
| 1.3.1 | Info and Relationships | A | Splněno | Použity sémantické značky (`header`, `nav`, `main`, `section`, `article`, `footer`), hierarchie nadpisů `h1`–`h3` a tabulka s `caption` a `th scope="col/row"`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v DOM odpovídá vizuálnímu pořadí čtení (úvod, O mně, Projekty, Dovednosti, Kontakt, patička). |
| 1.3.3 | Sensory Characteristics | A | Splněno | Instrukce ani popisy na stránce neodkazují pouze na tvar, barvu, velikost nebo vizuální polohu prvku. |
| 1.3.4 | Orientation | AA | Splněno | Rozvržení využívá responzivní CSS Grid a Flexbox bez uzamčení orientace displeje na výšku či na šířku. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce není žádný vstupní formulář sbírající osobní údaje uživatele. |
| 1.4.1 | Use of Color | A | Splněno | Informace nejsou předávány pouze barvou; odkazy v režimu vysokého kontrastu jsou podtržené a fokus má výrazný obrys (`outline`). |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se automaticky nespouští žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrast textu (`rgb(26, 32, 44)` na bílém pozadí, kontrast > 15:1) i odkazů (`rgb(0, 68, 153)`, kontrast > 8:1) vysoce překračuje minimum 4,5:1 ve světlém i tmavém režimu. |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti písma i mezer jsou definovány v relativních jednotkách (`rem`, `em`) a při zvětšení textu na 200 % nedochází ke ztrátě obsahu. |
| 1.4.5 | Images of Text | AA | Splněno | Veškerý text na stránce je tvořen skutečným HTML textem stylovaným přes CSS, nikoli obrázky textu. |
| 1.4.10 | Reflow | AA | Splněno | Rozvržení je navrženo mobile-first, při šířce `320 px` (přiblížení 400 %) se prvky skládají pod sebe a tabulka je obalena v `.table-wrapper` s `overflow-x: auto`. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Ohraničení karet, navigačních tlačítek a indikátor `:focus-visible` (`3px solid currentColor`) mají dostatečný kontrast vůči okolí (nad 3:1). |
| 1.4.12 | Text Spacing | AA | Splněno | Kontejnery karet a textové bloky nemají pevnou výšku, takže při úpravě `line-height`, `letter-spacing` ani `word-spacing` nedochází k oříznutí ani překryvu textu. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Stránka nezobrazuje žádné dodatečné vyskakovací prvky (tooltipy ani rozbalovací nabídky) při najetí myší či zaostření. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Celá stránka včetně skip linku, navigace a kontaktního odkazu je plně ovladatelná klávesnicí (`Tab`, `Shift+Tab`, `Enter`). |
| 2.1.2 | No Keyboard Trap | A | Splněno | Na stránce není žádný prvek ani modální okno, ve kterém by fokus klávesnice uvízl. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá žádné vlastní jednoznakové klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce není žádný časový limit pro čtení nebo interakci. |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Jediná krátká vstupní animace karet (`0.4s`) proběhne jednorázově při načtení a v režimu `prefers-reduced-motion: reduce` je zcela vypnuta. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje žádný blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku stránky je funkční odkaz `.skip-link` (`href="#obsah"`), který přeskočí hlavičku a navigaci přímo na hlavní obsah. |
| 2.4.2 | Page Titled | A | Splněno | Dokument má výstižný element `<title>` (`Antonín Franěk – Personal Page`) popisující účel stránky. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí procházení klávesnicí (`Tab`) sleduje logickou strukturu stránky od skip linku přes navigaci až po patičku. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Všechny odkazy v navigaci i e-mailový odkaz (`mailto:antoninfranek199@gmail.com`) mají srozumitelný text popisující jejich cíl. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jedná se o jednostránkovou prezentaci (single-page web), nikoli o sadu více provázaných stránek. |
| 2.4.6 | Headings and Labels | AA | Splněno | Všechny sekce (`O mně`, `Projekty`, `Dovednosti`, `Kontakt`) i jednotlivé projekty mají jasné a popisné nadpisy (`h2`, `h3`). |
| 2.4.7 | Focus Visible | AA | Splněno | Globální pravidlo `:focus-visible` vykresluje dobře viditelný obrys `3px solid currentColor` s odsazením `3px`. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Hlavička není pevně přichycená (`position: sticky/fixed`) a `html` má `scroll-padding-top: 2rem`, takže žádný zaostřený prvek není zakrytý. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyužívá žádná vícedotyková ani složitá gesta ukazatelem. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Všechny odkazy používají standardní aktivaci při uvolnění tlačítka myši/dotyku (výchozí chování prohlížeče). |
| 2.5.3 | Label in Name | A | Splněno | Viditelné popisky všech odkazů a skip linku se shodují s jejich přístupným názvem pro asistenční technologie. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nevyužívá ovládání pohybem ani nakláněním zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce není žádný prvek vyžadující přetahování myší (drag and drop). |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Navigační odkazy mají nastaveno `min-height: 2.75rem` (`44 px`) a dostatečný `padding` i rozestupy (`gap`), což výrazně překračuje minimum `24 × 24 px`. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Hlavní jazyk dokumentu je správně určen atributem `lang="en"` na kořenovém elementu `<html>`. |
| 3.1.2 | Language of Parts | AA | Splněno | Veškerý text i atributy `aria-label` na stránce jsou v jednotném jazyce dokumentu (angličtině). |
| 3.2.1 | On Focus | A | Splněno | Přesun fokusu na jakýkoli prvek nevyvolá nečekanou změnu kontextu ani přesměrování. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou žádné formulářové ovládací prvky měnící nastavení nebo kontext. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Hlavní navigace v hlavičce zachovává neměnné pořadí položek napříč všemi rozlišeními. |
| 3.2.4 | Consistent Identification | AA | Splněno | Odkazy a navigační prvky mají jednotný vzhled, chování i pojmenování v celé stránce. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka je jednoduchá jednostránková prezentace bez opakovaného mechanismu nápovědy napříč více stránkami. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce nejsou žádné formuláře ani uživatelské vstupy. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce nejsou žádné vstupní prvky vyžadující popisky nebo instrukce. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka nezpracovává uživatelské vstupy, u kterých by vznikaly chyby zadání. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neprovádí žádné právní, finanční ani datové transakce. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na stránce není žádný vícekrokový proces s opakovaným zadáváním údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka neobsahuje žádné přihlašování ani autentizaci uživatele. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Stránka používá standardní sémantické HTML elementy (`a`, `nav`, `table`, `th`, `img`) se správnými atributy (`alt`, `aria-label`, `aria-labelledby`, `scope`). |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce se dynamicky nezobrazují žádné stavové zprávy bez přesunu fokusu. |
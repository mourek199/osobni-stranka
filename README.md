# Osobní stránka – Antonín Franěk

Osobní webová prezentace vytvořená pomocí sémantického HTML a responzivního CSS s důrazem na přístupnost podle standardu WCAG 2.2 (úroveň AA) a přizpůsobení systémovým nastavením uživatele.

## VAROVÁNÍ
Jako vyjádření nespokojenosti k zadání tohoto úkolu jsem si stejně jako jeho autor (promptér) nedal na obsahu tohoto readme záležet a nechal jsem ho taktéž až na tento odstavec vygenerovat pomocí umělé inteligtence :)

## Nasazená stránka

* **GitHub Pages:** [https://mourek199.github.io/osobni-stranka/](https://mourek199.github.io/osobni-stranka/) *(odkaz začne fungovat po dokončení nasazení v Kroku 6)*

## Přehled použitých Media rules

| Pravidlo (`@media`) | Co se mění a proč |
| :--- | :--- |
| `(min-width: 40em)` / `60em` / `80em` | Navigace se přeskupí ze sloupce do řádku a karty projektů se rozloží do 2 až 3 sloupců, aby se rozvržení přizpůsobilo šířce displeje bez vodorovného posouvání. |
| `(prefers-color-scheme: dark)` | Přepnou se barevné proměnné pozadí, textu, odkazů i systémových posuvníků do tmavých odstínů, aby stránka neoslňovala uživatele se zapnutým tmavým režimem. |
| `(prefers-contrast: more)` | Nastaví se nejvyšší kontrast barev (WCAG AAA), zesílí se okraje, podtrhnou se odkazy a odstraní se barevný přechod na pozadí, aby byl text lépe čitelný pro uživatele se slabším zrakem. |
| `(prefers-reduced-motion: reduce)` | Vypnou se animace karet, barevné přechody odkazů i plynulé rolování stránky, aby pohyb nezpůsoboval nevolnost nebo nesoustředěnost citlivým uživatelům. |
| `(prefers-reduced-transparency: reduce)` | Poloprůhledné pozadí a rozostření (`backdrop-filter`) u hlavičky a karet se nahradí plnou barvou, aby text pod nimi zůstal vždy dobře čitelný. |
| `(forced-colors: active)` | Barvy karet, odkazů a fokusu se přepnou na systémové barvy (`Canvas`, `CanvasText`, `LinkText`, `Highlight`) a stíny se nahradí okraji, aby rozhraní fungovalo v režimu vysokého kontrastu Windows. |
| `(prefers-color-scheme: dark) and (prefers-contrast: more)` | Zkombinuje se čistě černé pozadí s čistě bílým textem a výraznými okraji, aby byl zachován maximální kontrast i při současném zapnutí tmavého režimu. |

## Struktura projektu

* `index.html` – hlavní HTML struktura stránky (úvod, sekce O mně, projekty, tabulka dovedností a kontakt)
* `css/style.css` – styly rozvržení, barevná schémata a media rules
* `res/` – obrázky k jednotlivým projektům
* `ACCESSIBILITY.md` – dokumentace testování a plnění kritérií přístupnosti WCAG 2.2
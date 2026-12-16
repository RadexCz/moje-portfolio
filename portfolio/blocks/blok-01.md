# Praxe – Projekt: Přestavba pohonu lokomotivy PIKO 57014

## Co jsem se naučil

V tomto projektu jsem řešil mechanickou rekonstrukci pohonu modelové lokomotivy PIKO 57014 pomocí 3D modelování (CAD), 3D tisku a zakázkové úpravy strojních dílů. Během práce jsem si v praxi ověřil několik klíčových věcí:

- **Prostorové limity v miniaturní mechanice:** Návrh, který funguje na papíře nebo na obrazovce, může selhat kvůli jedinému milimetru, který chybí mezi převody, závažím a vnitřní stěnou karoserie.
- **Iterativní vývoj (pokus–omyl v CADu):** Zjistil jsem, jak důležité je nejprve díly přesně zaměřit, vymodelovat a ověřit jejich kolize digitálně, než se pustím do samotného 3D tisku nebo nákupu součástek.
- **Vlastnosti materiálů a přesné tolerance:** Naučil jsem se pracovat s přesnými rozměry hřídelí a otvorů (v řádu desetin milimetru) a pochopil jsem, kde jsou limity domácích úprav (vrtání, broušení kalené oceli) oproti zakázkové strojírenské výrobě.
- **Skryté funkce původních dílů:** Zjistil jsem, že původní gumička nesloužila jen k přenosu síly, ale zároveň mechanicky držela dvojkolí v rámu. Její odstranění proto vyžaduje i nové uložení nápravy.

---

## Postup hledání konstrukčního řešení

Konstrukce nového pohonu prošla čtyřmi vývojovými fázemi, během kterých jsem postupně řešil narážející prostorové a mechanické problémy:

### 1. fáze: Odhalená čelní ozubená kola
Prvním nápadem bylo nahradit gumičku jednoduchou soustavou čelních ozubených kol, která by zůstala nezakrytovaná. Po rozkreslení a vymodelování jednotlivých součástek v CADu jsem ale zjistil, že takové řešení by vyžadovalo vytvoření složité soustavy samostatných držáků pro každou hřídel. Vymodelovat a přesně vytisknout takto členitý díl na 3D tiskárně by bylo velmi obtížné a nepřesné.

### 2. fáze: Uzavřená převodová krabička
Další variantou bylo nahradit soustavu jednotlivých držáků kompaktní uzavřenou krabičkou, ve které by byly všechny hřídele i ložiska pohromadě. Tím by se zajistila přesná osová vzdálenost kol a zvýšila celková spolehlivost.

Při usazování modelu do šasi lokomotivy se ale ukázal kritický nedostatek místa:
- Gumička byla tenká a pružná, zatímco ozubená kola mají svou šířku a vyžadují přesnou rozteč.
- Krabička i kola okamžitě kolidovaly s vnitřkem kapoty a se závažím umístěným v karoserii (na složitý držák nezbýval ani milimetr).
- Zmenšit převody a zuby na absolutní minimum nepřipadalo v úvahu, protože by se plastové zuby při zátěži okamžitě ulomily.

![3D návrh převodů a uložení motoru v CADu](img/02-cad-model.png)

### 3. fáze: Přechod na šnekový převod
Kvůli kritickému nedostatku prostoru jsem od čelních ozubených kol úplně ustoupil a rozhodl se sestrojit **šnekový převod**, který dokáže přenést výkon na mnohem menším prostoru.

Zavedení šnekového pohonu si vyžádalo kompletní přepracování uložení motoru:
- Šnekový převod mění směr přenosu síly o 90°, proto bylo nutné motor pootočit a umístit v rámu výrazně níže.
- Musel jsem v CADu navrhnout nové lože (uchycení) motoru přesně na míru rámu lokomotivy a následně ho vytisknout na 3D tiskárně.
- Zároveň bylo nutné přesně pohlídat výšku hřídele vůči ose dvojkolí a správný převodový poměr.

### 4. fáze: Konstrukce vlastního izolovaného dvojkolí
Původní plán počítal s nákupem hotového oboustranně izolovaného dvojkolí. Nakonec jsem se ale rozhodl toto dvojkolí nekupovat a **postavit si vlastní** přímo na míru mému převodu. Vlastní konstrukce mi umožní:
- Přesně přizpůsobit rozchod kol a délku nápravy novému uložení v rámu.
- Vyřešit elektrickou izolaci obou kol tak, aby nebránila pevnému upevnění šnekového kola.
- Zamezit jakémukoliv prokluzu mezi kolem, osou a ozubeným převodem.

---

## Výběr komponent a řešení výrobních problémů

Na stránkách výrobce `ALtechnologies` jsem našel hotové převodovky i samostatné strojní díly. Celá převodovka by se ale do těsného rámu lokomotivy nevešla, proto jsem zakoupil pouze samostatný šnek a ozubené (šnekové) kolo.

Při kompletaci jsem narazil na problém s průměry otvorů pro hřídele:

1. **Úprava ozubeného kola:** Otvor v ozubeném kole šel bez problému převrtat vrtákem o průměru `1,5 mm`, aby šlo kolo přesně nasadit na osu vlastního dvojkolí.
2. **Problém se šnekem a hřídelí motoru:** Šnek měl menší vnitřní otvor, než byl průměr hřídele motoru. Převrtat ho na větší průměr ale nebylo možné, protože by po odvrtání zbyla stěna silná pouze `0,5 mm`, což by při záběru prasklo.
3. **Limity úpravy hřídele:** Zbrousit samotnou hřídel motoru na menší průměr také nešlo, protože je vyrobena z **kalené oceli**, kterou v domácích podmínkách nelze přesně opracovat.

### Řešení zakázkovou výrobou
Spojil jsem se přímo s výrobcem `ALtechnologies` a domluvil zakázkovou výrobu šneku, který bude mít už z výroby přesný průměr otvoru odpovídající hřídeli motoru při zachování dostatečné tloušťky stěny.

![Detail šneku a ozubeného kola](img/03-snek-prevod.jpg)

---

## Další postup a plán dokončení

Projekt je aktuálně ve fázi čekání na dodání zakázkově vyrobeného šneku. Po jeho doručení budou následovat tyto kroky:

1. **Upevnění šneku na hřídel motoru:** Protože je hřídel z hladké kalené oceli a nelze do ní vrtat ani brousit plošku, bude šnek na hřídel připevněn pomocí speciálního lepidla na válcové spoje (zajišťovače hřídelí a ložisek, např. typu Loctite), aby se při zátěži neprotáčel.
2. **Kompletace vlastního dvojkolí:** Sestavení izolovaného dvojkolí a pevné usazení převrtaného ozubeného kola na nápravu.
3. **Nové uchycení dvojkolí do rámu:** V původní konstrukci držela dvojkolí v rámu samotná gumička, která ho svým tahem přitahovala směrem k motoru. Po jejím odstranění je nutné navrhnout a vyrobit nové mechanické zajištění (držák/krytku ložisek v rámu), které udrží dvojkolí ve správné vzdálenosti od šneku a zabrání jeho vypadnutí při zvednutí lokomotivy z kolejí.
4. **Zkušební jízda:** Seřízení vůle mezi šnekem a ozubeným kolem, promazání převodů a otestování jízdních vlastností na kolejišti.




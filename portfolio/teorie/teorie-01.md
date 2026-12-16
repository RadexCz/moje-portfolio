# Teorie – Projekt: Přestavba pohonu lokomotivy PIKO 57014

## Původní stav a princip pohonu

Modelová lokomotiva PIKO 57014 (v měřítku H0) je předlohou menší posunovací a lehké nákladní lokomotivy. Vzhledem k jejím kompaktním rozměrům výrobce v původní konstrukci zvolil jednoduchý **třecí pohon pomocí gumičky** (řemínku), která přímo spojuje řemeničku na hřídeli elektromotoru s osou dvojkolí.

Ačkoliv je toto řešení výrobně levné a tiché, v reálném provozu má zásadní mechanické nedostatky:

- **Prokluzování:** Při rozjezdu nebo při tažení těžší soupravy se gumička po hladké hřídeli protáčí.
- **Ztráta pružnosti:** Materiál gumičky časem stárne, vytahuje se a prověšuje, čímž ztrácí potřebné předpětí.
- **Padání z hřídele:** Při změně směru jízdy nebo nerovnostech na trati má uvolněná gumička tendenci sklouznout z drážky, což lokomotivu okamžitě znehybní.

Cílem projektu je nahradit tento nespolehlivý třecí převod pevným **tvarovým převodem** (ozubenými koly), který zaručí stálý přenos krouticího momentu bez prokluzu.

![Původní stav pohonu lokomotivy PIKO 57014](img/01-puvodni-stav.jpg)

---

## Teorie mechanických převodů v modelech

Při návrhu nového pohonu bylo nutné zvážit dva základní typy ozubených převodů a jejich chování v omezeném prostoru lokomotivy:

### 1. Čelní ozubený převod
Skládá se ze dvou a více ozubených kol s rovnoběžnými osami otáčení.
- **Výhody:** Vysoká účinnost přenosu síly, možnost volnoběhu (lokomotivu lze po kolejích potlačit rukou).
- **Nevýhody:** Pro dosažení potřebného zpomalení (převodového poměru) vyžaduje kaskádu několika kol za sebou. Tím zabírá mnoho místa na délku i na výšku a vyžaduje složité uložení více hřídelí.

### 2. Šnekový převod
Skládá se ze šneku (hřídele se šroubovicí) a šnekového kola. Osy obou prvků jsou na sebe kolmé (svírají úhel 90°).
- **Výhody:** Umožňuje dosažení velmi velkého převodového poměru na minimálním prostoru (jediný stupeň nahradí celou sadu čelních kol).
- **Nevýhody:** Je samosvorný (pohon funguje pouze od motoru ke kolům, nikoliv naopak), má o něco vyšší tření a vyžaduje přesné vymezení vůlí, aby nedocházelo k zadírání.

---

## Elektrický sběr proudu a izolace dvojkolí

U dvoukolejnicového systému napájení (stejnosměrný proud) slouží jedna kolejnice jako kladný pól a druhá jako záporný. Pokud by byla obě kovová kola vodivě spojena kovovou nápravou, došlo by při položení na koleje k okamžitému zkratu.

Z tohoto důvodu musí být dvojkolí elektricky izolováno. Existují dva hlavní přístupy, jak toho dosáhnout:
1. **Izolační pouzdra (vložky):** Mezi kovovou osu a náboj kola (nebo obou kol) se vloží nevodivé plastové pouzdro.
2. **Dělená náprava:** Osa je rozdělena na dvě samostatné poloviny, které jsou uprostřed spojeny pevnou nevodivou (plastovou) spojkou, na které může být zároveň umístěno ozubené kolo.

Sběr proudu do motoru pak zajišťují pružné sběrací plíšky, které se dotýkají vnitřních stran kovových obručí kol.

---

## Slovník pojmů

Pojmy a konstrukční prvky, se kterými jsem během projektu pracoval, vysvětlené vlastními slovy.

---

**Dvojkolí (soukolí)**
Dvě železniční kola pevně spojená jednou nápravou (osou), která přenášejí tažnou sílu z převodů na koleje.

---

**Šnekový převod**
Mechanický převod složený ze šneku (hřídele se šroubovicí) a šnekového kola. Umožňuje velký převodový poměr na velmi malém prostoru a mění směr osy otáčení o 90°.

---

**Převodový poměr**
Poměr mezi otáčkami hnacího prvku (motoru) a hnaného prvku (dvojkolí). Určuje, kolikrát se musí otočit motor, aby se jednou otočila kola lokomotivy. Vyšší převodový poměr znamená pomalejší, ale silnější a plynulejší jízdu.

---

**Modul ozubení**
Základní rozměrový parametr ozubených kol, který určuje velikost zubů. Aby do sebe dvě kola správně zapadala, musí mít přesně stejný modul ozubení.

---

**CAD (Computer-Aided Design)**
Software pro 2D a 3D navrhování součástek. Používá se k modelování dílů (např. nového držáku motoru) a ke kontrole prostorových kolizí před samotnou výrobou.

---

**Šasi (rám)**
Základní nosná konstrukce lokomotivy, na které je upevněn motor, převody, závaží a na kterou se nasazuje karoserie.

---

**Kalená ocel**
Tepelně upravená ocel s vysokou tvrdostí a odolností proti opotřebení. Používá se na hřídele motorů. Kvůli své tvrdosti ji nelze běžnými domácími nástroji snadno brousit ani vrtat.

---

**Oboustranná izolace kol**
Elektrické oddělení obou kol od nápravy (nebo od sebe navzájem pomocí dělené osy), aby nedocházelo ke zkratu mezi levou a pravou kolejnicí.

---

## Zdroje

- Dokumentace a katalog náhradních dílů modelu **PIKO 57014**
- Technický katalog strojních součástí a převodů **ALtechnologies**
- Základy strojních součástí – ozubené a šnekové převody


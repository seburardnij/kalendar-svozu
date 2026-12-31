# Přehled změn

Nejnovější verze je nahoře. Od verze 0.1.1 se používá číslování 0.x; předchozí zveřejněná verze měla číslo 1.0.

## 0.1.5 — 31. 12. 2026

### Přidáno

- Frekvence „Každý měsíc (den v týdnu)“, například vždy první pátek v měsíci.
- Frekvence „Vlastní termíny…“: data svozu vypíšete nebo vložíte jako seznam. Pole se předvyplní už vygenerovanými termíny,
  takže jde svoz snadno přidat nebo zrušit. Když je ve vloženém seznamu i jiný text, generátor ho nabídne odstranit.
- Pod počtem termínů se ukáže, kolik jich vychází do konce roku. Kliknutím se číslo zapíše do počtu.
- PDF (plánovací) jde uložit i na šířku, s pololetími nad sebou.
- PDF (plánovací) na šířku jde připravit i na postavení na stůl jako stříšku: každé pololetí je na jedné straně a obě stojí správně.
  Lze zvolit, na které straně budou obrázky.
- PDF (plánovací) se dá přeložit na polovinu: každé pololetí je na jedné straně přehybu a texty pod kalendářem ho nekříží.
- Svoz těsně před začátkem nebo po konci roku (například 1. 1. přesunutý na 31. 12.) se ukáže i přímo v PDF (plánovací)
  a v ročním přehledu pro web. V nastavení PDF a tisku to jde vypnout.
- Hláška „Vejde se na stránku“ je nově nad tlačítkem „Generovat data“.

### Změněno

- Nastavení PDF a tisku je rozdělené na tři části: kalendář se seznamem termínů, plánovací kalendář a údaje o dokumentu.
  U každé je napsané, pro které výstupy platí.
- „Vlastní…“ se jmenuje „Opakování po počtu dní…“ a „Každý měsíc (28 dní)“ správněji „Každé 4 týdny (28 dní)“.

### Opraveno

- Pole pro počet dní se ukáže i tehdy, když u prvního data svítí chyba.
- Obrys při ovládání klávesnicí je dobře vidět i ve světlém vzhledu a všude vypadá stejně.
- Termín vybraný klávesnicí je čitelný i v tmavém vzhledu a ve vysokém kontrastu.

## 0.1.4 — 30. 12. 2026

### Přidáno

- Když po vygenerování změníte první datum, počet nebo frekvenci, sekce upozorní, že termíny jsou ještě podle původního nastavení.
- Před exportem se otevře okno „Zkontrolujte termíny“, pokud některá zapnutá sekce má neaktuální termíny nebo žádné nemá.
  Můžete se vrátit, nebo pokračovat. V panelu HTML pro web to říká řádek u kódu.

### Opraveno

- Přejmenování sekce se hned projeví v náhledu i v otevřeném HTML kódu pro web. Dřív se dal zkopírovat kód se starým názvem.
- Chybná předpona CSS tříd se ukáže až po opuštění pole a čtečka ji ohlásí.
- Hláška o prvním datu mimo roky 2000 až 2100 zůstane zobrazená, dokud datum neopravíte. Dřív po změně jiného pole zmizela.
- Chybová hláška u přístupného PDF je čitelná i v tmavém vzhledu a ve vysokém kontrastu.
- Tlačítko „Zkopírovat“ se po opakovaném kliknutí i po změně jazyka vrátí ke správnému textu.
- Hláška o příliš mnoha obrázcích má správný nadpis „Chyba“.
- Nápověda „Vejde se na stránku“ se přepočítá i po přidání nebo odebrání obrázku v záhlaví.
- Ukázkový text v prázdných polích je čitelnější.
- Po zavření okna čtečka už nezopakuje předchozí hlášku.
- Popis nahraného obrázku pro čtečky („Logo vlevo“, „Logo vpravo“) se přeloží s jazykem.

### Změněno

- PDF (text) o více stránkách se stáhne rovnou, bez okna s počtem sekcí a stránek.
- Náhled se při psaní a výběru barev překresluje rychleji, nejvíc u kalendáře s mnoha termíny.
- Barevná tlačítka exportu ztmavnou při najetí myší stejně jako ostatní tlačítka.
- Tlačítko nápovědy „?“ je větší (44 × 44 px).

## 0.1.3 — 29. 12. 2026

### Opraveno

- Datum prvního svozu napsané na klávesnici se uloží celé; přijme se rok 2000 až 2100.
- Přechod mezi políčky sekce neztratí kurzor ani napsané znaky.
- Adresa QR kódu se do výstupů dostane jen s `http` nebo `https`.
- Tlačítka mají ve vysokém kontrastu Windows viditelný okraj.
- Ukazatel kontrastu u barev kalendáře je vyplněný hned po načtení a přeloží se s jazykem.
- Srozumitelné názvy tlačítek pořadí sekcí pro čtečky, náhled jako oblast stránky, sekce bez termínů bez prázdného seznamu.
- Velmi dlouhé slovo v názvu nebo nadpisu se zalomí (generátor, HTML pro web i pro tisk).
- Napsaná hodnota se v Safari neztratí, když hned potom přidáte, přesunete nebo vypnete sekci.
- Generátor se spustí i se zablokovaným úložištěm prohlížeče.
- Políčko pro zapnutí vypnuté sekce se čtečkám nehlásí jako nedostupné; patička stránky je mimo hlavní obsah.
- Vypnutá sekce nemá tlačítka termínů dostupná z klávesnice.
- Čtečka po vygenerování termínů a po vypnutí či zapnutí sekce nečte znovu název stránky.
- Čtečka při vstupu do sekce řekne jen „Sekce 1“, ne i názvy všech tlačítek v jejím záhlaví.
- HTML pro web: nadpis sekce zůstane čitelný i v šabloně, která dává nadpisům tmavé pozadí.
- Přístupné PDF: když prohlížeč zablokuje nové okno, hláška řekne, že se místo něj stáhlo HTML pro tisk.
- S vypnutým nebo zablokovaným JavaScriptem stránka nahoře napíše, že ho generátor potřebuje. Když doplněk zablokuje
  jen knihovny, hláška u exportu řekne, odkud skripty povolit.
- Prázdný název kalendáře se v náhledu a ve výstupech nahradí výchozím, například „Svoz odpadu 2027“.
- Výběr barvy pozadí a nadpisu kalendáře má pro čtečky správný název.
- Termíny jednotlivých sekcí už pro čtečky nejsou samostatné oblasti stránky, pohyb po oblastech je kratší.
- V zastaralém prohlížeči, kde generátor nemusí fungovat, se nahoře zobrazí upozornění.
- Když ochrana soukromí v prohlížeči nebo doplněk zkresluje obrázky, generátor to řekne a nevytvoří tiše vadné
  PDF (obrázek), QR kód ani obrázek v záhlaví.
- Když se QR kód nepodaří vytvořit, export na to vždy upozorní.
- Přístupné PDF: HTML pro tisk se stáhne i tehdy, když doplněk nové okno hned po otevření zavře.
- Termíny odpovídají zadanému datu i na zařízení s časovým pásmem západně od Evropy (dřív byly o den posunuté).

## 0.1.2 — 29. 12. 2026

### Opraveno

- Přepínání jazyka a vzhledu klepnutím v Safari (iPhone, iPad, Mac): nabídka se zavřela dřív, než se volba provedla.
- Na úzké obrazovce už stránka není širší než displej; tlačítka exportu a ovládání pořadí sekcí se zalomí.
- Název sekce s uvozovkami se po překreslení v políčku neuřízne.
- „Generovat data“ zabere na první kliknutí i hned po změně data, počtu nebo frekvence.
- Nápověda „Vejde se na stránku“ po vygenerování termínů nezmizí.

## 0.1.1 — 22. 12. 2026

### Přidáno

- **PDF (plánovací):** celý rok na jedné straně A4 s víkendy, českými svátky, čísly týdnů a legendou.
  Dny svozu mají barvu a zkratku sekce, více svozů v jeden den buňku rozdělí.
- **Poznámka pod kalendářem** v PDF (plánovací), například pro přesunutý svoz (Nastavení PDF a tisku).
- **Roční přehled v HTML pro web:** volitelně 12 tabulek po měsících. Má vlastní okno s kódem a vlastní CSS
  (nebo samostatnou stránku), kód kalendáře se nemění.

### Změněno

- První řada tlačítek exportu se na úzké obrazovce skládá 2 × 2.

## 1.0 — 21. 12. 2026

První zveřejněná verze.

- Až 6 druhů odpadu s vlastními barvami, frekvencí a termíny; nadpis, obrázky v záhlaví a QR kód.
- Exporty: PDF (text), PDF (obrázek), HTML pro tisk, přístupné PDF, HTML pro web a kalendář .ics.
- Rozhraní v češtině, slovenštině, němčině a angličtině; vzhled světlý, tmavý a vysoký kontrast.

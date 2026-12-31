# Kalendář svozu odpadu

Generátor kalendáře svozu odpadu pro obce v jednom souboru HTML. Stačí ho otevřít v prohlížeči.
Nic se neinstaluje, nepotřebuje server ani účet a zadané údaje nikam neodesílá.

**Aktuální verze: 0.1.5** (vydána 31. 12. 2026). Přehled změn po verzích v [CHANGELOG.md](CHANGELOG.md).

Generátor se snaží o přístupné výstupy (například PDF se strukturou pro čtečky obrazovky). Výsledek si před
zveřejněním vždy ověřte, u PDF například v [PAC](https://pac.pdf-accessibility.org/).

## Co umí

- **Až 6 druhů odpadu (sekcí):** název, emoji, barvy s kontrolou kontrastu, první termín, počet termínů
  a frekvence (po 1 až 4 týdnech, každý měsíc třeba první pátek, po zvoleném počtu dní, nebo vlastní seznam dat).
- **Nadpis, znaky obce a QR kód** s odkazem na online verzi kalendáře.
- **Exporty:**

  | Výstup | K čemu |
  |---|---|
  | PDF (text) | malý soubor s textem |
  | PDF (plánovací) | celý rok na jedné straně A4 na výšku nebo na šířku, s víkendy, českými svátky a čísly týdnů |
  | PDF (obrázek) | věrná podoba náhledu |
  | HTML pro tisk | tisk z prohlížeče a cesta k **přístupnému PDF** |
  | HTML pro web | čistý fragment pro redakční systém a CSS pro šablonu webu, volitelně zvlášť i roční přehled po měsících |
  | .ics | události do kalendáře v telefonu nebo v Outlooku |

- **Přístupné PDF (PDF/UA):**
  1. HTML pro tisk uložíte v Chrome nebo Edge jako PDF.
  2. Soubor nahrajete zpět do generátoru.
  3. Generátor doplní strukturu dokumentu a nabídne opravené PDF ke stažení.
- **Rozložení tisku a PDF:** 3, 2 nebo 1 sekce na stránku (méně sekcí = větší písmo pro lepší čitelnost), volitelné opakování
  nadpisu a čtyři polohy QR kódu.
- **Jazyky rozhraní:** čeština, slovenština, němčina, angličtina. Vzhled světlý, tmavý a vysoký kontrast.
- **Přístupnost samotného generátoru:** ovládání klávesnicí, viditelný fokus, ohlašování změn čtečkám
  a kontrastní barvy ve všech třech vzhledech.

## Použití

Online: **[seburardnij.github.io/kalendar-svozu](https://seburardnij.github.io/kalendar-svozu/)**

Nebo si generátor stáhněte a otevřete z disku (připojení k internetu je i tak potřeba kvůli knihovnám):

1. Stáhněte soubor `index.html` a otevřete ho v prohlížeči (Chrome, Edge, Firefox).
2. Vyplňte nadpis a sekce, případně nahrajte znak obce a zapněte QR kód.
3. Zvolte export.

Pro tisk a přístupné PDF zapněte v dialogu tisku volbu **„Grafika na pozadí“**, jinak se nevytisknou barvy sekcí.

## Když něco nefunguje

Nejdřív zkuste **anonymní okno**. Doplňky v něm bývají vypnuté, takže se ukáže, jestli potíže nezpůsobuje některý z nich.

| Co se děje | Co s tím |
|---|---|
| Nahoře je upozornění na JavaScript, tlačítka nic nedělají | Povolte JavaScript pro stránku generátoru, v prohlížeči nebo v doplňku (například NoScript). |
| Nahoře je upozornění na zastaralý prohlížeč | Aktualizujte prohlížeč, nebo použijte jiný či jiné zařízení. |
| Nefunguje PDF nebo QR kód, hláška zmiňuje `cdnjs.cloudflare.com` | Zkontrolujte připojení k internetu a v doplňku povolte skripty z této adresy. HTML pro tisk, HTML pro web a .ics fungují i bez ní. |
| Hláška, že prohlížeč zkresluje obrázky | Povolte stránce čtení obrázků (canvas). Omezuje ho přísnější ochrana soukromí, například Tor Browser nebo doplněk CanvasBlocker. |
| U přístupného PDF se neotevřelo okno s tiskem | Místo něj se stáhlo HTML pro tisk: otevřete ho a vytiskněte. Nebo pro stránku povolte vyskakovací okna. |
| Soubor se nestáhl | Zkontrolujte, zda prohlížeč nebo správce počítače nezakazuje stahování z této stránky. |

Před zveřejněním kalendáře porovnejte termíny s podklady od svozové firmy a QR kód načtěte telefonem.

## Knihovny

Knihovny se načítají z [cdnjs](https://cdnjs.com/) s kontrolou integrity (SRI). Generátor proto potřebuje
připojení k internetu.

| Knihovna | Verze | Použití |
|---|---|---|
| [pdfmake](https://github.com/bpampuch/pdfmake) | 0.3.16 | PDF (text), PDF (plánovací) |
| [jsPDF](https://github.com/parallax/jsPDF) | 4.2.1 | PDF (obrázek) |
| [html2canvas](https://github.com/niklasvh/html2canvas) | 1.4.1 | PDF (obrázek) |
| [QRCode.js](https://github.com/davidshimjs/qrcodejs) | 1.0.0 | QR kód |
| [pdf-lib](https://github.com/Hopding/pdf-lib) | 1.17.1 | oprava přístupného PDF (načítá se až při použití) |

## Úpravy kódu

Jak je generátor uvnitř uspořádaný, jaká pravidla platí pro úpravy a co přesně generují jednotlivé exporty,
popisuje [ARCHITECTURE.md](ARCHITECTURE.md).

## Poznámka k autorství

Generátor vzniká **„vibe codingem“ s [Claude Code](https://claude.com/claude-code)** (Anthropic). Kód navrhuje
a píše AI na základě zadání, s lidskou kontrolou a testováním; přístupné PDF se ručně ověřuje v PAC. Berte
prosím kód jako takový: před nasazením si ho projděte a otestujte.

## Licence

Copyright (c) 2026 [seburardnij](https://github.com/seburardnij)

[EUPL 1.2](LICENSE.txt) — Veřejná licence Evropské unie, verze 1.2.

Ve zkratce:

- Generátor můžete zdarma používat, upravovat a šířit, i pro obec nebo firmu.
- Když upravenou verzi dáte dál (nebo ji zveřejníte na webu), musí zůstat pod EUPL nebo pod licencí
  slučitelnou podle přílohy EUPL a její zdrojový kód musí být dostupný.
- Ponechte upozornění na autora a licenci.
- Bez záruky.

Shrnutí je jen orientační, platí plné znění licence. Oficiální text ve všech jazycích EU včetně češtiny:
[EUPL-1.2 na Interoperable Europe](https://interoperable-europe.ec.europa.eu/collection/eupl/eupl-text-eupl-12),
návod k použití: [Guidelines for users and developers](https://interoperable-europe.ec.europa.eu/collection/eupl/guidelines-users-and-developers).

Knihovny v tabulce výše mají vlastní licence (MIT, font Roboto v pdfmake Apache 2.0). Načítají se z cdnjs,
nejsou součástí tohoto repozitáře.


# Architektura generátoru

Popis pro toho, kdo chce generátor upravovat. Uživatelský návod je v [README.md](README.md),
přehled změn v [CHANGELOG.md](CHANGELOG.md).

Celý generátor je jeden soubor `index.html` (HTML, CSS a JavaScript dohromady), bez sestavování a bez serveru.
Kód je uvnitř rozdělený značkami `↓ === js/… ===` / `↑ === konec js/… ===` (v CSS `css/…`) podle
[plánovaného rozdělení do souborů](#struktura-kódu). Podle nich se v souboru dá hledat.

## Obsah

- [Tok změny](#tok-změny)
- [Pravidla pro úpravy](#pravidla-pro-úpravy)
- [Stav aplikace](#stav-aplikace)
- [Render skupiny](#render-skupiny)
- [Struktura kódu](#struktura-kódu)
- [Externí knihovny](#externí-knihovny)
- [Frekvence](#frekvence)
- [Kontroly před exportem](#kontroly-před-exportem)
- [Co generují jednotlivé exporty](#co-generují-jednotlivé-exporty)
- [Přístupnost — dohodnutá pravidla](#přístupnost--dohodnutá-pravidla)
- [Překlady a nový jazyk](#překlady-a-nový-jazyk)
- [Údržba](#údržba)

## Tok změny

```
Obsluha události (klik, změna pole)
   │  volá příkaz, nebo mutaci + render skupinu
   ▼
Příkaz (command vrstva)        cmd…(), handleColorChange(), addSection(), removeSection(),
   │                           moveSection(), toggleSection(), generateDates(), editDateForSection()
   │  mutace + render skupina (+ updateCalendar) + ohlášení čtečce
   ▼
Mutační funkce                 updateSection(), addSectionToState(), …  — mění jen stav
   ▼
Render skupina                 renderHeavy(), syncSectionFields/Dates/Active(uuid), liveRender(uuid),
                               calendarRender(), imagesRender(), qrRender(), webExportRender()
```

Aplikace je malá, takže úplné překreslení je v pořádku a předvídatelné. Optimalizuje se jen tam, kde by
bylo poznat zpomalení (živý náhled při psaní a tažení barvy).

## Pravidla pro úpravy

**Pravidlo 1 — `renderSections()` smí volat jen `renderHeavy()`.** Nikde jinde, bez výjimky.

**Pravidlo 2 — obsluha události nikdy nevolá přímo `renderSections()` ani `updateCalendar()`.**
Po změně stavu volá render skupinu nebo příkaz:

- render skupiny: `renderHeavy()`, `syncSectionFields/Dates/Active(uuid)`, `liveRender(uuid)`, `liveRenderName(uuid)`,
  `calendarRender()`, `imagesRender()`, `qrRender()`, `webExportRender()`;
- příkazy = mutace + vykreslení (+ ohlášení), smějí volat `updateCalendar()`:

  | Příkaz | Co dělá |
  |---|---|
  | `cmdSectionField` | změna pole uvnitř sekce (emoji, barva, frekvence…) |
  | `cmdStartCount` | změna data prvního svozu nebo počtu termínů |
  | `cmdCleanDateList` | „Odstranit text a nechat jen data“ u vlastních termínů |
  | `cmdCountToYearEnd` | řádek „Nastavit počet termínů na N (do konce roku RRRR)“ pod počtem |
  | `cmdWebExportSetting` | nastavení HTML pro web (forma, typ seznamu, předpona tříd, roční přehled) |
  | `cmdPrintLayoutSetting` | sekce na stránku, opakování nadpisu, pozice QR, volby PDF (plánovací): orientace, stříška, její obrázky, přelom roku (+ `syncPlannerControls`) |
  | `cmdIcsSetting` | nastavení .ics (+ `syncIcsControls`) |
  | `cmdQrSetting` | zapnutí QR a adresa (+ `qrRender`) |
  | `handleColorChange` | barvy sekce (konečná změna → `cmdSectionField`, živá → `liveRender`) |
  | `cmdCalendarColor` | barvy kalendáře (+ `calendarRender`, ohlášení) |
  | `addSection`, `removeSection`, `moveSection`, `toggleSection` | strukturální změny sekcí |
  | `generateDates`, `editDateForSection` | termíny sekce |

  Nový příkaz pojmenujte `cmd…` a doplňte ho sem (starší názvy zůstávají). Každý příkaz = jedna akce
  uživatele. Pomocníky bez vykreslování (`announce`, `validateField`, `updateA11yMetaSummary`…) obsluha
  volat smí.

**Pravidlo 3 — stav mění jen pojmenované mutační funkce** (jen stav, žádné vykreslení ani ohlášení):
`updateSection()`, `updateSectionDates()`, `markDatesGenerated()`, `addSectionToState()`, `removeSectionFromState()`,
`moveSectionInState()`, `toggleSectionInState()`, `updateCalendarConfig()`, `updateQrConfig()`,
`updateDocumentMetadata()`, `updateWebExportConfig()`, `updateIcsConfig()`.
Obsluha události nemění stav přímo, jen přes ně nebo přes příkaz. Výjimka: `headerImages` mění přímo
načtení obrázku a `removeImage` (pak `imagesRender`).

**Překreslování**

- Nejde-li o pole uvnitř sekce a nejste si jistí, jak „těžká“ změna je, použijte `renderHeavy()`. Překreslí všechno,
  ale vymění i políčka, takže by vzalo fokus a rozepsanou hodnotu.
- Změna *uvnitř* sekce proto sekci nepřestavuje: `syncSectionFields(uuid)` po změně pole, `syncSectionDates(uuid)` po
  vygenerování termínů, `syncSectionActive(uuid)` po zapnutí nebo vypnutí. Část šablony sekce, která závisí na stavu,
  se musí obnovit i v nich.
- Přidání, odebrání a přesun sekce = `renderHeavy()`; odebrání a přesun přes `renderHeavyKeepScroll()` (zachová posun stránky).
- `renderHeavy()` nemá parametry a nevětví se. `liveRender(uuid)` nesmí volat `renderSections()` (volá se při každém stisku klávesy).
- Nová část rozhraní, která závisí na stavu → přidejte její obnovení do příslušné render skupiny.

**Pole a ovládací prvky**

- Barvy popisují tabulky `SECTION_COLORS` a `CALENDAR_COLORS` (klíč = `data-type` políčka); napsanou barvu čte jen `parseHexColor()`.
- Skupina přepínačů se napojuje přes `bindRadioGroup(name, příkaz)`. Pole sekce, které jen zapíše hodnotu, = řádek
  v `SECTION_FIELDS`; tlačítko sekce = řádek v `CLICK_DISPATCH`.
- Textové pole s kontrolou mimo sekce jde přes `bindValidatedInput()`: chyba se ukáže a ohlásí až po opuštění pole
  (přes `renderAfterPress()`), při psaní jen zmizí. Neplatná hodnota předpony se do stavu nezapíše a v poli zůstane.
- Text pro uživatele zapsaný skriptem mimo `renderHeavy()` jen přes `setI18nText()`; výjimka je text uvnitř sekce, který
  se při každém jejím vykreslení skládá znovu ze stavu (`syncFrequencyFields()`, `updateCountHint()`)
  (viz [Překlady](#překlady-a-nový-jazyk)).

**Výstupy**

- QR se čte přes `getExportQrConfig()` (jen adresa http/https), `getQrConfig()` je pro ovládací panel.

**Aby kód zbytečně nerostl**

Než něco napíšete, podívejte se, jestli už to neexistuje:

| Potřebuji | Použít |
|---|---|
| sekce do výstupu | v exportu `prepareExportSections()` (kontroly a okna), jen seznam `getExportSections()` |
| QR kód do výstupu | `tryGetQRBase64()`, umístění `qrPlacement()` |
| stáhnout soubor | `downloadFile()` |
| datum | `formatDate()` („15. 1.“), `formatDateLong()` (celé, pro čtečky), jiný tvar `getDateFormat()` |
| název sekce i bez vyplněného názvu | `getSectionDisplayName()` |
| text nebo hodnotu do HTML | `escapeHTML()`, do atributu `escapeAttr()`, adresu `sanitizeUrl()` |
| hlášku, dotaz, ohlášení čtečce | `showAlert()`, `showConfirm()`, `announce()` |
| ukazatel kontrastu | `renderContrastIndicator()` |

- Opakovaný kód slučujte, až když je na třech místech a bude se měnit společně. Exporty se liší záměrně, podobný
  vzhled kódu nestačí.
- Co odeberete, odeberte celé: HTML, styly, překlady ve všech jazycích, funkce i zmínku v tomto dokumentu.

## Stav aplikace

### Hlavní stav

| Část | Obsah |
|---|---|
| `sections[]` | sekce odpadu; pořadí = index v poli (pole `order` neexistuje) |
| `calendarConfig` | název, barvy kalendáře, opakování nadpisu, `sectionsPerPage` (3 / 2 / 1), `plannerNote` (poznámka v PDF plánovacím), `plannerOrientation` (`portrait` / `landscape`), `plannerStand` (stříška na stůl, jen na šířku), `plannerStandImages` (`first` / `second` / `both` / `none`), `plannerEdgeDates` (svozy na přelomu roku v mřížce) |
| `qrConfig` | zapnutí, adresa a pozice QR kódu |
| `documentMetadata` | údaje o dokumentu (autor, vydavatel, popis, klíčová slova) |
| `headerImages[]` | nejvýš 2 obrázky (base64) |
| `webExportConfig` | nastavení HTML pro web — předvolba prohlížeče (`localStorage` `ksv-web-export`), ukládá ji `cmdWebExportSetting` |
| `icsConfig` | smajlík v názvu události, připomenutí (den předem / v den svozu, čas HH:MM); neukládá se |

Invarianty sekce:

- `section.uuid` je jedinečné, neměnné a vždy přítomné;
- `section.dates` se mění jen přes `updateSectionDates()` (drží soulad s `count` a `startDate`);
- `section.frequency` je počet dní, nebo `FREQ_DAYS`, `FREQ_MONTHLY`, `FREQ_LIST` (viz [Frekvence](#frekvence));
- `section.customDates` (text pole „Vlastní termíny“) udržuje shodný s termíny `updateSectionDates()`; rozepsaný seznam nepřepíše;
- `section.count` je to, co zadal uživatel (nemusí se rovnat `dates.length`);
- `section.datesFrom` zapisuje jen `markDatesGenerated()` (viz [Kontroly před exportem](#kontroly-před-exportem));
- `uuid`, `dates` a `datesFrom` nejdou měnit přes `updateSection()` (pojistka `SECTION_PATCH_BLACKLIST`).

Neplatné klíče a hodnoty mutační funkce odmítnou. S `DEV = true` vyhodí výjimku (`assert`),
v běžném provozu (`DEV = false`) je tiše ignorují.

### Stav rozhraní (`UI_STATE`)

Vzhled, otevřené nabídky, okna. UI funkce mění `UI_STATE` a DOM přímo, bez prostředníka:
`setTheme()`, `open/closeThemeDropdown()`, `open/closeLanguageDropdown()`, `setLanguage()`,
`openHelpModal()`…

## Render skupiny

| Funkce | Co volá | Kdy |
|---|---|---|
| `renderHeavy()` | `renderSections()` + `updateCalendar()` + `updateAllCountHints()` + `updateAddButtonState()` + `updateCalendarUi()` | strukturální změny (přidání, odebrání, přesun sekce), změna jazyka, start |
| `syncSectionDates(uuid)` | termíny (zachová sbalení), počet a jeho nápověda, smazání chyb políček, řádek o neaktuálních termínech | vygenerování termínů |
| `syncSectionActive(uuid)` | `disabled`, `tabindex`, `aria-hidden` podle stavu a pořadí; i v `renderSections()` po vykreslení termínů | zapnutí a vypnutí sekce |
| `syncSectionFields(uuid)` | volby a barvy podle stavu, upozornění, kontrast, nápověda počtu; políčka se nevyměňují | změna pole sekce (emoji, barva, frekvence, datum, počet) |
| `liveRender(uuid)` | `updateContrastIndicators()` + `updateHexLabels()` + `updateCalendar()` | živý náhled barev (událost `input` na výběru barvy nebo hex poli) |
| `liveRenderName(uuid)` | `updateSectionNameLabels()` + `updateCalendar()` | psaní názvu sekce (náhled, kód pro web, popisky tlačítek) |
| `calendarRender()` | `updateCalendarUi()` + `updateCalendar()` | barvy kalendáře, název, opakování nadpisu, tlačítko Aktualizovat, typ seznamu HTML pro web; nic neohlašuje (volá se při psaní) |
| `imagesRender()` | `displayImages()` + `updateImageButtonState()` + `updateAllCountHints()` | přidání a odebrání obrázku, změna jazyka |
| `qrRender()` | skrytí/zobrazení nastavení QR + `updateQRPreview()` | změna `qrConfig.enabled` (přes `cmdQrSetting`) |
| `webExportRender()` | `syncWebExportControls()` + `renderWebExportOutput()` + upozornění na termíny a „CSS se změnilo“; jen otevřený panel | konec `updateCalendar()` (kód pro web vždy odpovídá sekcím, barvám a jazyku), `cmdWebExportSetting`, `generateHTML` |

## Struktura kódu

Plánované rozdělení do souborů. Dnes je všechno v `index.html`, části jsou ohraničené značkami.

### CSS

| Soubor | Obsah |
|---|---|
| `css/variables.css` | proměnné a vzhledy (světlý, tmavý, vysoký kontrast) |
| `css/base.css` | reset, `body`, kontejner, základní prvky; hlavička stránky, nabídky jazyka a vzhledu, nápověda, hlavní části stránky |
| `css/buttons.css` | tlačítka, stavy, `:focus-visible` |
| `css/forms.css` | pole, výběry, popisky, výběr barvy; živá validace polí |
| `css/sections.css` | sekce odpadu (`fieldset`, `legend`) |
| `css/modals.css` | okna `<dialog>` |
| `css/calendar-preview.css` | náhled kalendáře; zatím i tipy a upozornění, nastavení a výstup HTML pro web, panel přístupného PDF, karty voleb a nastavení exportů |
| `css/panels.css` | rozbalovací panely |
| `css/footer.css` | patička |
| `css/responsive.css` | `@media` |

- Stránka generátoru nemá atributy `style=""`. Vzhled patří do CSS, jinak ho vzhledy nepřebijí bez `!important`.
- Skript mění vzhled třídou (`is-copied`, `is-error`) nebo atributem `data-*`, viditelnost atributem `hidden`,
  ne přes `style.display`. Pozor: `hidden` nefunguje u prvku, kterému `display` nastavuje CSS.
- Výjimky: hodnoty z dat (barvy náhledu, `--section-color` v HTML pro tisk) a sestavení PDF (obrázek) včetně `buildQRBlock()`.
- Mezery určuje CSS podle místa (např. `.qr-url-group`), ne obecné třídy typu `.mt-15`. U jednoho prvku jen jedno z toho.
- PDF (obrázek) se skládá ve stránce a přebírá její CSS (`.odpad-sekce`, obecná pravidla pro nadpisy). Změna těchto
  pravidel změní i PDF.
- CSS pro web a pro tisk je samostatné, vypisuje ho skript. Úprava CSS stránky se do něj nepřenáší a naopak.
- Obrys fokusu je jeden pro všechny prvky (`*:focus-visible`), barvu určuje `--focus-ring` podle vzhledu. Vlastní obrys
  prvkům nepřidávejte; na podkladu, kde barva nemá kontrast 3 : 1, přepište jen proměnnou (`.export-buttons > button`).
  Výjimky: pole s chybou má obrys červený, tlačítka ve vysokém kontrastu větší mezeru.

### JavaScript

| Soubor | Obsah | Kdy se používá |
|---|---|---|
| `js/translations.js` | `LANGUAGES` (seznam jazyků — jediné místo), `DEFAULT_LANG`, `findLanguage`, `TRANSLATIONS`, `LANG`, `t()`, `DEV` + `assert()`, volby emoji, vzorů zvýraznění a frekvencí | vždy — `t()` volají všechny moduly |
| `js/translations/cs.js`, `sk.js`, `de.js`, `en.js` | texty jednoho jazyka (ve všech stejné klíče) | — |
| `js/state.js` | stav, mutační funkce, gettery | vždy |
| `js/commands.js` | příkazy `cmd…`, `syncIcsControls` | změny polí sekce, nastavení HTML pro web, PDF a .ics |
| `js/render-groups.js` | render skupiny, mezipaměť prvků `DOM` | po každé změně stavu |
| `js/sections-ui.js` | `buildSectionElement`, `renderSections`, `add/remove/move/toggleSection`, `announce` | `renderHeavy()` |
| `js/contrast.js` | kontrast WCAG (`getLuminance`, `getContrastRatio`), kontrola před exportem | `liveRender`, `syncSectionFields`, export |
| `js/modals.js` | `showAlert`, `showConfirm`, `showPrompt`, `openDialog`, `setLoading` | chyby, potvrzení, úprava termínu |
| `js/utils.js` | `escapeHTML`, `escapeAttr`, `sanitizeUrl`, `formatDate`, `getDateFormat` (formát data v jazyce rozhraní, každý se vytvoří jen jednou — `Intl.DateTimeFormat` jinde nevytvářet), `formatDateLong` (celé datum pro čtečky), `getSectionDisplayName`, `getEmojiName`, `getHighlightSrLabel`, `getCalendarYears` | všude, kde se pracuje se vstupem |
| `js/images.js` | nahrávání obrázků, `displayImages` | `imagesRender()`, export PDF |
| `js/dates.js` | `getDateAt`, `validateDateFields`, `generateDates`, `displayDatesForSection`, `editDateForSection` | tlačítko Generovat, `renderSections` |
| `js/calendar.js` | `updateCalendar`, `updateCalendarUi`; náhled = stejné HTML jako výstup pro web (`buildWebSectionsHTML`) + CSS barev | `calendarRender()`, `liveRender`, `renderHeavy` |
| `js/pdf-layout.js` | `getPdfHeaderH`, `findLayoutParams`, `calcSectionH`, `splitIntoPages`, `qrPlacement`, `findDocumentLayout` | PDF (text) i (obrázek), nápovědy „vejde se“ |
| `js/export-helpers.js` | `getExportSections` (aktivní sekce s termíny), `prepareExportSections`, `checkDates` (okno „Zkontrolujte termíny“), `getDateProblems`, `tryGetQRBase64`, `canvasReadable`, `downloadFile`, `downloadHTML`, `libsAvailable`, `ensureLibs` | všechny exporty |
| `js/export-pdf-text.js` | PDF (text) — pdfmake | tlačítko PDF (text) |
| `js/export-pdf-planner.js` | PDF (plánovací) — pdfmake: `getCzechHolidays`, `getPlannerData`, `getPlannerWeeks`, `getPlannerDay`, `getPlannerTexts`, `buildPlannerContent` (na výšku), `buildPlannerSheet` (na šířku), `generatePDFPlanner` | tlačítko PDF (plánovací) |
| `js/export-pdf-image.js` | PDF (obrázek) — jsPDF + html2canvas | tlačítko PDF (obrázek) |
| `js/export-print-html.js` | `buildPrintHTML()` — HTML pro tisk | HTML pro tisk, přístupné PDF |
| `js/export-a11y-pdf.js` | `openPrintForA11yPdf` (tisk v Chrome/Edge), `handleA11yPdfFile` (nahrání), `fixChromePdf` mezi značkami `⟦fixChromePdf⟧` | tlačítko PDF přístupné |
| `js/export-ics.js` | iCalendar: `foldICSLine` (zalamování po 75 bajtech), `buildICSAlarms` (VALARM), `toICSDuration` | tlačítko Export .ics |
| `js/export-html.js` | HTML pro web: `buildWebSectionsHTML`, `buildWebCSS`, `buildWebColorCSS`, roční přehled `buildWebYearHTML`, `buildWebYearCSS` a `renderWebYearOutput`, `webExportRender`, upozornění na změnu CSS | panel HTML pro web, každá změna kalendáře (otevřený panel) |
| `js/sections-events.js` | `attachEventListeners`, `handleColorChange`, `SECTION_COLORS`, `bindValidatedInput`, nápovědy počtu termínů, živá validace polí | jednou při startu |
| `js/qr.js` | `qrRender`, `updateQRPreview`, `generateQRBase64`, `buildQRBlock` | změna QR, náhled adresy, export |
| `js/i18n.js` | `applyTranslations()` (`data-i18n`, `-aria`, `-placeholder`, `-title`), `setI18nText()` | start, změna jazyka |
| `js/collapsible.js` | rozbalování panelů `.section-secondary.collapsible` | jednou při startu |
| `js/ui-state.js` | `UI_STATE`; vzhled (`THEMES`, `setTheme`, nabídka vzhledu, uložení v `localStorage`); nabídka jazyků (`setLanguage`, `?lang=` v adrese: `getLanguageFromUrl`, `updateLanguageInUrl`); nápověda | start, vzhled, jazyk, tlačítko ❓ |
| `js/init.js` | inicializace a hlavní obsluha událostí; skript je na konci `<body>`, bez `DOMContentLoaded` | při načtení |

## Externí knihovny

Načítají se z `cdnjs.cloudflare.com` s kontrolou integrity (SRI). Když se nenačtou, export to ohlásí přeloženou
hláškou. Bez JavaScriptu se zobrazí `<noscript>` na začátku `<main>`: jazyk bez skriptu zjistit nejde, proto je text
ve všech jazycích najednou a není v `TRANSLATIONS`; při přidání jazyka ho doplňte i tam.

Název kalendáře pro náhled a výstupy se čte jen přes `getCalendarConfig().title`: prázdný název nahradí výchozím
s rokem termínů. `calendarConfig.title` obsahuje přesně to, co je v políčku.

Zastaralý prohlížeč pozná samostatný skript za `#outdatedBrowser` podle chybějících funkcí (`showModal`,
`Array.at`, `replaceAll`, `replaceChildren`), ne podle čísla verze. Smí používat jen starý zápis (ES5), jinak by
se v takovém prohlížeči sám nespustil. Když nový kód začne potřebovat novější funkci, přidejte ji do kontroly.
Text je také ve všech jazycích najednou, mimo `TRANSLATIONS`.

Obrázky v záhlaví, QR kód a PDF (obrázek) se čtou z canvasu. Ochrana proti sledování může vrátit prázdný nebo
náhodný obrázek bez výjimky, proto se před každým čtením volá `canvasReadable()`: nakreslí šachovnici, přečte ji
a porovná. Malou odchylku barev připouští. Nový kód, který čte canvas, ji musí zavolat také.

| Knihovna | K čemu | Proč právě ona |
|---|---|---|
| pdfmake 0.3.16 + `vfs_fonts.js` (písmo Roboto) | PDF (text) — `generatePDFText()`, PDF (plánovací) — `generatePDFPlanner()` | přesné stránkování a textové PDF bez vykreslování DOM |
| html2canvas 1.4.1 | PDF (obrázek) — převod stránky na obrázek | zachová barvy a CSS přesně tak, jak jsou vidět |
| jsPDF 4.2.1 | PDF (obrázek) — zabalí obrázky do PDF | přijme výstup html2canvas |
| QRCode.js 1.0.0 | QR kód ve všech exportech a náhled v panelu | knihovna kreslí do DOM, proto dočasný kontejner a převod na base64 |
| pdf-lib 1.17.1 | přístupné PDF — úprava PDF z Chrome/Edge (`fixChromePdf`) | načte se až po nahrání PDF (`loadPdfLib`), není v `<head>` |

Knihovny v `<head>` se načítají bez `defer`, takže blokují vykreslení stránky, dokud se nestáhnou.
Když se nestáhnou (bez připojení, blokované sítí nebo doplňkem, nesedí SRI), PDF (text), PDF (plánovací),
PDF (obrázek) a QR ohlásí srozumitelnou přeloženou chybu (`errorLibPdf`, `errorLibQr`, `errorLibQrPreview`).
HTML pro tisk, HTML pro web a .ics knihovny nepotřebují.

Poznámky k pdfmake 0.3: odmítá obsah větší než stránka, prázdnému textu dává výšku řádku, `download()`
vrací Promise (nutné `await`), otočený text neumí (svislý název měsíce je SVG) a písma z `vfs_fonts.js` jsou v `pdfMake.sharedVirtualfs`.

## Frekvence

| Hodnota | Volba | Termíny |
|---|---|---|
| 7, 14, 21, 28 | každý týden až každé 4 týdny | první datum + násobek dnů |
| `FREQ_MONTHLY` | každý měsíc (den v týdnu) | stejný den v týdnu ve stejném pořadí v měsíci; po 28. dni poslední v měsíci |
| `FREQ_DAYS` | opakování po počtu dní | první datum + násobek `customFrequency` |
| `FREQ_LIST` | vlastní termíny | seznam z `customDates` |

- Termín číslo i počítá jen `getDateAt()`; používá ho generování i nabídka počtu do konce roku (`getCountToYearEnd`).
- Seznam čte `parseDateList()` a zapisuje `formatDateList()`. Vrátí všechny termíny, nebo první chybu; nic nevynechává potichu.
  Oddělovače: čárka, středník, svislá čára, mezera, nový řádek. Když vadí jen slova kolem platných dat, nabídne je odstranit
  (`cleaned`, `cmdCleanDateList`); ne u zbylých číslic a pomlček, tam by se ztratil svoz nebo změnil význam.
- Pole podle zvolené frekvence ukazuje jen `syncFrequencyFields()`. Schované pole ztratí i svou chybu. Volá se i při chybě v jiném poli.
- Kontrola polí před výpočtem: `validateDateFields()`.

## Kontroly před exportem

Každý export začíná voláním `prepareExportSections()`. Kontroly jdou v tomto pořadí a po „Zrušit“ export skončí:

1. **Žádné termíny** – hláška, export se neprovede.
2. **„Zkontrolujte termíny“** (`checkDates`) – zapnuté sekce, jejichž termíny neodpovídají nastavení (`hasStaleDates`), a zapnuté
   sekce bez termínů. Po „Zrušit“ dostane fokus první z nich. Po „Pokračovat“ se neptá znovu, dokud se u nich něco nezmění.
3. **Kontrast** (`checkContrastCompliance`) – u .ics se nekontroluje.

Sekce si v `datesFrom` pamatuje nastavení, ze kterého termíny vznikly (`getDateSettings`: první datum, počet, počet dní).
Zapisuje ho jen `markDatesGenerated()` při generování, takže ruční úprava termínu neaktuálnost nevyvolá ani neskryje.
Stejnou kontrolu používá řádek pod „Generovat data“ (`updateStaleDatesNote`) a řádky v panelu HTML pro web
(`updateWebDatesNotes`). V panelu je místo okna řádek, protože se kód mění průběžně a okno by se ukazovalo při každém kopírování.

## Co generují jednotlivé exporty

Každý export má záměrně jiné schopnosti. Před úpravou exportu zkontrolujte tuto tabulku.

| Export | Obrázky | QR kód | Zvýraznění barvou | Zvýraznění tučně | Struktura pro čtečky |
|---|---|---|---|---|---|
| PDF (text) | ano | ano | ne | ano | ne (jen tisk) |
| PDF (plánovací) | ano | ano | ne | ne | ne (jen tisk) |
| PDF (obrázek) | ano | ano | ano | ano | ne (jen tisk) |
| HTML (text, tisk) | ne | ano | ne | ano | ano (HTML) |
| PDF přístupné | ne | ano | ne | ano | ano (PDF/UA-1) |
| HTML kód pro web | ne | ne | ano (v CSS) | ano (v CSS) | ano (HTML) |
| .ics | — | — | — | — | — |

### Rozložení stránek

Platí pro PDF (text), PDF (obrázek) a HTML pro tisk (a tedy i přístupné PDF). PDF (plánovací) má vlastní
rozložení, viz níže.

- **Sekce na stránku:** `calendarConfig.sectionsPerPage` 3 (výchozí) / 2 / 1, dělení `splitIntoPages()`.
  Nastavení se neukládá.
- **Velikost termínů** podle volby. Při nedostatku místa se zmenší, ale vždy *stejně* na všech stránkách
  jednoho dokumentu:

  | Export | Velikost (3 / 2 / 1 sekce) | Minimum |
  |---|---|---|
  | PDF (text) | 16 / 20 / 24 pt (`findDocumentLayout`) | 11 pt |
  | PDF (obrázek) | ≈ 14 / 18 / 22 pt; stránky kreslené 768 px široké, jedno měřítko pro všechny, zarovnané nahoru | ≈ 12 pt |
  | HTML pro tisk | 10 / 14 / 18 pt (bez zmenšování) | — |

  PDF (obrázek) ukládá stránky jako PNG s bezztrátovou kompresí FAST (≈ 0,2 MB na stránku, bez ní ≈ 10 MB).
- **QR kód** — `qrConfig.position`, rozhoduje `qrPlacement()`:

  | Hodnota | Kde |
  |---|---|
  | `end` | jednou, pod posledním termínem |
  | `first-bottom` | jednou, pod termíny první stránky |
  | `end-every` | dole na každé stránce |
  | `header` | u nadpisu: první stránka vždy, další jen při „Opakovat nadpis“ |

  V HTML pro tisk je každý QR plnohodnotný (alternativní text a funkční odkaz), i když se opakuje.
  Skrytý opakovaný QR by v PDF nefungoval: skrytý odkaz dá anotaci Link bez prvku Link
  (Matterhorn 28-011).

### PDF (plánovací)

Celý rok na jedné A4, řádky po týdnech s číslem týdne (ISO 8601). Rozměry obou orientací jsou v `PLANNER_LAYOUTS`.

- **Na výšku** (výchozí, `buildPlannerContent`): dvě pololetí vedle sebe jako tabulky pdfmake, zkratka vedle čísla dne.
- **Na šířku** (`buildPlannerSheet`): pololetí nad sebou, v každém šest měsíců vedle sebe, zkratka pod číslem. Celá stránka je jedno
  SVG, protože pdfmake sám obsah otočit neumí. Text v SVG se nezalamuje, řádky počítá `paragraph`.
- **Přehyb:** list jde přeložit mezi pololetími (na výšku svisle, na šířku vodorovně). V pásu `PLANNER_FOLD` nesmí být nic;
  jen na výšku ho kříží nadpis. Texty pod kalendářem se proto dělí podle přehybu: na výšku vlevo legenda a vpravo QR a texty, na šířku
  pod prvním pololetím svátky a pod druhým legenda (sloupec = dva měsíce), QR a ostatní texty.
- **Stříška** (`plannerStand`, jen na šířku): první pololetí je otočené o 180°, aby po přehnutí potiskem ven stály obě strany správně.
  Nadpis je na obou stranách, první má krátkou legendu, obrázky podle `plannerStandImages`.
- Vzhled dne, zkratky a texty jsou pro obě orientace společné (`getPlannerDay`, `fitPlannerMarks`, `getPlannerTexts`).

- **Rok** = rok, do kterého spadá nejvíc termínů. Svozy mimo něj se vypíšou pod kalendářem.
- **Přelom roku** (`plannerEdgeDates`, výchozí zapnuto): svoz z konce minulého roku se ukáže i v prvním lednovém týdnu a ze začátku
  dalšího v posledním prosincovém, s celým datem („31.12.“). Když v tom týdnu políčko není, zůstane jen v textu.
  Platí i pro roční přehled v HTML pro web.
- **Den svozu** má barvu sekce a její zkratku (nejkratší jedinečný začátek názvu, `getPlannerMarks`), aby se
  druhy odpadu nerozlišovaly jen barvou. Víc svozů v jeden den = buňka rozdělená na barevné pruhy; když se
  zkratky nevejdou, je v buňce počet („4×“) a názvy pod kalendářem.
- **Víkendy a svátky** mají červené číslo a vlastní podklad, svátky navíc tučně a s výpisem názvů. Den svozu
  si nechá barvu sekce. Odstín červené se volí podle podkladu (kontrast ≥ 4,5 : 1).
- **Svátky** jsou jen české (`getCzechHolidays`, Velikonoce výpočtem), názvy jsou v překladech (`holiday…`).
- **Legenda** se skládá z termínů (`describePlannerDates`): frekvence, den v týdnu, lichý/sudý týden, u měsíčního svozu „1. pátek v měsíci“ (`describeMonthlyDate`).
- **Velikost:** hledá se největší výška řádku (`rowMax` až `rowMin`), při které má dokument jednu stránku. Když se
  nevejde ani nejmenší, generátor na to upozorní a soubor přesto vytvoří (na šířku jdou texty na další stránku).
- Sekce na stránku, opakování nadpisu a poloha QR se nepoužijí; QR je vždy vedle legendy.

### Přístupné PDF

HTML pro tisk vytištěné v Chrome nebo Edge („Uložit jako PDF“) a nahrané zpět do generátoru. Funkce
`fixChromePdf` (knihovna pdf-lib, vše běží v prohlížeči) ho upraví na PDF/UA-1:

- doplní metadata a XMP s identifikátorem PDF/UA;
- upraví strukturu: `LI` → `LI/LBody`, obsah mimo strukturu → artefakt, `BBox` obrázků, odkazy v `P`;
- doplní záložky z nadpisů struktury (H1 kalendáře, pod ním H2 sekcí), protože dialog tisku je nevytváří.
  Názvy jsou z `meta.headings`; když nesedí počet nebo úrovně nadpisů, záložky se nevytvoří. Záložky,
  které PDF už má, se nemění.

Výsledek doporučujeme ověřit, například v [PAC](https://pac.pdf-accessibility.org/).

### Kalendář (.ics)

- Celodenní události (`DTEND` = další den), název „emoji název – svoz“ (smajlík jde vypnout).
- Připomenutí `VALARM` (výchozí vypnutá): den předem v zadaném čase (výchozí 18:00) a/nebo v den svozu
  (výchozí 6:00). `TRIGGER` je relativně k začátku dne (`-PT6H` / `PT6H`), takže platí místní čas bez
  časových pásem.
- Google Kalendář (web) a iPhone převezmou obě připomenutí, Outlook žádné (nepodporuje je).
- Řádky se zalamují po 75 bajtech UTF-8 (RFC 5545), nikdy uprostřed znaku.

## Přístupnost — dohodnutá pravidla

Pravidla, kterých se kód drží. Výstupy je přesto dobré před zveřejněním ověřit.

### HTML kód pro web

- Fragment je čisté HTML bez atributu `style`. Barvy, skrytý text a rozvržení jsou v generovaném CSS,
  které patří do šablony webu.
- Barvy sekcí přes třídy `odpad-sekce-N` (pořadí v editoru). Po změně barev nebo pořadí je nutné CSS
  v šabloně vyměnit — generátor na to upozorní.
- Předpona tříd je volitelná, výchozí prázdná. CSS nepřebíjí písmo a nadpisy webu, nastavuje jen
  rozvržení a barvy.
- Termíny jsou ve výchozím stavu `div role="list"` / `role="listitem"` (weby často stylují `ul/li`);
  volba `ul/li` jen s upozorněním.
- Fragment nemá `h1` (ten patří stránce webu); nadpisy sekcí jsou vždy `h2`.
- Datum: viditelně „15. 1.“, pro čtečky celé datum s dnem v týdnu a rokem (třída `sr-only`) a význam
  zvýraznění (sudé/liché týdny, první v měsíci).

- **Roční přehled** (`webExportConfig.yearGrid`, výchozí vypnutý) je doplněk seznamu termínů, ne náhrada:
  - má vlastní okna s HTML a CSS (`renderWebYearOutput`), kód kalendáře nemění; u samostatné stránky je to
    druhý celý dokument;
  - 12 samostatných tabulek, měsíc v `caption`, dny v `th scope="col"`, číslo týdne v `th scope="row"`.
    Pořadí čtení je po měsících; vedle sebe jsou nejvýš dva (šířka 768 px jako kalendář), na úzké
    obrazovce jeden;
  - svoz = barevný štítek se zkratkou pod číslem dne (víc svozů = víc štítků), pro čtečky skrytý text
    „, svoz PLAST“ a název svátku, u dne z jiného roku i rok;
  - CSS závisí jen na barvách a pořadí sekcí (`odpad-barva-N`), ne na termínech;
  - CSS je soběstačné (i s `sr-only`), platí jen uvnitř `.odpad-rok` a výslovně nastavuje i vlastnosti, které weby u tabulek často mění;
  - data jsou společná s PDF (plánovací): `getPlannerData`, `getPlannerWeeks`.

### HTML pro tisk a přístupné PDF

- Skrytý text pro čtečky je průhledný text (`.pdf-sr`) — text skrytý ořezem Chrome do PDF vůbec nezapíše.
- Emoji jsou skrytá před čtečkou (v PDF artefakt). Opakovaný nadpis na dalších stránkách je skrytý před
  čtečkou; řídí ho jen zatržítko „Opakovat nadpis“.
- V horním okraji stránky nic, dole „Strana X z Y“ (artefakt).
- Odkaz pod QR kódem je v `<p>`, obrázek QR má alternativní text.

### Sekce bez názvu (všechny výstupy)

- Viditelný nadpis se nepřepisuje (může být jen emoji).
- Pro čtečky a v .ics se použije název podle emoji („Žlutá popelnice“), bez emoji „Sekce N“.

### Generátor

- Po překreslení se vrací fokus (přesun a odebrání sekce).
- Živá oblast (`announce`) jen pro výsledky akcí; ne pro seznamy termínů, nápovědy všech sekcí ani při
  psaní. Změna barvy se ohlásí až po zastavení.
- Kontrast textu ≥ 4,5 : 1 a okrajů polí ≥ 3 : 1 ve všech třech vzhledech, i při najetí myší.
- Nativní prvky místo ARIA:
  - seznam termínů `ul > li > button`;
  - sekce = `fieldset` pojmenovaný přes `aria-labelledby` jen textem „Sekce N“ (v `legend` jsou i tlačítka pořadí);
  - Nastavení PDF a tisku je rozdělené podle výstupů na části `.settings-part` (`role="group"` s nadpisem `h3`); pro co volba platí,
    říká část, ne název volby. Nová volba patří do části, pro jejíž výstupy platí;
  - skupiny přepínačů `fieldset` + `legend`; s popisem jako karty `fieldset.radio-cards` +
    `label.radio-card` (klikací celá karta);
  - nabídka jazyků = tlačítko (`aria-expanded`, `aria-controls`) + `ul` s odkazy `?lang=`
    (`hreflang`, název s `lang`, aktuální `aria-current`; klik bez načtení stránky);
  - nabídka vzhledu stejně (tlačítko + `ul` s tlačítky, aktuální `aria-current`, změna se ohlásí);
  - tlačítko se nesmí překreslit ani posunout mezi stiskem a uvolněním (click by nevznikl): překreslení a hlášky
    vyvolané opuštěním políčka jdou přes `renderAfterPress()` (`js/commands.js`), stav se mění hned;
    před akcí tlačítka nebo zaškrtávacího políčka se rozepsané políčko opustí (posluchač `click` v `js/commands.js`),
    před generováním převezme hodnoty z políček i `commitDateInputs()`;
  - obě nabídky zavírá `focusout`, jen když fokus dostal jiný prvek (`relatedTarget` není `null`): Safari tlačítkům
    a odkazům při klepnutí fokus nedá; klepnutí mimo nabídku zachytí `pointerdown`;
  - hodnoty vkládané do atributů v šablonách vždy přes `escapeAttr` (ne `escapeHTML`, ten neošetří uvozovky);
  - okna = nativní `<dialog class="modal-dialog">` + `showModal()` (`openDialog`): pozadí je neaktivní,
    Esc zavře, fokus se vrátí; zpráva v `aria-describedby`. Okna se řadí do fronty (`queueDialog`).
    Otevření okna vymaže `#aria-announcer`, jinak by čtečka po zavření zopakovala starou hlášku.
    Žádné vlastní držení fokusu.
- Během exportu `setLoading()` označí stránku jako `inert` a ohlásí „Připravuji PDF…“.
- Zvýraznění termínů bez tučného písma = rozlišení jen barvou (WCAG 1.4.1) → upozornění u volby
  (`isHighlightColorOnly`), výstupy se nemění.
- Společné třídy místo stylů napevno: `label.check`, `.hint-text`, `.section-desc`, `.export-desc`
  (každý popisek začíná tučným názvem exportu), `.code-output`, `.gen-sr-only` (text jen pro čtečku).
- Tipy a upozornění jedním stylem: `p.notice` a `p.notice.notice-warn`; druh říká i první slovo textu
  („Tip:“ / „Upozornění:“), ne jen barva. Bez emoji.

## Překlady a nový jazyk

- Texty jsou v `TRANSLATIONS[kód]`, všechny jazyky mají stejné klíče. Prvky v HTML mají `data-i18n`
  (text), `data-i18n-aria`, `data-i18n-placeholder`, `data-i18n-title`; `applyTranslations()` je při změně
  jazyka přepíše.
- Klíč, který už nic nepoužívá, smažte ve všech jazycích. Název klíče pište v kódu celý, neskládejte ho z částí.
  Obecné nadpisy oken jsou společné: `errorTitle`, `errorDateTitle`.
- Hláška vzniklá za běhu (chyba pole, stav zpracování, „CSS se změnilo“) se zapisuje přes
  `setI18nText(prvek, klíč, hodnoty)`, aby se při změně jazyka přeložila znovu. Validační pravidla mají
  tvar `{ test, key, params }`.
- **Nový jazyk:** zkopírujte blok `cs` v `TRANSLATIONS`, přeložte ho a přidejte řádek do `LANGUAGES`
  (kód, název ve vlastním jazyce, vlajka, zkratka). Nabídka jazyků a `?lang=` se přizpůsobí samy.
  Do hlavičky doplňte odkaz `<link rel="alternate" hreflang="…">` se stejným kódem (pořadí jako
  v `LANGUAGES`, `x-default` na konci).
- Jazykové verze pro vyhledávače: odkazy `hreflang` v `<head>` — výchozí jazyk na adrese bez parametru,
  ostatní s `?lang=kód`, `x-default` = výchozí jazyk. Odkaz `canonical` záměrně není: statický soubor ho
  nemůže nastavit pro každý jazyk zvlášť.
- Popis stránky (`meta description`) je jen česky (smí být jen jeden).

## Údržba

- **Nová verze:** číslo a datum změňte v úvodním komentáři, v patičce (`footerVersion` ve všech jazycích a text
  v HTML) a v README, změny popište v CHANGELOG.md.
- **Každý podzim** přepište rok ve výchozím názvu kalendáře („Svoz odpadu: 2027“) — `calendarConfig.title`
  a nápověda `calendarNamePlaceholder` ve všech jazycích.
- Hostujete-li generátor na jiné adrese, změňte adresu v odkazech `hreflang` v `<head>`.
- Ladění: `DEV = true` zapne kontroly `assert()` (výjimka při porušení pravidel stavu).
- Po aktualizaci knihovny změňte adresu i otisk SRI (`integrity`), u pdf-lib v konstantách `PDF_LIB_SRC` a `PDF_LIB_SRI`.

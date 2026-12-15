# Úkol: Vlastní projekt pro micro:bit v Pythonu

## Zadání

V editoru [MakeCode](https://makecode.microbit.org/) vytvořte **program pro micro:bit v jazyce Python**. Vymyslete něco, co je **poutavé a motivující** – hru, hudební nástroj, hlídače, mini-zvířátko, měřicí přístroj, interaktivní hračku… Cokoli, co by chtěl vyzkoušet i někdo další. Výsledek musí být skutečně funkční program, ne jen pár řádků na ukázku.

### Co má projekt obsahovat

- program psaný v **Pythonu** (v MakeCode přepnuté na *Python*, ne na bloky),
- použití alespoň několika vstupů a výstupů micro:bitu (tlačítka, LED displej, zvuk, senzory, rádio…),
- vlastní nápad a vlastní kód; inspirace je v pořádku, opisování bez porozumění ne,
- čitelný kód s pojmenovanými proměnnými a krátkými komentáři tam, kde to pomůže.

## Sdílení hotového programu

Hotový program sdílejte **dvěma způsoby**:

1. **Otevřený repozitář na GitHubu** na svém vlastním účtu
   - repozitář musí být veřejný,
   - obsahuje zdrojový kód (`main.py`) a krátký `README.md` s popisem projektu.
2. **Sdílený projekt hostovaný na MakeCode**
   - v editoru klikněte na **Share** (Sdílet) → **Publish project** (Publikovat projekt),
   - zkopírujte vygenerovaný odkaz, který funguje i bez přihlášení.

## Zápis do Galerie micro:bit

Oba odkazy (**URL** na MakeCode i na GitHub) spolu se **stručným popisem projektu** přidejte do souboru [`GalerieMicrobit.md`](GalerieMicrobit.md).

> 💡 **Doporučení:** soubor upravujte **ve vlastní větvi** (branch), ne přímo v hlavní, a změnu odevzdejte přes pull request. Předejdete tak konfliktům při současných úpravách více studentů.

Každý student přidá **vlastní oddíl** na konec galerie. Dodržte stejnou strukturu jako v ukázce níže: jméno jako nadpis druhé úrovně, název projektu v `<h3>`, dva odkazy označené 🔗 (nejdřív MakeCode, potom GitHub) a stručný popis o několika větách.

### Ukázkový oddíl studenta

```markdown
---

## Marek Miláček
<h3>Bit Catcher</h3>
🔗 https://makecode.microbit.org/S75869-65916-19453-23618

🔗 https://github.com/marek-milacek/projekt-microbit

Hra začíná odpočtem *3, 2, 1* s úvodní melodií, po kterém hráč na spodním řádku tlačítky `A` a `B` chytá padající body a s rostoucím skóre se hra zrychluje a přidává další objekty s rozestupem. Za každý nechycený bod ztrácí život a bez vypisování skóre končí hru až po třetím minutí. Po třetí chybě zahraje smuteční melodii, ukáže lebku, spustí odpočet *3, 2, 1* a automaticky začne nové kolo.
```

## Doporučený postup

1. Vymyslete nápad a ověřte si ho v simulátoru MakeCode.
2. Naprogramujte a odlaďte projekt v Pythonu, pokud možno vyzkoušejte i na skutečném micro:bitu.
3. Publikujte projekt na MakeCode a uložte si odkaz.
4. Vytvořte veřejný repozitář na GitHubu a nahrajte do něj kód a `README.md`.
5. Vytvořte si vlastní větev, doplňte svůj oddíl do `GalerieMicrobit.md` a odevzdejte pull request.

## Hodnocení

- funkčnost a nápaditost projektu,
- kvalita a čitelnost kódu,
- správně fungující oba odkazy,
- popis v galerii (stručný, srozumitelný, v dodržené struktuře).

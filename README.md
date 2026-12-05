# Conan Exiles Enhanced — TEXT TOOL (Flego)

![Engine](https://img.shields.io/badge/Unreal%20Engine-5-0E1128?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=flat-square)
![Content](https://img.shields.io/badge/Podpora-V%C5%A1etky%20DLC%20(auto--detekcia)-2EA44F?style=flat-square)
![Format](https://img.shields.io/badge/V%C3%BDstup-.pak%20%2F%20.ucas%20%2F%20.utoc-orange?style=flat-square)

Samostatný lokalizačný nástroj pre hru **Conan Exiles Enhanced** (Unreal Engine 5). Jedným spustením automaticky vyhľadá a extrahuje všetky anglické texty zo všetkých `.locres` priečinkov pod `ConanSandbox/Content/Localization/*/en/*.locres` (vrátane prípadných budúcich DLC) do `ORIGINAL.TXT` a `PREKLAD.TXT`, a druhým spustením naimportuje preklad späť do hry a vytvorí hotový komunitný balíček na zdieľanie.

---

## Hlavné funkcie

- **Všetko v jednom súbore (`Conan Exiles Enhanced_TEXT_TOOL_Flego.exe`)** — obsahuje integrovaný `repak.exe` (s podporou Oodle kompresie a UE5 `.pak` súborov) a vlastný binárny parser/writer pre UE `.locres` (v1/v2/v3). Nevyžaduje Python, `.NET` ani externé nástroje.
- **Automatický 2-krokový režim:**
  1. **1. spustenie** (bez TXT súborov) → extrakcia a deduplikácia všetkých textov do `ORIGINAL.TXT` a `PREKLAD.TXT`.
  2. **2. spustenie** (ak existujú `ORIGINAL.TXT` aj `PREKLAD.TXT`) → import prekladu do všetkých `.locres`, zabalenie do `z_Conan Exiles Enhanced_SK_P.pak`, vytvorenie `z_Conan Exiles Enhanced_SK_P.ucas` a `z_Conan Exiles Enhanced_SK_P.utoc` (kópia a premenovanie `global.ucas` / `global.utoc`), inštalácia do hry a vytvorenie priečinka `BALICEK_NA_ZDIELANIE\` + ZIP archívu.
- **Automatická detekcia všetkých aj budúcich DLC:** nástroj pri každom behu dynamicky preskenuje oficiálne `pakchunk*.pak` archívy a spracuje každý súbor zodpovedajúci vzoru `ConanSandbox/Content/Localization/<Názov>/en/*.locres`.
- **Čistenie duplicít:** pri extrakcii spojí texty zo všetkých lokalizačných balíkov a odstráni duplicity (pri zachovaní poradia). Pri importe sa preklad automaticky dosadí na všetky výskyty naprieč všetkými `.locres` súbormi.
- **Vždy čisté originály:** pri skenovaní automaticky ignoruje komunitné `z_*` a `*_P.pak` módy, takže vždy číta pôvodné herné texty.
- **Plná podpora slovenskej a českej diakritiky:** automatické prepínanie ASCII / UTF-16LE kódovania v `.locres` pri zachovaní pôvodnej hash tabuľky (`CityHash64`).
- **Flexibilná detekcia cesty k hre:** automaticky prehľadá uloženú konfiguráciu (`ce_tool_config.ini`), pracovný priečinok, knižnice Steamu z registrov (`libraryfolders.vdf`) a bežné priečinky na všetkých diskoch. Ak sa hra nenájde automaticky, otvorí sa okno na výber priečinka (priečinok hry sa dá na `.exe` aj pretiahnuť).

---

## Rýchly návod na použitie

### 1. Extrakcia textov (prvé spustenie)
1. Umiestni `Conan Exiles Enhanced_TEXT_TOOL_Flego.exe` do prázdneho pracovného priečinka (alebo do priečinka hry).
2. Spusti `Conan Exiles Enhanced_TEXT_TOOL_Flego.exe`.
3. Nástroj automaticky nájde hru a vytvorí vedľa seba:
   - `ORIGINAL.TXT` — **neupravuj** (slúži ako 1:1 kľúč pre spätný import).
   - `PREKLAD.TXT` — **tento súbor prelož** (UTF-8).

### 2. Preklad súboru `PREKLAD.TXT`
- **Zachovaj presný počet riadkov** (1 riadok = 1 unikátny text). Nástroj pred importom kontroluje zhodu počtu riadkov a pri odchýlke bezpečne zastaví.
- Špeciálne sekvencie ponechaj v texte na tom istom riadku:
  - `\n`, `\r\n`, `\v` — zalomenie riadku v hre
  - `\t` — tabulátor
- Herné premenné v zložených zátvorkách (napr. `{0}`, `{PlayerName}`) **neprekladaj**.
- Môžeš editovať v akomkoľvek editore (VS Code, Notepad++, Poznámkový blok, CAT nástroje) — nástroj podporuje UTF-8 s BOM aj bez BOM, Windows `CRLF` aj Unix `LF`.

### 3. Import prekladu a vytvorenie balíčka (druhé spustenie)
1. Keď máš `PREKLAD.TXT` pripravený vedľa `ORIGINAL.TXT`, znova spusti `Conan Exiles Enhanced_TEXT_TOOL_Flego.exe`.
2. Nástroj naimportuje preklad do všetkých `.locres` balíkov a vytvorí 3 výsledné súbory:
   ```text
   z_Conan Exiles Enhanced_SK_P.pak
   z_Conan Exiles Enhanced_SK_P.ucas
   z_Conan Exiles Enhanced_SK_P.utoc
   ```
3. Výstup sa uloží na tri miesta:
   - **Priamo do hry** → `<CestaKHre>\Conan Exiles\ConanSandbox\Content\Paks\`
   - **Priečinok na zdieľanie** → `BALICEK_NA_ZDIELANIE\` (3 súbory + `INSTALACIA.txt`)
   - **ZIP archív na zdieľanie** → `z_Conan Exiles Enhanced_SK_P.zip`

---

## Inštalácia vytvoreného prekladu (pre hráčov)

Skopíruj všetky 3 súbory (`z_Conan Exiles Enhanced_SK_P.pak`, `.ucas`, `.utoc`) do priečinka `Paks` v nainštalovanej hre:

```text
<Disk>:\...\Conan Exiles\ConanSandbox\Content\Paks\
```

Pre odinštalovanie stačí tieto 3 súbory z priečinka `Paks` zmazať.

---

## Voliteľné parametre príkazového riadku

```powershell
# Ručné zadanie cesty k hre (funguje aj pretiahnutím priečinka na .exe)
& ".\Conan Exiles Enhanced_TEXT_TOOL_Flego.exe" --game-dir "H:\SteamLibrary\steamapps\common\Conan Exiles"

# Vytvoriť len balíček na zdieľanie bez kopírovania do priečinka hry
& ".\Conan Exiles Enhanced_TEXT_TOOL_Flego.exe" --no-install

# Vlastný pracovný priečinok a ukončenie bez čakania na Enter
& ".\Conan Exiles Enhanced_TEXT_TOOL_Flego.exe" --work-dir "D:\Preklad_CE" --no-pause
```

---

## Zostavenie zo zdrojového kódu (Build)

Požiadavky:
- Python 3.10+ (testované na Python 3.14)
- PyInstaller (`pip install pyinstaller`)
- `repak.exe` v nadradenom priečinku vedľa `Tool_Source\`

Spustenie zostavenia:
```powershell
powershell -ExecutionPolicy Bypass -File ".\Tool_Source\build_exe.ps1"
```

---

## Riešenie problémov

- **Chyba `POCET RIADKOV SA NEZHODUJE`:** v `PREKLAD.TXT` pribudol alebo ubudol riadok oproti `ORIGINAL.TXT`. Skontroluj, či niektorý text nebol zalomený reálnym Enterom namiesto `\n`.
- **Nepodarilo sa zapísať do priečinka hry (`PermissionError`):** hra práve beží a drží súbory uzamknuté. Zatvor hru a skopíruj 3 súbory z priečinka `BALICEK_NA_ZDIELANIE\` alebo spusti nástroj znova.
- **Zmena umiestnenia hry na inom disku:** zmaž súbor `ce_tool_config.ini` (alebo pretiahni nový priečinok hry na `.exe`) a nástroj si cestu znova automaticky nájde.

---

## Poďakovanie
- **Autor nástroja a slovenského lokalizačného balíčka:** Flego
- **UE .pak nástroj:** [repak](https://github.com/trumank/repak)

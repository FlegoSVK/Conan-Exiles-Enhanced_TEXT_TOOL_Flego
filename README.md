<div align="center">

<img src="./Tool_Source/app_icon.png" alt="Conan Exiles Enhanced TEXT TOOL Icon" width="128" />

# Conan Exiles Enhanced — TEXT TOOL (Flego)

![Engine](https://img.shields.io/badge/Unreal%20Engine-5-0E1128?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=flat-square)
![Content](https://img.shields.io/badge/Podpora-18%2B%20DLC%20(auto--detekcia)-2EA44F?style=flat-square)
![Fonts](https://img.shields.io/badge/SK%2FCZ%20Fonty-13%20.ufont%20v%20bal%C3%ADku-8A2BE2?style=flat-square)
![Format](https://img.shields.io/badge/V%C3%BDstup-.pak%20%2F%20.ucas%20%2F%20.utoc-orange?style=flat-square)

Samostatný lokalizačný nástroj pre hru **Conan Exiles Enhanced** (po prechode zo staršieho Unreal Engine 4.15 na moderný **Unreal Engine 5**). Jedným spustením extrahuje a deduplikuje všetky anglické texty z `ConanSandbox/Content/Localization/*/en/*.locres` (vrátane budúcich DLC) do `ORIGINAL.TXT` a `PREKLAD.TXT`, a druhým spustením naimportuje preklad späť do hry, pribalí opravené SK/CZ fonty a vytvorí hotový komunitný balíček na zdieľanie.

</div>

> [!TIP]
> Pre bežné použitie nepotrebuješ Python ani žiadne ďalšie programy — stačí si v sekcii **Releases** stiahnuť jediný súbor `Conan Exiles Enhanced_TEXT_TOOL_Flego.exe`, ktorý už obsahuje všetko potrebné vrátane `repak.exe` a všetkých 13 opravených SK/CZ fontov.

---

## Hlavné funkcie

- **Všetko v jednom súbore (`Conan Exiles Enhanced_TEXT_TOOL_Flego.exe`):**
  - Integrovaný [repak](https://github.com/trumank/repak) (podpora Oodle kompresie a UE5 `.pak` V11).
  - Vlastný binárny parser/writer pre UE `.locres` (verzie 1–3) so zachovaním `CityHash64` hash tabuľky a refcountov.
  - Všetkých **13 opravených SK/CZ `.ufont` fontov** so slovenskou a českou diakritikou zabalených priamo v `.exe` (s možnosťou vlastného prepísania cez `pakchunk0-Windows\ConanSandbox\`).
- **Automatický 2-krokový režim:**
  1. **1. spustenie** (bez `ORIGINAL.TXT` a `PREKLAD.TXT`) → extrakcia a deduplikácia všetkých herných textov.
  2. **2. spustenie** (ak existujú `ORIGINAL.TXT` aj `PREKLAD.TXT`) → kontrola riadkov, import prekladu do všetkých `.locres`, pridanie SK/CZ fontov, zabalenie do `z_Conan Exiles Enhanced_SK_P.pak`, vytvorenie `z_Conan Exiles Enhanced_SK_P.ucas` a `z_Conan Exiles Enhanced_SK_P.utoc` (kópia `global.ucas` / `global.utoc`), inštalácia do hry a vytvorenie komunitného balíčka.
- **Automatická detekcia súčasných aj budúcich DLC:** pri každom behu dynamicky preskenuje oficiálne `pakchunk*.pak` archívy a načíta všetky `ConanSandbox/Content/Localization/<Názov>/en/*.locres`. Ak Funcom pridá nové DLC, nástroj ho automaticky spracuje bez úpravy kódu.
- **Výrazná úspora pri preklade:** z celkových **`82 374`** textových záznamov v hre (`35 830` slotov v `.locres` tabuľkách) odstráni **`48 277`** duplicít (**58,6 %**) → prekladáš iba **`34 097`** unikátnych riadkov. Pri spätnom importe sa preklad automaticky prejaví na všetkých výskytoch v hre.
- **Vždy čisté originály:** pri skenovaní automaticky ignoruje komunitné `z_*` a `*_P.pak` módy.
- **Plná podpora slovenskej a českej diakritiky:** automatické prepínanie `ASCII` / `UTF-16LE` kódovania v `.locres` a kompletná sada upravených herných fontov.
- **Flexibilná detekcia cesty k hre (pre komunitu na ľubovoľnom PC):** kontroluje uloženú konfiguráciu (`ce_tool_config.ini`), pracovný priečinok, knižnice Steamu z registrov (`libraryfolders.vdf`) a bežné priečinky naprieč všetkými diskami. Ak hru nenájde automaticky, otvorí dialóg výberu priečinka (podporuje aj pretiahnutie priečinka hry na `.exe`).

<details>
<summary><strong>Prehľad zahrnutých lokalizačných balíkov (18) a SK/CZ fontov (13)</strong></summary>

### Lokalizačné `.locres` balíky (`ConanSandbox/Content/Localization/*/en/*.locres`)

| Balík | Celkovo záznamov | Unikátnych slotov v `.locres` |
| :--- | ---: | ---: |
| `Exiles_Items` | 32 004 | 10 774 |
| `Exiles_Special_DLC` | 18 419 | 6 536 |
| `Exiles_UI` | 16 180 | 10 644 |
| `Exiles_Dialogues` | 5 668 | 3 495 |
| `Exiles_Code` | 1 653 | 1 484 |
| `Exiles_Siptah_DLC` | 1 223 | 481 |
| `Exiles_Nemedia_DLC` | 838 | 286 |
| `Exiles_Aquilonia_DLC` | 743 | 269 |
| `Exiles_Khitai_DLC` | 742 | 274 |
| `Exiles_Argos_DLC` | 732 | 251 |
| `Exiles_Yamatai_DLC` | 694 | 215 |
| `Exiles_Pict_DLC` | 692 | 228 |
| `Exiles_Turan_DLC` | 657 | 225 |
| `Exiles_Riders_DLC` | 640 | 236 |
| `Exiles_BloodAndSand_DLC` | 637 | 174 |
| `Exiles_RPPack_DLC` | 576 | 199 |
| `Exiles_RiddleOfSteel_DLC` | 262 | 50 |
| `Exiles_EARhino_DLC` | 14 | 9 |
| **SPOLU** | **82 374** | **35 830** *(→ **34 097** globálne unikátnych)* |

### Opravené SK/CZ fonty (`ConanSandbox/Content/...`)
- `ConanSandbox/Content/Fonts/df_heiseigothic_w7.ufont`
- `ConanSandbox/Content/Fonts/df_heiseigothic_w9.ufont`
- `ConanSandbox/Content/Fonts/KelsonSans_0_Normal.ufont`
- `ConanSandbox/Content/Fonts/NotoSans-Italic_0_Default.ufont`
- `ConanSandbox/Content/Fonts/NotoSans-Regular_0_Default.ufont`
- `ConanSandbox/Content/Fonts/NotoSans_0_Bold.ufont`
- `ConanSandbox/Content/Fonts/NotoSans_0_BoldItalic.ufont`
- `ConanSandbox/Content/Fonts/NotoSans_0_Italic.ufont`
- `ConanSandbox/Content/Fonts/NotoSans_0_Normal.ufont`
- `ConanSandbox/Content/UI/Fonts/Cardo/Cardo-SC-Bold.ufont`
- `ConanSandbox/Content/UI/Fonts/CrimsonPro/CrimsonPro-Bold.ufont`
- `ConanSandbox/Content/UI/Fonts/CrimsonPro/CrimsonPro-Italic.ufont`
- `ConanSandbox/Content/UI/Fonts/CrimsonPro/CrimsonPro-Regular.ufont`

</details>

---

## Návod na použitie (pre prekladateľov)

### 1. Extrakcia textov (prvé spustenie)
1. Umiestni `Conan Exiles Enhanced_TEXT_TOOL_Flego.exe` do prázdneho pracovného priečinka (alebo priamo do priečinka hry).
2. Spusti `Conan Exiles Enhanced_TEXT_TOOL_Flego.exe`.
3. Nástroj automaticky nájde hru a za ~1,2 s vytvorí vedľa seba:
   - `ORIGINAL.TXT` — **neupravuj** (slúži ako 1:1 kľúč pre spätný import).
   - `PREKLAD.TXT` — **tento súbor prelož** (UTF-8, `34 097` riadkov).

### 2. Preklad súboru `PREKLAD.TXT`
- **Zachovaj presný počet riadkov** (`1 riadok = 1 unikátny text`). Nástroj pred importom kontroluje zhodu počtu riadkov a pri odchýlke bezpečne zastaví.
- Špeciálne sekvencie ponechaj v texte na tom istom riadku:
  - `\n`, `\r\n`, `\v` — zalomenie riadku v hre
  - `\t` — tabulátor
- Herné premenné v zložených zátvorkách (napr. `{0}`, `{PlayerName}`) **neprekladaj**.
- Editovať môžeš v ľubovoľnom editore (VS Code, Notepad++, Poznámkový blok, CAT nástroje) — nástroj podporuje UTF-8 s BOM aj bez BOM, Windows `CRLF` aj Unix `LF`.

### 3. Import prekladu a vytvorenie balíčka (druhé spustenie)
1. Keď máš `PREKLAD.TXT` pripravený vedľa `ORIGINAL.TXT`, znova spusti `Conan Exiles Enhanced_TEXT_TOOL_Flego.exe`.
2. Nástroj naimportuje preklad do všetkých `.locres` balíkov, pridá 13 SK/CZ fontov a vytvorí 3 výsledné súbory:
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

- **Steam / Epic Games / Xbox PC:**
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

## Štruktúra repozitára a zostavenie zo zdrojového kódu (Build)

```text
.
├── Tool_Source/
│   ├── conan_exiles_text_tool.py              # Hlavný zdrojový kód (extrakcia, .locres parser, import, balenie)
│   ├── build_exe.ps1                          # PyInstaller build skript
│   ├── Conan Exiles Enhanced_TEXT_TOOL_Flego.spec
│   ├── app_icon.ico                           # 7-vrstvová ikona pre Windows .exe
│   └── app_icon.png                           # Náhľad ikony pre README
├── pakchunk0-Windows/
│   └── ConanSandbox/Content/...               # 13 opravených SK/CZ .ufont fontov
├── repak.exe                                  # Binárka repak (vyžadovaná pri builde .exe)
└── README.md
```

### Požiadavky na zostavenie
- **Python 3.10+** (testované na Python 3.14)
- **PyInstaller** (`pip install pyinstaller`)
- **`repak.exe`** v koreňovom priečinku repozitára (stiahnuteľný z [trumank/repak](https://github.com/trumank/repak/releases))

### Spustenie zostavenia
```powershell
powershell -ExecutionPolicy Bypass -File ".\Tool_Source\build_exe.ps1"
```
Výsledný súbor `Conan Exiles Enhanced_TEXT_TOOL_Flego.exe` sa vytvorí v koreňovom priečinku repozitára.

---

## Riešenie problémov

- **Chyba `POCET RIADKOV SA NEZHODUJE`:** v `PREKLAD.TXT` pribudol alebo ubudol riadok oproti `ORIGINAL.TXT`. Skontroluj, či niektorý text nebol zalomený reálnym Enterom namiesto `\n`.
- **Nepodarilo sa zapísať do priečinka hry (`PermissionError`):** hra práve beží a drží súbory uzamknuté. Zatvor hru a skopíruj 3 súbory z priečinka `BALICEK_NA_ZDIELANIE\` alebo spusti nástroj znova.
- **Zmena umiestnenia hry na inom disku:** zmaž súbor `ce_tool_config.ini` (alebo pretiahni nový priečinok hry na `.exe`) a nástroj si cestu znova automaticky nájde.

---

## Autor a poďakovanie
- **Autor nástroja, úpravy fontov a slovenského lokalizačného balíčka:** **Flego**
- **UE `.pak` nástroj:** [repak](https://github.com/trumank/repak)

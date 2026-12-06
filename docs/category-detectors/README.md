# Kategória-felismerők importálása

Saját kategória-felismerőt a **Beállítások → Category detection → Import** gombbal, Linuxon a `multiuploader detectors import <fájl.json>` paranccsal lehet betölteni. A fájlban egyetlen felismerő (objektum) vagy több felismerő (tömb) lehet. Mintafájl: [detectors.json](detectors.json).

Az **Export** gomb, illetve a `multiuploader detectors export <fájl.json>` parancs a saját felismerőket ugyanebben a formában írja ki. A beépítetteket nem exportálja, mert azok minden gépen megvannak. Az exportált fájlban az alapértékek is szerepelnek (például `"Boundary": "Scene"`); importnál ezek elhagyhatók.

Az importált felismerő bekapcsolva érkezik. Ha már van ugyanilyen nevű, a beépítetteket is beleértve, az import kihagyja.

## Kulcsok

| Kulcs | Kötelező | Jelentés |
| --- | --- | --- |
| `Name` | igen | A felismerő neve a listában. Egyedinek kell lennie. |
| `Category` | igen | `MOVIEANDSERIE` (film és sorozat), `MUSIC`, `XXX`, `EBOOK`, `APPS` (program), `MOBILE`, `PCGAME` vagy `CONSOLE`. |
| `NameCondition` | igen | Mi kell a release nevébe (lásd lent). |
| `NotInName` | nem | Névfeltételek listája. Ha bármelyik illeszkedik, a felismerő nem számít. |
| `Checks` | nem | Beépített névellenőrzések listája (lásd lent). Mindnek teljesülnie kell. |
| `Files` | nem | Fájlfeltételek listája (lásd lent). Mindnek teljesülnie kell. |
| `TagTable` | nem | Címkék a saját fájljaikkal (lásd lent). |

### Névfeltétel (`NameCondition`, és a `NotInName` elemei)

| Kulcs | Jelentés |
| --- | --- |
| `Kind` | `Tags`: a címkék bármelyike önálló szóként a névben (`Some.Topic.XYZCOURSE-GRP`). `Prefix`: a név szögletes zárójeles előtaggal kezdődik (`[Android] Some App`). `TagBeforeGroup`: a címke közvetlenül a csoportnév előtt áll (`Some_Game_NEOGEO-GRP`). `SharedSet`: egy közös címkekészlet (`@xxx`, `@console`, `@software`, `@musicvideo`). `NotCounted`: a név nem számít, csak a fájlok döntenek; ilyenkor legalább egy fájlfeltétel kell. `BuiltInPattern`: egy beépített minta (`Pattern`). |
| `Entries` | Vesszővel elválasztott címkék. Előtagnál az előtag szögletes zárójel nélkül, készletnél a készlet neve (`@xxx`). Két perjel között reguláris kifejezés (`/PS[1-5](DVD\|CD)/`). |
| `Boundary` | Mi állhat a címke két oldalán. `Scene` (alapérték): pont, alulvonás, kötőjel vagy szóköz, illetve a név vége. `SceneOrBracket`: ugyanez szögletes zárójellel. `Separated`: elválasztó mindkét oldalon (pont, kötőjel, alulvonás, perjel, szóköz). `Enclosed`: pont, alulvonás, szóköz vagy kötőjel mindkét oldalon. `Word`: szóhatár. |
| `Pattern` | Csak `BuiltInPattern`-nél számít: `EpisodeMarker` (évad- vagy epizódjel), `DateMarker` (dátum), `YearAndResolution` (évszám és felbontás), `YearAndBlurayDisc` (évszám és Blu-ray-méret), `XxxImageset`, `MusicReleaseName` (`Előadó-Cím-2024-CSOPORT`), `RetailVideoDvd` (`DVD5`/`DVD9` és `PAL`/`NTSC`/`COMPLETE`), `VariousArtists` (`VA - ` kezdet), `NonSceneArchitecture` (nem scene név `x86`/`x64` végződéssel), `StoreGroup` (a Steam/GOG/Epic csoportlisták), `ConsoleToken` (konzolcímke). |

### Beépített névellenőrzések (`Checks`)

`NotTheSameYearTwice` (nincs kétszer ugyanaz az évszám a névben), `NotAMusicReleaseName` (nem zenei név), `NonSceneName` (nem scene név: szóköz van benne, vagy nincs csoport), `NoDashOrThreeVideos` (ha ` - ` van a névben, legalább 3 videó kell), `VideoDiscName` (videólemez-név: DVD, Blu-ray, COMPLETE).

### Fájlfeltételek (`Files`)

| Kulcs | Jelentés |
| --- | --- |
| `Test` | `MustContainOneOf`: legyen benne legalább egy ilyen fájl. `OnlyThese`: csak ilyen fájlok legyenek benne. `NotOnlyThese`: ne csak ilyen fájlok legyenek benne. `MustNotContain`: ne legyen benne ilyen fájl. |
| `Entries` | Vesszővel elválasztva: kiterjesztés (`.mkv`), fájlnév (`steam_emu.ini`), mappa (`sce_sys/`), helyettesítő karakter (`*setup*.exe`) vagy két perjel között reguláris kifejezés (`/\.r\d{2}$/`). |
| `Extra` | `OnlyThese` és `NotOnlyThese` mellett: ezek a fájlok is megengedettek (például minta, NFO). `MustNotContain` mellett: a feltétel mégis teljesül, ha ilyen fájl is van benne. |

### Címketábla (`TagTable`)

Soronként egy címke (`Tag`), egy leírás (`Description`) és a hozzá tartozó fájlok (`Files`, ugyanúgy, mint a fájlfeltételeknél). Ha a névfeltételben nincs saját címke (`Entries` üres), a tábla címkéit keresi. A felismerő csak akkor illeszkedik, ha a névben talált címke sorának fájljai közül legalább egy benne van a torrentben. A mintafájl második felismerője ilyen: `TagBeforeGroup` névfeltétel, címketáblával.

## Mit hagy ki az import?

Kihagyja a felismerőt, ha:

- hiányzik a neve, a kategóriája vagy a névfeltétele, vagy a kategória ismeretlen;
- címkés névfeltételnél (`Tags`, `Prefix`, `TagBeforeGroup`, `SharedSet`) nincs sem címke, sem címketábla;
- `NotCounted` névfeltételnél nincs fájlfeltétel;
- egy fájlfeltétel üres, egy reguláris kifejezés hibás, vagy egy érték ismeretlen (például egy elírt `Test`).

A végén kiírja, mennyit vett fel és mennyit hagyott ki.

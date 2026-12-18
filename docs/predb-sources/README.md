# PreDB-források importálása

Saját PreDB-forrást a **Beállítások → PreDB API settings → Import source** gombbal lehet betölteni egy `api.json` fájlból. A fájl egyetlen forrást (objektum) vagy több forrást (tömb) tartalmazhat. Az [api.json](api.json) kitöltött minta: másold le, írd át a kulcsokat a saját oldaladra, és importáld.

A fájlba nem kerül API-kulcs. Ha az oldal kulcsot kér, importálás után az **Edit** gombbal add meg.

## Kulcsok

| Kulcs | Kötelező | Jelentés |
| --- | --- | --- |
| `Name` | igen | A forrás neve a listában. |
| `SearchUrl` | igen | HTTPS keresési cím, a keresett release-név helyén `{query}`. Ha a kulcs a címben megy, a helyére `{apikey}` kerül. |
| `ApiKeyHeader` | nem | Ha meg van adva, a kulcs ebben a HTTP-fejlécben megy (például `X-API-Key`). Az `Authorization` fejlécben `Bearer <kulcs>` alakban megy, hacsak a kulcs maga nem tartalmaz szóközt (például `Token abc`). Ha Windowson az **Add source** vagy **Edit** ablakban kulcsot adsz meg fejléc és `{apikey}` nélkül, a fejléc `Authorization` lesz; Linuxon a `predb add --key-header Authorization` ugyanezt adja. |
| `Use` | nem | `CategoryAndNuke`, `CategoryOnly` vagy `Off`. Alapból `CategoryAndNuke`. |
| `Fields.Results` | nem | A találatlista útvonala a válaszban (például `data` vagy `data.rows`). Üresen maga a válasz a lista. |
| `Fields.Name` | igen | A release-név mezője. |
| `Fields.Section` | igen | A scene-kategória (section) mezője. |
| `Fields.PreTime` | nem | A pre-idő mezője (Unix-idő másodpercben vagy ezredmásodpercben, illetve ISO dátum). |
| `Fields.Nuke` | nem | A nuke-állapot mezője. Lehet objektum is (például `nuke`, ha az oldal a nem nukeolt release-nél `null`-t, a nukeoltnál `{"reason": "..."}`-t ad). |
| `Fields.NukeValues` | nem | Azok az értékek, amelyek nuke-ot jelentenek (például `["1"]` vagy `["nuke", "modnuke"]`). Üresen csak a nem üres objektum vagy tömb jelent nuke-ot (a `null` és minden egyszerű érték nem); egy jelző- vagy állapotmezőnél (`1`, `true`, `nuke`) az értékeket meg kell adni. |
| `Fields.NukeReason` | nem | A nuke okának mezője. |
| `Fields.Genre` | nem | A műfaj mezője (zene, ebook). |
| `Fields.GenreSeparators` | nem | A vesszőn kívüli műfaj-elválasztó karakterek egy szövegben (például `"/;"`): a `Drama/Action` így `Drama, Action` lesz. Üresen a műfaj változatlan marad. |
| `Fields.Nfo` | nem | Az NFO-link mezője. Csak linket tartalmazó mező jó; egy `true`/`false` jelző nem az. |
| `Fields.PageUrl` | nem | A release oldalának címe, `{mező}` helyettesítéssel (például `https://example-predb.org{url}`). Relatív cím a keresési cím hostjához igazodik, ezért ha az API külön aldomainen fut (például `api.example-predb.org`), teljes címet adj meg. A **Detect fields** ezt magától így ajánlja fel. |

A mezőútvonalak a találatlista egy elemén belül értendők, a beágyazott mezőt pont választja el (például `nuke.type`).

A **Detect fields** a mintaválasz minden sorát végignézi, így az a mező is választható, amelyik a példa release-nél `null` (például a műfaj), és a mezőlistában `null` értékkel jelenik meg.

Ha az oldal keresője a teljes release-nevet nem találja meg (például a `--` jelet tartalmazó zenei neveket, mert a szövegkereső a `-` jelet kizárásnak veheti), nézd meg, van-e az API-nak pontos névre kereső paramétere (például `&exact=1`) vagy olyan címe, amelynek az útvonalában a release-név áll (például `https://example-predb.org/api/releases/{query}`). Mivel a program mindig teljes release-nevet keres, a pontos keresés a jobb választás.

A kulcsokat nem kell kézzel kikeresni: az **Add source** ablakban a keresési cím beillesztése után a **Detect fields** gomb a válaszból felismeri és felajánlja őket. Egy így beállított forrás mezőit ebbe a formába átírva megosztható másokkal.

Ha a `SearchUrl` nem HTTPS, nincs benne `{query}`, vagy hiányzik a `Name`, a `Fields.Name` vagy a `Fields.Section`, az import kihagyja a forrást. Akkor is kihagyja, ha ugyanez a keresési cím már szerepel a listában.

## Felajánlott források

A program a `https://multiuploader.github.io/predb/predb-sources.json` listából ajánl fel új forrásokat. A lista formája ugyanaz, mint az importfájlé (egy tömb), és mellette (a github.io repó `predb` mappájában) a `predb-sources.json.sig` aláírás áll, ugyanazzal a kiadói kulccsal, mint az `update.xml` (`dotnet run --file tools/SignUpdate.cs -- sign <kulcs> predb-sources.json`). Aláírás nélküli vagy módosított listát a program eldob.

- Indításkor, legfeljebb naponta egyszer, és csak ha a frissítéskeresés be van kapcsolva, a program letölti a listát, és felajánlja, ami még nincs a forrásai között és amit nem utasítottak el. AutoUpload módban nem jelenik meg ablak; Linuxon az AutoUpload naplóba ír egy sort.
- A kipipált forrás bekerül (ha kulcs kell, az ablakban meg lehet adni), a kipipálatlan elutasított lesz. Az elutasítás a keresési cím hostjához kötődik (`DeclinedPredbSourceOffers` a beállításokban).
- A **Beállítások → PreDB API settings → Offered sources** gomb (Linuxon `predb offers`) mindig újra letölti a listát, és az elutasított forrásokat is mutatja, kipipálatlanul: így lehet egy elutasítást visszavonni.
- Egy megszűnt vagy már nem működő oldalt a lista egy `"Retired": true` bejegyzéssel vezet ki, például `{ "Name": "valami", "SearchUrl": "https://valami.example/?q={query}", "Retired": true }`. Ehhez csak a `SearchUrl` hostja számít, `Fields` nem kell. Ha a felhasználónál megvan egy ilyen hostú forrás, ugyanez az ablak törlésre ajánlja fel (alapból kipipálva). Ami kipipálatlan marad, megmarad, és többé nem kérdez rá (`KeptRetiredPredbSources`); az **Offered sources** gomb ezeket is mutatja, így a megtartás visszavonható. Linuxon `predb offers` listázza, `predb remove <forrás>` törli, `predb offers keep <forrás>` megtartja. A beépített predb.club és predb.net nem vezethető ki.
- A lista a már felvett forrásokat nem írja át: egy mezőjavítás csak az új felvevőkhöz jut el.

A kiadandó lista a [predb-sources.json](predb-sources.json).

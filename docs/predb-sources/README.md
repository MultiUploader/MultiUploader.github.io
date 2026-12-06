# PreDB-források importálása

Saját PreDB-forrást a **Beállítások → PreDB API settings → Import source** gombbal lehet betölteni egy `api.json` fájlból. A fájl egyetlen forrást (objektum) vagy több forrást (tömb) tartalmazhat. Az [api.json](api.json) kitöltött minta: másold le, írd át a kulcsokat a saját oldaladra, és importáld.

A fájlba nem kerül API-kulcs. Ha az oldal kulcsot kér, importálás után az **Edit** gombbal add meg.

## Kulcsok

| Kulcs | Kötelező | Jelentés |
| --- | --- | --- |
| `Name` | igen | A forrás neve a listában. |
| `SearchUrl` | igen | HTTPS keresési cím, a keresett release-név helyén `{query}`. Ha a kulcs a címben megy, a helyére `{apikey}` kerül. |
| `ApiKeyHeader` | nem | Ha meg van adva, a kulcs ebben a HTTP-fejlécben megy (például `X-API-Key`). |
| `Use` | nem | `CategoryAndNuke`, `CategoryOnly` vagy `Off`. Alapból `CategoryAndNuke`. |
| `Fields.Results` | nem | A találatlista útvonala a válaszban (például `data` vagy `data.rows`). Üresen maga a válasz a lista. |
| `Fields.Name` | igen | A release-név mezője. |
| `Fields.Section` | igen | A scene-kategória (section) mezője. |
| `Fields.PreTime` | nem | A pre-idő mezője (Unix-idő másodpercben vagy ezredmásodpercben, illetve ISO dátum). |
| `Fields.Nuke` | nem | A nuke-állapot mezője. |
| `Fields.NukeValues` | nem | Azok az értékek, amelyek nuke-ot jelentenek (például `["1"]` vagy `["nuke", "modnuke"]`). |
| `Fields.NukeReason` | nem | A nuke okának mezője. |
| `Fields.Genre` | nem | A műfaj mezője (zene, ebook). |
| `Fields.Nfo` | nem | Az NFO-link mezője. |
| `Fields.PageUrl` | nem | A release oldalának címe, `{mező}` helyettesítéssel (például `https://example-predb.org{url}`). Relatív cím a keresési cím hostjához igazodik, ezért ha az API külön aldomainen fut (például `api.example-predb.org`), teljes címet adj meg. A **Detect fields** ezt magától így ajánlja fel. |

A mezőútvonalak a találatlista egy elemén belül értendők, a beágyazott mezőt pont választja el (például `nuke.type`).

A kulcsokat nem kell kézzel kikeresni: az **Add source** ablakban a keresési cím beillesztése után a **Detect fields** gomb a válaszból felismeri és felajánlja őket. Egy így beállított forrás mezőit ebbe a formába átírva megosztható másokkal.

Ha a `SearchUrl` nem HTTPS, nincs benne `{query}`, vagy hiányzik a `Name`, a `Fields.Name` vagy a `Fields.Section`, az import kihagyja a forrást. Akkor is kihagyja, ha ugyanez a keresési cím már szerepel a listában.

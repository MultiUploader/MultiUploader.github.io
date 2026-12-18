<div align="center">

<a href="#"><img src="docs/images/logo_wide.png" alt="MultiUploader"></a>

# MultiUploader <sub><sup>for nCore</sup></sub>

**Beolvassa a .torrent fájlt, összegyűjti hozzá a netről a leírást, képeket és adatokat, kitölti az nCore feltöltő űrlapját – te csak ellenőrzöl és rányomsz az Upload gombra.**

<br>

<a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/MultiUploader/MultiUploader.github.io?style=for-the-badge&logo=github&logoColor=white&label=Let%C3%B6lt%C3%A9s" alt="Letöltés"></a>
<a href="../../releases"><img src="https://img.shields.io/github/downloads/MultiUploader/MultiUploader.github.io/total?style=for-the-badge&logo=github&logoColor=white&label=Let%C3%B6lt%C3%A9sek&color=2ea44f" alt="Letöltések"></a>
<img src="https://img.shields.io/badge/Windows-10_%2F_11-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11">
<a href="docs/linux.md"><img src="https://img.shields.io/badge/Linux-x64_%2F_arm64-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux x64/arm64"></a>
<img src="https://img.shields.io/badge/.NET-10-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET 10">
<a href="LICENSE"><img src="https://img.shields.io/badge/Licenc-MIT_%2B_felt%C3%A9telek-blue?style=for-the-badge" alt="Licenc"></a>

<br>

🎬 Film &nbsp;•&nbsp; 📺 Sorozat &nbsp;•&nbsp; 🎮 Játék &nbsp;•&nbsp; 🕹️ Konzol &nbsp;•&nbsp; 💿 Program &nbsp;•&nbsp; 📱 Mobil &nbsp;•&nbsp; 🎵 Zene &nbsp;•&nbsp; 🎤 Klip &nbsp;•&nbsp; 📖 Könyv &nbsp;•&nbsp; 🔞 XXX

<br>

<a href="#-mi-ez">Mi ez?</a> &nbsp;•&nbsp;
<a href="#-mire-van-szükséged">Mire van szükséged?</a> &nbsp;•&nbsp;
<a href="#-beállítás-6-lépésben">Beállítás</a> &nbsp;•&nbsp;
<a href="#-az-első-feltöltés">Első feltöltés</a> &nbsp;•&nbsp;
<a href="#-linux">Linux</a> &nbsp;•&nbsp;
<a href="#-kategóriák">Kategóriák</a> &nbsp;•&nbsp;
<a href="#-haladó-beállítások">Haladó</a> &nbsp;•&nbsp;
<a href="#-hibaelhárítás">Hibaelhárítás</a> &nbsp;•&nbsp;
<a href="#-ismert-hibák">Ismert hibák</a> &nbsp;•&nbsp;
<a href="#-változásnapló">Változásnapló</a>

<sub>📷 Főablak (<a href="docs/images/main_light.png">világos</a> · <a href="docs/images/main_dark.png">sötét</a>) &nbsp;·&nbsp; 📷 Beállítások (<a href="docs/images/settings_light.png">világos</a> · <a href="docs/images/settings_dark.png">sötét</a>) &nbsp;·&nbsp; 🎞️ <a href="docs/images/sample.gif">Működés közben (GIF)</a></sub>

</div>

<br>

## ✨ Mi ez?

Ha feltöltesz nCore-ra, ismered a menetet: megnyitod a feltöltő oldalt, kikeresed az IMDb linket, a leírást, a borítót, mintaképeket készítesz, kitöltöd a technikai adatokat, kiválasztod a kategóriát… **minden egyes release-nél.** A MultiUploader ezt csinálja meg helyetted – odaadsz neki egy mappát a `.torrent` fájlokkal, és:

<table align="center">
  <tr>
    <td align="center" width="33%">
      <h3>🔍</h3>
      <b>Felismeri</b><br>
      <sub>Film, sorozat, játék, program, zene, könyv, XXX – és a pontos nCore kategória (HD/SD, ISO/RIP, MP3/Lossless…)</sub>
    </td>
    <td align="center" width="33%">
      <h3>🌐</h3>
      <b>Összegyűjti</b><br>
      <sub>Leírás, borító, IMDb · TMDB · Steam · GOG · Epic · itch.io · Big Fish · MusicBrainz adatok, előadó és tracklista, ISBN – attól függően, mi a tartalom</sub>
    </td>
    <td align="center" width="33%">
      <h3>🖼️</h3>
      <b>Mintaképeket készít</b><br>
      <sub>A videóból, a könyvből vagy a játék oldaláról, és feltölti őket képtárhelyre</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <h3>📝</h3>
      <b>Kitölti</b><br>
      <sub>Az nCore feltöltő űrlapját: cím, kategória, leírás, infobar kép, technikai infók, IMDb link</sub>
    </td>
    <td align="center">
      <h3>✅</h3>
      <b>Ellenőrzi</b><br>
      <sub>Nincs-e már fent ugyanez a release, nem nuked-e, van-e rá nyitott kérés</sub>
    </td>
    <td align="center">
      <h3>🚀</h3>
      <b>Feltölti</b><br>
      <sub>Egy gombnyomással, akár több tucatot egymás után – és a kész torrentet átadja a kliensednek, indul a seed</sub>
    </td>
  </tr>
</table>

<p align="center"><i>A Windowsos programban minden adat a beolvasás után szerkeszthető, mielőtt bármi felmenne az oldalra. Linuxon parancssoros változat fut, felügyelet nélkül: <a href="#-linux">Linux</a>.</i></p>

<div align="center">

| 🆕 Új vagy? | 🔧 Már használod? | 🆘 Elakadtál? |
|:---:|:---:|:---:|
| Windows: [Beállítás 6 lépésben](#-beállítás-6-lépésben) → [Első feltöltés](#-az-első-feltöltés)<br>🎬 [A beállító varázsló mozgóképen](docs/images/setup_wizard.gif)<br>Linux: [Linuxos leírás](docs/linux.md) | [Kategóriák](#-kategóriák) · [Haladó beállítások](#-haladó-beállítások) · [Testreszabás](#-testreszabás) | [Hibaelhárítás](#-hibaelhárítás) |

</div>

<br>

## 🧩 Mire van szükséged?

| | Mi | Miért | Honnan |
|:---:|---|---|---|
| 🪟 | **Windows 10 vagy 11** | Az asztali, ablakos program ezen fut | – |
| 🐧 | **vagy 64 bites Linux** | A parancssoros változat ezen fut: seedbox, saját szerver, NAS, Docker | [Linuxos követelmények](docs/linux.md#-mire-van-szükséged) |
| ⚙️ | **.NET 10** | A program ezzel fut: Windowson a Desktop Runtime, Linuxon a sima runtime | Ha hiányzik, Windowson a telepítő, Linuxon a program első indításkor letölti és telepíti |
| 👤 | **nCore fiók** | Erre a fiókra fog feltölteni | – |
| 🎬 | **TMDB API kulcs** *(csak filmhez/sorozathoz)* | Innen jönnek a filmadatok, ingyenes, 3 perc regisztráció | [themoviedb.org](https://www.themoviedb.org/settings/api/request) – lásd a [3. lépést](#3-tmdb-kulcs--csak-filmhez-és-sorozathoz) |
| 🧲 | **qBittorrent 4.1 vagy újabb** *(nem kötelező)* | Ha használod, a program feltöltés után automatikusan hozzáadja a torrentet és indul a seed | [qbittorrent.org](https://www.qbittorrent.org/) |

> [!NOTE]
> Minden mást a program **maga intéz**: a mintaképekhez szükséges FFmpeg-et és a MediaInfót első használatkor letölti, Windowson a beépített böngészőhöz szükséges WebView2 futtatókörnyezetet is.

<br>

## 🚀 Beállítás 6 lépésben

> [!TIP]
> Kb. **10 perc**, egyszer kell megcsinálni. A sorrend számít: előbb a belépés, aztán a többi. Ez a rész a Windowsos programról szól; Linuxon a `setup` parancs kérdez végig mindent, lásd [Linux](#-linux).

### 1️⃣ Telepítés

1. Töltsd le a legfrissebb `MultiUploader_Setup_x.x.exe` fájlt a repó [Releases](../../releases/latest) füléről.
2. Indítsd el, Tovább → Tovább → Befejezés. A program a Start menübe kerül. Ha a gépen nincs .NET 10 Desktop Runtime, vagy a meglévőből biztonsági javítások hiányoznak, a telepítő az elején felajánlja, hogy letölti és telepíti (kb. 60 MB, a Microsoft oldaláról); **Nem** esetén a telepítő kilép.
3. Indítsd el a MultiUploadert. Az első indításkor egy beállító varázsló (*first-time setup*) végigvezet a lenti lépéseken: nyelv és téma, nCore-belépés, mappák, torrent kliens, kulcsok, feltöltők, automatizálás. Ha bezárod, a következő indításkor újra jön; mindent a jobb felső sarok **⚙️ fogaskerekével** (Beállítások) is megadhatsz. A lenti lépések a Beállítások ablakról szólnak, a varázslóban ugyanezek a mezők vannak.

<details>
<summary>🎬 <i>Mozgókép: a beállító varázsló</i></summary>
<br>
<p align="center"><kbd><img src="docs/images/setup_wizard.gif" alt="A beállító varázsló az első indításkor"></kbd></p>
</details>

> [!TIP]
> A .NET biztonsági javításait a Windows Update hozza, ha a *Beállítások → Windows Update → Speciális beállítások* alatt a **Frissítések fogadása más Microsoft-termékekhez** be van kapcsolva. Ehhez nem kell új MultiUploader-verzió.

> [!NOTE]
> A program világos és sötét témával is használható; a váltást lásd a [Testreszabás](#-testreszabás) részben.

### 2️⃣ Bejelentkezés nCore-ra

A Beállítások ablak **Connections** oldalán az **Auth settings** kártya kell most.

<details>
<summary>📷 <i>Képernyőkép: Beállítások ablak</i></summary>
<br>
<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/settings_dark.png"><img src="docs/images/settings_light.png" alt="Beállítások ablak – Connections oldal: Auth settings, qBittorrent settings" width="570"></picture></p>
</details>

1. Kattints a **`Log in via browser...`** gombra.
2. Megnyílik egy ablak az nCore bejelentkező oldalával. Jelentkezz be úgy, ahogy szoktál.
3. Az ablak magától bezárul, és a program **kitölti** a *nCore Username*, *nCore Cookie Password*, *nCore Passkey* és *nCore API Token* mezőket. Ezekhez nem kell hozzányúlnod.
4. Kattints az **`Auth Test`** gombra – ha mellette **zöld OK** jelenik meg, kész.

<details>
<summary>🔑 <i>Az API Token megújítása és a kijelentkezés</i></summary>
<br>

Az API Token 60 napig érvényes. A program naponta egyszer megnézi, és a lejárata előtt 30 nappal a cookie-val magától újat kér, a régit pedig visszavonja az nCore-on. Ha ez nem sikerül (például lejárt a cookie), a napló megírja, mikor jár le, és a `Log in via browser...` a megoldás.

A **`Log out`** gomb visszavonja az API Tokent az nCore-on, törli a *nCore Cookie Password*, *nCore Passkey* és *nCore API Token* mezőt (a beállításokból is), és kikapcsolja az AutoUploadot. Ha a tokent a böngésződből másoltad ki, az nCore ott is kiléptethet; ugyanez igaz a megújításra is. A cookie az nCore-on érvényes marad, mert minden eszközön ugyanaz: ha rossz kezekbe kerülhetett, változtasd meg az nCore-jelszavad.
</details>

> [!IMPORTANT]
> Belépésnél **pipáld be a „Ne léptessen ki” opciót**, különben a bejelentkezésed pár óra után lejár, és a program nem tud majd feltölteni.

<details>
<summary>🔧 <i>Kézi kitöltés, ha a böngészős belépés nem működne</i></summary>
<br>

* **Cookie Password:** Chrome-ban, az nCore belépő oldalán kapcsold be a `Csökkentett biztonság` opciót, lépj be, majd F12 → [itt találod](https://i.kek.sh/BwsW6ykghEC.png).
* **API Token:** nyisd meg pl. a [Prémium](https://ncore.pro/shop) oldalt, F12 → [itt találod](https://i.kek.sh/y00g5YkHcPL.png). 60 napig érvényes, a program a lejárata előtt magától megújítja (ilyenkor a böngésződben az nCore egyszer újra belépést kérhet).
* **Passkey:** a profilodban, a „Saját Passkey” sorban.
* **nCore Domain:** alapból `https://ncore.pro`, csak akkor írd át, ha más címen éred el az oldalt.

A mezőkbe **ne írj idézőjelet** – ha mégis, a program kitörli.
</details>

### 3️⃣ TMDB kulcs – csak filmhez és sorozathoz

1. Regisztrálj a [themoviedb.org](https://www.themoviedb.org/signup) oldalon (ingyenes).
2. Nyisd meg az [API igénylő oldalt](https://www.themoviedb.org/settings/api/request), az *Is the intended use of our API for personal use?* kérdésnél válaszd a **This is for my own personal use only** lehetőséget (ne a Developer kulcsot igényeld), majd töltsd ki az űrlap többi részét (bármit írhatsz, pl. alkalmazás neve: *MultiUploader*, URL: *none*).
3. Másold ki az **API Key** *(v3 auth)* értéket.
4. A Beállításokban nyisd meg az **Uploader settings** oldalt, kattints a **Movie/Serie** csempére, és illeszd be a kulcsot a **TMDB API Key** mezőbe.

Kulcs nélkül csatlakozáskor a program megkérdezi, használod-e a film- és sorozatfeltöltést TMDB nélkül. Ha igen, működik, csak a találatok pontatlanabbak (a TMDB-ből nem jön magyar cím és leírás); ha nem, a film/sorozat feltöltés ki van kapcsolva. Auto upload módban nem kérdez, ott kulcs nélkül ki van kapcsolva.

<details>
<summary>📷 <i>Képernyőkép: Movie/Serie settings</i></summary>
<br>
<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/movie_settings_dark.png"><img src="docs/images/movie_settings_light.png" alt="Uploader settings › Movie/Serie – TMDB API Key mező" width="570"></picture></p>
</details>

### 4️⃣ A két mappa

A Beállítások **Folders & logging** oldalán:

| Mező | Mit adj meg | Példa |
|---|---|---|
| 📁 **Torrents folder** | A mappa, ahol a feltöltendő `.torrent` fájlok vannak | `E:\Feltöltendő` |
| 📂 **Torrent data folder** | A mappa, ahol a letöltött release-ek **mappái** vannak (a program ezekben keresi az NFO-t és a videót/könyvet a mintaképekhez) | `E:\Torrentek` |

<details>
<summary>💽 <i>Több meghajtó – több mappa</i></summary>
<br>

Mindkettőből több mappát is megadhatsz, pl. `E:\Torrentek` és `F:\Torrentek`. A mező egy lista: az **`Add`** gombbal tallózva veszel fel újat, a **`Remove`** kiveszi a kijelöltet, dupla kattintással lecserélheted a sort. Ugyanaz a mappa kétszer nem vehető fel (a kis- és nagybetű, illetve a záró `\` nem számít).

* A program minden *Torrents folder* `.torrent` fájljait beolvassa, és release-enként megkeresi, melyik *Torrent data folder*-ben van a release mappája (egyfájlos release-nél a fájlja). Utána minden lépés – mintakép, MediaInfo, NFO, a kliensnek átadás, a törlés – a release saját mappáját használja.
* A *Torrents folder*-ek sorrendje csak azt dönti el, hová kerül a programban készített `.torrent` (**`Read & Create torrent(s)`**): az első elérhető mappába. A data folderek sorrendje nem számít.
* Egymásba ágyazott data folderek (pl. `E:\Torrentek` és `E:\Torrentek\Sorozatok`) megadhatók, de a Beállítások figyelmeztet rájuk.
</details>

<details>
<summary>🔀 <i>Ha ugyanaz a release több helyen is megvan</i></summary>
<br>

Ha ugyanaz a release több helyen is megvan (ugyanaz a `.torrent` több *Torrents folder*-ben, vagy ugyanaz a release több data folderben), a beolvasás végén egy ablak (*Releases found in several places*) kérdez rá. Release-enként felsorolja a helyeket mérettel és módosítási dátummal, a data helyeknél azt is, hogy a tartalom egyezik-e a `.torrent` fájllistájával (*✓ matches the torrent* / *✕ … files differ from the torrent* – név és méret alapján). Jelöld ki a helyet, majd **`Use selected`**; a *Skip this release* csak azt a release-t, a **`Skip all`** (vagy az ablak bezárása) mindet kihagyja.

* A választást a program megjegyzi (`%AppData%\MultiUploader\folder-choices.json`), és csak akkor kérdez újra, ha megváltozik, hol van meg a release. A kihagyást csak a program bezárásáig jegyzi meg.
* Ha rosszul választottál: jobb klikk a több helyen talált release-en a *Torrents* listában → **Choose location again**, és a következő beolvasáskor újra megkérdezi.
* Ha a `Remove torrent file after uploaded?` be van kapcsolva, feltöltés után a nem választott `.torrent` példányok is törlődnek. A release adatát a program a másik helyről nem törli.
</details>

<details>
<summary>🔌 <i>Lecsatolt meghajtó</i></summary>
<br>

Ha egy megadott mappa meghajtója épp nincs meg (pl. kihúzott külső lemez), a program a többi mappával dolgozik tovább.

* A Beállításokban az ilyen mappa mellett figyelmeztetés látszik, de a beállítás menthető.
* A naplóban piros sor jelzi (ha a főablak nincs előtérben, tálcaértesítés is), és amikor a meghajtó visszajön, egy újabb sor.
* Ha egy release-nél korábban erre a meghajtóra esett a választásod, a program nem veszi helyette a másik példányt: a release vár.
* Ugyanígy vár – kézi és auto upload módban is, kérdés nélkül – az a release, amelynek az adata egyik elérhető data folderben sincs meg, miközben egy data folder nem elérhető. Nem kerül a kihagyottak közé, és a `.torrent` fájlja megmarad.
* A beolvasás összesítője megmutatja, hány release vár, és a meghajtó visszadugása után a következő beolvasás feldolgozza őket.
* Ha csak egy data foldered van, és épp annak a meghajtója nincs meg, kézi beolvasásnál a megszokott kérdés jön (*Do you want to remove the single torrent file?*), kiegészítve azzal, hogy a data folder nem elérhető – ilyenkor válaszd a **No**-t.
* Ha viszont a meghajtó megvan, csak a mappa nincs (elgépelted vagy törölted), az hiba: a Beállítások így nem engedi menteni, futás közben pedig piros sor és a szokásos kihagyás jön.
* Indításkor a program csak akkor áll le, ha egy fajtából egyik mappa sincs meg.
</details>

### 5️⃣ Torrent kliens – nem kötelező

Feltöltés után a program letölti az nCore-ról a kész torrentet, és kétféleképpen adhatja át a kliensnek: a qBittorrent **WebUI**-ján keresztül, vagy egy **figyelt mappába** (*Watch folder*) mentve. Ezt az első indítás varázslója kérdezi meg; ha azt bezártad, a Beállítások ablak első megnyitásakor kérdez rá (*Do you want to use qBittorrent WebUI…?*): **Yes** → a `qBittorrent settings` doboz él, **No** → az `Optional settings without qBittorrent`; a másik doboz *Disabled by User!* jelzést kap (összecsukódik, csak a fejléce látszik). Később a letiltott doboz **`Use this`** gombjával válthatsz át rá, majd **`Save settings`** – a program ilyenkor újracsatlakozik.

**🧲 qBittorrent – mindkét módhoz** (*Eszközök → Beállítások… → Letöltések*):

* **Alapértelmezett mentési útvonal** = a MultiUploader **Torrent data folder**-e. A program nem ad meg mentési helyet, a qBittorrent ide teszi a torrentet, és itt kell megtalálnia a release mappáját. Több data foldernél ez nem számít: WebUI-val a program minden torrentnél megadja a release saját data folderét, figyelt mappával pedig a figyelt mappák saját mentési helye dönt (lásd lent).
* **Torrent tartalom elrendezése:** *Eredeti* – a másik két beállítás más mappaszerkezetet vár, mint ami a lemezen van.
* **Ne induljon el automatikusan a letöltés** legyen kikapcsolva, különben a torrent megállítva kerül be, és nem indul a seed.

<details>
<summary>📷 <i>Képernyőkép: qBittorrent – Letöltések</i></summary>
<br>
<p align="center"><img src="docs/images/qbittorrent_downloads.png" alt="qBittorrent Beállítások – Letöltések: Torrent tartalom elrendezése, Ne induljon el automatikusan a letöltés" width="570"></p>
</details>

**🌐 qBittorrent WebUI-val** – `qBittorrent settings` doboz:

**Automatikusan** (ha a qBittorrent ugyanezen a gépen fut): kattints a **`Set up automatically`** gombra. A program megkeresi a qBittorrent beállításfájlját (ha nem találja, rákérdez a `qBittorrent.ini` helyére), és ha a WebUI még nincs bekapcsolva, megkér, hogy lépj ki a qBittorrentből – az ablak bezárása nem elég, a tálcaikonon jobb klikk → **Kilépés**. Ezután biztonsági mentést készít (`qBittorrent.ini.bak`), bekapcsolja a WebUI-t a **Hitelesítés mellőzése a helyi gépen lévő klienseknél** opcióval (jelszót csak akkor állít be, ha még nincs), újraindítja a qBittorrentet, kitölti a **WebUI URL** mezőt, lefuttatja a `qBittorrent Test`-et, és kiírja, sikerült-e. Utána már csak a **Save settings** kell.

**Kézzel:**

1. qBittorrentben: *Eszközök → Beállítások… → Web UI*, pipáld be a **Webes felhasználói felület (Távoli vezérlés)** opciót.
2. Jegyezd meg a **Port**ot, a *Hitelesítés* részben adj meg **Felhasználónevet** és **Jelszót**, majd **OK**. Ha a qBittorrent ugyanezen a gépen fut, elég bepipálni a **Hitelesítés mellőzése a helyi gépen lévő klienseknél** opciót – ilyenkor felhasználónév és jelszó nem kell.
3. A MultiUploaderben írd be a **WebUI URL** (`http://localhost:<port>`, a qBittorrent alapportja 8080; ha a qBittorrent a helyi hálózat egy másik gépén fut, annak IP-címével vagy nevével). Ha a WebUI az interneten van (például bérelt seedboxon), csak `https://` cím fogadható el: `http://`-n a program oda nem küldi el a jelszót. Utána töltsd ki a **Username** és **Password** mezőt (a hitelesítés mellőzésénél ez a kettő üresen maradhat). A **Done category** és **Working category** mezőt hagyd üresen – ezek nem szükségesek, lásd [Haladó beállítások](#-haladó-beállítások).
4. Kattints a **`qBittorrent Test`** gombra – zöld OK = jó. Ha a qBittorrent alapértelmezett mentési útvonala eltér a *Torrent data folder*-től, a program felajánlja, hogy átírja – válaszd a **Yes**-t. (Ezt csak egy data foldernél kérdezi.)

A program hash-ellenőrzés nélkül adja hozzá a torrentet (a fájlok már a helyükön vannak), így **azonnal indul a seed**.

> [!IMPORTANT]
> Több data foldernél a program minden torrentnél a release saját data folderét adja át a qBittorrentnek mentési helyként. Ez csak akkor működik, ha a qBittorrent **ugyanazokon az útvonalakon** látja a fájlokat, mint a MultiUploader – ha másik gépen vagy Dockerben fut, és ott más az útvonal (pl. `E:\Torrentek` helyett `/downloads`), a qBittorrent nem találja meg a fájlokat.

<details>
<summary>📷 <i>Képernyőkép: qBittorrent – Web UI</i></summary>
<br>
<p align="center"><img src="docs/images/qbittorrent_webui.png" alt="qBittorrent Beállítások – Web UI: Webes felhasználói felület, Port, Felhasználónév, Jelszó" width="570"></p>
</details>

**📁 Figyelt mappával** – `Optional settings without qBittorrent` doboz:

1. Adj meg egy üres mappát a **Watch folder** mezőben (pl. `E:\Watch`).
2. qBittorrentben: *Eszközök → Beállítások… → Letöltések*, lent a **Torrentek automatikus hozzáadása innen** résznél **Hozzáadás…**, válaszd ki ugyanezt a mappát, majd **OK**.

A program feltöltés után `<torrent azonosító>.torrent` néven ide menti a kész torrentet, a qBittorrent felveszi, ellenőrzi a meglévő fájlokat, és indul a seed. Más kliens (uTorrent, Deluge…) is így használható: a saját figyelt mappáját add meg.

**Több data foldernél** minden data folderhez saját watch folder tartozik, és a program a feltöltött torrentet a release data folderéhez tartozóba menti. A dobozban data folderenként egy sor van (*Torrent data folder* → *Watch folder*), a watch folder mezőre kattintva tallózhatsz. Minden data folderhez kötelező watch foldert választani, különben a beállítás nem menthető. A qBittorrentben mindegyik watch foldert külön vedd fel a **Torrentek automatikus hozzáadása innen** résznél, és mindegyiknél a hozzá tartozó data folder legyen a mentési hely. Más klienssel ez csak akkor működik, ha az is több figyelt mappát kezel, mindegyiket saját mentési hellyel.

<details>
<summary>📷 <i>Képernyőkép: qBittorrent – figyelt mappa</i></summary>
<br>
<p align="center"><img src="docs/images/qbittorrent_watch_folder.png" alt="qBittorrent Beállítások – Letöltések: Alapértelmezett mentési útvonal, Torrentek automatikus hozzáadása innen" width="570"></p>
</details>

**🚫 Ha egyiket sem akarod:** hagyd üresen, a program akkor is feltölt, csak a seedet kézzel kell indítanod.

### 6️⃣ Mentés

Kattints a **`Save settings`** gombra. Kész – a program használatra kész! 🎉

<br>

## 🎬 Az első feltöltés

```mermaid
flowchart LR
    A[📁 .torrent fájlok<br/>a Torrents folderben] --> B[🔍 <b>Read</b>]
    B --> C[🏷️ Kategória + nuke<br/>NFO-link · név és fájlok<br/>predb · xREL · srrDB]
    C --> D[🌐 Adatgyűjtés<br/>fent van-e már · IMDb · TMDB<br/>Steam · GOG · Epic · itch.io · Big Fish…]
    D --> E[👀 Ellenőrzöd,<br/>javítod ha kell]
    E --> F[💾 <b>Save</b>]
    F --> G[🚀 <b>Upload</b>]
    G --> H[🧲 Torrent a kliensbe<br/>→ seed indul]
```

A számok a főablak képén lévő jelölőkre utalnak – nyisd le:

<details>
<summary>📷 <i>Képernyőkép: főablak a lépések számaival</i></summary>
<br>
<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/main_dark.png"><img src="docs/images/main_light.png" alt="MultiUploader főablak – 1 Beállítások, 2 Read, 3 lista, 4 képek és leírás, 5 Save, 6 Upload, 7 napló" width="900"></picture></p>
</details>

1. ⚙️ **Beállítások** (fogaskerék) – ezt már megcsináltad fent.
2. 🔍 **`Read`** – a program beolvassa a *Torrents folder*ek összes `.torrent` fájlját, kikeresi hozzájuk az adatokat a netről, és megnézi, nincs-e már fent az oldalon. Ha egy release-hez nincs NFO, megkérdezi, letöltse-e a pre-adatbázisból vagy az [srrDB](https://www.srrdb.com/)-ről; ha nem biztos a kategóriában, egy kis ablakban rákérdez. Ha egy release több helyen is megvan, egy ablakban megkérdezi, melyiket használja (lásd [A két mappa](#4-a-két-mappa)).
3. 📋 **A beolvasott release-ek listája** – kattints egyre, és a jobb oldalon megjelenik minden, amit a program összegyűjtött róla. A **Tab** / **Shift+Tab** a következő / előző release-re lép, a lista végéről körbe az elejére; csak az éppen használt listán belül mozog (a *Torrents* és a *Ready* lista között nem ugrik át). Ha egy release-t ki akarsz venni, jobb klikk → **Remove from the list** – a program előtte megerősítést kér, a **No** mindent úgy hagy. Ugyanebben a jobb klikkes menüben adhatod meg vagy cserélheted az IMDb-azonosítót (*Add / Change IMDb ID*), a játék azonosítóját (*Add / Change GameID*), zenénél és könyvnél a műfajt (*Add / Change genre*), állíthatod vissza az előző azonosítót (*Reset to previous ID*), és szerkesztheted az infobar címeit (*Edit infobar titles*). A több helyen talált release-nél itt vonhatod vissza a helyválasztást is (*Choose location again*).
4. 👀 **Nézd át, javítsd ha kell** – a három mintakép és az infobar kép (jobb klikk → saját kép), a leírás (szabadon szerkeszthető), a kategória legördülő.
5. 💾 **`Save selected`** (vagy `Save All`, ha mind jó) – a release átkerül a feltöltendők közé: a lista alján a **Ready** fülre. A release-ek a beolvasás sorrendjében kerülnek át, és a program ebben a sorrendben is tölti fel őket. Az **`Undo selected`** a kijelölt mentett release-t visszateszi a beolvasottak közé.
6. 🚀 **`Upload torrent(s)`** – a program egyesével feltölti őket (köztük legalább 5 mp szünettel), majd a kész torrentet átadja a kliensnek vagy a figyelt mappába teszi.
7. 📜 **Napló** – itt látod, mi történik, és ha valami nem sikerül, itt írja ki, miért.

> [!TIP]
> A **`Read & Create torrent(s)`** gombbal a `.torrent` fájlt is elkészítheted a programban: kijelölöd a mappákat/fájlokat, választasz szeletméretet (vagy hagyod automatikusan), és a program elkészíti, majd rögtön be is olvassa.

> [!WARNING]
> A duplikáció-ellenőrzés azt nézi, hogy *pontosan ugyanez a release-név* fent van-e már. Ha ugyanaz a film más release-csoporttól már fent van, azt neked kell észrevenned.

<details>
<summary>🎞️ <b>Nézd meg működés közben</b> – <i>egy teljes beolvasás és feltöltés animált GIF-en (14 MB)</i></summary>
<br>
<p align="center"><kbd><img src="docs/images/sample.gif" alt="MultiUploader működés közben"></kbd></p>
</details>

<br>

## 🐧 Linux

Linuxon a MultiUploader ablak nélküli, parancssoros program seedboxra, saját szerverre vagy NAS-ra, Dockerrel is. Főleg AutoUpload módban fut, és ugyanazokat a döntéseket hozza, mint a Windowsos program AutoUpload módban: ugyanaz a kategória, feltöltési név, leírás és infohash. Ami közben elakad, azt a terminálos kézi mód (`interactive`) kérdezi meg.

```sh
tar xf MultiUploader_Linux_x64_x.x.tar.gz
./multiuploader/multiuploader setup
```

A csomag a [Releases](../../releases/latest) fülön van (x64, és kísérleti jelleggel arm64). Root nem kell, a `setup` sorban kérdez végig mindent: titkok védelme, mappák, qBittorrent, nCore-belépés, folyamatos futás (systemd vagy cron). Ha valami nem működik, a `multiuploader doctor` megmondja, mi a baj.

| | |
|---|---|
| 🐳 **Docker** | Kész image x64-re és arm64-re, NAS-ra (Synology, Unraid, QNAP) ez a legegyszerűbb. |
| 🔄 **Átállás Windowsról** | A `config import-windows` átveszi a beállításokat; a titkokat újra meg kell adni. |
| ⬆️ **Frissítés** | A `self-update` csak a kiadó aláírásával ellenőrzött csomagot telepít, és megvárja a futó feltöltést. |
| ✋ **Kézi mód** | Ugyanazokat a kérdéseket teszi fel, mint a Windowsos program, de a leírás, az extra mezők és a képek nem szerkeszthetők, a kategória utólag nem írható át. |

A [Kategóriák](#-kategóriák) szabályai Linuxon is ugyanazok. A Windowsos ablakok és gombok helyett ott a `setup` és a `config set` parancs használható, a beállítások neveit a `config get` listázza.

A README-ben szereplő `%AppData%\MultiUploader` Linuxon a `~/.config/MultiUploader` mappa, a napló és az `ERROR.log` viszont a `~/.local/state/MultiUploader` mappában van.

**Teljes leírás: [docs/linux.md](docs/linux.md)** (követelmények, telepítés, parancsok, Docker, eltávolítás, eltérések a Windowsos programtól).

<br>

## 📚 Kategóriák

A kategóriát a program ebben a sorrendben állapítja meg – az első forrás dönt, amelyik biztosat mond:

1. **Játék-link az NFO-ban** (Steam, GOG, Epic, itch.io, Big Fish) → játék.
2. **A release neve és a torrent fájllistája** – amit pre-adatbázis nélkül is el lehet dönteni (például évad/epizód a névben videófájlokkal → film/sorozat, csak hangfájlok → zene, konzol jelölés → konzol játék). A név alapján talált kategóriát a program csak akkor fogadja el, ha a fájllista alátámasztja, és semmi nem mond neki ellent; ellentmondás vagy bizonytalanság esetén a pre-adatbázisok döntenek. A szabályok teljes listája, kikapcsolásuk és szerkesztésük: lásd lent, *Kategória-felismerők*.
3. **Pre-adatbázisok:** [predb.club](https://predb.club) *(csak saját API-kulccsal, lásd lent)* → [predb.net](https://predb.net) → a saját PreDB-források *(a sorrend állítható, lásd lent)* → [xREL](https://www.xrel.to) → [srrDB](https://www.srrdb.com/) (ha ott van IMDb-azonosítója → film/sorozat). A pre oldal szekcióját a torrent tartalmához méri: ha zenének mondja, de nincs benne hangfájl, nem fogadja el.
4. Ha egyik sem tud semmit, egy kis ablakban **rákérdez** (auto upload módban kihagyja a release-t).

Ha a Beállítások → *Other settings* → **Category selection** értéke *Manual*, a program minden release-nél megmutatja ezt az ablakot, és kiemeli benne az automatikusan talált kategóriát – elég jóváhagyni, vagy másikat választani. Auto upload módban ilyenkor is az automatikus kategória marad.

Ha rosszul sorolná be, beolvasás után szabadon átváltható. Ha a release-t a pre-adatbázisban találja meg, **nuke-ra is ellenőrzi**: a nuked release-t felajánlja törlésre; a visszavont nuke („unnuke”) nem számít nuke-nak. **Minden kategóriában** feltölthetsz saját infobar képet vagy mintaképet (jobb klikk a képen); az infobar képet a program méretre igazítja.

**nCore-szabályok:** beolvasáskor a program azt is megnézi, nem tiltja-e a release-t az nCore feltöltési szabályzata – XviD/DivX videó, x265 1080p alatt vagy 1080p-ben HDR/Dolby Vision nélkül (a Blu-ray anime kivétel), 2160p nem x265-tel, `.ts`/`.m2ts` fájl Blu-ray lemezszerkezeten kívül, NFO nélküli 480p (az anime kivétel), RAR-okra bontott release (csak PC játék és program RIP-nél megengedett), Early Access / Alpha / Beta (a GOG kivétel) és demó játék, XXX SD, 128 kbps alatti MP3. Ilyenkor megmutatja az okokat, és választhatsz: **`Upload anyway`** vagy **`Delete .torrent file`**; auto upload módban kihagyja a release-t. A `.txt` könyvet és a jelszóval védett PDF-et kérdés nélkül kihagyja, a naplóban jelzi.

<details>
<summary>🔑 <strong>predb.club API-kulcs</strong> – nem kötelező</summary>
<br>

2026 novembere óta a predb.club API-ja csak saját kulccsal válaszol. Kulcs nélkül a program nem kérdezi a predb.club-ot, a pre-kategóriát, a nuke-ot és a műfajt a predb.net adja. Kulcsot a [predb.club/signup](https://predb.club/signup) regisztráció után (a felhasználás céljához elég annyit írni: *personal release monitoring*) a [predb.club/account](https://predb.club/account) oldalon lehet kérni. A Beállításokban a **PreDB API settings** oldalon a predb.club sorában az **Add API key** (megadott kulcsnál **Change API key**) gomb nyit egy kis ablakot a kulcsnak (a **Get API key** gomb a fiókoldalt nyitja meg). A kulcs **egy IP-címhez kötött**: csak arról a nyilvános IPv4-címről működik, amelyhez a predb.club-on kötötted. A mellette lévő **What is my IP** gomb megmutatja és a vágólapra teszi a gép mostani nyilvános IP-jét (az [ipify](https://www.ipify.org) szolgáltatástól kérdezi le) – ezt kell a kulcshoz beállítani.

A beírt kulcsot a program a predb.club-nál ellenőrzi, és a mezőnél jelzi, elfogadta-e: elfogadott kulcsnál zöld visszaigazolás, elutasításnál sárga figyelmeztetés jelenik meg. A predb.club nem árulja el, miért utasít el egy kulcsot: ilyenkor vagy rossz, illetve törölt a kulcs, vagy másik IP-hez van kötve – az üzenet ezért mindkettőt említi, a mostani IP-vel együtt. Ha a predb.club feltöltés közben utasítja el a kulcsot, a program abban a munkamenetben a többi PreDB-forrással megy tovább, és a napló narancs sora megírja a mostani IP-t; ablakot nem nyit, és a kulcsot nem törli. A sikeres ellenőrzés (a Beállítások mezője vagy Linuxon a `doctor`) után ugyanaz a kulcs újra használatba kerül. Változó (dinamikus vagy NAT/CGNAT mögötti) IP mellett a kulcsot minden IP-váltás után át kell állítani a predb.club-on, ezért leginkább fix IP-s gépen (seedbox, szerver) érdemes megadni.
</details>

<details>
<summary>🗄️ <strong>PreDB-források</strong> – sorrend, használat, saját forrás (<i>PreDB API settings</i>)</summary>
<br>

A Beállítások *Other settings* fölötti oldalán vannak a PreDB-források. A sorszám mutatja, milyen sorrendben kérdezi őket a program (1., 2., …), amíg valamelyik kategóriát nem ad. Alapból fent a két beépített (predb.club, predb.net), alattuk a saját források; a sorrend a nyilakkal átrendezhető, a **Reset order** gomb a két beépítettet az alap sorrendben visszateszi felülre, a saját források alattuk maradnak. A kulcsot igénylő forrás (például a predb.club) kulcs nélkül **Off**, és a kulcs megadásakor magától bekapcsol. Forrásonként legördülő mezőkből tudod kiválasztani, mire használja: **Category and nuke** (kategória és nuke), **Category only** (csak kategória – annál a forrásnál kimarad a nuke-ellenőrzés, erre figyelmeztetés is utal) vagy **Off** (kikapcsolva). Ha egy forrás nem ad nuke-adatot, nincs *Category and nuke* választás, és a sor alatti jelzés mutatja, hogy onnan csak kategória jön. Nuke miatt a program soha nem küld külön kérést: a nuke csak a kategória miatt úgyis lekért találatból jön. Ha egy bekapcsolt forrás tartósan nem válaszol, a beolvasás végén sárga naplósor javasolja a kikapcsolását. A főablak alsó állapotsorában a **PreDB** jelző mutatja a források állapotát: *Working* (zöld, minden bekapcsolt forrás működik), *Partly down* (sárga, valamelyik nem működik, például tartósan hibás, vagy elutasította a kulcsot), *Down* / *Off* (piros, egyik sem működik, illetve mind ki van kapcsolva), az első lekérés előtt pedig *Not checked yet*; ráállva kiírja, mi a gond.

Saját forrást az **Add source** gombbal veheted fel. A szerkesztő lépésenként enged: előbb egy HTTPS keresési URL-t kell beilleszteni, amelyben egy teljes release-név szerepel (például `https://api.pelda.org/search?q=Valami.Release.2024-CSOPORT`): a **Detect fields** gomb a release-nevet `{query}`-re cseréli, lekéri a választ, és felajánlja a mezőket (találatlista, release-név, section, pre-idő, nuke, nuke oka, műfaj, NFO-link, release-oldal) mintaértékekkel; ezeket a lekérés után legördülő mezőkből tudod módosítani (előtte a mezők nem szerkeszthetők, és ha a keresési URL változik, újra le kell kérni). Ha az oldal API-kulcsot kér, az HTTP-fejlécben vagy az URL-ben `{apikey}` helyén küldhető. A nuke-mezőt a program csak egy megadott nuke-olt release-ből ismeri fel; ha nem biztos benne, üresen hagyja. A release-oldal linkje a weboldal címére mutat (a keresési URL elején álló `api.` aldomain nélkül), az előnézet a teljes linket is mutatja – ha mégsem jó, a *Release page* mezőben átírható. Az **Import source** gomb egy `api.json` fájlból vesz fel egy vagy több forrást (API-kulcsot nem importál, azt az **Edit** gombbal kell megadni); a hiányos, nem HTTPS és a már szereplő keresési című forrásokat kihagyja, és kiírja, mennyit vett fel. Sablon és leírás: [docs/predb-sources](docs/predb-sources/README.md).
</details>

<details>
<summary>🧪 <strong>Kategória-felismerők</strong> – a 2. lépés szabályainak szerkesztése (<i>Category detection</i>)</summary>
<br>

**A beépített szabályok:** `MDVDR` / `MVID` / `MBLURAY` jelölés → zene; évad/epizód vagy dátum a névben videófájlokkal, illetve évszám + felbontás → film/sorozat (a zenei `-Év-ReleaseCsoport` végződés kivétel); forrásjelölés (`BDRip`, `x264`…) vagy `COMPLETE`/`PAL`/`NTSC` + `DVD5`/`DVD9` csak videóval vagy lemezképpel → film/sorozat (a minta, a proof és a felirat nem számít más tartalomnak); `XXX` + `IMAGESET`, `XXX` jelölés videófájlokkal, illetve `[Hentai]` előtag → XXX; csak hangfájlok → zene; `BOOKWARE` → program (csak könyvfájlokkal könyv); `EBOOK` a névben vagy könyvfájlok → könyv; mobil telepítő → mobil; konzol jelölés (`NSW`, `PS4`, `XBOX`…) → konzol játék, a játék videói mellett is, ha konzolos fájlok (`PARAM.SFO`, `EBOOT.BIN`, `sce_sys`, `.nsp`…) vannak benne; a crack fájljai (`steam_emu.ini`, `steam_api*.rne`/`.cdx`, `tenoke.ini`), `GOG` a névben vagy a *Game Uploader settings*-ben boltra rendelt release-csoport → PC játék.

A név alapján talált kategóriát a program csak akkor fogadja el, ha a fájllista alátámasztja, és semmi nem mond neki ellent (például egy „film” crack fájllal, telepítővel vagy csak hangfájlokkal). A tömörített fájl (`rar`, `zip`, `7z`) önmagában nem alátámasztás. Ha a név és a fájlok alapján több kategória is szóba jön, nem a szabályok sorrendje dönt: ez is ellentmondás. Az `XXX` jelölésű release-ből soha nem lesz automatikusan film. Ellentmondás vagy bizonytalanság esetén a pre-adatbázisok döntenek.

Ezek a szabályok a Beállítások *Category detection* oldalán felismerőkként látszanak. A sorszám mellett a név, a kategória és a jelek: ✎ módosított beépített, ⬆ a beépítettnek újabb változata jött, ★ saját felismerő. Mindegyik egyenként kikapcsolható. A sorrend nem számít: minden bekapcsolt felismerő lefut, és ha más-más kategóriát mondanak, a pre-adatbázisok döntenek.

- A ⚙ gomb a **szerkesztőt** nyitja: név, a release-név feltétele, *Not in the release name* (ha ezek közül bármi szerepel a névben, a felismerő nem számít), beépített névellenőrzések és fájlfeltételek. A saját fájllal rendelkező tagok (például a retro platformok) listában látszanak: az **Add tag** és a sor ⚙ gombja külön ablakot nyit (*Tag*, *Description*, *Files*), a kuka törli a sort; az **Add tag** mellett a tagok száma látszik (*Tags: 7*). A **Try it** csak ezt az egy felismerőt próbálja ki egy beírt névre és fájllistára. A változtatást a szerkesztő **Save** gombja menti (a gomb csak hiánytalan felismerőnél aktív), és rögtön a beállításfájlba is írja, a **Save settings** ehhez nem kell. Csak a szerkesztett felismerőt írja be: a listán végzett, még nem mentett változtatások (kapcsoló, törlés, Reset, Import) továbbra is a **Save settings**-re várnak, így ablakbezárással mentés nélkül visszavonhatók. Ha mentés nélkül lépsz ki a szerkesztőből, a program rákérdez, eldobja-e a változtatásokat. Az új, még nem mentett felismerőnél a **Cancel** bezárja a szerkesztőt, a mentett sajátnál a **Delete** törli.
- A beépített felismerő **kategóriája nem változtatható**, mert a kategória fájlvédelme hozzá tartozik. Más kategóriához a **Copy as new** készít belőle saját másolatot. Néhány beépített név-minta (például az epizódjel vagy a dátum) csak kikapcsolható, a többi része ott is szerkeszthető.
- A **New detector** saját felismerőt hoz létre. Kötelező a név, a kategória és legalább egy feltétel; ami hiányzik, a kártya alján látszik. Ha egy címke egy másik kategóriájú, bekapcsolt felismerőben is szerepel, a szerkesztő figyelmeztet.
- A program csak a **gyáritól való eltérést** menti, így frissítéskor a beépítettek javításai megérkeznek. Ha egy általad módosított beépítettnek újabb változata jön, a szerkesztő megmutatja, miben tér el a tiéd, és választhatsz: **Use the new version** vagy **Keep mine**.
- A **Reset** rákérdez, és minden beépítettet visszaállít. A saját felismerők csak akkor törlődnek, ha bepipálod az *Also delete my own detectors* jelölőnégyzetet.
- Az **Export** és az **Import** JSON-fájllal viszi át a saját felismerőket másik gépre vagy Linuxra. Sablon és leírás: [docs/category-detectors](docs/category-detectors/README.md).
- A **Test a release** kártya egy beírt névre (fájllistával vagy anélkül), egy `.torrent` fájlra vagy egy mappára lefuttatja a teljes kategórialáncot, és lépésenként kiírja, mi döntött. Az NFO-linket csak mappánál nézi. Linuxon ugyanez a `detectors` paranccsal megy (lásd [docs/linux.md](docs/linux.md)).
</details>

**NFO nélküli (nem scene) release** csak filmnél, sorozatnál, klipnél és zenénél tölthető fel, ott is csak bekapcsolva (lásd az adott kategóriánál). Játéknál, programnál, mobilnál, könyvnél és XXX-nél NFO kell: ha nincs a torrentben, a program név alapján megkeresi a pre-adatbázisokban; ha ott sincs, a naplóban jelzi és kihagyja a release-t.

**Kategóriánként:**

<details>
<summary>🎬 <strong>Film és Sorozat</strong></summary>
<br>

* **Kategória automatikusan:** film vagy sorozat (csak évszám → film; évad/epizód/dátum → sorozat), SD vagy HD. A sportesemény csak évszámmal is sorozat: ha a TVmaze *Sports* műsornak ismeri, vagy az IMDb-n sportközvetítés (lásd lent, *Nem scene release*). A dátumos sportközvetítés (pl. `NBA.2026.10.23...`) is így ismeri fel, ezért sport-infobart kap. Az IMDb-je ilyenkor a release-hez kötött (srrDB / xREL) azonosító, ha van; különben az esemény saját adatlapja (csak a release évéből, pl. a 2023-as US Open-hez nem az 1982-es) vagy a verseny sorozata, amely az esemény idején futott – azonos című sorozatok közül a legkorábban indult (pl. a Formula 1 bajnoksága, nem egy csatorna F1-műsora). A predb SPORTS szekciójába sorolt release is sorozat, kivéve, ha filmre utaló bizonyíték van: az xREL filmnek mondja, vagy az IMDb-n azonos címmel és a release évével film van (pl. a *World Cup Heist* dokumentumfilm). Ha az adatbázis-keresés ki van kapcsolva, a szekció csak évszám nélküli névnél dönt.
* **IMDb keresés sorrendje:** NFO-ban lévő link vagy rögzített azonosító (lásd lent) → [srrDB](https://www.srrdb.com/) → [xREL](https://www.xrel.to) → [JustWatch](https://www.justwatch.com/) → cím alapján az IMDb-n. A JustWatch és a cím alapú keresés a beállított *Minimum similarity percent in search* egyezéssel dolgozik (alapértelmezés 90%); ha az NFO-ban TVmaze- vagy TheTVDB-link van, a JustWatch kimarad.
* A *Movie/Serie settings*-ben kikapcsolható az automatikus keresés (*Disable automatic IMDb/TVmaze/TMDB search?*), és kérheted, hogy beolvasáskor minden scene release-nél rákérdezzen a film/sorozat kategóriára (*Always ask for Movie/Series category before upload?*; auto upload módban nem kérdez).
* Az NFO-ban lévő IMDb-link és a kézzel megadott vagy statikus IMDb-azonosító mindenhol az alap. A többi forrásból (TVmaze/TMDB/TheTVDB link, srrDB, xREL) kapott azonosítót az IMDb-ről azonosító alapján kéri le, és a címét (AKA-listával együtt) a release nevéhez méri: ha egyik cím sem egyezik **és** a cím alapú keresés másik azonosítót talál, azt veszi; ha a keresés nem talál mást, a linkelt azonosító marad.
* **Az adatok forrása, a legmegbízhatóbbtól:** az infobar adatait az IMDb adja azonosító alapján (egy lekérdezés), a többi forrás csak azt tölti ki, amit az IMDb nem ad. Kivétel az angol cím: nem angol nyelvű produkciónál az IMDb főcíme gyakran az eredeti cím vagy egy másik változat (*Kirik Hayatlar* – *Broken Lives*, *A Night's Tale* – *The Nightfall*), ezért ott a TVmaze GB/US AKA-ja és a TMDB angol fordítása előrébb áll; az IMDb címe akkor kerül be, ha ezek nem adtak angol címet, vagy ha ugyanazt adja bővebben (*Tougen Anki* – *Tougen Anki: Dark Demon of Paradise*). A TMDB magyar neve csak akkor számít magyar címnek, ha nem az eredeti cím (magyar produkciónál az).

  | Mező | 1. | 2. | 3. | 4. |
  |---|---|---|---|---|
  | Angol cím | TVmaze GB/US AKA | TMDB (angol fordítás) | IMDb | nCore IMDb-segéd |
  | Magyar cím | IMDb magyar AKA | TVmaze magyar AKA | nCore IMDb-segéd | TMDB (magyar) |
  | Eredeti cím | IMDb (latin betűs, pl. *Gisaengchung*) | nCore IMDb-segéd | JustWatch | TMDB |
  | Év, értékelés, ország | IMDb | nCore IMDb-segéd | TVmaze | – |
  | Rendező, szereplők | IMDb (rendező híján az alkotók, pl. sorozatnál) | nCore IMDb-segéd | – | – |
  | Hossz | IMDb | TVmaze | nCore IMDb-segéd | – |
  | Műfajok | IMDb (az nCore magyar neveivel) | nCore IMDb-segéd | TMDB (magyar) | – |
  | Infobar kép | IMDb | TVmaze | TMDB | nCore IMDb-segéd |
  | Leírás (plot) | port.hu | mafab.hu | TMDB (magyar) | JustWatch → TMDB (angol) → TVmaze → IMDb (angol) |

  Ha az IMDb-n nincs értékelés, az értékelés `0` lesz (ahogy az nCore-on is), a TVmaze pontszáma nem kerül a helyére. Az nCore IMDb-segédje (`imdb_movie` ajax) csak akkor fut, ha az IMDb nem válaszol, vagy ha egy műfajnak nincs magyar neve – ilyenkor csak a műfajokat kéri onnan. A műfajok nCore-os magyar neveit a program tanulja is: 30 naponta egyszer (és minden ilyen segéd-lekérésnél) összeveti az IMDb műfajait az nCore szavaival, az eltérést eltárolja (`%AppData%\MultiUploader\imdb-genres.json`) és a naplóban jelzi – a beépített szótárt nem kell kézzel frissíteni.
* Az NFO-ban talált egyéb linkeket (TVmaze, TheTVDB, Rotten Tomatoes, mafab, port.hu, MyAnimeList, Netflix) is beteszi a feltöltésbe.
* Ha az IMDb magyar címe egyezik a release nevével, az infobarba az angol cím kerül eredeti/magyar címként. Az eredeti (nem angol) címmel ellátott release-nél magyar cím nélkül az eredeti/magyar címhez is az angol cím kerül, ahogy az nCore szabályzatának példája mutatja (*Burlacii: Foc în paradis*: – / Bachelors: Fire in Paradise / Bachelors: Fire in Paradise). Ehhez a TMDB-nek ismernie kell a mű nem angol eredeti nyelvét; enélkül az eredeti cím marad a mezőben.
* **3 mintakép** a film elejéről (alapból a hossz 5, 7 és 9%-ánál; évadpack esetén az első epizódból). A *Thumbnail picture's settings*-ben állítható a helyük, a fekete/fehér kockák kiszűrése, hogy kerüljön-e **6 véletlen kép** a leírásba, és hogy egyszerre hány ffmpeg mintakép készülhessen (*Parallel ffmpeg snapshots*, alapértelmezés 3, 1 és 8 között) – ez utóbbi a film és a lemez terhelését osztja be, nem a képek számát. A HDR10, HLG és Dolby Vision filmek mintaképét a program a videókártyán SDR-re képezi le, így az eredetihez hű színeket ad (Linuxon videókártya nélkül lásd [docs/linux.md](docs/linux.md)). Ha a leképezés vagy a videó elemzése nem sikerül, a mintakép nyers marad, és a színe hibás lehet – ezt a napló jelzi. Ha egyetlen képkocka sem dekódolható, a release mintakép nélkül kerül feltöltésre.
* A mintaképek formátuma a *Thumbnail format* beállításban választható (a **Format and size limits** kártyán): az **Automatic (recommended)** (alapértelmezés) veszteségmentes PNG-t küld, és csak akkor vált a legjobb még beférő minőségű JPEG-re, ha a feltöltés nagyobb lenne az *nCore upload limit*-nél (alapértelmezés 50 MB, például 8K-s VR-videónál). Az **Always PNG** a korlát fölött is PNG-t küld, az **Always JPEG** minden feltöltést kisebbé tesz. Ha a feltöltés így is a korlát fölött marad, a napló figyelmeztet, mert az nCore valószínűleg elutasítja.
* A leírásba kerülő képek alapból névtelenül a kek.sh-ra töltődnek, a *kek.sh picture limit* méretkorláttal (alapértelmezés 5 MB). A *Thumbnail picture's settings* **API keys (optional)** kártyáján két nem kötelező kulcs adható meg: a saját kek.sh-fiókod **kek.sh API Key**-e (a képek a fiókodba kerülnek, a korlátot a program a csomagodból olvassa ki), és egy ingyenes **imgbb API Key** – ezzel az a kép, amelyet a kek.sh nem fogad vagy nem fér a korlátjába, az imgbb-re kerül (*imgbb picture limit*, alapértelmezés 32 MB). A képeket a program PNG-ként küldi; ha egyik szolgáltatás sem veszi át, JPEG-ként próbálja a legjobb még beférő minőségben. Ami így sem fér el, vagy nem sikerült feltölteni, kimarad, és a napló szól róla.
* Ha egy megadott opcionális API-kulcsot (Google Books, imgbb) a szolgáltatás elutasít, a program abban a munkamenetben nélküle megy tovább, és egyszer szól: kézi módban megkérdezi, törölje-e a kulcsot a beállításokból; AutoUpload alatt egy OK-gombos ablak jelzi, ami nem állítja meg a feltöltést.
* **Technikai infó** opcionálisan a leírásba: hangsávok, feliratok nyelve – magyarra fordítva vagy bekérve. A beépített listában nem szereplő nyelvnevet a **Movie/Serie** beállítások **Translate language names online?** opciójával online fordítók fordítják le, ebben a sorrendben próbálva: Google, Microsoft, Yandex, Bing. A TMDB és a Google Books műfajait a program ettől az opciótól függetlenül ugyanígy fordítja.
* **Nem scene release** (saját rip, NFO nélkül): bekapcsolható (*Movie/Serie settings* → *Turn on uploads without NFO?*), csak kézi beolvasással – auto upload módban nem –, és csak akkor, ha a torrentben kizárólag `.mkv`, `.avi`, `.mp4` vagy `.wmv` videó és felirat van; lemezkép (pl. DVD ISO) vagy DVD-mappa nem lehet benne. Ha nincs NFO, a program megkérdezi, hogy keressen-e hozzá, vagy a saját MediaInfójával töltse fel; ez utóbbinál maga generálja a MediaInfót, bekéri a címet és a torrent nevét, filmnél **sample fájlt** is készít – a scene szokását követve külön `sample` mappába (a *Sample create options* szerint, a megadott méret fölötti fájloknál). HD filmnél 2 GB fölött az nCore szabálya kötelezővé teszi: ha a sample nem sikerül, a program megkérdezi, próbálja-e újra, töltse-e fel nélküle, vagy törölje a `.torrent` fájlt. Megadhatsz IMDb- vagy TVmaze-linket: ilyenkor pontos találattal egészíti ki az adatokat, és ha sportesemény, magától sorozat kategóriába kerül, generált epizódszám nélkül, sport-infobarral. Sporteseménynek a TVmaze *Sports* műsorait veszi, és ha a TVmaze nem ismeri (pl. UFC), akkor az olyan IMDb-tételt, amely tévéműsor/-epizód/-különkiadás/-film, a műfajai között ott a *Sport*, és mellette legfeljebb *Action* szerepel (a pankrációs gálák ilyenek) – a sportfilmek, -vígjátékok és -dokumentumfilmek más műfajt is hordoznak, azok filmek maradnak. Ha IMDb-link nélkül az infobar adatait (címek, év, ország, rendező, szereplők) magad írod be, azok maradnak: az adatbázisok csak az üresen hagyott mezőket töltik ki, és ha mást találnak, a naplóban narancs sor jelzi. Ha a magyar cím megegyezik az angollal, az nCore szabálya szerint csak az *Angol cím* marad kitöltve. Link nélkül a beírt cím alapján keres az IMDb-n, a TVmaze-en és a TMDB-n (a release-névre épülő srrDB / xREL / JustWatch itt értelemszerűen kimarad).

<details>
<summary><i>Rossz IMDb-t talál egy sorozathoz?</i></summary>
<br>

Rögzítsd a *Movie/Serie settings → Add static imdb with Movie's/Serie's name* mezőben, pl.:

> "The Voice AU" - "tt2334429"<br>
> "The Block AU" - "tt0418372"<br>
> "Insight AU" - "tt1604928"<br>
> "World War Two Battles Won And Lost" - "tt9394316"<br>
> "Gruen" - "tt5957238"

Ha egy release-nél jobb klikkel (*Change IMDb ID*) kézzel adod meg az IMDb-azonosítót, a program felajánlja, hogy a címet és az azonosítót ebbe a listába is elmentse – legközelebb ennél a címnél már magától ezt használja. A kérdésnél bejelölheted, hogy jegyezze meg a választásodat és ne kérdezzen többet; ezt a *Save a manually given IMDb ID* beállításban (*Ask* / *Always save* / *Never save*) bármikor visszaállíthatod.
</details>
</details>

<details>
<summary>🎮 <strong>PC és Konzol játék</strong></summary>
<br>

* **Kategória automatikusan:** ISO / RIP, a konzol kategóriát név vagy predb alapján dönti el.
* Ha az NFO-ban **Steam, GOG, Epic, itch.io vagy Big Fish** link van, biztosan játék kategória lesz, és az adatok abból a boltból jönnek.
* **Öt bolt:** Steam, GOG és Epic linkből vagy név alapján kereséssel; **itch.io és Big Fish csak linkből** (NFO-ból vagy a bekérő ablakban megadva) – ott a név alapú keresés túl sok hamis találatot adna (rajongói játékok ugyanazzal a címmel, nyelvi duplikátumok).
* **Az adatok a boltból:** leírás, rendszerkövetelmény, 3 kép a bolt képernyőképeiből (a képek melletti nyilakkal léptethető, amíg van még kép) és az infobar kép. YouTube videó és igazoló link is hozzáadható. Ha a bolt nem közöl rendszerkövetelményt (itch.io), a szakasz kimarad a leírásból. Big Fish linknél a release platformjának (Windows / Mac) megfelelő változatot tölti be, ha van olyan.
* **Név alapú keresés** (*Game Uploader settings → Select search type*): *Auto determinate by name/nfo* – Steam → GOG → Epic sorrendben, de ha a névben `GOG` van, a GOG az első; *Search by release groups* – a *Search this release on Steam / GoG / Epic* listákba írt release-csoportok a saját boltjukban indulnak, utána a többi jön (egy release-csoport csak egy listában szerepelhet, ütközésnél a mentés megnevezi); *Search only on Steam / GoG / Epic* – csak az egyik bolt; *Steam → GoG → Epic* (és a GoG, illetve Epic kezdetű változat) – a választott bolt után a másik kettő az alap Steam → GOG → Epic sorrendben; *Disabled*. Minden boltot legfeljebb egyszer kérdez le release-enként, a találathoz a *Minimum similarity percent* egyezés kell.
* **DLC-release:** mindig az alapjáték adatait kapja (pl. `Stellaris_Utopia` → Stellaris, `Fallout_4_Far_Harbor` → Fallout 4). Ha a bolt magát a DLC-t nem találja, a név végéről legfeljebb 5 szót elhagyva keresi az alapjátékot; ilyenkor a bolti cím végén álló kiadásjelölő (pl. *Remastered*, *Game of the Year Edition*) nem számít. A sorszám nem maradhat le: az `Alan_Wake_2_Night_Springs` nem kapja meg az első Alan Wake-et.
* A leírás elemei (mit tegyen bele) a *Game Uploader settings*-ben kapcsolhatók.
* Ha sem linket, sem találatot nem talál: beállítástól függően **bekéri** a bolt linkjét (az ablakban Steam / GoG / Epic / itch.io / Big Fish keresőlink segít), vagy **üresen** tölti fel (opcionális sablonnal).
* A „Telepítés” szakasz szövege release-csoportonként testreszabható – lásd [lent](#-testreszabás).
</details>

<details>
<summary>💿 <strong>Program és Mobil</strong></summary>
<br>

* **Kategória automatikusan:** ISO / RIP / Mobil.
* Ha az NFO-ban talál linket, a leírás végére beszúrja *(kikapcsolható)*.
</details>

<details>
<summary>🎵 <strong>Zene és Klip</strong></summary>
<br>

* **Kategória automatikusan:** MP3 / Lossless / Klip.
* **Stílus:** a fájlból, vagy a pre oldalról; ha egyik sem ad, bekéri.
* Zenénél **teljes leírás**: előadó, albumcím, tracklista *(kikapcsolható)*; albumborító a fájlból *(kikapcsolható)*. Ha a fájlban nincs borító, a címkék (album, előadó) alapján a MusicBrainz-ből keresi meg, és a Cover Art Archive-ból tölti le. Kulcs nem kell hozzá, és csak egyértelmű találatot fogad el.
* Ha az NFO-ban talál linket, a leírás végére beszúrja *(kikapcsolható)*.
* **Nem scene release:** bekapcsolható (*Music/Clip settings* → *Turn on uploads without NFO?*), csak kézi beolvasással – auto upload módban nem. Zenénél a torrentben csak MP3 vagy lossless hangfájl lehet (kísérőfájlokkal, képekkel). Klipnél csak `.mkv`, `.avi`, `.mp4` vagy `.wmv` videó és felirat, és ehhez a *Movie/Serie settings*-ben is be kell kapcsolni; ilyenkor a program megkérdezi, hogy film/sorozat vagy klip legyen. A program generálja a MediaInfót, bekéri az igazoló linket, extrákat és a torrent nevét; klipnél a filmhez hasonlóan sample fájlt is készít.
</details>

<details>
<summary>📖 <strong>Könyv</strong></summary>
<br>

* **Nyelv automatikusan** (magyar / külföldi) a release nevéből.
* **Műfaj:** a pre oldalról; ha az NFO-ban ISBN van, a Google Books kategóriái magyarra fordítva kiegészítik; magazinnál és képregénynél a release nevéből; ha egyik sem ad, bekéri.
* **ISBN** (az NFO-ból) alapján a Google Books-ról leírást (író, cím, kiadás dátuma) és – ha nincs más – borítót is tölt *(kikapcsolható)*. Ha a Google nem ad adatot, az Open Library-ból próbálja (cím, író, kiadás éve, borító – műfajt onnan nem vesz át).
* **Google Books API kulcs** *(nem kötelező)*: kulcs nélkül a program minden felhasználója a Google közös napi keretén osztozik, ami gyakran elfogy, és ilyenkor az ISBN-adat üres marad. Saját, ingyenes kulccsal napi 1000 lekérés jár: a [Google Cloud Console](https://console.cloud.google.com/apis/library/books.googleapis.com)-ban hozz létre egy projektet, engedélyezd a *Books API*-t, majd a *Credentials* alatt készíts egy API kulcsot, és illeszd be a Beállítások **Uploader settings** oldalán az **Ebook** csempe **Google Books API Key** mezőjébe. Ha a kulcs hibás, a program kulcs nélkül is megpróbálja.
* **Mintaképek** automatikusan: PDF, EPUB, CBZ, CBR, FB2, MOBI, AZW, AZW3, PRC, DOCX, XPS, OXPS, HTM, HTML.
* MOBI / AZW / AZW3 / PRC fájlból a borítót infobar képnek is használja.
* `.txt` könyvet és jelszóval védett PDF-et nem tölt fel (nCore-szabály), a naplóban jelzi.
</details>

<details>
<summary>🔞 <strong>XXX</strong></summary>
<br>

* **Kategória automatikusan:** HD / SD / Imageset.
* **3 mintakép** a videó elejéről; videónál kérhetsz a videóból egy infobar képet is (*Should we create an infobar image for the movie XXX?*).
* Ha az NFO-ban talál linket, a leírás végére beszúrja *(kikapcsolható)*.
* Imageset esetén 3 véletlen képet tölt fel, és opcionálisan megkeresi a borítóképet (pl. `cover` vagy `poster` nevű fájl) az infobarhoz.
</details>

<br>

## ⚙️ Haladó beállítások

<details>
<summary>🧲 <strong>qBittorrent kategóriák</strong></summary>
<br>

A kategóriák **nem szükségesek** a feltöltéshez és a seedhez: egyedi, plusz funkciók egy olyan munkafolyamathoz, ahol a qBittorrent kategóriákkal különíti el a még letöltődő és a feltöltésre kész release-eket. Ha nem így dolgozol, hagyd üresen mindkettőt.

* **Working category in client** – ha megadod, beolvasáskor megnézi ezt a kategóriát: ha a release itt megállítva van, és a *Done category*-ben nincs belőle megállított példány, kihagyja (*still in the progress*); ha a *Done category*-ben is megállítva van, a Working category-beli példányt törli a kliensből (a fájlokat nem), és beolvassa.
* **Done category in client** – ebből a kategóriából feltöltés után törli az eredeti torrentet, hogy ne legyen duplikáció a kliensben (az nCore-os példány veszi át a seedet).

A kategóriát legördülő mezőkből tudod kiválasztani: a **qBittorrent Test** lekéri a kliens kategóriáit, és ezek közül választhatsz (a lista a következő Testig megmarad). Az első Test előtt csak a már mentett kategóriák szerepelnek a listában. Ha a kliensben nincs egyedi kategória, és mentett sincs, a két mező meg sem jelenik.

</details>

<details>
<summary>🔎 <strong>Keresés kérésekben</strong></summary>
<br>

`Enable request search on nCore?` – a beolvasás végén (és ha a kategóriát vagy az azonosítót átírod, újra) megkeresi, van-e nyitott **kérés** a release-re – auto upload módban nem keres –, és ha igen, hozzákapcsolja (a főablak *RequestID* mezőjében látod és átírhatod).

Két lépcsőben keres: először a pontos release-névre, majd – ha be van kapcsolva az `If the exact search didn't find anything, try using the game/movie name?` – a címre is (pl. `Shoresy.S01E06.720p.WEB.h264-KOGi` → `Shoresy`). Ez utóbbi téves találatot is adhat, **ellenőrizd, mielőtt feltöltöd** – a rossz kérésre feltöltött torrentet utólag már csak törölni lehet (vagy a kérő vonhatja vissza), a kérés azonosítóját módosítani nem lehet.
</details>

<details>
<summary>🤖 <strong>Auto upload mód</strong></summary>
<br>

Az *Auto upload settings*-ben bekapcsolható **felügyelet nélküli** mód: a program adott időközönként figyeli a *Torrents folder*eket, és minden új `.torrent`-et automatikusan beolvas és feltölt – kérdések nélkül.

* **Skip torrent if…** – mikor hagyja ki a release-t (hiányzik az NFO, hiányzik a release mappája, hiányzó epizód, hibás torrent-újragenerálás, hiányzó zene/könyv műfaj…).
* **If torrent exist/nuked** – mi legyen, ha már fent van vagy nuked.
* **Max retries after upload failure** – hányszor próbálja újra.
* **Upload game empty if no Steam/GOG link found?** – játéknál üresen töltse fel, ha nem talál adatot.
* **Check for updates every** – ebben a módban ennyi óránként nézi meg, van-e programfrissítés.
* **Max reconnect attempts** – ha megszakad az nCore-kapcsolat, a program a *Torrent's folder checking interval* ütemében magától újracsatlakozik; ennyi egymást követő sikertelen próbálkozás után kikapcsolja az auto upload módot (a beállításban is), és a naplóban jelzi, hogy kézzel kell újracsatlakozni.
* **If category is missing** – ha a PreDB még nem ismeri a release-t, a program kategória nélkül kihagyja. A *Retry only with the button* esetén csak a főablak **Retry skipped (no category)** gombja engedi vissza ezeket azonnal; a *Retry periodically* esetén a program a *Retry skipped torrents every* percenként, legfeljebb *Max retries per torrent* alkalommal magától is újra megpróbálja őket. A gomb ablakot nyit: ott a kategória nélkül kihagyott torrentek közül többet is kijelölhetsz, és egyszerre ugyanabba a kategóriába tölthetsz fel (a megadott kategória csak az adott feltöltésre érvényes), vagy a *Retry all* gombbal újra lekérdezheted a kategóriájukat. A gomb a próbák elfogyása után is működik.

Ha egy release több helyen is megvan, ebben a módban nincs kérdés: a program a kézi módban mentett helyválasztást használja (lásd [A két mappa](#4-a-két-mappa)); ha nincs ilyen, kihagyja (*Found in several locations*). Ha később kézi módban választasz helyet, a következő beolvasás már nem hagyja ki. A lecsatolt meghajtón lévő release-ek itt is várnak, nem kerülnek a kihagyottak közé.

Ebben a módban a *Read* és a listák le vannak tiltva, a főablakon piros felirat jelzi, hogy aktív.
</details>

<details>
<summary>🧰 <strong>Egyéb</strong></summary>
<br>

* **Exist checking** (főablak) – beolvasás előtt megnézi, mi van már fent, és eleve kihagyja azokat.
* **Anonymous Upload** (főablak) – névtelen feltöltés. Csak akkor jelenik meg, ha az nCore-rangod engedi (Feltöltő, Releaser, VIP, HelpDesk, Moderátor, Admin, Tulaj).
* **Reconnect** (főablak) – csak akkor jelenik meg, ha a legutóbbi nCore-kapcsolódás nem sikerült; ezzel lehet kézzel újracsatlakozni. Ha közben visszajön a hálózat, a program **magától** lefuttatja ugyanezt: a hálózati változás után 3 másodperccel (hogy a DHCP és a DNS beálljon); ha épp feltöltés, beolvasás, torrentkészítés vagy auto upload fut, megvárja, amíg végez. A naplóban jelzi, amikor megpróbálja.
* `Remove torrent file after uploaded?` – sikeres feltöltés után törölje-e a `.torrent` fájlt a *Torrents folderből*.
* `Always add release's name to description (length doesn't matter)?` – a release nevét mindig tegye a leírásba.
* `Ask for confirmation when exiting if the list is not empty or read in progress?` – kilépéskor rákérdez, ha van még release a listán, vagy fut a beolvasás.
* `Update checking` – nCore-kapcsolódáskor megnézi, van-e programfrissítés (alapból bekapcsolva).
* A feltöltések közti szünet minimum **5 másodperc**, feljebb állítható – lejjebb nem, mert nem akarjuk spammelni az nCore-t.
* `Logging` / `Log file location` – a napló fájlba is mehet: naponta új fájlt kezd, ha *Days to archive*-nál több napi fájl gyűlt össze, a régebbieket egy zip-be tömöríti, és legfeljebb *Max archives* archívumot tart meg.
* Minden hibáról részletes hibafájl készül: `%AppData%\MultiUploader`
* `Clear Settings` – minden beállítás törlése.
</details>

<br>

## 🌍 Testreszabás

<details>
<summary>🎨 <strong>Megjelenés: világos vagy sötét téma</strong></summary>
<br>

A téma a Beállítások → *Other settings* → *Appearance* kártya **Theme** sorában váltható (**Light** / **Dark**), és mentéskor azonnal átvált, újraindítás nélkül.
</details>

<details>
<summary>🗣️ <strong>A program szövegének lefordítása</strong></summary>
<br>

A program nyelvenként egy fájlt olvas a `%AppData%\MultiUploader\Languages\` mappából, a neve `language_<kód>.json`, ahol a kód a nyelv kódja (pl. `hu`, `fr`, `de`, `pt-BR`). Alapból csak a `language_en.json` van ott, a program **összes** megjelenített szövegével, angolul: ablakfeliratok (`AblakNév.vezérlőNév.Text`), üzenetek, menük, tooltipek (`UiText.`), napló- és értesítő szövegek (`StaticLogStrings.`), valamint a Linuxos parancssori változat kiírásai (`CliText.`).

1. Nyisd meg a `%AppData%\MultiUploader\Languages\` mappát, és másold le a `language_en.json`-t a nyelved kódjával, pl. `language_hu.json`, `language_fr.json`.
2. Fordítsd le az **értékeket** (a `:` utáni részt) – a kulcsokhoz ne nyúlj. A `{0}`, `{1}` jelöléseket **hagyd meg** (ide kerül pl. a release neve) – a mondatban mozgathatod, de egyet sem hagyhatsz el és újat sem adhatsz hozzá.
3. Beállítások → Other settings → Language: válaszd ki a nyelvet (a saját nevén jelenik meg, pl. Magyar, Français), mentsd el, és indítsd újra a programot.
4. A `language_en.json`-t ne szerkeszd: a program minden indításkor visszaírja. Más nevű fájlt a program nem olvas be.

Ha egy szövegben hibás a jelölés, csak az marad angolul. Ha egy nyelvi fájl nem olvasható vagy érvénytelen JSON, a Beállításokban szürkén, a hiba okával (JSON-hibánál a sor számával) jelenik meg, és nem választható ki; ha a már kiválasztott nyelv fájlja romlik el, a program angolul indul, amíg ki nem javítod – a program ettől nem hibásodik meg. Frissítéskor az új szövegek kulcsai angolul bekerülnek minden nyelvi fájlba, a már nem használtak törlődnek, a fordításaidhoz a program sosem nyúl – az angolul hagyott sorokba viszont bekerül a frissítés javított angol szövege (ezt az előző `language_en.json`-ból tudja). A release-nevek, a netről/NFO-ból jövő adatok és a feltöltött leírás nem fordíthatók.

A régi `translation.json`-t az első induláskor a program átnézi: ha nincs benne lefordított sor, törli; ha van, meghagyja, és a naplóba kiírja, hogy nevezd át `language_<kód>.json`-ra (pl. `language_hu.json`), majd válaszd ki a Beállításokban.
</details>

<details>
<summary>🎮 <strong>Telepítési infó szövege játékoknál</strong></summary>
<br>

A `%AppData%\MultiUploader\InstallInfo\installInfo.json` fájlban (első indításkor létrejön):

* **Általános szövegek** a `$General:` kulcsok alatt (pl. `$General:ImageMount`, `$General:RunInstallerFile`) – a `{0}`/`{1}` helyére a talált fájlnevek kerülnek, hagyd meg őket valahol a mondatban.
* **Release-csoportonkénti egyedi szöveg:** adj hozzá egy `"ReleaseCsoport": "egyedi szöveg"` bejegyzést (pl. `SKIDROW`, `RELOADED`, `CODEX`) – ennél a release-csoportnál a teljes általános szöveget lecseréli, behelyettesítés nélkül.

Hibás szerkesztésnél a beépített alapértelmezésre esik vissza, a fájlt sosem írja felül.
</details>

<br>

## 🆘 Hibaelhárítás

| Tünet | Mit nézz meg |
|---|---|
| 🔴 `Auth Test` piros | Lejárt a cookie – nyomj újra a `Log in via browser...` gombra, **„Ne léptessen ki”** pipával. Az API Tokent a program magától megújítja; ha ez nem sikerült (a napló jelzi), ilyenkor is ez a megoldás. |
| 🎬 Filmnél nincs adat / TMDB hiba | Nincs vagy rossz a TMDB API kulcs a *Movie/Serie Uploader settings*-ben – a **v3** kulcs kell. |
| 📖 Könyvnél nincs ISBN-adat | Elfogyott a Google Books közös napi kerete – adj meg saját, ingyenes kulcsot az **Ebook** beállítások **Google Books API Key** mezőjében (lásd a *Könyv* részt). |
| 🔁 „Már fent van” – pedig nincs | A program pontos release-névre keres. Nézd meg az oldalon; ha tényleg nincs fent, kapcsold ki az *Exist checking* pipát erre a beolvasásra. |
| 🖼️ Nincs mintakép | A *Torrent data folder* rossz, vagy a release mappája nincs benne – a program nem találja a videófájlt. |
| 🎞️ Az FFmpeg nem töltődik le | Töltsd le kézzel a [gyan.dev](https://www.gyan.dev/ffmpeg/builds/)-ről (a *full* buildet), és a `bin` mappája tartalmát másold a `%AppData%\MultiUploader\Tools` mappába (Linuxon a `~/.cache/MultiUploader/Tools` mappába, a [BtbN-buildből](https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases/latest)). A teljes `bin` mappa kell, ne csak az `ffmpeg` és az `ffprobe`: a *shared* buildek a mellettük lévő DLL-ek nélkül el sem indulnak (ezt a napló is jelzi). Ha a Tools mappában nincs FFmpeg, a program a PATH-on találtat használja. Amint a letöltés újra sikerül, a program a saját letöltésére cseréli. |
| ⚙️ A program el sem indul, a Windows a .NET Desktop Runtime letöltését ajánlja | A .NET 10 Desktop Runtime hiányzik vagy megsérült – telepítsd (újra) a *.NET Desktop Runtime* x64-es változatát [innen](https://dotnet.microsoft.com/download/dotnet/10.0). |
| 🌐 A böngészős belépés hibaüzenettel leáll (WebView2) | A WebView2 futtatókörnyezet hiányzik, és a program nem tudta telepíteni – töltsd le [innen](https://developer.microsoft.com/microsoft-edge/webview2/), vagy töltsd ki kézzel a mezőket. |
| 🎯 Rossz IMDb egy sorozathoz | *Add static imdb with Movie's/Serie's name* beállítás – lásd a Film/Sorozat kategóriánál. |
| 🐧 Linuxon nem indul vagy nem tölt fel | Futtasd a `multiuploader doctor` parancsot: átnézi a beállításokat, a titkokat, az nCore- és qBittorrent-kapcsolatot, az FFmpeg-et és a MediaInfót. Ha az AutoUpload magától leállt, a [Linuxos leírás](docs/linux.md) megmondja, mi a teendő. |
| ❓ Bármi más | A főablak alsó naplója és a `%AppData%\MultiUploader` mappa hibafájljai (Linuxon a `~/.local/state/MultiUploader` mappa) megmondják, hol akadt el. |

> [!NOTE]
> Ha olyat találsz, ami **nem jó**, nem az **nCore szabályai szerint** lett feltöltve, vagy az alkalmazás **valamit hibásan talált meg** – nyiss egy [[Issue](../../issues)]-t! A leírással és ha lehet, az `%AppData%\MultiUploader` (Linuxon a `~/.local/state/MultiUploader`) hibafájljaival együtt segíted a javítást.

<br>

## 🐞 Ismert hibák

<details>
<summary>⚽ <strong>Sportesemények infobarja</strong> – ismert hiba</summary>
<br>

* Sporteseményeknél a *Magyar cím* az nCore szabálya szerint a sportág neve: a magyar gyűjtőnév (pl. *Futball*, *Tenisz*, *Jégkorong*, *Ökölvívás*, *Cselgáncs*, *Strandröplabda*, *Alpesi sí*), az amerikai ligák (*NFL*, *NCAA*, *CFL*, *NBA*, *NHL*, *MLB*, *MLS*), az *AFL*, a pankráció (*WWE*, *AEW*, *TNA*, *NJPW*), az MMA (*UFC* – a Bellator és a PFL is –, *ONE Championship*) és a motorsport (*Formula 1*, *MotoGP* – a Moto2 és a Moto3 is –, *IndyCar*, *NASCAR*, *WEC*, *MXGP*…) a saját nevén. A program a release nevéből csak a verseny nevét nézi (az évszám, dátum vagy gálaszám előtti részt, a csapat- és versenyzőneveket nem), és a műsor címét. Ha ezek kiírják a sportágat, az nyer egy másik sportág ligájával szemben (pl. *Premier League Darts* → Darts). A kézzel beírt infobar-adatok (*Magyar*, *Angol*, *Eredeti/magyar cím*, év) mindig megmaradnak, a sportszabály csak az üresen hagyott mezőket tölti ki. Ha a sportág nem ismert vagy kétértelmű (pl. *World Cup*, *US Open*), a műsor/esemény neve marad, és az infobar egyéb adatai sem mindig az nCore szabályai szerint töltődnek ki – ismert hiba. **Mentés előtt** a beolvasott release-ek listájában jobb klikk → *Edit infobar titles*; feltöltés után már csak nCore-on javítható. (A már mentett tételnél a menüpont csak megmutatja az adatokat.)

</details>

<br>

## 📝 Változásnapló

<details>
<summary>🆕 <strong>5.1</strong> – a legutóbbi kiadás változásai</summary>

### [5.1]

#### Added

- Setup wizard at the first start (Windows): language and theme, nCore login, folders, qBittorrent, TMDB and predb.club keys, logging, uploader settings and automation in one window. Closing it saves nothing, and it opens again at the next start
- Offered PreDB sources: new sources (the first one is ngp.re) and the removal of closed ones are offered from a signed list, at most once a day and only when update checking is on. Nothing is added or removed without your choice. Settings: the Offered sources button on the PreDB API page; Linux: the predb offers command
- PreDB source editor: a help icon explains every row, genre separators can be set, a key in the Authorization header is sent as Bearer, a filled nuke field can mean nuked, and the field detection looks at every row of the answer
- A progress window is shown when a torrent is recreated during reading (not in AutoUpload mode)
- Linux setup: asks the language, several torrent and data folders, the watch folders, the predb.club key, logging, the uploader settings and the AutoUpload options too, and offers a qBittorrent connection test with a category list
- Linux: Tab completion in bash and zsh, and the interactive prompt recalls the earlier commands with the arrow keys

#### Changed

- .NET 10.0.16 (a security update) is required; the installer offers the download when it is missing
- Audio and subtitle list: only a real language variant stays next to the language (Brazilian, Latin American, Canadian, simplified or traditional Chinese, Cantonese and others), a plain country or the language's own name is left out
- After a manual category change the nCore upload rules are checked again, and an answered question is not asked twice
- qBittorrent: before a torrent with the same hash is replaced, the old one is exported, and it is put back when adding the new one fails (qBittorrent 4.5 or newer)
- A mandatory update opens no window in AutoUpload mode: AutoUpload stops after the running upload, and the updated program continues with it
- A new nCore API token is tried before the old one is revoked
- The PreDB indicator is refreshed after every PreDB query; the rejected predb.club key warning comes at the end of reading with a clickable link, and a rejected optional API key is tried again after an hour
- A saved qBittorrent category that no longer exists is reported instead of being cleared silently
- Own category detectors: a numbered back-reference (\1) is no longer accepted in a regex, use a named group
- Log archive limits: up to 365 days and 999 archives; the wait between uploads can be 5-100 seconds
- Plainer labels in the uploader settings
- Bump SkiaSharp to 4.159.0

#### Fixed

- AutoUpload could upload a release again when its .torrent file stayed in the folder, and a nuked or already uploaded release whose removal failed was still uploaded
- Set up automatically works with qBittorrent 5.3, which keeps the WebUI settings in a new section
- An unreadable settings file is never overwritten with default values
- An NFO download on a dead connection could stop the AutoUpload round forever
- AutoUpload switched off during a round now stops before the upload
- Renaming the torrent files could overwrite the .torrent of another release
- The Test button of the Settings could change the login of a running upload
- Pictures of anamorphic and interlaced videos are no longer distorted, and the description screenshots keep the aspect ratio of the picture
- Category: the word Hu or Hun in a title or artist name does not mean Hungarian, an Incl.Update game is a full game, a number in a series title (The 4400) is not a year, and a group name like E76 does not make a movie a series
- Books in EPUB with a TXT file next to them are accepted, and the tracklist of albums with several discs is complete and in order
- FFmpeg or MediaInfo that does not start is downloaded again
- Closing the Settings, reconnecting or undoing during running work no longer leaves wrong button states or lost changes
- Linux: saving a setting no longer restores older values (AutoUpload switched off by a cron round came back), upload reconnects first, setup can replace a damaged settings file and waits for the running round of the old service, and self-update refuses a package made for another processor
- More than a hundred smaller fixes found by whole-project reviews

</details>

A korábbi verziók (5.0 … 1.0) változásai: [docs/CHANGELOG.md](docs/CHANGELOG.md).

[5.1]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/5.1

<br>

## 📜 Licenc

A program **ingyenes**, a telepítőt a [Releases](../../releases/latest) fülön találod. A forráskód nem nyilvános.

Licenc: [MIT + felhasználási feltételek](LICENSE). Röviden: a program „ahogy van” érkezik, garancia nélkül; nem tartalmaz és nem szolgáltat tartalmat vagy fiókot – a feldolgozott fájlokért, a megadott fiókadatokért, a feltöltött tartalomért és az nCore szabályainak betartásáért a felhasználó felel.

<br>

<div align="center">

**MultiUploader** · készítette Kycore & foxi

<sub><a href="#">⬆️ Vissza a tetejére</a></sub>

</div>

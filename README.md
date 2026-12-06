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
| Windows: [Beállítás 6 lépésben](#-beállítás-6-lépésben) → [Első feltöltés](#-az-első-feltöltés)<br>Linux: [Linuxos leírás](docs/linux.md) | [Kategóriák](#-kategóriák) · [Haladó beállítások](#-haladó-beállítások) · [Testreszabás](#-testreszabás) | [Hibaelhárítás](#-hibaelhárítás) |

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
3. Indítsd el a MultiUploadert, majd kattints a jobb felső sarokban a **⚙️ fogaskerékre** – ez a Beállítások.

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

Az API Token 60 napig érvényes. A program naponta egyszer megnézi, és a lejárata előtt 30 nappal a cookie-val magától újat kér, a régit pedig visszavonja az nCore-on. Ha ez nem sikerül (például lejárt a cookie), a napló megírja, mikor jár le, és a `Log in via browser...` a megoldás.

A **`Log out`** gomb visszavonja az API Tokent az nCore-on, törli a *nCore Cookie Password*, *nCore Passkey* és *nCore API Token* mezőt (a beállításokból is), és kikapcsolja az AutoUploadot. Ha a tokent a böngésződből másoltad ki, az nCore ott is kiléptethet; ugyanez igaz a megújításra is. A cookie az nCore-on érvényes marad, mert minden eszközön ugyanaz: ha rossz kezekbe kerülhetett, változtasd meg az nCore-jelszavad.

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

**💽 Több meghajtó – több mappa:** mindkettőből több mappát is megadhatsz, pl. `E:\Torrentek` és `F:\Torrentek`. A mező egy lista: az **`Add`** gombbal tallózva veszel fel újat, a **`Remove`** kiveszi a kijelöltet, dupla kattintással lecserélheted a sort. Ugyanaz a mappa kétszer nem vehető fel (a kis- és nagybetű, illetve a záró `\` nem számít).

* A program minden *Torrents folder* `.torrent` fájljait beolvassa, és release-enként megkeresi, melyik *Torrent data folder*-ben van a release mappája (egyfájlos release-nél a fájlja). Utána minden lépés – mintakép, MediaInfo, NFO, a kliensnek átadás, a törlés – a release saját mappáját használja.
* A *Torrents folder*-ek sorrendje csak azt dönti el, hová kerül a programban készített `.torrent` (**`Read & Create torrent(s)`**): az első elérhető mappába. A data folderek sorrendje nem számít.
* Egymásba ágyazott data folderek (pl. `E:\Torrentek` és `E:\Torrentek\Sorozatok`) megadhatók, de a Beállítások figyelmeztet rájuk.

**🔀 Ha ugyanaz a release több helyen is megvan** (ugyanaz a `.torrent` több *Torrents folder*-ben, vagy ugyanaz a release több data folderben), a beolvasás végén egy ablak (*Releases found in several places*) kérdez rá. Release-enként felsorolja a helyeket mérettel és módosítási dátummal, a data helyeknél azt is, hogy a tartalom egyezik-e a `.torrent` fájllistájával (*✓ matches the torrent* / *✕ … files differ from the torrent* – név és méret alapján). Jelöld ki a helyet, majd **`Use selected`**; a *Skip this release* csak azt a release-t, a **`Skip all`** (vagy az ablak bezárása) mindet kihagyja.

* A választást a program megjegyzi (`%AppData%\MultiUploader\folder-choices.json`), és csak akkor kérdez újra, ha megváltozik, hol van meg a release. A kihagyást csak a program bezárásáig jegyzi meg.
* Ha rosszul választottál: jobb klikk a több helyen talált release-en a *Torrents* listában → **Choose location again**, és a következő beolvasáskor újra megkérdezi.
* Ha a `Remove torrent file after uploaded?` be van kapcsolva, feltöltés után a nem választott `.torrent` példányok is törlődnek. A release adatát a program a másik helyről nem törli.

**🔌 Lecsatolt meghajtó:** ha egy megadott mappa meghajtója épp nincs meg (pl. kihúzott külső lemez), a program a többi mappával dolgozik tovább.

* A Beállításokban az ilyen mappa mellett figyelmeztetés látszik, de a beállítás menthető.
* A naplóban piros sor jelzi (ha a főablak nincs előtérben, tálcaértesítés is), és amikor a meghajtó visszajön, egy újabb sor.
* Ha egy release-nél korábban erre a meghajtóra esett a választásod, a program nem veszi helyette a másik példányt: a release vár.
* Ugyanígy vár – kézi és auto upload módban is, kérdés nélkül – az a release, amelynek az adata egyik elérhető data folderben sincs meg, miközben egy data folder nem elérhető. Nem kerül a kihagyottak közé, és a `.torrent` fájlja megmarad.
* A beolvasás összesítője megmutatja, hány release vár, és a meghajtó visszadugása után a következő beolvasás feldolgozza őket.
* Ha csak egy data foldered van, és épp annak a meghajtója nincs meg, kézi beolvasásnál a megszokott kérdés jön (*Do you want to remove the single torrent file?*), kiegészítve azzal, hogy a data folder nem elérhető – ilyenkor válaszd a **No**-t.
* Ha viszont a meghajtó megvan, csak a mappa nincs (elgépelted vagy törölted), az hiba: a Beállítások így nem engedi menteni, futás közben pedig piros sor és a szokásos kihagyás jön.
* Indításkor a program csak akkor áll le, ha egy fajtából egyik mappa sincs meg.

### 5️⃣ Torrent kliens – nem kötelező

Feltöltés után a program letölti az nCore-ról a kész torrentet, és kétféleképpen adhatja át a kliensnek: a qBittorrent **WebUI**-ján keresztül, vagy egy **figyelt mappába** (*Watch folder*) mentve. A Beállítások ablak első megnyitásakor megkérdezi, melyiket választod (*Do you want to use qBittorrent WebUI…?*): **Yes** → a `qBittorrent settings` doboz él, **No** → az `Optional settings without qBittorrent`; a másik doboz *Disabled by User!* jelzést kap (összecsukódik, csak a fejléce látszik). Később a letiltott doboz **`Use this`** gombjával válthatsz át rá, majd **`Save settings`** – a program ilyenkor újracsatlakozik.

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
2. **A release neve és a torrent fájllistája** – amit pre-adatbázis nélkül is el lehet dönteni: `MDVDR` / `MVID` / `MBLURAY` jelölés → zene; évad/epizód vagy dátum a névben videófájlokkal, illetve évszám + felbontás → film/sorozat (a zenei `-Év-ReleaseCsoport` végződés kivétel); forrásjelölés (`BDRip`, `x264`…) vagy `COMPLETE`/`PAL`/`NTSC` + `DVD5`/`DVD9` csak videóval vagy lemezképpel → film/sorozat (a minta, a proof és a felirat nem számít más tartalomnak); `XXX` + `IMAGESET`, `XXX` jelölés videófájlokkal, illetve `[Hentai]` előtag → XXX; csak hangfájlok → zene; `BOOKWARE` → program (csak könyvfájlokkal könyv); `EBOOK` a névben vagy könyvfájlok → könyv; mobil telepítő → mobil; konzol jelölés (`NSW`, `PS4`, `XBOX`…) → konzol játék, a játék videói mellett is, ha konzolos fájlok (`PARAM.SFO`, `EBOOT.BIN`, `sce_sys`, `.nsp`…) vannak benne; a crack fájljai (`steam_emu.ini`, `steam_api*.rne`/`.cdx`, `tenoke.ini`), `GOG` a névben vagy a *Game Uploader settings*-ben boltra rendelt release-csoport → PC játék.
   A név alapján talált kategóriát a program csak akkor fogadja el, ha a fájllista alátámasztja, és semmi nem mond neki ellent (például egy „film” crack fájllal, telepítővel vagy csak hangfájlokkal). A tömörített fájl (`rar`, `zip`, `7z`) önmagában nem alátámasztás. Ha a név és a fájlok alapján több kategória is szóba jön, nem a szabályok sorrendje dönt: ez is ellentmondás. Az `XXX` jelölésű release-ből soha nem lesz automatikusan film. Ellentmondás vagy bizonytalanság esetén a pre-adatbázisok döntenek. Ezek a szabályok a Beállításokban kapcsolhatók ki és be, szerkeszthetők és bővíthetők (lásd lent: *Category detection*).
3. **Pre-adatbázisok:** [predb.club](https://predb.club) *(csak saját API-kulccsal, lásd lent)* → [predb.net](https://predb.net) → a saját PreDB-források *(a sorrend állítható, lásd lent)* → [xREL](https://www.xrel.to) → [srrDB](https://www.srrdb.com/) (ha ott van IMDb-azonosítója → film/sorozat). A pre oldal szekcióját a torrent tartalmához méri: ha zenének mondja, de nincs benne hangfájl, nem fogadja el.
4. Ha egyik sem tud semmit, egy kis ablakban **rákérdez** (auto upload módban kihagyja a release-t).

Ha a Beállítások → *Other settings* → **Category selection** értéke *Manual*, a program minden release-nél megmutatja ezt az ablakot, és kiemeli benne az automatikusan talált kategóriát – elég jóváhagyni, vagy másikat választani. Auto upload módban ilyenkor is az automatikus kategória marad.

**predb.club API-kulcs** *(nem kötelező)*: 2026 novembere óta a predb.club API-ja csak saját kulccsal válaszol. Kulcs nélkül a program nem kérdezi a predb.club-ot, a pre-kategóriát, a nuke-ot és a műfajt a predb.net adja. Kulcsot a [predb.club/signup](https://predb.club/signup) regisztráció után a [predb.club/account](https://predb.club/account) oldalon lehet kérni. A Beállításokban a **PreDB API settings** oldalon a predb.club sorában az **Add API key** (megadott kulcsnál **Change API key**) gomb nyit egy kis ablakot a kulcsnak (a **Get API key** gomb a fiókoldalt nyitja meg). A kulcs **egy IP-címhez kötött**: csak arról a nyilvános IPv4-címről működik, amelyhez a predb.club-on kötötted. A mellette lévő **What is my IP** gomb megmutatja és a vágólapra teszi a gép mostani nyilvános IP-jét (az [ipify](https://www.ipify.org) szolgáltatástól kérdezi le) – ezt kell a kulcshoz beállítani. A beírt kulcsot a program a predb.club-nál ellenőrzi, és a mezőnél jelzi, elfogadta-e: elfogadott kulcsnál zöld visszaigazolás, elutasításnál sárga figyelmeztetés jelenik meg. A predb.club nem árulja el, miért utasít el egy kulcsot: ilyenkor vagy rossz, illetve törölt a kulcs, vagy másik IP-hez van kötve – az üzenet ezért mindkettőt említi, a mostani IP-vel együtt. Ha a predb.club feltöltés közben utasítja el a kulcsot, a program abban a munkamenetben a többi PreDB-forrással megy tovább, és a napló narancs sora megírja a mostani IP-t; ablakot nem nyit, és a kulcsot nem törli. A sikeres ellenőrzés (a Beállítások mezője vagy Linuxon a `doctor`) után ugyanaz a kulcs újra használatba kerül. Változó (dinamikus vagy NAT/CGNAT mögötti) IP mellett a kulcsot minden IP-váltás után át kell állítani a predb.club-on, ezért leginkább fix IP-s gépen (seedbox, szerver) érdemes megadni.

**PreDB API settings**: a Beállítások *Other settings* fölötti oldalán vannak a PreDB-források. A sorszám mutatja, milyen sorrendben kérdezi őket a program (1., 2., …), amíg valamelyik kategóriát nem ad. Alapból fent a két beépített (predb.club, predb.net), alattuk a saját források; a sorrend a nyilakkal átrendezhető, a **Reset order** gomb a két beépítettet az alap sorrendben visszateszi felülre, a saját források alattuk maradnak. A kulcsot igénylő forrás (például a predb.club) kulcs nélkül **Off**, és a kulcs megadásakor magától bekapcsol. Forrásonként legördülő mezőkből tudod kiválasztani, mire használja: **Category and nuke** (kategória és nuke), **Category only** (csak kategória – annál a forrásnál kimarad a nuke-ellenőrzés, erre figyelmeztetés is utal) vagy **Off** (kikapcsolva). Ha egy forrás nem ad nuke-adatot, nincs *Category and nuke* választás, és a sor alatti jelzés mutatja, hogy onnan csak kategória jön. Nuke miatt a program soha nem küld külön kérést: a nuke csak a kategória miatt úgyis lekért találatból jön. Ha egy bekapcsolt forrás tartósan nem válaszol, a beolvasás végén sárga naplósor javasolja a kikapcsolását. A Modern felület alsó állapotsorában a **PreDB** jelző mutatja a források állapotát: *Working* (zöld, minden bekapcsolt forrás működik), *Partly down* (sárga, valamelyik nem működik, például tartósan hibás, vagy elutasította a kulcsot), *Down* / *Off* (piros, egyik sem működik, illetve mind ki van kapcsolva), az első lekérés előtt pedig *Not checked yet*; ráállva kiírja, mi a gond.

Saját forrást az **Add source** gombbal veheted fel. A szerkesztő lépésenként enged: előbb egy HTTPS keresési URL-t kell beilleszteni, amelyben egy teljes release-név szerepel (például `https://api.pelda.org/search?q=Valami.Release.2024-CSOPORT`): a **Detect fields** gomb a release-nevet `{query}`-re cseréli, lekéri a választ, és felajánlja a mezőket (találatlista, release-név, section, pre-idő, nuke, nuke oka, műfaj, NFO-link, release-oldal) mintaértékekkel; ezeket a lekérés után legördülő mezőkből tudod módosítani (előtte a mezők nem szerkeszthetők, és ha a keresési URL változik, újra le kell kérni). Ha az oldal API-kulcsot kér, az HTTP-fejlécben vagy az URL-ben `{apikey}` helyén küldhető. A nuke-mezőt a program csak egy megadott nuke-olt release-ből ismeri fel; ha nem biztos benne, üresen hagyja. A release-oldal linkje a weboldal címére mutat (a keresési URL elején álló `api.` aldomain nélkül), az előnézet a teljes linket is mutatja – ha mégsem jó, a *Release page* mezőben átírható. Az **Import source** gomb egy `api.json` fájlból vesz fel egy vagy több forrást (API-kulcsot nem importál, azt az **Edit** gombbal kell megadni); a hiányos, nem HTTPS és a már szereplő keresési című forrásokat kihagyja, és kiírja, mennyit vett fel. Sablon és leírás: [docs/predb-sources](docs/predb-sources/README.md).

**Category detection**: a fenti 2. lépés szabályai a Beállítások *Category detection* oldalán felismerőkként látszanak. A sorszám mellett a név, a kategória és a jelek: ✎ módosított beépített, ⬆ a beépítettnek újabb változata jött, ★ saját felismerő. Mindegyik egyenként kikapcsolható. A sorrend nem számít: minden bekapcsolt felismerő lefut, és ha más-más kategóriát mondanak, a pre-adatbázisok döntenek.

- A ⚙ gomb a **szerkesztőt** nyitja: név, a release-név feltétele, *Not in the release name* (ha ezek közül bármi szerepel a névben, a felismerő nem számít), beépített névellenőrzések és fájlfeltételek. A saját fájllal rendelkező tagok (például a retro platformok) listában látszanak: az **Add tag** és a sor ⚙ gombja külön ablakot nyit (*Tag*, *Description*, *Files*), a kuka törli a sort; az **Add tag** mellett a tagok száma látszik (*Tags: 7*). A **Try it** csak ezt az egy felismerőt próbálja ki egy beírt névre és fájllistára. A változtatást a szerkesztő **Save** gombja menti (a gomb csak hiánytalan felismerőnél aktív), és rögtön a beállításfájlba is írja, a **Save settings** ehhez nem kell. Csak a szerkesztett felismerőt írja be: a listán végzett, még nem mentett változtatások (kapcsoló, törlés, Reset, Import) továbbra is a **Save settings**-re várnak, így ablakbezárással mentés nélkül visszavonhatók. Ha mentés nélkül lépsz ki a szerkesztőből, a program rákérdez, eldobja-e a változtatásokat. Az új, még nem mentett felismerőnél a **Cancel** bezárja a szerkesztőt, a mentett sajátnál a **Delete** törli.
- A beépített felismerő **kategóriája nem változtatható**, mert a kategória fájlvédelme hozzá tartozik. Más kategóriához a **Copy as new** készít belőle saját másolatot. Néhány beépített név-minta (például az epizódjel vagy a dátum) csak kikapcsolható, a többi része ott is szerkeszthető.
- A **New detector** saját felismerőt hoz létre. Kötelező a név, a kategória és legalább egy feltétel; ami hiányzik, a kártya alján látszik. Ha egy címke egy másik kategóriájú, bekapcsolt felismerőben is szerepel, a szerkesztő figyelmeztet.
- A program csak a **gyáritól való eltérést** menti, így frissítéskor a beépítettek javításai megérkeznek. Ha egy általad módosított beépítettnek újabb változata jön, a szerkesztő megmutatja, miben tér el a tiéd, és választhatsz: **Use the new version** vagy **Keep mine**.
- A **Reset** rákérdez, és minden beépítettet visszaállít. A saját felismerők csak akkor törlődnek, ha bepipálod az *Also delete my own detectors* jelölőnégyzetet.
- Az **Export** és az **Import** JSON-fájllal viszi át a saját felismerőket másik gépre vagy Linuxra. Sablon és leírás: [docs/category-detectors](docs/category-detectors/README.md).
- A **Test a release** kártya egy beírt névre (fájllistával vagy anélkül), egy `.torrent` fájlra vagy egy mappára lefuttatja a teljes kategórialáncot, és lépésenként kiírja, mi döntött. Az NFO-linket csak mappánál nézi. Linuxon ugyanez a `detectors` paranccsal megy (lásd [docs/linux.md](docs/linux.md)).

Ha rosszul sorolná be, beolvasás után szabadon átváltható. Ha a release-t a pre-adatbázisban találja meg, **nuke-ra is ellenőrzi**: a nuked release-t felajánlja törlésre; a visszavont nuke („unnuke”) nem számít nuke-nak. **Minden kategóriában** feltölthetsz saját infobar képet vagy mintaképet (jobb klikk a képen); az infobar képet a program méretre igazítja.

**nCore-szabályok:** beolvasáskor a program azt is megnézi, nem tiltja-e a release-t az nCore feltöltési szabályzata – XviD/DivX videó, x265 1080p alatt vagy 1080p-ben HDR/Dolby Vision nélkül (a Blu-ray anime kivétel), 2160p nem x265-tel, `.ts`/`.m2ts` fájl Blu-ray lemezszerkezeten kívül, NFO nélküli 480p (az anime kivétel), RAR-okra bontott release (csak PC játék és program RIP-nél megengedett), Early Access / Alpha / Beta (a GOG kivétel) és demó játék, XXX SD, 128 kbps alatti MP3. Ilyenkor megmutatja az okokat, és választhatsz: **`Upload anyway`** vagy **`Delete .torrent file`**; auto upload módban kihagyja a release-t. A `.txt` könyvet és a jelszóval védett PDF-et kérdés nélkül kihagyja, a naplóban jelzi.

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
* **3 mintakép** a film elejéről (alapból a hossz 5, 7 és 9%-ánál; évadpack esetén az első epizódból). A *Thumbnail picture's settings*-ben állítható a helyük, a fekete/fehér kockák kiszűrése, hogy kerüljön-e **6 véletlen kép** a leírásba, és hogy egyszerre hány ffmpeg mintakép készülhessen (*Parallel ffmpeg snapshots*, alapértelmezés 3, 1 és 8 között) – ez utóbbi a film és a lemez terhelését osztja be, nem a képek számát. HEVC videónál a kockát a videókártya dekódolja. A HDR10, HLG és Dolby Vision filmek mintaképét a program a videókártyán SDR-re képezi le (libplacebo, Vulkan), így az eredetihez hű színeket ad. A Dolby Vision Profile 5-ös filmek színeit, ha a videókártyás leképezés nem sikerül, a processzoron állítja helyre a videóba ágyazott Dolby Vision-adatokból; ha ezek hiányoznak vagy sérültek, a kép lila-zöld marad, és a napló jelzi. Ez MPEG-TS-ben (`.ts`, `.m2ts`) és Dolby Vision-jelölés nélküli fájlnál is működik (ffmpeg-gel remuxolt fájlnál a jelölés gyakran hiányzik): a program ilyenkor a képkockák Dolby Vision-adataiból ismeri fel a Profile 5-öt; ha a fájl semmilyen Dolby Vision-adatot nem hordoz, nem ismeri fel. Ha a felismerés nem dönthető el (például a fájl nem kulcskockával kezdődik, és az első 10 másodpercben sincs dekódolható képkocka), a napló ezt jelzi, a mintakép nyers marad, Linuxon Vulkan nélkül pedig a program HDR-ként kezeli: a „kihagyás” beállítás mellett a release visszamarad. Ha a videó nem elemezhető vagy nem ad hosszt, a program a videó elejéről készít nyers mintaképeket (figyelmeztetéssel, HDR- és Dolby Vision-kezelés nélkül, ezért a színük hibás lehet); ilyenkor a „kihagyás” beállítás sem tartja vissza a release-t. Ha semmilyen képkocka nem dekódolható, a release mintakép nélkül kerül feltöltésre.
* A mintaképek formátuma a *Thumbnail format* beállításban választható (a **Format and size limits** kártyán): az **Automatic (recommended)** (alapértelmezés) veszteségmentes PNG-ként küldi őket, és csak akkor JPEG-ként, ha a feltöltés nagyobb lenne az *nCore upload limit*-nél (alapértelmezés 50 MB) – ez például a 8K-s VR-videóknál fordul elő. A JPEG mindig a legjobb még beférő minőségű: 100-as minőséggel kezd, és csak ha így nem fér bele, lépcsőzetesen csökkenti (95, 90, 80, 70, végül 60); az **Always PNG** a korlát fölött is PNG-t küld, az **Always JPEG** minden feltöltést kisebbé tesz. Ha a feltöltés így is a korlát fölött marad, a napló figyelmeztet, mert az nCore valószínűleg elutasítja.
* A leírásba kerülő képek a kek.sh-ra töltődnek. Ha a kek.sh nem válaszol, és a *Thumbnail picture's settings* jobb oldali oszlopában (az **API keys (optional)** kártyán) meg van adva egy ingyenes **imgbb API Key**, a képek az imgbb-re kerülnek. A kulcs nem kötelező; nélküle minden a régi módon megy. Ha a kép mellett megadod a saját kek.sh-fiókod **kek.sh API Key**-ét is (ugyanott, az imgbb-kulcs fölött), a képek a fiókodba kerülnek, és a program a fiókból olvassa ki a csomagod fájlméret-korlátját, ezért kulccsal a *kek.sh picture limit* sor el is tűnik. A kulcs nem kötelező: nélküle a program névtelenül tölt fel, a *kek.sh picture limit*-tel (alapértelmezés 5 MB; ezt használja akkor is, ha a fiók épp nem olvasható). Az e korlát alatti kép PNG-ként megy a kek.sh-ra. Ha nagyobb, vagy a kek.sh nem fogadja, imgbb-kulccsal PNG-ként az imgbb-re küldi, ha belefér az *imgbb picture limit*-be (alapértelmezés 32 MB). Ha a PNG-t egyik sem vette át, ugyanígy JPEG-ként próbálja, a korlátba még beférő legjobb minőségben (100-tól 60-ig); egy szolgáltatás ugyanazt a képet csak egyszer kapja. Ami JPEG-ként sem fér egyik korlát alá sem, kimarad, és a napló szól róla, ahogy arról is, ha egy kép feltöltése nem sikerült.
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
* **Nem scene release** (NFO nélkül) nem tölthető fel: NFO kell – a torrentben, vagy név alapján megkeresi a pre-adatbázisokban; ha nincs, a naplóban jelzi és kihagyja a release-t.
</details>

<details>
<summary>💿 <strong>Program és Mobil</strong></summary>
<br>

* **Kategória automatikusan:** ISO / RIP / Mobil.
* Ha az NFO-ban talál linket, a leírás végére beszúrja *(kikapcsolható)*.
* **Nem scene release** (NFO nélkül) nem tölthető fel: NFO kell – a torrentben, vagy név alapján megkeresi a pre-adatbázisokban; ha nincs, a naplóban jelzi és kihagyja a release-t.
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
* **Nem scene release** (NFO nélkül) nem tölthető fel: NFO kell – a torrentben, vagy név alapján megkeresi a pre-adatbázisokban; ha nincs, a naplóban jelzi és kihagyja a release-t.
</details>

<details>
<summary>🔞 <strong>XXX</strong></summary>
<br>

* **Kategória automatikusan:** HD / SD / Imageset.
* **3 mintakép** a videó elejéről; videónál kérhetsz a videóból egy infobar képet is (*Should we create an infobar image for the movie XXX?*).
* Ha az NFO-ban talál linket, a leírás végére beszúrja *(kikapcsolható)*.
* Imageset esetén 3 véletlen képet tölt fel, és opcionálisan megkeresi a borítóképet (pl. `cover` vagy `poster` nevű fájl) az infobarhoz.
* **Nem scene release** (NFO nélkül) nem tölthető fel: NFO kell – a torrentben, vagy név alapján megkeresi a pre-adatbázisokban; ha nincs, a naplóban jelzi és kihagyja a release-t.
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
<summary>🆕 <strong>5.0</strong> – a legutóbbi kiadás változásai</summary>

### [5.0]

#### Added

- Linux version (x64, and an experimental arm64 package): a command-line AutoUpload for servers and seedboxes with the same recognition and upload logic as on Windows. Commands: setup, autoupload (systemd user service or cron), interactive, doctor, config, login, predb, detectors, skipped-torrents and a signed self-update; a Docker image is available too. See docs/linux.md
- Category detection page in the Settings: the category rules are editable detectors (name tags and file conditions) with a release tester and an editor; the settings file stores only what differs from the built-in detectors
- PreDB API settings page: the PreDB source list can be extended with the API of other PreDB sites, by hand or from an api.json file; the order and the use (Category and nuke / Category only / Off) can be set for every source
- predb.club: optional, IP-bound API key; without a key predb.club is not queried and predb.net gives the data
- Thumbnail picture's settings: thumbnail format (Automatic / Always PNG / Always JPEG), size limits for the nCore upload, kek.sh and imgbb, and an optional kek.sh API key; the whole upload request is measured before it is sent, and too big pictures fall back to JPEG
- Dolby Vision Profile 5 thumbnails without Vulkan: the colours are restored on the CPU from the Dolby Vision data of the video
- Exist check, own nCore upload: with the qBittorrent WebUI the program checks whether the torrent already seeds and adds it for seeding when it does not; before reading, a confirmed own upload is removed only from the working category and its files are kept
- A request that is already being fulfilled: AutoUpload uploads the torrent once more without the request, interactive mode asks (Skip / Upload without the request)
- Same-title games: the candidate confirmed by the NFO is chosen automatically, and the chooser has a View NFO button
- Retro platform releases (NEOGEO, Amiga, Atari, Mega-CD, Saturn, Dreamcast and others) with the platform's ROM or disc image are PC games, RIP or ISO by their files
- FFmpeg: when the download fails, a copy placed by hand in the Tools folder (or the one on the PATH) is used until the download works again
- Log out asks for confirmation

#### Changed

- The Simple interface and the Modern/Simple switch are removed: Modern is the only interface, it fits a 1280x672 working area, and smaller screens get a tighter layout. Going back to 4.x with a settings file written by 5.0 is not supported
- The category is decided locally when the file list supports the rule matched by the release name; the PreDB sources are asked only when the local decision is uncertain (nuke, pre date, genre and NFO link still come from them)
- FFmpeg: the Full/Essentials selector is removed, Windows always downloads the Full build, so HDR and Dolby Vision thumbnails always get the GPU tone mapping
- The Corrupt-Net source is removed
- Season pack length: every episode is added up, with a 30 second limit for each
- List switcher: the Ready list is shown after Save All, the Torrents list after Read
- Settings: the category detector and external service rows are switched with a toggle, and the window opens without flicker
- A failed sample and rule-violating content: Enter no longer deletes the .torrent file (the first choice is Try again and Skip for now)
- Movie/Serie settings: the translation option names the online translation services it uses
- An NFO download failure and a translation service outage are log lines, not ERROR.log entries; an NFO over 2 MiB is skipped; an NFO's port.hu or mafab.hu link and the API links are followed only to their own host
- "Still working on" appears only after a silent interval, and the orange lines get a [WARNING] tag in the log file
- Torrent processing, FFmpeg start, NFO reading and settings reading run off the UI thread, and less of the main window is repainted when the selection changes
- Bump FFMpegCore to 6.0.0, TMDbLib to 4.0.0, SharpCompress to 0.50.12, Polly.Core to 8.9.1, NJsonSchema to 11.6.2, SkiaSharp to 4.158.0 and WebView2 to 1.0.4370.26

#### Fixed

- Layout defects at 125%, 150% and 175% display scaling (drop-downs, list rows, wrapped captions), blurred rounded borders, and main window button rows of different widths
- A restored window lost the border strip at its top; the log fell apart after minimizing and some warnings were not coloured
- Update: an earlier downloaded installer that is still open no longer stops the download
- An srrDB error and an unreadable settings file are handled properly
- Steam: an empty system requirements block; itch.io: a rate-limited request is repeated with the cookie of the answer, and the limit is reported as such
- A question opening in the background belongs to the main window
- The picture right-click menus could start a second operation while another one was running on the item
- Delayed exit: the list switcher stays usable, and the Ready list is shown during the upload
- Long AutoUpload runs: the slowly growing internal lists are bounded
- FFmpeg: a package with a 256 MiB LZMA2 dictionary can be extracted, and a picture read from the FFmpeg pipe is not lost when FFmpeg exits
- A retro release with PLUS N TRAINER gets a game description; the whole Hungarian subtitle entry is highlighted
- An unreadable subfolder is reported at every processing that walks it
- More than a hundred smaller fixes found by whole-project reviews (qBittorrent, AutoUpload, secrets, categories, lock files, sessions, picture upload)

</details>

<details>
<summary>🗂️ <strong>Korábbi verziók</strong> – 4.3 … 1.0</summary>

### [4.3]

#### Added

- Several Torrents folders and several Torrent data folders can be set in the Settings (more drives): every torrent keeps its own .torrent and data location, a release found in more places can be chosen, and a disconnected drive does not stop the run
- IMDb: search by name when the database page linked in the NFO has no IMDb ID; the original title can also match the release name
- Game ID window: the NFO name is a link that opens the NFO
- Game right-click menu: Change GameID for every store when the torrent has an ID

#### Changed

- Sport releases: the Hungarian title is the sport name required by nCore's rules; a PreDB SPORTS release is a series unless something points to a movie, a dated sports broadcast is a sport event, and the IMDb linked to the release decides (no general title search for sport events)
- Values typed by hand in the infobar are not overwritten by the databases or the automatic rules
- Infobar: an original-language release without a Hungarian title gets the English title in the Original/Hungarian field; an English title completed with its own year is not a separate original/Hungarian title
- Infobar cover: a portrait image is preferred, a landscape IMDb image is only a fallback
- Title matching ignores spaces, punctuation, curly apostrophes, backticks and a leading English article
- Duration: the length of the local video file takes precedence; for a season pack or a CD1/CD2 movie the parts are added up
- Modern main window: in a bigger window every area grows proportionally and the images follow the new size
- External sources: the documented rate limits are kept (xREL, TVmaze, MusicBrainz, Open Library), timeouts, retries and jitter follow the Microsoft standard, a host that keeps failing is paused for a while, and a server error is retried 2 times instead of 5
- Release name recognition accepts +, _, & and a tracker tag, so such names also go into the description of an upload without NFO
- qBittorrent 4.1.0-4.1.3: the connection test passes without the category list
- Thumbnail caption: no video percentage or picture set number for a single image
- Bump SharpCompress to 0.50.7, UTF.Unknown to 2.8.0, Polly.Core to 8.8.1 and WebView2 to 1.0.4314.35

#### Fixed

- qBittorrent: the uploaded torrent is added with the save path of the original torrent, so it seeds even when the release was not downloaded to qBittorrent's default folder
- qBittorrent: a wrong WebUI username or password is reported as such, not as a timeout
- qBittorrent 5.3.0: the uploaded torrent is added without hash checking again
- The technical info (MediaInfo) of an upload without NFO no longer contains the full local path of the file
- The file paths in a torrent's file list and the fallback torrent name are checked to stay inside the release folder
- After saving, clicking another torrent showed the category, description and images of the saved one
- Modern interface: a window shown again after missing or wrong data (game ID, IMDb ID, movie and music info) collapsed to a few pixels

### [4.2]

#### Added

- AutoUpload: the torrents skipped for a missing category can be given one category at once - Retry skipped (no category) opens a list with multiple selection, a category drop-down, a one-off Upload selected with this category and Retry all
- Modern interface: Website and Check for updates now buttons in the main window header; the check runs even when automatic update checking is off or postponed
- NFO links: a port.hu link without IMDb gives the Hungarian and original title, the year and the proof link; the year is taken from every linked database (port.hu, mafab, TMDB, TheTVDB)

#### Changed

- Steam store requests are paced (about 190 per 5 minutes), so a long AutoUpload run no longer hits Steam's rate limit and loses the Steam data for 10 minutes
- Game search: no match rather than a wrong one - loose and one-word matches, retro and console releases and store links copied from a group's NFO template are checked; trailing scene tags (Plus N Trainer, Keygen, DIRFIX, NFOFIX) are dropped from the search name
- nCore request search: hyphenated titles are found, programs, mobile and console releases are searched by name without version and group, and a movie or series request with a different year is not linked
- Bump HtmlAgilityPack to 1.13.1 and SharpCompress to 0.50.5

#### Fixed

- Movie and series title matching ignores accents, so an accentless release name finds its accented title; an article of the searched title must also be in the found title
- A series episode got an older series with the same title from xREL; the series whose episode aired around the release date is used
- The shorter variant of an English title no longer goes into the Original/Hungarian title field
- An audio or subtitle track without a language code is named through the language table by its title, and Hungarian accents in track titles are kept
- The end of a longer number (e.g. 61850.7.3.) was taken for a series air date
- A minimized or very narrow window could fail to create the thumbnail, and an image above the pixel limit was decoded at full size

### [4.1.1]

#### Added

- AutoUpload can retry the torrents it skipped for a missing category (the PreDB may learn the release minutes after the pre) - with the new Retry skipped (no category) button on the main window, or periodically with a delay and a maximum number of tries set in the Auto upload settings

#### Changed

- The main window shows how many torrents were skipped for other reasons

### [4.1]

#### Added

- Optional API keys in the category settings - imgbb as a fallback image host when kek.sh does not answer, and a Google Books key for ebooks; an invalid key is reported once and the app continues without it
- Music without an embedded cover gets its album cover from MusicBrainz and the Cover Art Archive
- Every external request works behind a system or corporate proxy (Windows sign-in for NTLM/Negotiate proxies), including the Epic store and NFO downloads; local network addresses bypass the proxy
- More categories are recognized from the release name and the torrent's files, and non-original releases are categorized by the nCore naming rules
- The nCore exist check runs before the PreDB lookup, so a torrent already on nCore is skipped without PreDB requests
- Without a TMDB API key the app asks whether movie and series uploads should continue without TMDB; AutoUpload continues without TMDB when the key is invalid
- Tab / Shift+Tab steps through the dialog fields in on-screen order
- The qBittorrent Done and Working categories are chosen from a drop-down list of the client's categories
- Progress bars show that work is ongoing (a shimmer, and a moving bar when the size is unknown)
- A fresh install starts with the Simple interface when the Modern window does not fit the screen

#### Changed

- The installer is about 17 MB instead of 67 MB: MultiUploader runs on the .NET 10 Desktop Runtime installed on the computer; if it is missing, the installer downloads and installs it from Microsoft once, and Windows Update keeps it up to date
- Ebooks fall back to Open Library when Google Books has no data
- Update, FFmpeg, MediaInfo and kek.sh transfers retry on temporary server errors; FFmpeg is downloaded from gyan.dev when GitHub does not serve the package
- A source that keeps failing is written to ERROR.log once; a single failure is not
- Framed NFO links broken across lines are joined
- The Light/Dark row is hidden when the Simple interface is chosen
- Bump Microsoft.Web.WebView2 to 1.0.4258.31

#### Fixed

- Epic Games Store: the name search works again, and newer Epic products get their description, images and system requirements; when a game store fails, the other stores are tried in the search order
- A DLC release always gets the data of its base game; a collector's edition marker no longer stops the game search
- Mafab series without a year are found, and the port.hu year check works again
- The log stays scrollable during a delayed exit; the description no longer comes up fully selected
- The Corrupt-Net nuke check found nothing
- The qBittorrent automatic setup kept asking for qBittorrent.ini when qBittorrent runs with an empty --profile=
- A non-disc release in the DVDR PreDB section (e.g. a magazine DVD) was taken for a movie
- Drop-down lists flashed when their items changed; open windows did not fully follow a live light/dark switch
- The MultiUploader comment was missing from a torrent when another program briefly held the .torrent file

#### Security

- The browser nCore login no longer sends the visited addresses to SmartScreen; the saved upload error page also hides the nCore API token

### [4.0]

#### Added

- Modern interface - themed controls, a card layout, Settings with a side menu, designed dialogs and a dark mode that switches without a restart; the Simple interface can still be chosen with the Interface switch in Settings
- The interface language is chosen in Settings from `language_<code>.json` files
- qBittorrent WebUI is set up automatically from Settings; the WebUI and the watch folder mode can be switched without Clear Settings
- Update installers are verified with a publisher signature before they start, on both interfaces (AutoUpdater.NET removed)
- A manually given IMDb ID can be saved to the static IMDb IDs
- Answered prompts are remembered across re-reads and ID or category changes, including the Movie/Series question
- Manual category selection asks for every release
- Removing a torrent from the list asks for confirmation; Tab / Shift+Tab steps through the active list in a circle; saving keeps the reading order
- Ebook sample images are taken from the text pages
- The IMDb plot is the last fallback for the description

#### Changed

- Runs on .NET 10; the installer brings its own runtime, so no separate .NET install is needed
- HEVC thumbnails are decoded on the GPU; HDR and Dolby Vision thumbnails are tone-mapped
- Faster torrent hashing with one sequential reader and parallel hashers; the Corrupt-Net lookup and the upload image preparation run during waits
- GOG system requirements without empty blocks, addon releases uploaded as updates; symbol-bulleted store paragraphs become a BBCode list
- The sample size limit is set in MB instead of GB
- The log window shows only the time and a dot separator before each line
- The rule-required parts of an upload without NFO stay on regardless of the switches
- An exhausted Google Books daily quota is no longer retried for a minute per ebook; the host is skipped until the quota resets
- An unreachable nCore in the settings check is no longer written to ERROR.log

#### Fixed

- Windows are scaled correctly across monitors with different DPI
- Includes the 3.6.1 fixes: the main window stays responsive while FFmpeg is installed and while images are processed
- The exist check again removes the same-name torrent from any category
- Every Hungarian letter of the nCore rank is read correctly
- Overlapping and squeezed dialog layouts
- The findings of two full code reviews (data safety, lifecycle, security and correctness)

### 3.6.1

#### Changed

- The last version for .NET Framework 4.8; the next version runs on .NET 10
- The previous nCore browser login profile is deleted in the background when the login window opens

#### Fixed

- The main window stays responsive while FFmpeg or the MediaInfo CLI is being installed
- Screenshots, thumbnails and cover images are processed off the UI thread, so the main window no longer freezes during reading and uploading

### [3.6]

#### Added

- itch.io and Big Fish Games support - a game is imported from its store link (never by a name search); a Big Fish link for the other platform is swapped to the release's Windows or Mac version
- itch.io and Big Fish search links in the game URL dialog
- Epic release group list in the game search settings; the message that blocks the save names every group listed for two stores
- "Search only on Epic" and store-order search types (Steam → GoG → Epic, GoG → Steam → Epic, Epic → Steam → GoG); every store is searched at most once per release
- The category group is decided from the release name and the torrent's files before the predb chain (music videos, MDVDR/MViD, XXX releases with a full date, retro console tokens, packed eBook releases)
- Every categorized torrent is checked for a nuke on Corrupt-Net, and its section is the last category source when every predb site fails
- A non-scene upload of an IMDb sports broadcast unknown to TVmaze (e.g. UFC) is uploaded as a sports event
- The app reconnects by itself when the network comes back; AutoUpload retries the connection and switches itself off after the Max reconnect attempts setting
- The video snapshots are taken concurrently; Parallel ffmpeg snapshots setting (1-8, default 3) on the Thumbnail picture settings

#### Changed

- Faster connections on every network: IPv4 is used where it is reachable instead of waiting 21 seconds on a broken IPv6 path, unresponsive server addresses are skipped, up to 8 connections per host, TLS 1.3 where Windows supports it, and a fast connection failure of a GET request is retried once
- Infobar English title: the TVmaze/TMDB English name comes before the IMDb primary title (Broken Lives instead of Kirik Hayatlar); a foreign release without a Hungarian title keeps its original title in the Eredeti/magyar field
- Fewer requests: the Hungarian and English TMDb data are requested together, the decoded torrent and NFO are reused, downloaded images are cached, and the nCore request page is searched once per release name
- An unknown predb section is a normal miss instead of a red log line; a gyan.dev checksum outage is no longer written to ERROR.log
- The rate-limit line of the log file names the release that triggered it; stack traces no longer contain build machine paths

#### Fixed

- A torrent whose comment already carries the MultiUploader signature is no longer rewritten on every read
- With the exact-only request setting a Linux or Mac release could match the Windows request
- An unnuked release was offered for removal as nuked (Corrupt-Net, predb.club)
- The game thumbnail arrows were enabled when the store had no other picture to step to

### [3.5]

#### Added

- Epic Games Store support - a game is imported from its store link or slug with full metadata, and a store search runs when there is no link
- Epic search link in the game URL dialog, next to the Steam and GOG ones
- The infobar titles (English, Hungarian, original) and the IMDb title search come from the IMDb GraphQL API; the nCore imdb_movie helper is only a fallback
- An IMDb id that comes from another database is verified against IMDb itself; an id from the NFO or typed by hand stays final
- API responses are cached for the session, so the same data is not queried twice during a run
- Long category reads report their progress periodically
- The Settings form shows a loading indicator during the exist check that runs before a read

#### Changed

- Oversized kek.sh screenshots are uploaded as high-quality JPEG instead of being dropped
- Images above the pixel limit are resized instead of rejected
- NFO database links are the primary source, dropped only when their title is foreign to the release
- Game search: punctuation-free similarity, never a demo, the patch notes link of the loaded game, Steam apps only
- The HTTP retry policy was rewritten on Polly v8 and honours Retry-After
- A TMDb HTTP error counts as a miss instead of an ERROR.log entry
- The "Still working on" log line pauses while a modal form waits for an answer; the game ID request labels are left-aligned
- Interlaced video is read from the ffprobe field_order (FFMpegCore 5.5.0)
- Bump FFMpegCore to 5.5.0, Polly.Core to 8.8.0 (instead of the Polly shim package) and xunit.v3 to 4.0.1

#### Fixed

- The infobar English title no longer carries the network name of a show (Dateline NBC to Dateline), and the same title no longer fills two infobar fields
- Right-click on an already selected torrent no longer reloads its images
- An unknown ffprobe video size classified the release as SD
- The qBittorrent test overwrote the result icon of the authentication test
- Left-over Hungarian and incorrect English UI and log strings
- Fixed six findings of a full code audit: the log link cache grew without a bound, an unreadable torrent threw instead of skipping the sample, a single-file torrent's stored path was resolved wrongly, the error log did not redact api_key=, a corrupt secret swallowed every exception, and an abandoned single-instance mutex crashed the start

### [3.4]

#### Added

- Browser login in Settings - the nCore cookie, passkey and API token are filled in automatically (the WebView2 runtime is installed on demand)
- Hungarian plot from mafab.hu and JustWatch; JustWatch moved to its GraphQL API (the old lookups no longer found anything)
- Sports events are recognised (TVmaze Sports shows, PreDB section) and uploaded to series categories, with the infobar filled in per the nCore wiki
- Non-scene (NFO-less) uploads are looked up on TVmaze, IMDb and TMDB too; a release identified as a movie by a database id becomes a series when TVmaze knows the show
- The disc image category (HD/DVD/DVD9) and the music category (MP3/lossless) are decided from the files; a lossless release without real lossless files is skipped
- Delayed Exit option on the exit confirmation - the app closes by itself once the running read, upload or torrent creation finishes
- Add/Change genre in the right-click menu for ebook and music torrents
- AutoUpload checks for updates periodically during long runs (Check for updates every N hours, default 24)
- Every text the app displays is translatable through translation.json; lines left in English also receive later English corrections
- Automatic piece length goes up to 16 MiB, 32/64/128 MiB can be chosen manually (with a caution note)
- Added Microsoft.Web.WebView2 1.0.4191.47

#### Changed

- The Would upload as preview shows the resolved category (e.g. Movies HD)
- Samples are recognised by their Sample/Minta folder; a single-file release is moved into a folder named after the file
- Game search finds names that write + as Plus and shortens update/trainer names; a store title with a different sequel number is refused
- Movie/series matching leaves a release unmatched rather than accepting a doubtful candidate
- The torrent creation progress dialog is modal and can be minimized
- The connection test validates the passkey from the profile page instead of downloading a torrent
- Settings are validated live (nCore domain, qBittorrent WebUI address, folders); a secret that cannot be decrypted is kept instead of being overwritten, and settings.json is written atomically
- An infobar picture or screenshot that cannot be downloaded is left out with a warning instead of failing the whole upload
- Clearer nCore error messages (expired cookie/token, rate limit, server error with its code)
- Installer: correct version number, asks to close the running app, always removes previous versions (including the old MSI installs)
- Performance: each torrent is decoded once per release, fewer folder walks, one AutoUpload timer across reconnects
- Replaced F23.StringSimilarity, LazZiya.ImageResize, Syroot.Windows.IO.KnownFolders and TvMaze.Api.Client with built-in code
- Newtonsoft.Json.Schema replaced by NJsonSchema 11.6.1 (MIT license)
- Bump SharpCompress from the unlisted 1.0.0 build to 0.50.4

#### Fixed

- Dialogs: long release names wrap instead of being cut off or pushing the window off the screen, controls are centered, texts are no longer clipped
- Tab no longer moves the focus between controls, and forms open without a fully selected text box
- Fixed AutoUpload hanging on a message box, not stopping after deciding to skip a release, and releasing the locks of saved items too early
- Fixed single-file torrents being deleted during the NFO search and a wrong upload success detection
- Fixed many category, genre, infobar title, TMDB/TVmaze and game lookup issues found by a full code audit
- Reliability: every external tool call has a timeout; settings, NFO, torrent and tool files are written through temp files; a stale temp.lock left by a crash is removed; the log no longer corrupts non-ASCII text and the newest log archives are kept

#### Security

- NFO links and every redirect are validated (no private/loopback addresses), download and archive sizes are capped, API keys and the passkey are redacted from the error log, the downloaded MediaInfo CLI and WebView2 installer are verified before running

### [3.3]

#### Added

- Automatic sample thumbnails for ebooks (PDF, EPUB, CBZ, CBR, FB2, MOBI, AZW, AZW3, PRC, DOCX, XPS, OXPS, TXT, HTM, HTML)
- MOBI/AZW/AZW3/PRC ebooks also set the infobar image from the file's embedded cover
- Nuked torrents now show a dedicated nuke icon
- Interlaced video is now detected and marked (1080i) in the upload title
- Added 11 additional language name mappings
- Added passkey validation to the connection test
- Added a warning log when an animated image is selected as the infobar picture

#### Changed

- AutoUpload settings now validate skip-option values, pruning invalid ones
- Blockquotes are now stripped from Markdown descriptions too
- The "Too many requests" retry log line now names which site is rate-limiting
- Centralized UI text into one place; small explorer.exe/URL/Auth fixes
- Cleaned up redundant audio/subtitle stream labels
- Re-enabled the torrent creation progress bar, now with real cancellation support
- Rewrote the FFmpeg auto-downloader to use the GitHub Releases API with dual hash verification
- Switched translation to GTranslate with automatic fallback and caching
- All auth errors are now logged during Test Connection too
- Better handling of a mistyped nCore username or invalid domain
- qBittorrent WebUI: torrents are now sent as a file instead of by URL

#### Fixed

- Fixed the found-request name link in the log unreliably jumping to/selecting the matching item, including a case where it could leave both lists selected at once
- Fixed NFO URL extraction truncating URLs that contain accented/non-ASCII characters or other valid URL symbols (parentheses, brackets, etc.)
- Selecting an already-selected item in the list no longer redundantly re-fetches/re-renders its data
- Fixed a NullReferenceException in Logger.LogToForm when the form isn't available yet
- Fixed the thumbnail percentage display for movie/serie thumbnails
- Read/upload controls now stay disabled for the entire duration of a read
- Fixed the IMDb ID cache never actually persisting; added 429 backoff and a rate-limit cooldown for hosts that keep throttling
- Fixed an NFO line-ending bug that truncated wrapped URLs
- Settings dialog now only asks once whether to keep changes when closing
- Fixed a NullReferenceException when testing the connection with an invalid cookie pass
- Fixed dynamic content being lost due to the localization system
- Fixed localization overwriting runtime values set by Load handlers
- Fixed AutoUpload using the description template even for empty uploads
- Fixed 401/403 authentication errors being silently swallowed

### [3.2]

#### Added

- New feature: release-group-specific install info overrides
- New setting: disable IMDb/TVmaze/TMDB search entirely, and always ask for Movie/Series category
- AutoUpload: new option to upload a game empty when no game link is found
- UI text is now community-translatable
- Installer is now available in multiple languages

#### Changed

- Recognize language packs more reliably in search value/update matching
- Force TLS 1.2 on outgoing requests; fixed a null-reference in GOG changelog parsing
- MediaInfo.exe is now launched directly instead of via PowerShell hosting
- Audio/subtitle track titles now have accents stripped for normalization
- Rewrote media analysis on top of FFMpegCore instead of Xabe.FFmpeg/NReco.VideoConverter
- Fetch TMDB data with append_to_response instead of separate endpoint calls (fewer requests per torrent)
- qBittorrent client now reuses its session instead of logging in on every call
- Now reusing a single shared HttpClient instead of creating a new one per request
- Music torrents are now decoded once per release instead of repeatedly
- Video file search now does 1 directory walk instead of 4
- Increased the regex cache size (94 patterns vs. the built-in 15-slot cache)
- Log file's daily header check and old-log archiving now run once a day instead of on every line
- Bump HtmlAgilityPack from 1.11.72 to 1.13.0
- Bump Polly from 8.5.1 to 8.7.0
- Bump MonoTorrent from 2.0.7 to 3.0.2
- Bump ReverseMarkdown from 4.6.0 to 6.2.1
- Bump F23.StringSimilarity from 5.1.0 to 7.0.1
- Bump UTF.Unknown from 2.5.1 to 2.7.0
- Bump Xabe.FFmpeg.Downloader from 5.2.6 to 6.0.2
- Bump TMDbLib from 2.2.0 to 2.3.0

#### Fixed

- Fixed XXX cover picture upload
- Fixed saved torrents' request ID
- Fixed newlines in Movie/Serie description
- Fixed several Movie/Series lookup bugs: wrong endpoint used for alternate titles on some branches, year filter throwing on dateless matches, last TMDB match always picked when no IMDb ID was found, missing flag when the IMDb ID came from TMDB, language code compared against country code
- 429 Too Many Requests responses were never actually retried (and got logged as real errors)
- A single shared 30s timeout could cut off an entire retry chain
- nCore cover image could get overwritten by a smaller TVmaze/TMDB image
- Fixed a memory leak in the log window (torrent name/ID links no longer pile up as controls)
- Fixed AutoUpload getting stuck after an exception instead of resuming on the next cycle
- Fixed 3 range/index calculation bugs (e.g. episode range/gap detection)
- Fixed several swallowed NullReferenceExceptions caused by missing null checks
- Fixed 4 cases of swapped/mistyped variable references
- Fixed a Bitmap handle leak, a stack-trace-losing rethrow, and a file write that didn't truncate old content
- TMDbClient instances were never disposed, accumulating over time
- Fixed screenshot large-file counting and a missed folder scan
- Fixed a bias in random picture index selection
- Fixed 2 bugs in the non-TMDB search branches (an nCore 404 wrongly logged as an error; a swallowed NullReferenceException in the JustWatch lookup)
- Fixed several Installer.iss bugs; the installer is now built (and translated) in CI too
- Fixed a PowerShell injection risk and broken TMDB genre building
- Fixed FFprobe output being read with the wrong codepage for accented filenames

#### Security

- Sensitive settings (API keys, passwords) are now encrypted with Windows DPAPI instead of stored in plain text

### [3.1]

#### Added

- Implement a MediaInfoHelper to get up-to-date MediaInfo version
- New feature: generate infobar pic from XXX movie

#### Changed

- Update builtin MediaInfo to v24.12
- Update Logger method to maximize the entries (50 in form)
- Bump Polly from 8.5.0 to 8.5.1
- Filter setup files when AutoUpload is running
- Validate year variables in Movie/Serie category
- Improve otherSubtitleInfos
- Improve Steam & GoG game search APIs
- Exclude Polly's TimeoutRejectedException
- Processing of all links in NFO, in the game category
- Use HttpClient instead of WebClient
- Now Auth test also test the nCore API token

#### Fixed

- Fixed port.hu url duplicate at infobar
- Fixed filtering non-latin characters
- Fixed log dates & log to file
- Fixed empty Audio/Subtitle streams at description
- Fixed Controls' state when AutoUpload mode enabled

### [3.0.2]

#### Added

- Implemented AutoUploadSkipList at settings

### [3.0.1]

#### Fixed

- Hotfix serie category

### [3.0]

#### Added

- New feature: AutoUpload! **(Since it cyclically polls the contents of the folder, it is possible that the antivirus will give you a false alarm!)**

#### Changed

- Optimize CreateTorrent method
- Check if an NFO file exists in the torrent file. If it doesn't, recreate it
- Rewrite the ExistChecker method
- Exclude bad torrent file, and remove it
- Bump HtmlAgilityPack from 1.11.64 to 1.11.72
- Bump Polly from 8.4.1 to 8.5.0
- Bump QBittorrent.Client from 1.9.23349.1 to 1.9.24285.1

#### Fixed

- Fixed music description if performers more than one
- Fixed a mistake in the request search
- Fixed form start positions
- Fixed the UpdateTorrentInfo() method

### [2.9]

#### Added

- Implemented a new method that checks for empty (zero-byte) files in torrents
- Implemented a new method that checks if a series is incomplete, then pops up a warning

#### Changed

- Improved GogGame data model handling
- Rewrite the ExistChecker method
- Error logging for 502 Bad Gateway errors has been turned off
- Updated MediaInfo CLI to 24.06

#### Fixed

- Fixed a mistake in the request search
- Fixed the bookware category in predb
- Fixed the UpdateTorrentInfo() method

### [2.8.3]

#### Added

- Implement new feature what search local file in NFO

#### Changed

- Set application icon
- Show exist form instead of warning message when app is already running
- Get url from NFO in game category when upload as empty
- Requests: check Linux or Mac in request titles - match with game type
- Remove music description if cannot get any data from files
- Improve post to kek.sh
- Get the best quality picture from GOG api
- Ignore country code in stream (Audio/Subtitle) title
- Updated dependencies - [ReverseMarkdown from 4.3.0 to 4.4.0], [Newtonsoft.Json.Schema from 3.0.15 to 3.0.16], [Polly from 8.3.0 to 8.4.0], [Autoupdater.NET.Official from 1.8.5 to 1.8.6], [HtmlAgilityPack from 1.11.59 to 1.11.61], [TMDbLib from 2.1.0 to 2.2.0]

#### Fixed

- Fix torrent create form
- Fixed torrents with multiple NFOs

### [2.8.2]

#### Fixed

- Fixed the error when there are several soundtracks, but one of them is Hungarian

### [2.8.1]

#### Added

- Add open TechInfo file button (same as Open NFO) it uses windows default notepad.exe if notepad++ is missing
- Add RetryPolicy to GetImdbInfoAsync

#### Changed

- Updated MediaInfo CLI to v24.01.1
- Check for nukes and exits before reading

#### Fixed

- Fixed Flurl.Http.FlurlHttpException in TVmaze API
- Fixed url in GoG changelog
- Fixed non-release infobar
- Fixed music performer value in description

### [2.8]

#### Changed

- Exclude translatedOtherStreamInfo if it same as AudioInfo or SubtitleInfo

#### Fixed

- Fixed settings changed checker
- Fixed html headings

### [2.7.5]

#### Added

- Option to turn off upload with mediainfo
- Added new feature what allow to upload music/clip with mediaInfo

#### Changed

- Find and replace three or more newlines with a maximum of two
- Check movieTitle and torrent's name missmatch

#### Removed

- Removed useless translate requests

#### Fixed

- Fixed sample create method
- Fixed MainForm torrentInfo's after upload terminated

### [2.7.4]

#### Fixed

- Fixed duplicated "forced" string in subtitle info
- Fixed subtitle's title has bad character set
- Fixed CreateTorrents form

### [2.7.3]

#### Added

- Add files to torrentCreate form
- Implement DataModel's Identification (for better search)

#### Changed

- Improve IsEbookFromTorrentAsync method
- Improve IsTorrentContainsOnlyMediaFile method
- Check if UserProvidedUploadTitle is contains MovieTitle
- Check fileStream is exist before ask a question to download
- Check NFO's & Torrent's size at read
- RequestGameURL resize form by torrentDirectoryPath.Length
- Exclude Menu info from series
- Exclude HttpStatusCode.Forbidden from error log

#### Fixed

- Fixed AddCommentToTheTorrentAsync method
- Fixed RequestExtraInfo when user wanna delete something

### [2.7.2]

#### Added

- Add a request form if language is missing

#### Changed

- Dont get steaminfos again after isImdbIDChanged

#### Fixed

- Fixed UserProvidedUploadTitle when hun title found
- Fixed RemoveItemAfterItFound method
- Fixed duplicate requestMovieInfos form when imdbIDChanged
- Fixed some null exceptions

### [2.7.1]

#### Added

- Add new method what count mediafiles without sample
- The user can specify the category in RequestMovieInfos form

#### Changed

- Accept imdbID in RequestMovieInfos form
- Check if userProvidedURL is valid url at RequestMovieInfos form
- Improve IsTorrentContainsOnlyMediaFile method (it will check the local files exist)

#### Removed

- Removed MediaInfo.Wrapper, use Xabe.FFmpeg instead

### [2.7]

#### Added

- Add AppBundle to InstallInfo method (MacOS)
- Add "BOOKWARE" to program instead of ebook
- !!!ready to upload movie/serie with mediainfo!!!
- New settings options in Movie/Serie Uploader

#### Changed

- Update isFixOrUnlockerRegex with 'lang pack'
- Read .torrent & NFO files directly to the memory instead of a local reference
- Ask subtitle language if it included in the torrent

#### Fixed

- Fixed Auth test with comas
- Fixed Unleashed's setup file

### [2.6.4]

#### Fixed

- Whoops fixed regex in gameCategory

### [2.6.3]

#### Changed

- Improve TranslateString with auto lang detection
- Translate genre only where needed
- Adjust RequestMediaInfoLanguage form again (meh...)
- Changed ExactRequestSearch to NotJustAnExactSearch (it update the settings.json so you should update your settings)

#### Fixed

- Fixed XrelAPI's "rating" variable (int to double)
- Fixed IsRequestValid method

### [2.6.2]

#### Added

- Implement new Feature: TranslateLanguageWithGoogle, default: false

#### Changed

- Improve RequestMediaInfoLanguage methods
- Little code refactoring

#### Fixed

- Fix RequestMediaInfoLanguage form layout

### [2.6.1]

#### Changed

- Bump QBittorrent.Client from 1.9.23340.1 to 1.9.23349.1

#### Fixed

- Whoops fixed log textbox colors

### [2.6]

#### Added

- Add "TRAiNER" string to filters
- Implement xREL API (category and imdbID searches)

#### Changed

- Read stored files from Torrent file
- Improve setupFileSearch method if only one executable file found
- Update FoundMoreSetupFileChooser form
- Remove the exist desktopShortcut before install
- Update MediaInfo.dll to 23.11
- Updated dependencies to the latest versions

#### Fixed

- Fix if nothing selected for torrentCreate

### [2.5]

#### Added

- Add UploadTimeout (60s)
- Add new feature: able to select multiple value for undo/saves
- Add BallonNotification when program is minimized
- Add request search for ebook's title

#### Changed

- Remove any space from Releasename at exist check
- Get changelog from gogAPI if changelog.txt missing
- Validate Image what user selected
- Remove whitespace in game descriptions

#### Fixed

- Fixed gameapibroken log message
- Fixed NotificationFlash when foundTorrentsListBox is empty
- Fixed RemoveFirstAndLastComa method
- Fixed inappropriate game ID

### [2.4.1]

#### Added

- Added new MobileURLRegex

#### Fixed

- Fixed if any game api broken

### [2.4]

#### Added

- Add BOOKWARE to predbEbookCategory
- Add ClickAble link when rls already exist

#### Changed

- Update MediaInfo.dll to 23.09

#### Removed

- Removed Timeout error logging

#### Fixed

- Fix SetupFileSearch
- Fix if ImdbID missing but NFO has hun url

### [2.3.7]

#### Fixed

- Fixed game description after GameID removed
- Fix MusicClip release's category

### [2.3.6]

#### Added

- Implement new Feature: get NFO from srrdb
- Add NotificationFlash when form not active
- Add ToolTip for selectedFolders

#### Changed

- Improve category definition
- Improve Imageset CoverPicture getting

#### Fixed

- Fix blank header picture in Clip category
- Fix read buttons state

### [2.3.5]

#### Changed

- predb.de changed to predb.net

#### Fixed

- Fixed some tipos
- Fixed some cases when game category changed to console

### [2.3.4]

#### Added

- Add flashing when got some error in upload
- Add error message in TorrentCreate progress

#### Fixed

- Fixed TooLongPath exceptions
- Updater fixed - The previous version (2.3.3) throws an error when searching for a new version.

### [2.3.3]

#### Added

- Add existCheckBeforeReadIsFinished to Form's exit check
- Add flashing when app is minimized

#### Changed

- Check if program already running
- Improve waitInSecondsBetweenUpload methods
- Change retryPolicy -&gt; except InternalServerError (it fixes predb.de errors)

#### Fixed

- Fixed deadlock when files to be deleted are in use

### [2.3.2]

#### Added

- Add error string when found movie, but TMDB Api key is invalid
- Add checks for video files if category is movie
- Add checking to readProgress when form closing
- Implement new searchType - Search by release groups
- Get imdbID and hungarian plot from port.hu

#### Fixed

- Fix upload button state when torrent already exist
- Fix Thumbnail 3 image open
- Fix updateChecking radio button state
- Fix CheckRequestIsValid method

### [2.3.1]

#### Added

- Added predb.club as a new pre site
- Added check to qBittorrentWebUIAnswer's is valid
- Added lossless file check in Music category
- Added new feature: able to open every Thumbnails
- Implement Exist check options (Right click)

#### Fixed

- Fixed predb search query with a backup query
- Fixed headerPictureBox ContextMenu

### [2.3]

#### Added

- Implement an Update checker

#### Changed

- Get genre and music infos with MediaInfo is success
- Get ImdbLength from MediaInfo
- Trim last '/' char from OtherMovieDatabaseURL

#### Fixed

- Fixed music description

### 2.2.2

#### Added

- Add nCoreDomain to settings form
- Added music description
- Implement new settings form for Apps, Ebooks, Musics etc

#### Changed

- Improve request search with category match (exclude completed requests)
- Correct otherDatabase url where hun title came from
- Update MediaInfo DLL to v23.03

#### Fixed

- Fixed createTorrents button state
- Fixed null or empty genre in music
- Fixed error exclamation mark when reconnect
- Fixed IsSteamGame or IsGogGame states
- Fixed Hungarian category when MediaInfo lang is null
- Fixed NumericUpDown text changed by user not triggered
- Fixed PictureBoxContextMenu items at popup

### 2.2.1

#### Added

- Implement GenerateScreenshotsToDescription method
- Implement Undo function
- Function: able to set maxTries in bad pic detection

#### Fixed

- Fixed qBittorrentState method

### 2.2

#### Added

- GetAudioStreamAndSubtitles from videoStream
- Add wmv file extension
- Add new settings option - Audio/Subtitle
- Implement multi season request search
- Add FFMpegConverter convertSettings to fix some rare error
- Implement TorrentCreate form

#### Changed

- Update GetInfoFromTvmaze method
- Prevent pure black thumbnails
- Validate settings with jsonSchema

#### Fixed

- Fix game pictures if screenshots is null
- Fix MusicOrEbookGenre starts with dot
- Fix JustWatchAPI multiple imdbID-s

### 2.1.4

#### Added

- Add ExitConfirmation to settings

#### Changed

- Trim movie/serie Descriptions

#### Fixed

- Fix too long path

### 2.1.3

#### Changed

- Check WebContent if exists before upload

#### Fixed

- Fix tvmaze hun title

### 2.1.2

#### Fixed

- Fixed imdbID when already found in NFO

### 2.1.1

#### Changed

- Replace first dot char in MusicOrEbook genre string
- Search tvmaze url in nfo to get hun title
- Search movie database urls only once per movie

#### Fixed

- Fix tmdb api check in settingsvalider

### 2.1

#### Added

- Check ImdbID is exist
- Add Warning message if foundTorrents listbox has value
- Implement hungarian title from tvmaze's akas
- Add able to skip/ignore tmdb error without reconnecting
- Implement JustWatchAPI to search imdbID

#### Changed

- Improve ImdbSuggestionAPI search
- Search tmdb url in NFO
- Improve errorLogger with version number
- Refactor webclients
- Check WatchFolder permissions and add log messages
- Rewrite MovieAndSeries category's logic

#### Removed

- Remove useless errorloggers

#### Fixed

- Fix button states
- Fix NullReferenceException in Attributes["data-ds-appid"] (Game category)
- Fix GetSearchValue trim last whitespace char
- Fix Bluray disk's category
- Fix rightClick menu when check in progress
- Fix tvmaze GetShowAkasAsync method
- Fix tmdbSearch with imdbID
- Fix if tmdb is ignored

### 2.0.1

#### Changed

- Updated TMDbLib to 2.0

#### Fixed

- Fix RenameTorrentFiles

### 2.0

#### Added

- Implement SrrdbAPI
- Able to choose another thumbnails in movie/serie category
- Add thumbnail chooser for XXX Videos
- Implement able to add custom requestID
- Add XXX coverimage with CustomInfoBarImage
- Implement Movies & Series & Games changeID
- Implement XXX Imageset search for cover pic
- Add random XXX coverpicture if nothing found with keywords
- Implement ThumbnailStep in movie settings

#### Changed

- Improve searchTypeAutodeterminate
- Search year at port.hu and use it as criteria
- Improve AddOrChangeImdbID - checks for valid imdbID

#### Fixed

- Fix RequestSearchString
- Fix SetButtons method, change selectedIndex to selectedItem
- Fix steamGame verificationText
- Fix game search if game object is null
- Fix tmdbAPI error message
- Fix getSearchValueRegex
- Fix IsNFOContainsGameURL to determinate category
- Fix NullReferenceException at SearchGameWithNameOnSteam
- Fix: movieCategory - handle WebException NotFound & BadRequest

### 1.7

#### Added

- Add search for port.hu url as other database
- Add more predbcategories (ask me if more needed)
- Implement GetEbookTagsByReleaseName
- Create errorHTML for every errors
- Add ebook verification url to the desc
- Implement verification url prop to every possibilities

#### Changed

- Try to optimize large imageFiles again
- Improve Checks for port.hu url
- Change error color to red and regular to green

#### Fixed

- Fix XXX category log messages
- Fix Thumbnail settings
- Fix multiSeriesPack's nfo
- Fix ebook category InforbarImage

### 1.6.7 / 1.6.6

#### Changed

- Check redicteredURL is valid

#### Fixed

- Fixed faulty negation

### 1.6.5

#### Added

- Implement CheckOtherMovieDatabaseURL (priorize port.hu or mafab from NFO)
- Able to change Thumbnail positions
- Add new regex what match with XXX-IMAGESET

#### Changed

- Update game category where localfile was used
- Optimize some ImageOperations & Log to XXX

#### Removed

- Remove XXX required thumbnails

#### Fixed

- Fix saveAllButton state
- Fixed Movie category - tmdb search

### 1.6.4

#### Changed

- Check resolutionMatch is valid int
- Check XXX thumbnails before save

#### Fixed

- Fix predbCategory is null
- Fix predbCalls

### 1.6.3

#### Added

- Added predb.de for backup site
- Implement RemoveTorrentAfterUploadFailed method
- Add MessageBox Icon to uninstaller

#### Changed

- Update resolutionRegex
- Using await instead of .Result
- DownloadStringWithPolly - async
- AutoSize RemoveExistTorrent form

#### Fixed

- Fix yearRegex and MovieTitle

### 1.6.2

#### Fixed

- Fix when predb.ovh is down

### 1.6.1

#### Added

- Add GetVerificationlinkFromNFO to XXX category
- Implement Torrents.IsImageFromTorrent instead of Files
- Implement CheckUploadProgress method

#### Changed

- Improve dateRegexInSeries
- Handle if game categorized as movie
- Check movieYear property is valid
- Improve nCore API Search query string
- Music Cover primary is the FileSource
- Improve predb API Search query string

#### Fixed

- Fixed foundGame's name
- Fix same torrents with different names
- Fix error if Directory isnt exist
- Fix Lock() method null exception

### 1.6

#### Added

- Add GetVerificationlinkFromNFO to XXX category
- Store ExistCheck and AnonymousUpload states in settings

#### Changed

- Using torrent's stored files instead of local files
- Handle if game categorized as movie
- Check movieYear property is valid

#### Fixed

- Fixed dateRegexInSeries
- Fixed same torrents with different names
- Fix error if Directory does not exist

### 1.5

#### Added

- Add Movie&Series category null checks
- Implement better webClient tries
- Implement tinyurl reverse engineering

#### Changed

- Check if file locked by another process

#### Fixed

- Fixed predb.ovh API 429 error
- Fix thumbnail arrow buttons after reset
- Fix Steam/GoG ID when its 0
- Fix GetVerificationlinkFromNFO - NullReferenceException
- Fix OtherMovieDatabaseURL
- Fix StripNameString method if object is null
- Fixed some typo

### 1.4

#### Added

- Implement Custom Image upload (right click)
- Implement create torrent before read
- Implement RequestMovieTitle method if movie title would be empty
- Implement new Feature: AlwaysAddReleaseNameToDescription (settings)
- Added TimeOut in qBittorrentClient

#### Changed

- Improved request search

#### Fixed

- Fixed GOG API data pulls
- Lot of other fixes...

### 1.3

#### Added

- Added tests for TMDB API Key

#### Changed

- Stored log messages to separeted class

#### Fixed

- Fixed Tools' directory

### 1.2

#### Changed

- Code clean up
- Changed Bencode.NET to MonoTorrent

#### Fixed

- Some bug fixes

### 1.1

#### Fixed

- Many bug fixes

### 1.0

#### Added

- Initial release

</details>

[4.3]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/4.3
[4.2]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/4.2
[4.1.1]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/4.1.1
[4.1]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/4.1
[4.0]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/4.0
[3.6]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/3.6
[3.5]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/3.5
[3.4]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/3.4
[3.3]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/3.3
[3.2]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/3.2
[3.1]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/3.1
[3.0.2]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/3.0.2
[3.0.1]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/3.0.1
[3.0]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/3.0
[2.9]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.9
[2.8.3]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.8.3
[2.8.2]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.8.2
[2.8.1]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.8.1
[2.8]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.8
[2.7.5]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.7.5
[2.7.4]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.7.4
[2.7.3]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.7.3
[2.7.2]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.7.2
[2.7.1]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.7.1
[2.7]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.7
[2.6.4]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.6.4
[2.6.3]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.6.3
[2.6.2]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.6.2
[2.6.1]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.6.1
[2.6]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.6
[2.5]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.5
[2.4.1]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.4.1
[2.4]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.4
[2.3.7]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.3.7
[2.3.6]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.3.6
[2.3.5]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.3.5
[2.3.4]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.3.4
[2.3.3]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.3.3
[2.3.2]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.3.2
[2.3.1]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.3.1
[2.3]: https://github.com/MultiUploader/MultiUploader.github.io/releases/tag/2.3

<br>

## 📜 Licenc

A program **ingyenes**, a telepítőt a [Releases](../../releases/latest) fülön találod. A forráskód nem nyilvános.

Licenc: [MIT + felhasználási feltételek](LICENSE). Röviden: a program „ahogy van” érkezik, garancia nélkül; nem tartalmaz és nem szolgáltat tartalmat vagy fiókot – a feldolgozott fájlokért, a megadott fiókadatokért, a feltöltött tartalomért és az nCore szabályainak betartásáért a felhasználó felel.

<br>

<div align="center">

**MultiUploader** · készítette Kycore & foxi

<sub><a href="#">⬆️ Vissza a tetejére</a></sub>

</div>

# MultiUploader Linuxon

Linuxon a MultiUploader ablak nélküli, parancssoros program. Főleg AutoUpload módban fut; ami közben elakad, azt a terminálos kézi mód (`interactive`) kérdezi meg. Seedboxra, saját szerverre vagy NAS-ra való, ahol a qBittorrent is fut. Ugyanazokat a döntéseket hozza, mint a Windowsos program AutoUpload módban: ugyanaz a kategória, feltöltési név, leírás és infohash.

<br>

## 🧩 Mire van szükséged?

| | Mi | Megjegyzés |
|:---:|---|---|
| 🐧 | **64 bites Linux, glibc 2.28 vagy újabb** | Hivatalosan Debian 13 és Ubuntu 22.04+; Debian 10–12, Ubuntu 20.04 és RHEL 8+ is megy, de ezeken csak „ahogy esik”. Alpine (musl) nem megy, ott a Docker-image való. A `doctor` kiírja a gép glibc-verzióját. |
| 🧪 | **arm64** *(kísérleti)* | Raspberry Pi 4/5, ARM-es NAS vagy VPS; glibc 2.29 kell (Debian 11+, Raspberry Pi OS Bullseye+). Valódi ARM-gépen még nem futott; ha kipróbálod, jelezd. |
| 📦 | `ca-certificates`, `libssl3` (régebbi rendszeren `libssl1.1`), `libstdc++`, `zlib`, `tzdata` | A legtöbb rendszeren megvannak. |
| ⚙️ | **.NET 10 runtime** | Ha nincs a gépen, a program első indításkor root nélkül felteszi a `~/.dotnet` mappába (ehhez `curl` vagy `wget` kell). |
| 👤 | **nCore fiók**, **TMDB API kulcs** *(filmhez, sorozathoz)* | Ugyanaz, mint Windowson. |
| 🧲 | **qBittorrent** *(nem kötelező)* | WebUI-val vagy figyelt mappával, mint Windowson. |

Az FFmpeg-et és a MediaInfót a program maga tölti le, a betűkészletek és az ICU vele jönnek. Az FFmpeg-et mindig ellenőrzőösszeggel veti össze, a MediaInfót csak a kiadásba égetett verziónál; ha a MediaArea ennél újabb MediaInfót kínál, azt ellenőrzőösszeg nélkül, csak HTTPS-en, a mediaarea.net-ről tölti le (a napló ezt jelzi).

Ha az FFmpeg nem töltődik le (például mert az ellenőrzőösszeg nem érhető el), töltsd le kézzel a [BtbN-buildet](https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases/latest), és a `bin` mappája teljes tartalmát (`ffmpeg`, `ffprobe` és ami mellettük van) másold a `~/.cache/MultiUploader/Tools` mappába; ha a program nem tudja elindítani őket, a napló szól. Ha a Tools mappában nincs FFmpeg, a program a PATH-on találtat használja (például az `apt install ffmpeg`-gel telepítettet). Amint a letöltés újra sikerül, a program a saját letöltésére cseréli; a `multiuploader doctor` megmutatja, van-e használható FFmpeg.

**Nem kötelező:** `mesa-vulkan-drivers` (HDR-filmek képei GPU nélkül, root kell hozzá), `libgssapi-krb5-2` (NTLM/Kerberos-proxy).

<br>

## 🚀 Telepítés

1. Töltsd le a [Releases](../../../releases/latest) fülről a géped csomagját. Hogy melyik kell, az `uname -m` parancs mutatja meg:
   - `x86_64` (Intel/AMD, a legtöbb seedbox és VPS): `MultiUploader_Linux_x64_x.x.tar.gz`
   - `aarch64` (ARM: Raspberry Pi, ARM-es NAS vagy VPS): `MultiUploader_Linux_arm64_x.x.tar.gz` *(kísérleti)*
2. Ha akarod, ellenőrizd (ugyanabban a mappában a `.sha256` fájllal): `sha256sum -c MultiUploader_Linux_x64_x.x.tar.gz.sha256`
3. Csomagold ki oda, ahol a program lakjon (például a home mappádba), és indítsd a beállítást:

   ```sh
   tar xf MultiUploader_Linux_x64_x.x.tar.gz
   ./multiuploader/multiuploader setup
   ```

Root nem kell. A `setup` újra is futtatható, a meglévő értékeket felajánlja. Sorban kérdezi:

- a titkok (jelszó, passkey, API-kulcsok) védelmét: mesterkulcs `systemd-creds`-szel (systemd 256-tól), `0600`-as kulcsfájlban, vagy jelszóval (ilyenkor minden induláskor kéri, cronnal és systemd-vel nem megy). Ha elfelejtetted a jelszót, vagy a kulcs olvashatatlan lett, a `setup` felajánlja az újrakezdést új kulccsal: a titkokat újra meg kell adni, minden más beállítás marad;
- az nCore címét és a TMDB-kulcsot;
- a torrentmappát és az adatmappát, figyelt mappás qBittorrentnél a figyelt mappát is (Linuxon a kis- és nagybetű számít; a `~/` a home mappát jelenti). Ami nem létezik, annak felajánlja a létrehozását. Alapból az asztal letöltési mappáját ajánlja (`~/.config/user-dirs.dirs`, magyar asztalon például `~/Letöltések`), ha az nincs, a `~/Downloads`-t;
- a qBittorrentet: WebUI (cím, név, jelszó, kategóriák) vagy figyelt mappa;
- a HDR-filmek képeit, ha a gépen nincs Vulkan: CPU-s tónusleképezés (alapértelmezés), fakó kép vagy kihagyás;
- a belépést az nCore-ra (név, jelszó, kétlépcsős kód; a jelszót nem tárolja). A belépés után az nCore-tól az API-tokent és a passkeyt is lekéri, és a sütivel együtt titkosítva menti, ezeket nem kell kimásolnod;
- az AutoUpload bekapcsolását és az automatikus frissítést;
- végül a folyamatos futást: systemd user szolgáltatást, ha van, különben cron-sort. Ha a szolgáltatás már fut, a köre végén újraindul az új beállításokkal (kikapcsolt AutoUploadnál leáll); feltöltés közben sosem.

A végén a `setup` a `~/.local/bin/multiuploader` szimlinket a programra állítja, így utána elég a `multiuploader` parancs. Ha ott már van valami más, ahhoz nem nyúl. Ha a `~/.local/bin` még nincs a PATH-on (Ubuntun csak a következő bejelentkezéstől lesz, ha a mappát a `setup` hozta létre), lépj ki és be; addig a `./multiuploader/multiuploader` működik.

Ha a gép proxyn át éri el az internetet, a `setup` a terminál `HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY` és `ALL_PROXY` változóit (kis- és nagybetűvel is) beírja a szolgáltatásba és a cron-sorba, mert ezek a terminál környezetét nem öröklik. A szolgáltatás egységfájlja ezért csak a tiéd (`0600`), a proxy jelszava ne legyen mások számára olvasható. Ha a proxy megváltozik, futtasd újra a `setup`-ot.

> [!NOTE]
> A qBittorrent WebUI-ja `http://` címen csak a gépen vagy a helyi hálózaton érhető el a programból (névnél a DNS dönt); máshol `https://` kell, hogy a jelszó ne menjen ki titkosítatlanul.

<br>

## 🔁 Folyamatos futás

- **systemd user szolgáltatás** (`multiuploader.service`, az `autoupload` parancs): folyamatosan figyel, mint a Windowsos program. Hogy kijelentkezés és újraindítás után is fusson, `loginctl enable-linger` kell; seedboxon ezt a szolgáltató engedélyezheti. Állapot és napló:

  ```sh
  systemctl --user status multiuploader
  journalctl --user -u multiuploader -f
  ```

- **cron** (az `autoupload --cron` parancs): ha nincs systemd, a `setup` a `TorrentsFolderCheckInterval` szerinti cron-sort teszi be. Egy futás egy AutoUpload-kör. Ha az AutoUpload magától leáll (például lejárt a süti, vagy kötelező frissítés jött), ezt egyszer jelzi: ahol a gép küld cron-levelet, egy levélben. A `doctor`, a `--version` és a `login` pedig kiírja, mikor és miért állt le, amíg egy sikeres kör el nem tünteti.
- **Kézzel**: `multiuploader autoupload` (például `tmux`-ban). Leállítás: Ctrl+C.

A kihagyott torrentek listáját, a próbaszámlálókat és a már kiírt várakozó sorokat a következő futás (cronnál) vagy az újraindult `autoupload` megkapja, mintha a Windowsos program futna tovább; a gép újraindulása vagy három kimaradt kör után elölről kezdi, mint Windowson a program újraindítása. Leállításkor (`systemctl stop`, Ctrl+C, `docker stop`) a program a futó lépést (minta, feltöltés) befejezi, új torrentbe nem kezd; a második Ctrl+C azonnal kilép.

Ha a `~/.dotnet`-be került a .NET, a `setup` egy heti időzítőt (vagy cron-sort) is beállít, ami a .NET 10 javításait telepíti; jelszavas módban is. Az `autoupload` két kör között újraindul, ha újabb .NET-javítás van a gépen.

A `config set`, `config set-secret`, `config edit` és `config import-windows` után, ha a beállításfájl tényleg megváltozott, a futó szolgáltatás a köre végén újraindul, és már az új beállításokkal dolgozik. Dockerben a konténert neked kell újraindítanod, lásd [Docker](#-docker-nas).

<br>

## 👤 Külön felhasználóval (saját szerver)

A program idegen fájlokat nyit meg (NFO, képek, PDF, videó az FFmpeg-gel). Saját szerveren biztonságosabb, ha nem a te felhasználóddal fut, hanem egy külön, csak erre használt felhasználóval: így egy rosszindulatú fájl legfeljebb ennek a felhasználónak a fájljaihoz fér hozzá. Ehhez nem kell külön mód, a fenti telepítés megy, csak ennek a felhasználónak a nevében:

```sh
sudo useradd -m -s /bin/bash multiuploader
sudo loginctl enable-linger multiuploader
sudo -iu multiuploader
echo 'export XDG_RUNTIME_DIR=/run/user/$(id -u)' >> ~/.profile && . ~/.profile
```

Az `XDG_RUNTIME_DIR` sor egyszer kell: nélküle a `sudo -iu`-val nyitott terminálban a saját `systemctl --user` és `journalctl --user` parancsaid nem érik el a felhasználó systemd-jét (a MultiUploader magától megtalálja). Utána ebben a terminálban jön a [Telepítés](#-telepítés) (letöltés, kicsomagolás, `setup`). Később minden parancsot (`login`, `doctor`, `systemctl --user status multiuploader` stb.) a `sudo -iu multiuploader` után adj ki.

A letöltésekhez a felhasználónak hozzá kell férnie: vedd fel a qBittorrent csoportjába (`sudo usermod -aG <a qBittorrent csoportja> multiuploader`), és a figyelt mappát a csoport is írhassa. Eltávolítás: `sudo loginctl disable-linger multiuploader`, majd `sudo userdel -r multiuploader`.

<br>

## ⌨️ Parancsok

| Parancs | Mit csinál |
|---|---|
| `setup` | Beállítás (újra is futtatható). |
| `autoupload` | Folyamatos AutoUpload (a systemd és a Docker ezt futtatja). |
| `autoupload --cron` | Egy AutoUpload-kör, utána kilép (cronhoz, ahol nincs systemd). |
| `interactive` | Kézi mód a terminálban, lásd lent. |
| `doctor` | Átvizsgálja a telepítést, és megmondja, mi a baj: beállítások, titkok, nCore- és qBittorrent-kapcsolat, FFmpeg, MediaInfo. Kiírja a PreDB-forrásokat a lekérdezési sorrendben és a használatukkal (Category and nuke / Category only / Off), és jelzi, ha egy saját forrás API-kulcsa itt nem fejthető vissza. Ha meg van adva az opcionális predb.club API-kulcs, azt is ellenőrzi: elutasított kulcsnál figyelmeztet, és kiírja a gép mostani nyilvános IP-jét. Összesíti a kategória-felismerőket (beépített, kikapcsolt, módosított, saját), és figyelmeztet, ha egy módosított beépítettnek újabb változata jött. |
| `login [--cookie]` | Belépés az nCore-ra a terminálban; `--cookie`: a böngészőből bemásolt süti. A program belépéskor bepipálja a „Csökkentett biztonság”-ot; a `--cookie`-hoz a böngészőben neked kell bepipálnod belépés előtt. Mindkét esetben az API-tokent és a passkeyt is lekéri és menti; az API-token 60 napig érvényes, az `autoupload` a lejárat előtt 30 nappal a mentett sütivel magától megújítja (naponta egyszer nézi). Új token mentésekor az előzőt visszavonja az nCore-on, így egyszerre csak egy érvényes token van; ha az előzőt a böngésződből másoltad ki, ott az nCore újra belépést kérhet. Ha ez nem megy, például mert lejárt a süti, a napló megírja, mikor jár le a token, és a `login` a megoldás. |
| `logout` | Visszavonja az API-tokent az nCore-on, törli a gépről a sütit, az API-tokent és a passkeyt, és kikapcsolja az AutoUploadot. Ha az nCore nem vonja vissza a tokent, semmit nem töröl; ilyenkor később próbáld újra. Az nCore-süti fiókonként állandó (minden gépen ugyanaz), ezért a `logout` csak erről a gépről törli; ha rossz kezekbe kerülhetett, változtasd meg az nCore-jelszavad. |
| `config get [<beállítás>] [--show]` | Beállítások kiírása (a titkok csak `--show`-val; a `PredbSources` listában a saját források API-kulcsa is elfedve). A külső szolgáltatások kapcsolói: `UseXrel`, `UseSrrdb`, `UseGameStoreSearch`, `UseMusicBrainz` (alapból `true`), például `config set UseXrel false`. |
| `config set <beállítás> <érték>` | Egy beállítás módosítása, ugyanazzal az ellenőrzéssel, mint Windowson. A beállítások neveit a `config get` listázza; a lista típusúakat (például `Torrents-Folders`) JSON-ban kell megadni (`'["/srv/torrents"]'`), ezeket kényelmesebb a `config edit`-tel. |
| `config set-secret <beállítás>` | Titok megadása rejtett bevitellel vagy csőből (parancssori argumentumként nem). Például az opcionális predb.club API-kulcs: `config set-secret PredbClubApiKey`. A kulcs egy IP-címhez kötött: a predb.club/account oldalon a seedbox nyilvános IPv4-címéhez kösd (`curl -4 https://api.ipify.org` kiírja). Ha a predb.club mentéskor elutasítja, a parancs figyelmeztet a mostani IP-vel, de a kulcsot elmenti. |
| `config edit` | A beállításfájl szerkesztése. Ha a szerkesztő hibakóddal lép ki, semmi nem mentődik, a szerkesztés a piszkozatban marad. A szerkesztő alatt a Ctrl+C a szerkesztőé, a multiuploadert nem állítja le. |
| `config import-windows <settings.json>` | A Windowsos beállítás átvétele. |
| `predb list` | A PreDB-források a lekérdezési sorrendben: sorszám, név, használat, és hogy van-e mentett API-kulcs. A többi `predb` parancsban a `<forrás>` a sorszám, a név vagy az azonosító. |
| `predb use <forrás> <both\|category\|off>` | Mire használja a forrást: kategória és nuke-ellenőrzés (`both`), csak kategória (`category`), vagy kikapcsolva (`off`). |
| `predb move <forrás> <up\|down\|sorszám>` | A forrás eggyel feljebb vagy lejjebb, vagy a megadott helyre kerül a lekérdezési sorrendben. |
| `predb reset-order` | A beépített források visszakerülnek felülre az eredeti sorrendben, a hozzáadottak alattuk maradnak. |
| `predb add <példa-URL> [--nuked <release>] [--name <név>] [--key-header <fejléc>]` | Új forrás egy teljes release-nevet tartalmazó keresési URL-ből, például `https://example.org/api/?q=Some.Release-GRP`. A mezőket ugyanúgy a válaszból ismeri fel, mint Windowson; amit nem ismer fel biztosan, azt nem találgatja. A nuke-mezőhöz egy nukeolt release kell (`--nuked`). Kulcsos forrásnál a kulcsot rejtetten kéri be. |
| `predb import <fájl.json>` | Forrásfájl (JSON) importja, mint Windowson; az API-kulcsok nem jönnek át. |
| `predb set-key <forrás>` | API-kulcs megadása rejtett bevitellel vagy csőből, titkosítva menti; üres válasz törli. A predb.club kulcsa ugyanaz, mint a `PredbClubApiKey`. |
| `predb remove <forrás>` | Hozzáadott forrás törlése; a beépítettek csak kikapcsolhatók. |
| `detectors list` | A kategória-felismerők: sorszám, név, kategória, be- vagy kikapcsolt állapot, és hogy saját felismerő, módosított beépített, vagy van-e újabb beépített változata. A többi `detectors` parancsban a `<felismerő>` a sorszám, a név vagy az azonosító. |
| `detectors enable <felismerő>`, `detectors disable <felismerő>` | A felismerő be- vagy kikapcsolása; a kikapcsoltat a program kihagyja. |
| `detectors remove <felismerő>` | Saját felismerő törlése; a beépítettek csak kikapcsolhatók. |
| `detectors use-new <felismerő>` | Egy módosított beépített felismerőnél, amelynek újabb beépített változata jött: az újat használja, a módosításaid elvesznek. |
| `detectors keep-mine <felismerő>` | Ugyanilyen felismerőnél a saját változatod marad, és eltűnik az „újabb változat” jelzés. |
| `detectors reset [--remove-own] [--yes]` | Minden beépített felismerő visszakerül a gyári állapotába. Előtte rákérdez; a saját felismerők megmaradnak, csak `--remove-own` mellett törlődnek. Csőből vagy szkriptből nincs kérdés, ott `--yes` kell, különben semmi nem változik. |
| `detectors import <fájl.json>` | Felismerőfájl (JSON) importja, mint Windowson; az azonos nevű felismerő nem kerül be még egyszer. |
| `detectors export <fájl.json>` | A saját felismerők kiírása felismerőfájlba (JSON), amit Windowson vagy egy másik gépen be lehet importálni. |
| `detectors test <release-név \| fájl.torrent \| mappa>` | Lefuttatja a kategórialáncot egy release-névre, `.torrent` fájlra vagy release-mappára, mint Windowson a *Test a release*, és lépésenként kiírja, mi döntött. Az NFO-linket csak mappánál nézi. A pre-adatbázisokat is megkérdezi, ha a helyi felismerők nem döntenek. |
| `skipped-torrents` | A legutóbbi AutoUpload-kör kihagyott torrentjei, okkal. |
| `self-update` | A program frissítése a legújabb verzióra. |
| `--help`, `--version` | Súgó; a telepített és (terminálban) a legújabb verzió. |

**Kilépési kódok:** 0 rendben; 1 egyéb hiba (például nincs kapcsolat); 2 beállítás kell (nincs mesterkulcs, hibás beállítás, kikapcsolt AutoUpload, kötelező frissítés) – ilyenkor a systemd nem indítja újra; 3 másik MultiUploader dolgozik a torrentmappákkal; 4 az `autoupload` két kör között leállt, mert újabb .NET vagy MultiUploader került a gépre – a systemd egy perc múlva újraindítja.

> [!IMPORTANT]
> Az AutoUploadot a parancssor magától soha nem kapcsolja be. Ha a program kikapcsolja (például lejárt az nCore-süti), lépj be újra (`login`), majd `config set AutoUploadModeEnabled true`, és indítsd el újra: systemd alatt `systemctl --user start multiuploader`, Dockerben `docker compose up -d`; cronnal semmi sem kell, a következő futás már dolgozik.

<br>

## ✋ Kézi mód a terminálban

Az `interactive` arra való, amin az AutoUpload elakadt: a bizonytalan kategória, a hiányzó IMDb-azonosító vagy játéklink, a hiányzó NFO, a több helyen meglévő release. Ugyanazokat a kérdéseket teszi fel, mint a Windowsos program kézi módban, számozott menüvel vagy sorbevitellel (Enter: a zárójelben lévő érték marad). A linkeket kiírja, nem nyitja meg. Induláskor szól, ha újabb verzió jött ki.

Az AutoUpload és az `interactive` nem dolgozhat egyszerre: ha a szolgáltatás fut, előbb állítsd le (`systemctl --user stop multiuploader`), és a végén indítsd el újra; ha az AutoUpload be van kapcsolva, erre a program kilépéskor emlékeztet. A beállításfájlhoz nem nyúl, az AutoUpload bekapcsolva maradhat.

```
$ multiuploader interactive
> read                 (beolvasás; ami hiányzik, azt itt kérdezi)
> list                 (talált: 1, 2…; mentett: s1, s2…)
> show 2               (részletek és leírás)
> nfo 2                (az NFO a $VISUAL vagy $EDITOR szerkesztőben, különben vi)
> id 2                 (rossz IMDb-azonosító vagy játéklink cseréje)
> save 1 2             (vagy: save all)
> upload               (minden mentettet feltölt)
> undo s1              (mentettet vissza a találatok közé)
> remove 3
> location 4           (a következő read újra megkérdezi, melyik helyről menjen a több helyen meglévő release)
> exit                 (vagy Ctrl+D)
```

A leírás, az extra mezők és a képek nem szerkeszthetők, a kategória utólag nem írható át; ezekhez a Windowsos program kell.

<br>

## ⬆️ Frissítés

```sh
multiuploader self-update
```

- Letölti a géped csomagját, és csak akkor telepíti, ha a kiadó aláírása rendben van. A régi verzió a mappa mellett `multiuploader.old` néven megmarad.
- A beállításokhoz és a mesterkulcshoz nem nyúl, jelszót sem kér.
- Ha a systemd-szolgáltatás fut, a `self-update` megvárja, hogy befejezze a mostani körét (feltöltés közben sosem áll le), csak utána cseréli a programot, és újraindítja a szolgáltatást. Egy épp futó cronos `autoupload --cron`-t is megvár. A kézzel indított `autoupload`-ot vagy `interactive`-ot is megvárja: ilyenkor kiírja, melyik fut, azt állítsd le Ctrl+C-vel (a futó lépést még befejezi), és a frissítés után indítsd újra. A cron következő futása már az újat indítja.
- A frissítést az a felhasználó futtassa, aki a programot használja, ezért a programot az ő home-jába telepítsd. Ha egy másik felhasználó (például a szolgáltatása) fut a programmappából, a `self-update` semmit nem cserél, hanem kiírja, ki futtatja.

Az `autoupload` (folyamatos és `--cron`) az `AutoUploadUpdateCheckIntervalHours` szerint (alapból naponta) megnézi, van-e új verzió, és a naplóba írja. Ha az `UpdateChecking` ki van kapcsolva, vagy az időköz 0, nem néz.

- **Automatikus frissítés** (alapból kikapcsolva): `config set AutoUpdate true`. Ilyenkor az új verzió két kör között magától települ, ugyanazzal az aláírás-ellenőrzéssel.
- **Kötelező frissítés:** ha egy verzió hibásnak bizonyul, a régi nem tölt fel tovább: az `autoupload` 2-es kóddal leáll, amíg nem frissítesz. A `self-update` a leállt systemd-szolgáltatást utána újraindítja (a kézzel indított `autoupload`-ot indítsd újra te). Automatikus frissítésnél, ha a letöltés átmenetileg nem sikerül, 1-es kóddal áll le, és a systemd egy perc múlva újrapróbálja.

<br>

## 🐳 Docker (NAS)

NAS-on (Synology Container Manager, Unraid, QNAP) vagy bárhol, ahol Docker fut, a kész image a legegyszerűbb: benne van a .NET, a Vulkan (a HDR-filmek képeihez) és a program. Az image x64-re és arm64-re is elkészül.

1. Egy mappában (például `~/multiuploader`) hozd létre a beállítások mappáját és a mesterkulcsot:

   ```sh
   mkdir config
   head -c 32 /dev/urandom | base64 > master-key && chmod 600 master-key
   ```

2. Ugyanide jön a `compose.yaml`:

   ```yaml
   services:
     multiuploader:
       image: ghcr.io/multiuploader/multiuploader:latest
       restart: on-failure:5
       stop_grace_period: 30m
       user: "1000:1000"
       volumes:
         - ./config:/config
         - /volume1/torrents:/volume1/torrents
       secrets:
         - master-key

   secrets:
     master-key:
       file: ./master-key
   ```

   - **`stop_grace_period`:** a `docker stop` megvárja a futó feltöltést (a Docker különben 10 másodperc után leállítja a programot).
   - **`user`:** a mappák tulajdonosa a gépen (`id -u` és `id -g`), hogy a program írhassa őket.
   - **Kötetek:** a torrent- és az adatmappát **ugyanazon az úton** csatold be, ahol kint van (a példában `/volume1/torrents`). A program ezt az utat adja át a qBittorrentnek, ezért annak is ugyanígy kell látnia.
   - **`master-key`:** a titkok kulcsa a `/config` mappán kívül marad. Ha kihagyod, a `setup` a `/config`-ba teszi; ilyenkor a `/config` másolatából (mentés, szinkron) a titkok is visszafejthetők.

3. Beállítás és indítás:

   ```sh
   docker compose run --rm -it multiuploader setup
   docker compose up -d
   docker compose logs -f
   ```

   A `setup` ugyanazt kérdezi, mint fent, csak systemd-t és cront nem állít be: a konténer maga futtatja az `autoupload`-ot. A többi parancs ugyanígy megy, például `docker compose run --rm -it multiuploader login`.

- **qBittorrent:** a WebUI-t használd. A konténer nem látja a gép többi programját, ezért figyelt mappás módban nem tudja, hogy a qBittorrent épp használ-e egy fájlt.
- **A WebUI címe:** a konténerben a `localhost` maga a konténer, nem a NAS. Ha a qBittorrent a NAS-on fut, a NAS helyi IP-címét add meg (például `http://192.168.1.10:8080`), vagy a compose-ban `network_mode: host`-tal futtasd a konténert; ha a qBittorrent is konténer ugyanabban a compose-ban, a szolgáltatás nevét (például `http://qbittorrent:8080`).
- **Beállítás módosítása:** `docker compose run --rm -it multiuploader config set <beállítás> <érték>`, utána `docker compose restart`. A futó konténer a beállításokat induláskor olvassa be, és magától nem indul újra; az újraindítás megvárja a futó feltöltést.
- **Frissítés:** `docker compose pull && docker compose up -d`. A konténerben a `self-update` és az `AutoUpdate` nem cserél programot, a napló az image frissítését kéri.
- **Ha a konténer leállt** (`Exited (2)`): a program olyasmire vár, amit neked kell megcsinálnod (például lejárt a süti, vagy kötelező frissítés jött), a napló megmondja. Utána `docker compose up -d`. Egyéb hibánál a Docker legfeljebb ötször indítja újra.

<br>

## 🔄 Átállás Windowsról

`config import-windows <a Windowsos settings.json útvonala>` átveszi a beállításokat. A titkokat (jelszó, passkey, API-kulcsok) Windowson a Windows-fiók védi, ezért Linuxon nem olvashatók: a parancs megnevezi őket, a sütit, az API-tokent és a passkeyt a `login` adja meg újra, a többit a `setup` vagy a `config set-secret`. A Windowsos mappautakat (`Torrents-Folders`, `Torrents-Data-Folders`) egyenként bekéri (Enter: marad, és később `config edit`-tel cseréled); a naplómappát magától a Linuxos alapra állítja. Az AutoUploadot és az automatikus frissítést nem veszi át a Windowsos beállításból, ezeket Linuxon te kapcsolod be; a Windowson üresen hagyott titok a Linuxon már megadottat nem törli. Ha a `settings.json` mellett az `InstallInfo` mappa is ott van (Windowson a `%AppData%\MultiUploader` alatt, release-csoportonkénti telepítési szövegek), azt is átveszi.

<br>

## 📁 Fájlok

| Mi | Hol |
|---|---|
| Beállítások | `~/.config/MultiUploader/settings.json` |
| Mesterkulcs (kulcsfájlnál) | `~/.local/share/MultiUploader/` |
| Napló, `ERROR.log`, állapot | `~/.local/state/MultiUploader/` |
| FFmpeg, MediaInfo, ideiglenes fájlok | `~/.cache/MultiUploader/` |

Az `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_STATE_HOME` és `XDG_CACHE_HOME` változókat a program figyelembe veszi. Dockerben minden a `/config` kötetben van.

<br>

## 🗑️ Eltávolítás

```sh
systemctl --user disable --now multiuploader multiuploader-dotnet-update.timer
rm ~/.config/systemd/user/multiuploader* ~/.local/bin/multiuploader
```

Cronnal a `crontab -e`-ben töröld a `# multiuploader` végű sorokat. Utána a program mappája és a fenti mappák törölhetők; a `~/.dotnet`-et csak akkor töröld, ha más nem használja.

<br>

## ⚖️ Miben más, mint Windowson?

- **Kézi mód csak a terminálban**, és szűkebb, mint Windowson: a kérdések ugyanazok, de a leírás, az extra mezők és a képek nem szerkeszthetők, a kategória utólag nem írható át (lásd [Kézi mód a terminálban](#-kézi-mód-a-terminálban)).
- **HDR-filmek képei GPU nélkül:** seedboxon nincs GPU és Vulkan, ezért a tónusleképezés CPU-n megy. Ugyanaz a képkocka, de a színe kissé más; a Dolby Vision Profile 5 színeit a program a videóba ágyazott Dolby Vision-adatokból (RPU) CPU-n állítja helyre. Ha ezek az adatok hiányoznak vagy sérültek, a kép zöldes marad, és a napló ezt jelzi. Ez MPEG-TS-ben (`.ts`, `.m2ts`) és Dolby Vision-jelölés nélküli (pl. ffmpeg-gel remuxolt) fájlnál is működik: a Profile 5-öt ilyenkor a képkockák Dolby Vision-adataiból ismeri fel, és a HDR-képek Vulkan nélküli beállítása (CPU-s leképezés, fakó kép vagy kihagyás) rá is vonatkozik. Ha a felismerés nem dönthető el (például a fájl nem kulcskockával kezdődik, és az első 10 másodpercben sincs dekódolható képkocka), a napló ezt jelzi, a program HDR-ként kezeli (kihagyásnál a release visszamarad), a mintakép pedig nyers. Ha a videó nem elemezhető vagy nem ad hosszt, a program a videó elejéről készít nyers mintaképeket (figyelmeztetéssel, HDR- és Dolby Vision-kezelés nélkül, ezért a színük hibás lehet); ilyenkor a „kihagyás” beállítás sem tartja vissza a release-t. Ha semmilyen képkocka nem dekódolható, a release mintakép nélkül kerül feltöltésre. `mesa-vulkan-drivers`-szel vagy GPU-val ugyanaz a módszer fut, mint Windowson.
- **Kategória-felismerők:** szerkesztő csak Windowson van. Saját felismerőt ott készíts, exportáld, és itt a `detectors import` paranccsal hozd át. Linuxon be- és kikapcsolni, törölni, visszaállítani, exportálni és a `detectors test` paranccsal kipróbálni lehet.
- **Mappanevek:** a `Filmek` és a `filmek` két külön mappa.
- **Más felhasználó programjai:** ha figyelt mappás módban a qBittorrent **másik felhasználóként** fut, a program nem látja, hogy épp használja-e az adatot. WebUI-val ez nem gond; a `setup` figyelmeztet.
- **Titkok seedboxon:** a gép rootja minden fájlt el tud olvasni; ez ellen root nélkül nincs védelem.
- **Leválasztott lemez:** ha a mappa lemeze nincs csatolva, a torrent vár, mint Windowson a hiányzó meghajtónál.

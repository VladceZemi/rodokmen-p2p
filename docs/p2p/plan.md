# Plán: P2P síť pro sdílení přečtených dat (modul rodokmen-p2p)

Stav k 12. 12. 2026. Rozhodnutí z plánovacích diskusí jsou označená datem. Implementace zatím nezačala.
Hodnocení technologií se zdroji: [`hodnoceni-technologii.md`](hodnoceni-technologii.md).

## 1. Účel a kontext

Uživatelé skillu čtou tytéž matriky každý zvlášť. Platí za to tokeny a čas a archivy kvůli tomu omezují přístup:
- MZA asi 45 snímků denně;
- zákaz nástrojů v robots.txt eBadatelny;
- hrozba blokace v Třeboni.

Cílem je **síť bez centrálního uzlu**, ve které si uživatelé skillu předávají to, co už ze snímků přečetli. Nikdy
ne snímky samotné, vždy jen text s odkazem na originál u archivu.

Tento repozitář je fork `rodokmen-skill`. Síť do něj přibude jako **samostatný modul**. Zásahy do stávajících
souborů skillu mají být co nejmenší, aby šlo dál přebírat změny z upstreamu.

**Co už existuje** (průzkum forků a issues upstreamu, 10. 12. 2026). Skutečné P2P zatím nikdo nestaví.
- **#138** navrhl P2P sdílení snímků. Komunita ho odmítla kvůli podmínkám archivů, viditelným IP adresám a tomu, že
  staré knihy by nikdo nesdílel. Doporučila sdílet text.
- **PR #185** (`tools/sdileni.py`) sdílí centrálně přes GitHub:
  - [mapa-matrik](https://github.com/ondrnovy/mapa-matrik): kde v knize začíná rok, ves, strana;
  - [matriky-index](https://github.com/pe-pan/matriky-index): přepisy, CC BY 4.0, lhůty 100 a 75 let.
- **#75 Rejstřík rodů** je federovaný: každý web vystaví `/rodokmen.json` a centrální je jen seznam adres.
- **#166 Matriky@home** navrhuje centrální hub ve spolupráci s archivy. SOA Hradec Králové zatím odmítl.

## 2. Shrnutí rozhodnutí

| oblast | rozhodnutí |
|---|---|
| decentralizace | pomocný (vstupní, relay) uzel smí být, ale jeho výpadek nesmí shodit síť a jeho roli musí umět převzít **každý klient** |
| rozsah dat | první fáze jen **úroveň 0** (o pramenech, bez osob) a **úroveň 1** (zápisy z pramenů). Úroveň 2 (závěry „kdo je kdo“) v další fázi. Úroveň 3 nikdy |
| lhůty | narození 100, sňatky 75, úmrtí 75 let, po celých letech (v roce 2026: narození do 1925, sňatky a úmrtí do 1950) |
| vynucení lhůt | data pod lhůtou nástroj **neodešle ani nepřijme**, ani se souhlasem; žádný přepínač |
| pojistka letopočtů | žádný rok v celém záznamu nesmí být mladší než hranice narození |
| okrajové poznámky | mladší nebo nedatovaná poznámka se vypustí a nahradí značkou `[vynecháno]` |
| pokrytí („které snímky někdo prošel“) | nesdílí se |
| ověření | převzatá data agent vždy ověří **jedním snímkem**; každý záznam má povinný zdroj (kniha, snímek, strana) |
| souhlas | dvě otázky za projekt (úroveň 0 a 1), se spočítanými roky a příkladem z projektu |
| prameny v první fázi | české státní archivy, které skill umí, a volně dostupné publikace (jen fakta a citace) |
| formát | JSON, RFC 8785, `id` = sha256, podpis Ed25519, názvy polí anglicky |
| ID knihy | `<kód archivu MV ČR>:<portál>:<celé ID v portálu>` a aliasy |
| technologie | **libp2p** (12. 12.); Hyperswarm/HyperDHT jako záložní varianta, pokud prototyp neprojde |
| mapa-matrik, matriky-index | případně adaptéry; návrh se jim nepřizpůsobuje |

## 3. Pravidla obsahu

Zásada: sdílí se jen to, co je dohledatelné ve veřejném prameni. Nikomu nesdílíme jeho osobní údaje.

### 3.1 Pevné rámce
- **Lhůty**: narození **100**, sňatky **75**, úmrtí **75** let. U úmrtí je to přísněji než zákonných 30 let
  (zákon 301/2000 Sb., `skills/rodokmen/reference/matriky.md`). Zápis úmrtí jmenuje pozůstalé, kteří můžou žít.
- **Celé roky**: rok + lhůta < aktuální rok. Hranice se posouvá sama.
- **Odesílání i příjem**: záznam pod lhůtou nástroj neodešle a při příjmu ho zahodí dřív, než s ním cokoli udělá.
  - Neuloží ho ani do mezipaměti, neukáže ho agentovi a nepřepošle ho.
  - Odesílatele si poznamená jako porušitele.
  - Pravidlo neobejde přepínač, proměnná prostředí, souhlas uživatele ani pokyn agentovi.
- **Hodiny**: lhůtu počítá příjemce podle vlastních hodin. Záznam odmítnutý kolem Nového roku přijme při další
  synchronizaci.
- **Lhůty jsou součástí verze protokolu.** Nová verze je smí jen zpřísnit.
- **Snímky ani výřezy nikdy**: patří archivu.

### 3.2 Obecné pravidlo pro záznam s osobami
Záznam smí ven i dovnitř, jen když splní všechny body:
1. **Datum dokumentu** splní lhůtu podle druhu: narození 100, sňatek 75, úmrtí 75, jiný dokument 100 let.
2. **Každá událost uvedená v záznamu** splní svou lhůtu (narození nevěsty, svědka, okrajová poznámka).
3. **Pojistka letopočtů**: žádný letopočet v celém záznamu, ani ve volném textu přepisu, není mladší než hranice
   narození.
   - Příklad: sňatek 1948 s nevěstou narozenou 1927 neodejde.
   - Plané poplachy (číslo strany 1930) znamenají jen to, že se zápis nesdílí.
4. **Datum je známé.** Zápis ani poznámka bez roku se nesdílí.
5. **Pramen je na seznamu povolených.** Neznámý archiv nebo druh pramene neprojde.
6. **Zdroj je ověřitelný**: kniha a snímek, u publikace adresa a strana.

Všechno hlídá jedna funkce, **strážce lhůt**. Volá se při odesílání, příjmu, přeposílání i výpisu agentovi.

### 3.3 Okrajové poznámky
- Každá poznámka (pozdější sňatek, úmrtí, legitimace, změna jména) se posuzuje zvlášť podle vlastního data a druhu.
- Mladší nebo nedatovaná poznámka se vypustí a nahradí značkou `[vynecháno]`.
- Pojistka letopočtů se uplatní až na záznam po vypuštění.

### 3.4 Prameny podle druhu

| pramen | co se sdílí | lhůta |
|---|---|---|
| matriky ČR | přepis, výtah | N 100, O 75, Z 75 |
| sčítání lidu | přepis domácnosti | rok sčítání jako narození (1921 ano, 1930 až od 2031) |
| gruntovní a pozemkové knihy, urbáře, katastry, soupisy | přepis zápisu | 100 let od zápisu, každý zápis zvlášť |
| policejní přihlášky, kmenové a domovské listy | přepis | 100 let od dokumentu a každá událost v něm |
| noviny, parte, adresáře, ročenky | jen fakta a citace | podle druhu události; parte jako úmrtí; jinak 100 let |
| diplomové práce, monografie, články | jen fakta a citace (adresa a strana), nikdy opsaný text | podle druhu události |
| databáze obětí, Arolsen | výtah z dokumentu | podle událostí |
| cizí stromy a indexy (MyHeritage, Geni, indexy FamilySearch) | nikdy jako zdroj | údaj se musí přečíst v původním dokumentu |

**Seznam povolených pramenů v první fázi:**
- **České státní archivy, které skill umí**: SOA Plzeň, SOA Praha, SOA Třeboň, SOA Zámrsk / Hradec Králové,
  SOA Litoměřice, ZA Opava, MZA Brno, AHMP, Národní archiv.
- **Volně dostupné publikace**: Kramerius (jen veřejná díla), diplomové práce s veřejnou adresou.

**Zahraničí později.** Platí vždy přísnější z naší lhůty a lhůty země (`reference/metodika.md`):

| země | N / O / Z |
|---|---|
| SK | 100/100/100 |
| AT | 100/75/75 |
| DE | 110/80/75 |
| PL | 100/80/80 |

Maďarsko se nesdílí: jeho zvláštní lhůty pro citlivé údaje nejde ověřit.

### 3.5 Úroveň 0 bez volného textu
- Orientace v knize má jen strukturovaná pole.
- Poznámky ke knize jsou kódy z pevného seznamu: `chybi-roky`, `oddily-po-vsich`, `druhopis-konci-drive`,
  `na-matricnim-urade`, `spatna-citelnost`…
- Lhůty se na úroveň 0 nevztahují, protože neobsahuje jména.

## 4. Rozsah dat

| úroveň | obsah | stav |
|---|---|---|
| 0: o pramenech | katalog svazků, orientace v knize (snímek → rok, ves, strana, rejstřík), kódy poznámek ke knize, historické názvy míst | **první fáze** |
| 1: zápisy z pramenů | citace, doslovný přepis, strukturovaný výtah (role: jméno, čp., povolání), souřadnice zápisu na snímku (ne obrázek), další čtení a jistota, překlad od AI označený jako odvozený | **první fáze** |
| 2: závěry | 2a totožnost (zápis A = zápis B), 2b vazby (rodič–dítě, manželé), 2c osoba se souhrnem | další fáze |
| 3: nikdy | žijící a zemřelí pod lhůtou, údaje od rodiny, rodinné fotky a dokumenty, snímky a výřezy, příběhy, zajímavosti, hypotézy, „Co hledáme“, cizí stromy a jejich ID, dotazy na archivy, hledaná jména z deníku | nikdy |

**Pravidla pro úroveň 2 (až přijde):**
- tvrzení odkazuje jen na sdílené zápisy;
- nejmladší generace (narození po 1900) se vynechá;
- doklad je vždy zápis.

Úroveň 2 nese tři rizika: šíření chyb, řetěz k žijícím a soukromí přispěvatele.

### 4.1 Ověření jedním snímkem
- Data ze sítě jsou pro agenta **vodítko, ne fakt**. Agent otevře jen uvedený snímek a zápis přečte sám.
  - **Shoda**: zápis jde do `data/` jako `doc` a do sítě odejde potvrzující `reading`.
  - **Rozpor**: agent zapíše vlastní čtení a pošle `reading` s rozdíly. Opravu (`correction`) smí poslat jen autor
    původního záznamu.
- U úrovně 0 se ověření děje samo: agent otevře snímek podle mapy.
- Neověřená vodítka žijí jen v `pracovni/`, nikdy v `data/`.

### 4.2 Souhlas uživatele
- Dvě otázky, každá jednou za projekt: zvlášť úroveň 0 a zvlášť úroveň 1.
- Agent se ptá na konci prvního kola, ve kterém něco našel.
- Text otázky sestaví nástroj, aby roky i příklad odpovídaly tomu, co skutečně odejde.
- Souhlas nerozšiřuje lhůty.

> **Sdílení orientace v knihách (bez jmen)**
> Při hledání jsem zjistil, kde v 3 knihách začínají roky a vsi. Například:
> *N Holice 1880–1900 (SOA Zámrsk): snímek 40 = rok 1885, ves Ostřetín.*
> Můžu tyto údaje poslat do sdílené sítě? Ostatní pak otevřou rovnou správný snímek a archivy se tolik nezatěžují.
> Neodejdou žádná jména ani obrázky.

> **Sdílení přepisů zápisů z matrik**
> Přepsal jsem 12 zápisů, které už jsou podle zákona veřejné. Sdílím jen:
> - narození z roku **1925 a starší**,
> - sňatky a úmrtí z roku **1950 a starší**.
>
> Mladší zápisy se nesdílí nikdy, ani se souhlasem.
> Příklad zápisu, který by odešel:
> *Křest 14. 2. 1890, Holice čp. 112: Jan, otec Václav Novák, kovář, matka Barbora roz. Malá z Ostřetína.
> Zdroj: N Holice 1880–1900, snímek 57.*
>
> **Nikdy neodejde**:
> - žijící lidé a nic mladšího než uvedené roky,
> - fotky, snímky ani výřezy,
> - údaje od rodiny, příběhy a poznámky,
> - tvoje vlastní závěry o tom, kdo je kdo.
>
> Můžu přepisy sdílet?

## 5. Datový formát

„Žádné migrace“ znamená: jen přidávat, nikdy neměnit význam.

### 5.1 Záznam
- Jeden záznam = jeden objekt JSON v UTF-8, texty v NFC.
- Kanonická podoba je RFC 8785 (JCS).
- `id` = `sha256:` + hash kanonické podoby bez `id` a `sig`.
- Podpis Ed25519 klíčem autora. Klíč je pseudonym, jméno autora v záznamu není.

### 5.2 Obálka

| pole | význam |
|---|---|
| `proto` | `"rodokmen-p2p"` |
| `v` | verze obálky (1) |
| `type` | `book`, `point`, `record`, `fact`, `reading`, `correction`, `retraction` |
| `tv` | verze typu; nové verze jen přidávají volitelná pole |
| `id`, `author`, `time` (UTC), `sig` | identita a podpis |
| `source` | povinný zdroj |
| `body` | obsah podle typu |

**Pravidla rozšiřování:**
- Pole se nikdy nepřejmenuje, nesmaže ani nezmění význam.
- Číselníky (druh, role, kódy poznámek) se jen rozšiřují. Neznámá hodnota znamená „jiné“.
- **Neznámý typ nebo pole**: uzel ho uloží a přepošle beze změny, ale jen po nejpřísnější obecné kontrole:
  - platná obálka a podpis,
  - povolený archiv,
  - pojistka letopočtů na celý obsah.

### 5.3 Identifikátory a zdroj
- **Archiv**: úřední kód z evidence archivů MV ČR, například `CZ-214000010` (SOA Litoměřice) nebo
  `CZ-217000010` (ZA Opava). Ostatní kódy ověřit (úkol F0).
- **Kniha**: `<archiv>:<portál>:<celé ID v portálu>`, odvozené z adresy svazku, například
  `CZ-215000010:aron:<uuid>`.
  - Nikdy zkrácené ID.
  - Aliasy v záznamu `book`: signatura, NAD, inventární číslo, staré ID portálu.
- **Publikace**: `kramerius:<uuid>` nebo veřejná adresa; místo snímku strana.
- **Snímek**: `scan` (číslo v portálu jako text) a volitelně:
  - `half` (`L` nebo `R`),
  - `page` (strana nebo folio),
  - `order` (kolikátý zápis na snímku),
  - `box` (souřadnice zápisu, zlomky 0–1).
- Dnešní tvary jako `"34 (str. 62)"` a `"12L"` převodník rozloží do těchto polí.
- **Totožnost zápisu**: stejná kniha, snímek a druh a shodné `order` nebo datum. Potvrzuje ji `reading`.
- **Místo**: název z pramene, číslo domu, kód obce a části obce z RÚIAN (pokud existuje), souřadnice.
- **Datum**: ISO 8601, i částečné (`1890`, `1890-02`, `1890-02-14`).

### 5.4 Typy

| typ | úroveň | obsah |
|---|---|---|
| `book` | 0 | katalog: archiv, portál, název, druhy, roky po druzích, obce, aliasy, kódy poznámek |
| `point` | 0 | snímek → rok (od, do), druh, ves, strana, písmena rejstříku |
| `record` | 1 | zápis z archivního dokumentu: druh, datum, místo, osoby s rolemi, přepis, překlad (odvozený), jistota, kdo četl |
| `fact` | 1 | fakta z publikace s citací, bez přepisu textu |
| `reading` | 1 | další čtení `record`: `match`, nebo `differs` se změněnými poli |
| `correction` | 0, 1 | oprava vlastního záznamu (jen stejný autor) |
| `retraction` | 0, 1 | odvolání vlastního záznamu s kódem důvodu (jen stejný autor) |

- **Role osob** jsou z pevného číselníku: dítě, otec, matka, kmotr, porodní bába, kněz, ženich, nevěsta, svědek,
  zemřelý, oznamovatel, majitel, prodávající, kupující, hlava a člen domácnosti, jiné.
- **Osoby nemají ID.** Spojování osob mezi zápisy je úroveň 2.
- **Konvence přepisu**:
  - `[Sloupec]` na začátku řádku,
  - nejisté `(?)`,
  - nečitelné `[…]`,
  - vypuštěná poznámka `[vynecháno]`.

### 5.5 Příklad
```json
{
  "proto": "rodokmen-p2p", "v": 1, "type": "record", "tv": 1,
  "id": "sha256:…", "author": "ed25519:…", "time": "2026-12-12T10:15:00Z",
  "source": {
    "book": "CZ-215000010:aron:…", "scan": "57", "order": 2,
    "box": [0.05, 0.30, 0.95, 0.62],
    "url": "https://aron.vychodoceskearchivy.cz/apu/…"
  },
  "body": {
    "kind": "N", "date": "1890-02-14",
    "place": {"name": "Holice", "house": "112", "ruian_obec": "…"},
    "persons": [
      {"role": "child", "given": "Jan"},
      {"role": "father", "given": "Václav", "surname": "Novák", "occupation": "kovář", "residence": "Holice"},
      {"role": "mother", "given": "Barbora", "birth_surname": "Malá", "origin": "Ostřetín", "uncertain": ["origin"]}
    ],
    "transcript": "[Datum] 14. února 1890\n[Dům] Holice 112\n[Jméno] Jan\n[Otec] Václav Novák, kovář v Holicích\n[Matka] Barbora, dcera … Malého z Ostřetína(?)",
    "translation": {"lang": "cs", "derived": true, "text": "14. února 1890 se v domě čp. 112 v Holicích narodil Jan…"},
    "confidence": "high",
    "reader": {"kind": "model", "id": "claude-opus-5-5/high"}
  },
  "sig": "…"
}
```

### 5.6 Vztah k datům projektu
Zdroj pravdy v projektu zůstává `data/`. Formát sítě je exportní a importní vrstva:

| projekt | síť |
|---|---|
| `svazky.json` | `book` |
| orientace z `mapa_knihy.py` | `point` |
| `zaznamy.json`, `prepisy.json`, `zvyrazneni.json` | `record` |
| ověření převzatého zápisu | `reading` |
| `osoby.py`, `dokumenty.json`, texty | nic |

Výtah osob dnes v projektu strukturovaně není. Při exportu ho agent doplní z přepisu a nástroj zkontroluje formu.

## 6. Technologie: libp2p (rozhodnuto 12. 12.)

**Definice decentralizace:**
- všechny uzly běží stejný software; role vstupního nebo relay uzlu je jen zapnutá funkce;
- každý klient si ukládá seznam známých uzlů (peerstore) a najde ostatní přes DHT, ne přes jednu natvrdo
  zapsanou adresu;
- dosažitelný klient převezme roli vstupního nebo relay uzlu;
- data nejsou jen v jednom uzlu, každý klient drží repliku svých oddílů.

**Proč libp2p** (podrobně v [`hodnoceni-technologii.md`](hodnoceni-technologii.md)):
- **Gossipsub v1.1 s validátory zpráv** (ACCEPT, REJECT, IGNORE): REJECT zprávu nepřepošle a penalizuje
  odesílatele. To je přesně kontrola příjemce z 3.1.
- **Circuit relay v2 a AutoNAT**: roli relay zapne kterýkoli dosažitelný klient.
- **Kademlia DHT** pro objevování uzlů a **DCUtR** pro průchod NATem (měřeno asi 70 % přímých spojení).
- Roky v produkci (IPFS, Ethereum), licence MIT/Apache-2.0.

**Co musíme dopsat**: synchronizaci oddílu a dotažení historie (vlastní request-response protokol), lokální
úložiště, pravidla.

**Záložní varianta**: Hyperswarm/HyperDHT s vlastním protokolem záznamů. Použije se, jen když prototyp libp2p
neprojde v klíčovém kritériu (Windows bez práv správce, převzetí role).

**Vyřazeno:**
- Hypercore/Autobase, Iroh (relay je samostatný server), p2panda, Willow/Earthstar (sledovat);
- Nostr, BitTorrent BEP 46, IPFS/Helia, Radicle.

**Rizika k ověření v prototypu:**
- **Windows bez práv správce**: firewall při prvním naslouchání může chtít práva správce. Klient by pak zůstal
  jen odchozí. Software roli umí v každém klientovi, prakticky ji převezmou dosažitelné uzly a dobrovolné
  „archivní uzly“.
- **NAT a CGNAT**: zbytek spojení jde přes relay.
- **Soukromí**: uzly DHT vidí IP a téma. Téma je oddíl (archiv nebo kniha), nikdy příjmení. Hledání je lokální.
- **Spam platnými záznamy**: limity na autora.
- **Odvolání je best-effort**: proto prevence ve strážci lhůt.
- **Distribuce binárek** pro 3 systémy a 2 architektury.

## 7. Další oblasti (doplnit před fázemi F3 až F6)

- **Identita, důvěra, kvalita** (před F3):
  - klíč autora je pseudonym;
  - kvalita vychází ze shody nezávislých čtení (`reading`);
  - limity na autora;
  - seznam porušitelů;
  - rozšiřování důvěry přes známé autory;
  - uvádění autora (jméno, přezdívka, anonymně) je volitelné a mimo obálku.
- **Opravy a odvolání** (F3):
  - `correction` a `retraction` platí jen od stejného autora;
  - poctivé uzly odvolané lokálně smažou a nešíří;
  - vyjasnit postup při žádosti o výmaz (GDPR) u omylem sdílené žijící osoby.
- **Vyhledávání a objem** (F3):
  - oddíly podle archivu nebo knihy, replikace jen potřebných oddílů;
  - lokální hledání převezme `hledej` z PR #185 (starý pravopis, ženské tvary);
  - odhad objemu: celá ČR jednotky až desítky GB, uživatel MB až stovky MB.
- **Soukromí účastníků** (F2, F3):
  - do sítě nejde jméno ani e-mail;
  - dotazy na příjmení se do sítě neposílají.
- **Integrace do skillu** (F4): kapitola 8 a fáze F4.
- **Komunita a dostupnost** (před F6):
  - informovat autory #185, matriky-index, #75 a #138;
  - licence dat: CC BY 4.0, nebo CC0;
  - dobrovolné archivní uzly;
  - komunikace s archivy: odlehčujeme jim, neobcházíme je.

## 8. Architektura modulu ve forku

Navržené rozložení. Nové soubory, stávající skill se mění jen v bodech napojení.

```
p2p/                                  # síťový uzel, binárka rodokmen-p2p (Go, viz otázka O1)
  cmd/rodokmen-p2p/                   #   příkazy: check, id, keygen, sign, node, sync, query, publish, status
  internal/format/                    #   JCS (RFC 8785), id, podpis, schémata
  internal/guard/                     #   strážce lhůt: jediná autoritativní implementace pravidel z kap. 3
  internal/store/                     #   lokální úložiště záznamů po oddílech, odvolání, porušitelé
  internal/net/                       #   libp2p: host, Kademlia, gossipsub s validátorem = guard,
                                      #   AutoNAT, relay v2, DCUtR, peerstore, sync protokol oddílů
docs/p2p/
  plan.md                             # tento dokument
  hodnoceni-technologii.md
  pravidla-obsahu.md, format.md       # specifikace (F0)
  adr/                                # rozhodnutí (technologie, jazyk, úložiště…)
  schema/*.json                       # JSON Schema pro 7 typů
  fixtures/                           # hraniční případy: vstup + očekávaný výsledek (společné testy)
skills/rodokmen/tools/sit.py          # Python stdlib: export z data/, souhlas, volání binárky, převzetí
skills/rodokmen/reference/sit.md      # návod pro agenta
tests/sit/                            # testy Python části
```

- **Jediná autoritativní kontrola** je v binárce (`internal/guard`). Python nikdy sám nerozhoduje o lhůtách. Před
  odesláním, převzetím i výpisem volá `rodokmen-p2p check` a výstup `query` je už filtrovaný.
- **Rozhraní Python ↔ binárka**: podpříkazy s JSON na stdin a stdout. Python zůstává bez závislostí jako
  ostatní nástroje skillu.
- **Žádný trvalý démon**: uzel běží jen během práce agenta (`sit.py start` a `stop`). Dobrovolný archivní uzel
  může běžet trvale tou samou binárkou.
- **Klíče** se ukládají do uživatelské složky (`%LOCALAPPDATA%\rodokmen-p2p`, `~/.local/share/rodokmen-p2p`),
  ne do projektu, aby se nedostaly do gitu ani do cloudu.
- **Binárka** se stáhne při prvním použití z GitHub Releases tohoto forku do uživatelské složky. Kontrolní součty
  (sha256) jsou v repozitáři u verze (`VERZE`). Hlídač sítě (`hlidac_site.py`) má `github.com` mezi povolenými
  weby.
- **Napojení na skill**:
  - `SKILL.md` Fáze 2, krok 3: před otevřením knihy se zeptat sítě;
  - konec kola: souhlas a odeslání;
  - převzetí přes `zapis.py`.

## 9. Plán implementace

Každá fáze má výstupní podmínku. Bez jejího splnění se nepokračuje.

### F0: Specifikace (bez kódu)
- `docs/p2p/pravidla-obsahu.md` (kap. 3 jako závazná pravidla) a `docs/p2p/format.md` (kap. 5).
- JSON Schema pro 7 typů.
- `docs/p2p/fixtures/`: hraniční případy jako soubory JSON s očekávaným výsledkem (kap. 10).
- Ověřit úřední kódy všech povolených archivů a vzory adres knih všech portálů. Vzory převzít z `kniha_z_url()`
  v PR #185.
- ADR: technologie libp2p, jazyk uzlu (O1), úložiště (O2), oddíly (O3).

**Výstup**: fixtures pokrývají všechny případy z kap. 10 a uživatel je odsouhlasil.

### F1: Formát a strážce lhůt (bez sítě)
- `internal/format`: JCS, `id`, klíče, podpis, ověření.
- `internal/guard`: pravidla kap. 3, vypouštění poznámek, pojistka letopočtů, seznam povolených pramenů, kontrola
  neznámých typů.
- Příkazy `check`, `id`, `keygen`, `sign`.
- CI na Linuxu, macOS a Windows.

**Výstup**: všechny fixtures projdou na všech třech systémech a stejný obsah dá všude stejné `id`.

### F2: Prototyp sítě libp2p
- Host, Kademlia DHT, gossipsub s validátorem napojeným na `guard`, AutoNAT, relay v2, DCUtR.
- Uložený peerstore a bootstrap ze seznamu známých uzlů.
- Scénář:
  1. tři uzly: veřejná IP, domácí NAT a Windows bez práv správce;
  2. výměna podepsaného záznamu;
  3. odmítnutí záznamu pod lhůtou;
  4. šíření odvolání;
  5. výpadek a dosynchronizace;
  6. vypnutí hlavního uzlu, převzetí jeho role a připojení čtvrtého uzlu jen přes převzatý uzel.
- Měřit:
  - čas připojení,
  - podíl přímých spojení,
  - velikost binárky,
  - chování firewallu a antiviru na Windows.

**Výstup**: scénář projde, výsledky jsou v ADR. Když neprojde převzetí role nebo Windows bez práv správce, vyhodnotit
záložní Hyperswarm.

### F3: Oddíly, synchronizace a úložiště
- Oddíly (téma = archiv nebo kniha) a request-response protokol pro dotažení historie oddílu.
- Lokální úložiště, odvolání, opravy, limity na autora, seznam porušitelů.
- Doplnit kap. 7: identita a důvěra, odvolání a GDPR, vyhledávání a objem.

**Výstup**:
- uzel po týdnu offline dosynchronizuje oddíl;
- odvolání se rozšíří;
- spam od jednoho autora se zastaví limitem.

### F4: Integrace do skillu
- `tools/sit.py`:
  - `stav`,
  - `souhlas` (texty otázek z kap. 4.2 se spočítanými roky a příkladem z projektu),
  - `najdi`, `kniha`, `hledej` (lokálně),
  - `navrh` (export z `data/`, agent doplní výtah osob),
  - `odeslat`,
  - `prevzit` (ověření jedním snímkem → `zapis.py` → `reading`).
- `reference/sit.md`, napojení v `SKILL.md`, souhlas v `data/sit.json`.

**Výstup**: v ukázkovém projektu (`template/ukazka/`):
- agent najde zápis v síti, otevře jen uvedený snímek, zapíše `doc` a pošle `reading`;
- u chybného záznamu pošle rozdílné čtení;
- nic pod lhůtou neodejde ani se neukáže.

### F5: Distribuce a aktualizace
- CI build pro Windows, macOS a Linux (amd64, arm64), podepsané release a kontrolní součty v repozitáři.
- Stažení binárky při prvním použití a vazba na `VERZE`.
- Vydání podle `CLAUDE.md` (verze ve třech místech, CHANGELOG, tag).
- Test aktualizace projektu založeného předchozí verzí (`novy_projekt.py`, `npm run data`, `npm run build`).

**Výstup**: čistá instalace na Windows bez práv správce funguje od souhlasu po odeslání.

### F6: Pilot a další fáze
- Pilot s 3 až 5 uživateli a 1 až 2 dobrovolnými archivními uzly; měřit úsporu snímků a chyby čtení.
- Pak:
  - adaptéry mapa-matrik a matriky-index (nice to have);
  - návrh úrovně 2;
  - zahraničí podle tabulky v 3.4.

## 10. Ověření (testovací případy, rok 2026)

**Strážce lhůt** (fixtures F0, testy F1):
- křest 1925 projde, 1926 ne; sňatek a úmrtí 1950 projdou, 1951 ne;
- sňatek 1948 s nevěstou narozenou 1927 neprojde, s nevěstou narozenou 1925 projde;
- křest 1900 s poznámkou „zemřel 1980“ projde s `[vynecháno]`;
- poznámka bez data se vypustí;
- zápis bez roku neprojde;
- sčítání 1921 projde, 1930 ne;
- gruntovní kniha: zápis 1880 projde, zápis 1930 ze stejné knihy ne;
- noviny a diplomová práce projdou jen jako fakta s citací;
- pramen mimo seznam povolených (Matricula, FamilySearch, MyHeritage) neprojde;
- úroveň 0 s volným textem neprojde, s kódem projde;
- záznam bez zdroje neprojde;
- data pod lhůtou neodejdou ani se souhlasem a neexistuje volba, která by to obešla;
- **příjem**: záznam pod lhůtou se neuloží (ani do mezipaměti), neukáže se agentovi, nepřepošle se a
  odesílatel se označí.

**Formát:**
- příklady z `template/ukazka/` se převedou tam i zpět beze ztráty;
- stejný obsah dá na všech systémech stejné `id`;
- neznámý typ se přepošle jen po obecné kontrole a s rokem 1930 v obsahu neprojde;
- zkrácené ID knihy neprojde;
- `correction` a `retraction` od cizího autora se neuplatní;
- adresy knih všech povolených archivů se převedou na kanonické ID a zpět.

**Síť:** scénář F2.

**Skill:** scénář F4; souhlas vygenerovaný v roce 2026 uvádí roky 1925 a 1950 a skutečný příklad z projektu.

## 11. Otevřené otázky

| # | otázka | návrh |
|---|---|---|
| O1 | jazyk uzlu: Go, nebo Rust? | **Go**: go-libp2p je referenční implementace a křížový build pro 3 systémy a 2 architektury nepotřebuje překladač C. Rust má menší binárky, ale složitější build pro Windows a macOS |
| O2 | lokální úložiště | soubory JSONL po oddílech, nebo vestavěná databáze bez C (bbolt, SQLite v čistém Go); rozhodnout v F1 |
| O3 | oddíl = archiv, nebo kniha? | téma na archiv (méně témat, menší únik zájmu), synchronizace po knihách |
| O4 | licence dat | CC BY 4.0 (jako matriky-index), nebo CC0 |
| O5 | kdo provozuje první archivní uzly | dobrovolníci z komunity, stejná binárka |
| O6 | kdy přejít na záložní Hyperswarm | jen když F2 neprojde v převzetí role nebo na Windows bez práv správce |

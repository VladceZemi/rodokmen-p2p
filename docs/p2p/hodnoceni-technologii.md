# Srovnání P2P technologií pro síť rodokmen-skill (podklad pro ADR)

Stav k 12. 12. 2026. Zdroje jsou uvedeny v závorkách; „neověřeno“ = nenašel jsem potvrzení ve zdroji; „odhad“ = můj úsudek.
Hodnocení: **S** = splňuje, **Č** = částečně, **N** = nesplňuje.
Kritéria: 1 definice (převzetí role, objevování bez jediné adresy), 2 validace po záznamu + odvolání, 3 částečná replikace + lokální hledání, 4 instalace bez admina, 5 ovládání z Pythonu, 6 NAT/offline, 7 soukromí, 8 zralost.

Obecná poznámka k bodu 5 (odhad): u všech kandidátů je nejschůdnější „samostatná binárka (Rust/Go/Bare) volaná z Pythonu přes `subprocess` + lokální JSON přes stdin/stdout nebo localhost“. Skill dnes spouští `python3 -I`; binárka se stáhne při prvním použití (ověření SHA-256, uložení do složky uživatele).
Obecná poznámka k bodu 3: žádný kandidát nemá „lokální hledání podle příjmení“; vyhledávání se dělá nad lokální replikou (SQLite/JSON) v nástroji skillu (odhad, platí pro všechny).

## Souhrnná tabulka

| Kandidát | 1 Definice | 2 Validace/odvolání | 3 Částečná repl. | 4 Instalace | 5 Python | 6 NAT/offline | 7 Soukromí | 8 Zralost |
|---|---|---|---|---|---|---|---|---|
| libp2p (rust/go/js) | S | S | Č | S (binárka) | Č | Č (~70 % DCUtR) | Č | S |
| Hyperswarm/HyperDHT (vlastní protokol) | S | S (vlastní kód) | S | Č | Č | S (~95 % dle výrobce; random↔random jen relay) | Č | Č |
| Hypercore + Autobase | Č | Č (apply) | S (per-core) | Č | N | S | Č | Č |
| Iroh (+gossip/docs/blobs) | Č (relay = server) | Č (jen ve vlastním protokolu) | Č | S (binárka) | Č (iroh-ffi jen jádro) | S (~90 % dle výrobce) | Č | S (jádro) / Č (gossip, docs, blobs) |
| Radicle | Č | N (Git, ne záznamy) | Č | N (Windows neoficiálně) | N | Č | N (IP v gossipu, díra v šifrování) | Č |
| IPFS / Helia | Č | Č (CID ověřuje bajty, ne pravidla) | N | Č | N | Č | N (provider záznamy v DHT) | S |
| BitTorrent v2 + BEP 46 | Č | N | Č | S | Č (libtorrent) | Č | N | S (síť), N (BEP 46 draft) |
| p2panda | Č | Č | Č | S (binárka) | Č (UniFFI, experimentální) | Č | Č | N (API nestabilní) |
| Willow / Earthstar | Č | S (v návrhu) | S (v návrhu) | Č | N | N (bez vlastního NAT) | Č | N (WIP) |
| Nostr (srovnání) | N | Č | S (filtry) | S | S (čistý WebSocket) | S (relay) | N | S |

## Pořadí (odhad, vážení kritérií 1, 2, 4, 5 nejvíc)

1. libp2p
2. Hyperswarm/HyperDHT s vlastním protokolem záznamů (ne celý Hypercore)
3. Iroh (silný, ale neplní roli relay u klienta)
4. p2panda (nad Iroh; nestabilní)
5. Hypercore + Autobase
6. Willow/Earthstar (sledovat)
7. Nostr (jen jako záložní vrstva)
8. BitTorrent BEP 46, 9. IPFS/Helia, 10. Radicle

## Dva kandidáti pro mini-prototyp

**A. libp2p (Rust nebo Go binárka).** Jediný kandidát, který má všechno, co definice žádá, hotové: validátor zpráv v gossipsub (ACCEPT/REJECT/IGNORE a skóre odesílatele), Kademlia DHT s vlastními validátory záznamů, circuit relay v2 a AutoNAT, které umí zapnout kterýkoli dosažitelný klient, DCUtR. Slabina: částečnou replikaci (oddíl podle archivu/knihy) si musíme postavit sami (topic = oddíl + vlastní „sync“ protokol).

**B. Hyperswarm/HyperDHT + vlastní protokol záznamů (Protomux), bez Hypercore.** Každý uzel je DHT uzel, jakmile se ukáže jako dosažitelný (trvalý po cca 30 minutách), bootstrap lze spustit jedním příkazem a výchozí tři adresy jdou nahradit seznamem uložených uzlů; topic (32 B hash) odpovídá oddílu, takže částečná replikace vychází přirozeně; každý záznam projde naší funkcí dřív, než ho uložíme. Slabina: JavaScript/Bare, Windows bez admina je jen částečně ověřen, random↔random NAT jde jen přes blind relay.

Proč ne Iroh: je nejpohodlnější na vývoj a má vynikající NAT traversal, ale relay je samostatný server (z dokumentace nevyplývá, že by jej mohl dělat běžný klient) a iroh-gossip nemá zdokumentovaný validační hook; definici by splnil jen s vlastním relay a vlastním gossip. Jako varianta C do prototypu přidat, pokud zbyde čas (iroh 1.x je stabilní, ale iroh-docs/gossip/blobs ne).

### Scénář prototypu (pro oba)
1. Tři uzly: N1 (VPS, veřejná IP, bootstrap/relay), N2 (domácí síť za NAT), N3 (Windows, bez práv správce, binárka v `%LOCALAPPDATA%`).
2. N2 vytvoří podepsaný záznam (RFC 8785, sha256, Ed25519), N3 ho přijme, ověří a uloží.
3. N2 pošle záznam s pokaženým podpisem a záznam po lhůtě: N3 oba zahodí, neuloží, nepřepošle, zapíše odesílatele (u libp2p REJECT + skóre; u Hyperswarm vlastní seznam a zavření spojení).
4. N2 vydá odvolání (tombstone); N3 smaže lokálně a při další synchronizaci už záznam nenabídne.
5. N3 se na hodinu odpojí, N2 mezitím přidá záznamy; po návratu se dosynchronizuje (řízeno vlastní reconcilací podle id/času).
6. Vypnout N1. Zjistit, že N2 (dosažitelný nebo po AutoNAT/ověření portu) převezme roli vstupního uzlu/relay; nový uzel N4 se připojí jen přes uložený seznam uzlů (N2), bez adresy N1.
7. Měřit: čas připojení, kolik % spojení šlo přímo, velikost binárky, chování na Windows (firewall dialog, antivir).

## Hlavní rizika a otevřené otázky

- **Windows bez admina:** firewall na Windows při prvním naslouchání zobrazí dialog vyžadující práva správce; bez něj zůstane klient „jen odchozí“ a nemůže převzít roli relay (odhad, ověřit v prototypu). U většiny netechnických uživatelů proto bude role relay/bootstrap jen na části klientů.
- **NAT:** libp2p DCUtR cca 70 % (měření, viz zdroje); Hyperswarm uvádí cca 95 % (tvrzení výrobce, neověřeno nezávisle); Iroh cca 90 % (tvrzení bez metodiky). Symetrický NAT/CGNAT (random NAT) se řeší jen relay; podíl CGNAT v ČR neověřeno.
- **Odvolání není „zapomenutí“:** replikovaná data už mohou mít jiné uzly; protokol zaručí jen to, že poctivé uzly přestanou šířit. Nostr NIP-09 to výslovně přiznává jako best-effort.
- **Soukromí dotazů:** DHT dotaz po topicu/klíči prozradí zájem (u Hyperswarm i libp2p vidí uzly DHT hash tématu a IP). Zmírnění: oddíl podle archivu/knihy (hrubé téma, ne příjmení), hash s pevnou solí, nikdy nedávat příjmení do topicu; hledání příjmení jen lokálně.
- **Spamy a Sybil:** validace podpisu nestačí proti zaplavení platnými záznamy; potřeba limity na autora, whitelist/vouching (otevřená otázka).
- **Údržba vlastního kódu:** u libp2p i Hyperswarm píšeme vlastní sync a pravidla; cena je v tom, že záznamy a reconcilace jsou naše odpovědnost.
- **Binárka z Pythonu:** podepisování a distribuce binárek pro 3 OS × 2 architektury, aktualizace (skill už má VERZE).

---

# Podrobně po kandidátech

## 1. libp2p (Rust, Go, JS, Python)
Modulární P2P stack: Kademlia DHT, gossipsub, circuit relay v2, AutoNAT, DCUtR. Implementace rust-libp2p, go-libp2p, js-libp2p, py-libp2p.
1. **S.** Relay v2 je protokol, který může zapnout kterýkoli host po zjištění dosažitelnosti přes AutoNAT („army of relays“) (spec circuit-v2: github.com/libp2p/specs/blob/master/relay/circuit-v2.md). Spec ale neřeší, jak soukromé uzly relay najdou (autorelay/DHT/rendezvous), to je na aplikaci. Adresy bootstrapu jsou konfigurace, seznam známých uzlů si lze ukládat sám (odhad, běžná praxe).
2. **S.** Gossipsub v1.1 má validátory zpráv s výsledkem ACCEPT / REJECT / IGNORE; REJECT zprávu nepřepošle a penalizuje odesílatele (P4 skóre); IGNORE zahodí bez penalizace (zdroje: gossipsub-v1.1 spec, issue go-libp2p-pubsub v hs-libp2p#354, peer_score.rs rust-libp2p). Pozor: při vypnutém skórování znamená REJECT jen „nepřeposlat“ (issue xe#1288, ssv-spec). Odvolání: aplikační logika.
3. **Č.** Topic na oddíl; stahování historie není součástí gossipsub, je nutný vlastní request-response protokol (odhad).
4. **S.** Rust/Go binárka je jeden soubor (odhad); py-libp2p je čistě Python, ale ještě „progressing toward production readiness“, Windows neověřeno (github.com/libp2p/py-libp2p).
5. **Č.** Python: py-libp2p (gossipsub, kad-dht, relay v2, autonat označeno hotové; WebRTC/WebTransport prototyp) nebo binárka. Rust/Go/JS implementace jsou zralejší.
6. **Č.** DCUtR hole punching cca 70 % ± 7 % (arXiv 2510.27500; FOSDEM 2023 Hole punching in the wild); úspěšnost TCP a QUIC podobná. Zbytek přes relay. Offline: vlastní sync.
7. **Č.** IP vidí protějšek a DHT uzly; DHT dotaz odhalí zájem o klíč. Oproti Hyperswarm žádné zvláštní krytí.
8. **S.** Roky ve výrobě (IPFS, Ethereum). rust-libp2p: v0.57.1 z října (rok neuveden na stránce, odhad 2025; github.com/libp2p/rust-libp2p/releases); js-libp2p: balíčky vydané 29. 11. 2026 (PR #3736). Licence MIT/Apache-2.0 (rust-libp2p a py-libp2p licenční soubory; přesné znění neověřeno). Údržba: komunita + Protocol Labs/Shipyard.

## 2. Hyperswarm / HyperDHT (Holepunch), použité s vlastním protokolem
Hyperswarm: hledání peerů podle 32B topicu přes HyperDHT, UDP hole punching, šifrované Noise streamy (github.com/holepunchto/hyperswarm, MIT). Kód v JavaScriptu (Node/Bare).
1. **S.** Výchozí bootstrap jsou 3 uzly node1–3.hyperdht.org:49737, ale jsou to obyčejné DHT uzly, lze je nahradit vlastními; `DHT.bootstrapper()` nebo `hyperdht --bootstrap` spustí bootstrap kdokoli s otevřeným portem; nový uzel začíná jako ephemeral a po cca 30 minutách se stane trvalým, pokud je dosažitelný (github.com/holepunchto/hyperdht). Seznam uzlů v souboru si musíme dodat sami (parametr `bootstrap`; ukládání neověřeno).
2. **S.** Spojení je naše: každý přijatý záznam projde naší funkcí, můžeme spojení zavřít a poznamenat si klíč odesílatele. Existuje hook `firewall(remotePublicKey, payload)` pro odmítnutí spojení (hyperdht README). Odvolání: aplikační vrstva.
3. **S.** Topic = oddíl (archiv/kniha), uzly se hledají podle něj (hyperswarm README).
4. **Č.** Pear CLI se na Windows instaluje do `%LOCALAPPDATA%\Programs\pear` a do uživatelského PATH (docs/pear-install; „bez admina“ explicitně neuvedeno, odhad ano). Bare umí sestavit samostatný exe pro win32-x64/arm64 (docs.pears.com hello-pear-bare). pear-runtime je označen MVP/Experimental (github.com/holepunchto/pear-runtime).
5. **Č.** Jen JS; Python volá binárku (Bare/Node). C++ reimplementace hyperdht-cpp (komunitní, neověřena).
6. **S.** NAT: OPEN/CONSISTENT/RANDOM; random↔random neprojde, použije se blind relay; random↔consistent funguje. Výrobce uvádí ~95 % přímých spojení (docs.pears.com, tvrzení neověřeno). Známé chyby: hyperdht#335.
7. **Č.** DHT uzly vidí IP a hash topicu; spojení po vytvoření nejde přes bootstrap. Topic lze nasolit/hashovat.
8. **Č.** MIT; aktivní vývoj (642 commitů hyperdht), ale release stránky prázdné a verze nezjištěna; hlavní údržba firma Holepunch (Tether). Produkční: Keet (neověřeno ve zdroji).

## 3. Hypercore + Autobase (Holepunch)
Podepsaný append-only log (Ed25519, Merkle strom) se sparse replikací; Autobase skládá více logů do jednoho pohledu (github.com/holepunchto/hypercore MIT, autobase Apache-2.0).
1. **Č.** Stejná síť jako výše, ale model je „log na autora“.
2. **Č.** Hypercore ověřuje integritu bloků, ale žádný hook na pravidla aplikace před uložením není zdokumentován; ověření je možné v Autobase `apply`, které ale běží po uložení bloku do jádra (blok je už uložen i přeposlán jádrem; odhad, ověřit). Pro náš požadavek „nikdy neuložit“ je to slabé. `core.clear()` smaže bloky lokálně a informuje peery.
3. **S.** Sparse: `core.get(i)`, `download(range)`.
4. **Č.** Jako výše.
5. **N.** Pouze JS (npm).
6. **S.** Jako výše.
7. **Č.** Jako výše; klíč jádra je veřejný identifikátor.
8. **Č.** Hypercore 10 „LTS“ formát; Autobase aktivní, ale releasy neověřeny.

## 4. Iroh (n0)
Rust knihovna: QUIC přes veřejný klíč, hole punching, relay; navíc iroh-blobs, iroh-gossip, iroh-docs. Iroh 1.0 vyšel 15. 6. 2026, aktuálně v1.7.0 (10. 12. 2026) (github.com/n0-computer/iroh/releases; iroh.computer blog). iroh-docs 0.101.0 (15. 6. 2026), iroh-blobs 0.105.0 (13. 11. 2026), iroh-gossip 0.103.0 (16. 11. 2026); docs nejde kombinovat s nejnovějšími blobs a gossip (crates.io API podle issue developing-today/code#21640). Licence MIT nebo Apache-2.0.
1. **Č.** Relay je samostatný server (`iroh-relay`), veřejné relay od n0 jsou jen pro vývoj, bez záruk; z dokumentace nevyplývá, že běžný klient dělá relay pro ostatní (docs.iroh.computer/concepts/relays). Discovery: DNS/Pkarr na dns.iroh.link, mDNS, DHT (volitelné crate) (docs.iroh.computer/concepts/discovery). Federované, ne plně P2P; „fully p2p“ je jen záměr.
2. **Č.** iroh-gossip: příjem jako `Event::Received`, žádný zdokumentovaný hook na zamítnutí před přeposláním (docs.rs/iroh-gossip). Vlastní protokol přes QUIC validovat umí (píšeme handler). iroh-docs: sync podepsaných záznamů key-value; validace pravidel neověřena.
3. **Č.** iroh-docs umí range-based reconciliation po klíčích (docs.iroh.computer/protocols/documents); detaily částečné sync neověřeny.
4. **S.** Rust binárka; Windows/macOS/Linux, neověřeno výslovně v dokumentaci, v praxi standardní (odhad).
5. **Č.** iroh-ffi: Python (PyPI), Swift, Kotlin, npm; podle README zrcadlí jen stabilní jádro 1.0, ne blobs/docs/gossip (github.com/n0-computer/iroh-ffi; verze a obsah rozporuplné zdroje, neověřeno). Praktická cesta: Rust binárka.
6. **S.** Výrobce: „zhruba 9 z 10 sítí umožní přímé spojení“, bez metodiky (docs.iroh.computer/concepts/relays); jinak relay. Offline: sync v docs.
7. **Č.** Relay vidí IP a metadata, ne obsah; DNS lookup vidí resolver; publikace přímých adres odhalí IP více; kdo zná EndpointID, najde relay.
8. **S** pro jádro (2 741 commitů, 13,3k hvězd, vydání každé 2–4 týdny; údržba N0, Inc.); **Č** pro docs/blobs/gossip (0.x).

## 5. Radicle
Git-založená P2P forge (Heartwood), gossip inventáře a refs, replikace přes Git fetch; Rust, MIT/Apache-2.0 (radicle.dev/guides/protocol; github mirror).
1. **Č.** Dva bootstrap uzly týmu (iris/rosa.radicle.network) při prázdné knize adres, pak gossip uzlů (Node Announcement); seed uzly zaměnitelné.
2. **N.** Zprávy gossipu se ověřují podpisem, ale replikovaná data jsou Git objekty; validace „po záznamu“ není součástí modelu; mohli bychom jen validovat po fetchi, což je pozdě (neuloženo ≠ platí).
3. **Č.** Politika seedingu podle repozitáře; jemnější oddíly ne.
4. **N.** Oficiální web: „Radicle only works on Linux, macOS and BSD“; nativní běh na Windows od 1.6.0 jen ze zdrojů, neoficiální komunitní build (radicle.dev; radicle.dev/2026/01/14/radicle-1.6.0; github.com/2048khz-gachi-rmx/radicle-windows-build).
5. **N.** Jen CLI `rad`; Git jako rozhraní.
6. **Č.** O NAT traversalu dokumentace mlčí (jen multiplexing); tzn. uzly za NATem jsou klientské.
7. **N.** Node Announcement šíří veřejné adresy; kapitola o šifrování a soukromí byla odstraněna kvůli vážné zranitelnosti protokolu (zveřejněno 23. 9. 2026).
8. **Č.** 1.10.3 (8. 9. 2026), rychlé vydání, ale aktivní bezpečnostní opravy (1.8.0 a další).

## 6. IPFS / Helia
Helia: TypeScript IPFS; obsah adresovaný CID, DHT + delegated routing (github.com/ipfs/helia, poslední commit 1. 12. 2026).
1. **Č.** Amino DHT a HTTP delegated routing (výchozí `delegated-ipfs.dev`) jsou centrální body; plně P2P jen s DHT klientem.
2. **Č.** Bitswap ověřuje hash bloku, ne pravidla; záznam by byl blob s vlastním ověřením po stažení, ne před uložením do blockstore (odhad).
3. **N.** Žádný oddíl, jen CID.
4. **Č.** Helia je JS knihovna, Kubo je Go binárka.
5. **N.** Python jen přes HTTP API Kubo.
6. **Č.** Přes libp2p (viz 1).
7. **N.** Provider záznamy v DHT prozrazují, kdo drží/hledá CID; IPIP-0421 řeší soukromí čtenáře jako první krok, nasazení v Helia neověřeno.
8. **S.** Velké nasazení, vydání pravidelně.

## 7. BitTorrent v2 + BEP 46 / BEP 44
Měnitelné torrenty: podepsaný ukazatel (Ed25519) v Mainline DHT na infohash (bittorrent.org/beps/bep_0046.html, stav Draft, 2016).
1. **Č.** Mainline DHT nemá centrální uzel, ale používá pevné bootstrap uzly; každý klient je DHT uzel.
2. **N.** Obsah je torrent po kusech; záznam po záznamu se neověřuje před uložením; nová verze = nový torrent.
3. **Č.** v2 umí soubory jednotlivě; oddíl = soubor v torrentu.
4. **S.** libtorrent 2.1.3 (23. 11. 2026) (Wikipedia/libtorrent).
5. **Č.** Python binding libtorrent; BEP 44 put/get v bindingu neověřeno.
6. **Č.** Uzly za NATem přes UPnP/uTP; bez relay.
7. **N.** Infohash a IP viditelné všem v roji.
8. **S** síť, **N** BEP 46 (Draft, klienti ho téměř nepodporují, HN 2020).

## 8. p2panda
Rust stavebnice (Iroh pod kapotou): p2panda-net (gossip, mDNS), p2panda-sync, p2panda-store (SQLite), p2panda-stream (zpracování); Apache-2.0/MIT (github.com/p2panda/p2panda). Poslední v0.8.3 (8. 12.), v1.0 „na obzoru“ (releases).
1. **Č.** Postaveno na Irohu (stejné omezení relay); discovery bootstrap v rámci balíku.
2. **Č.** Operace jsou podepsané Ed25519 hlavičky; Authoriser a „sync hooks“ existují, přesnou validaci před uložením neověřeno.
3. **Č.** Sync podle topicu (p2panda-sync), mazání/pruning neověřeno.
4. **S.** Rust binárka.
5. **Č.** p2panda-ffi (Node, Python, Go přes UniFFI) experimentální.
6. **Č.** Viz Iroh.
7. **Č.** „Confidential topic and node discovery“ (p2panda-discovery); dopad neověřen.
8. **N.** „APIs are not yet considered stable for production use“; v0.8.0 obsahuje známé zranitelnosti ve Spaces.

## 9. Willow / Earthstar
Willow: datový model podepsaných záznamů (jmenný prostor/subspace/cesta), Meadowcap capability, Confidential Sync (WGPS), mazání prefixem (willowprotocol.org). Earthstar v11 v beta na Willow.
1. **Č.** Protokol sám je transportně agnostický, discovery a NAT nemá.
2. **S (návrh).** Záznamy jsou podepsané, prefix pruning maže všechny pod cestou; implementace validace před uložením v Store traitu (willow-rs). Zralost implementace neověřena.
3. **S (návrh).** Sync jen toho, k čemu má druhá strana capability.
4. **Č.** willow-rs (Rust, Sled store) a willow-js (Deno/TS).
5. **N.**
6. **N.** Bez vlastního NAT traversalu (jeden zdroj tvrdí použití v Iroh; neověřeno).
7. **Č.** Capabilities omezují, co kdo vidí; IP viditelná transportem.
8. **N.** willow-rs přesunut na Codeberg (GitHub archiv 23. 10. 2025); OpenHaven (březen 2026): WIP; Earthstar v11 beta.

## 10. Nostr (srovnání)
Klient a relay jsou různé programy; událost má id sha256 a podpis Schnorr (BIP-340) (NIP-01). Relay validuje a odpoví `OK`.
- Definice **N**: relay je servrový program, klienti ho nedělají; outbox model (NIP-65) rozhoduje, na které relay se píše; relay si klient musí vybrat.
- Odvolání: NIP-09 jen žádost (SHOULD), nelze zaručit; NIP-62 „request to vanish“.
- Kanonizace: jiná než RFC 8785 a jiný podpis (secp256k1) – nesedí na rozhodnutou kanonizaci/Ed25519 bez nové vrstvy.
- Hodnocení: vhodné jako záložní „mailbox“ relay vrstva, ne jako řešení definice. Zdroje: github.com/nostr-protocol/nips (01, 09, 62, 65).

## 11. Další zmíněné (stručně)
- **Veilid:** Rust, DHT + privátní směrování; Python binding (PyPI veilid 0.5.6 z 13. 7. 2026; web uvádí 0.5.8), potřebuje běžící headless node, MPL-2.0 (pypi.org/project/veilid; veilid.com). Silné soukromí (privátní trasy), ale pomalé, hodně změn API a ne zaměřeno na replikaci oddílů; pro náš případ spíš přehnané (odhad).
- **Syncthing/rsync-like** nezkoumáno.


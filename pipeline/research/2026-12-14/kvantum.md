# Kvantum és deep tech – 2026. december 14., hétfő

Ablak: dec. 10–14. A friss hírek szinte mind dec. 11–12-i keltezésűek (a forrásoldalakon dec. 10., 13. és 14. tételt nem láttam). A Quantum Insider-tételeknél a lead/kivonat alapján dolgoztam. A JPMorgan–Infleqtion tétel a QCR összefoglalója szerint arXiv-előnyomaton alapul.

---

**1. Az NSF 33 millió dolláros kvantum-pályázati versenyt indít a bankoknak, energiaóriásoknak és gyógyszercégeknek**
- Mi történt: Az amerikai Nemzeti Tudományos Alapítvány (NSF) elindította a hároméves, 33 millió dolláros Quantum+X Grand Research Challenge-et kvantumalgoritmusokra és alkalmazásokra. A célágazatok az energia, a biotechnológia, a pénzügy és a fizetési rendszerek. Nyolc ipari partner van: AbbVie, Moderna, bp, SLB, Citi, JPMorganChase, Mastercard és Visa. Az 1. fordulóban legfeljebb 40 csapat kap fejenként 50 ezer dollárt. A 2. fordulóban legfeljebb 30 csapat kap 200 ezer dollárt, majd legfeljebb 20 csapat 500 ezret. A döntőben 15 millió dollárt osztanak szét, az első díj 5 millió. Az 1. forduló beadási határideje 2027 áprilisa. A program az NSF Project Triad kezdeményezésének része.
- Miért fontos: A hangsúly a hardverről az alkalmazásokra tolódik. A pénzt nem gépépítésre adják, hanem arra, hogy valaki megmondja, mire jó a gép. A felhasználó cégek (bankok, gyógyszeripar) közvetlenül beleszólnak a feladatok kijelölésébe. Kisebb csapatoknak és startupoknak is nyitott belépő lehet.
- Forrás: The Quantum Insider – https://thequantuminsider.com/2026/12/11/nsf-33-million-quantum-x-research-challenge/ – 2026. dec. 11.

**2. Az Alice & Bob a francia hadsereg PROQCIMA programjának 2. fázisába jutott (3 cég maradt)**
- Mi történt: A francia Alice & Bob egyike annak a három cégnek, amelyek a PROQCIMA 2. fázisába jutottak. A programot a francia fegyveres erők minisztériumán belül a DGA és a Védelmi Innovációs Ügynökség vezeti, a France 2030 terv finanszírozza. Az összeget a cikk nem közli. A cél két, egyenként 1000 logikai kubites univerzális prototípus, amely 2032-re ipari gyártásra érett. A verseny 10 éves: négy év után három induló marad, a nyolcadik év után kettő. A cég az 1. fázisban három demonstrátort mutatott be (két 6 kubites és egy 12 kubites chip) a „macskakubit” alapú logikai kubitjához. A 2. fázis a hibajavítás hardveres megvalósításáról szól.
- Miért fontos: Az európai kvantumfinanszírozás egyre inkább védelmi, szuverenitási logikát követ: állami megrendelő, verseny, kilépési pontok. Ez ellensúly az amerikai és kínai programokkal szemben.
- Forrás: The Quantum Insider – https://thequantuminsider.com/2026/12/11/alice-bob-selected-phase-2-france-proqcima/ – 2026. dec. 11.

**3. A JPMorgan és az Infleqtion 30 logikai kubiten tesztelt jelzáloghitel-csomagolási feladatot**
- Mi történt: A JPMorganChase és az Infleqtion az utóbbi Sqale semleges atomos processzorán futtatott egy kombinatorikus optimalizálási feladatot. A 30 logikai kubitet 80 fizikai céziumatom kódolta. A hitelcsomagolási feladat kicsi volt: 9 jelzáloghitel, 3 csomag. A legjobb megvalósítható minta az optimum 89,7%-át érte el (98,73 a 110,02 helyett). A törlési hibák kezelése a érvényes megoldások számát 13-ról 22-re növelte 9105 lövésből. Az Infleqtion célja 100 logikai kubit 2028-ra. A forrás arXiv-előnyomat (arXiv:2612.14493), nem lektorált.
- Miért fontos: Ez jó példa arra, hogyan néz ki ma a „bank + kvantum” kapcsolat. A logikai kubitok száma már érdemi, de a feladat még játékméretű, és klasszikus gép megoldaná. Kvantumelőnyről nincs szó.
- Forrás: Quantum Computing Report – https://quantumcomputingreport.com/jpmorganchase-and-infleqtion-test-30-logical-qubits-on-a-mortgage-pooling-problem/ – 2026. dec. 12.

**4. Klasszikus CPU-n is reprodukálták a Google 65 kubites „Quantum Echoes” mérését**
- Mi történt: Pablo Bermejo (DIPC) és Marco Cerezo (Los Alamos) két előnyomatban bemutatta a Coherent-Core Simulation (CCS) módszert. Ez a Google 2025-ös Willow-kísérletének OTOC-méréseit szimulálja. A 65 kubites másodrendű feladatnál a jel/zaj arány 2,24 volt (Google küszöbe 2,0), körülbelül 151 másodperc alatt áramkörönként, négy CPU-szálon, 0,29 GiB memóriával. Google becslése szerint a pontos tenzorháló-számítás áramkörönként kb. 3,2 évig tartana a Frontier szuperszámítógépen. A szerzők maguk is jelzik a korlátokat: referenciaválasztás, a 40 kubites referencia csak 20 Pauli-párt használ, és a Willow 65 kubites 2–3-as SNR-je előrejelzés, nem mért érték. Az előnyomatok lektorálásáról nincs adat.
- Miért fontos: Ha a módszer megáll, a „kvantumelőny” állítások újabb csapást kapnak. Ez rendszeres minta: az előnyt kimondják, aztán klasszikus algoritmus beéri. A befektetőknek és a cégeknek érdemes a hasznos, ellenőrizhető előnyt keresni, nem a látványos benchmarkot.
- Forrás: Quantum Computing Report – https://quantumcomputingreport.com/researchers-reproduce-googles-65-qubit-quantum-echoes-benchmark-on-a-standard-cpu-using-coherent-core-simulation/ – 2026. dec. 12.

**5. Európai kvantumtámogatások sora: ERC-ösztöndíjak, EuroHPC, holland pénz**
- Mi történt: Dec. 11–12-én a QCR egész sor ERC Consolidator-támogatást listázott kvantumkutatásra, például Padova 3,33 millió euró egy 100 ionos szimulátorra, Innsbruck 3 millió euró háromcsomópontos semleges atomos hálózatra, Cambridge két támogatás összesen legfeljebb 4,5 millió euró, QuTech/TU Delft két támogatás összesen legfeljebb 4 millió euró. A holland NWO és a Holland High Tech több mint 15,5 millió eurót (kb. 16,7 millió dollár) adott hét kvantum- és félvezetőprojektre. A QuiX Quantum bekerült az EuroHPC Quantum Grand Challenge 1. fázisába (a Quantum Insider szerint, részletek nélkül).
- Miért fontos: Az EU a kutatásban erős, a kereskedelmi skálázásban gyengébb. A sok kis támogatás mutatja az alapkutatási bázist, de az igazi kérdés, hogy az EU Quantum Act és a védelmi programok (lásd a 2. tétel) átviszik-e ezt iparba.
- Forrás: Quantum Computing Report – https://quantumcomputingreport.com/nwo-and-holland-high-tech-commit-over-e15-5-million-16-7-million-usd-across-seven-quantum-and-semiconductor-projects/ (2026. dec. 12.); https://quantumcomputingreport.com/university-of-padua-awarded-e3-33-million-3-6-million-usd-erc-consolidator-grant-to-build-a-100-ion-quantum-simulator/ (2026. dec. 11.); QuiX: https://thequantuminsider.com/2026/12/11/quix-quantum-eurohpc-quantum-grand-challenge/ (2026. dec. 11., csak lead).

**6. Kisebb tételek: IonQ–Honeywell navigáció, SEALSQ előrejelzés, Princeton-qubitanyag**
- Mi történt: Az IonQ és a Honeywell Aerospace új egyetértési megállapodást kötött a kvantumnavigációról (dec. 11., csak lead). A SEALSQ (poszt-kvantum biztonsági chipek) szerint 2026-os bevétele legalább 28,5 millió dollár, ez 56%-os növekedés, 2027-re 50 millió dollárt vár (cégprognózis, dec. 11.). A Princeton kutatói az alumínium-oxidot szilícium-dioxiddal váltották a szupravezető Josephson-átmenetekben, ami 30-szor kisebb felületi dielektromos veszteséget és legfeljebb 3,42 ms-os T1 élettartamot hozott (QCR, dec. 11.). Az IonQ kutatói szerint 19 összekapcsolt ioncsapdás processzor egyes szimulációkban megközelítőleg egy nagy gépet pótolna (dec. 11., csak lead).
- Miért fontos: A kvantumszenzorika (navigáció GPS nélkül) az egyik legközelebbi kereskedelmi alkalmazás. A PQC-chipgyártók már mérhető bevételt mutatnak. A hardver pedig az anyagok finomhangolásán javul.
- Forrás: https://thequantuminsider.com/2026/12/11/ionq-honeywell-aerospace-quantum-navigation-collaboration/ ; https://thequantuminsider.com/2026/12/11/sealsq-forecasts-56-percent-revenue-growth-fy2026/ ; https://quantumcomputingreport.com/princeton-researchers-replace-aluminum-oxide-with-silicon-dioxide-in-superconducting-josephson-junctions-reaching-3-4-ms-lifetimes/ – mind 2026. dec. 11.

---

## Lehetséges összefüggések
- Pénz követi a felhasználót: az NSF-verseny (bankok, bp, gyógyszercégek) és a JPMorgan–Infleqtion kísérlet ugyanazt mutatja: a pénzügy a legaktívabb kvantum-megrendelő. A kísérletek azonban még játékméretűek.
- A Google-benchmark klasszikus reprodukciója és a „még csak 9 hitel” feladat együtt: a hype és a bizonyítható haszon közötti rés továbbra is nagy. Ez magyarázhatja, miért fordul a finanszírozás védelem és szuverenitás felé (PROQCIMA, EuroHPC).
- Védelem és navigáció (IonQ–Honeywell, PROQCIMA) kapcsolódik az előző adás D-Wave védelmi beszállító-felvásárlásához: a kormányzati megrendelő a legbiztosabb bevételi forrás.
- A SEALSQ-bevétel a poszt-kvantum migráció (előző adás témája) piaci oldala.

## Lehetőségek (kockázattal)
- Kisvállalkozás/startup: az NSF-verseny (határidő 2027 április) amerikai csapatoknak vagy partnereknek nyitott lehet; a részvételi feltételeket nem ellenőriztem. Kockázat: kis díj (50 ezer dollár), nagy mérnöki ráfordítás.
- Szakember: a poszt-kvantum biztonsági szolgáltatások és chipek (SEALSQ-típus) mérhető bevételt hoznak. Kockázat: a cégprognózis nem garancia, a kisebb kvantum-részvények nagyon volatilisak.
- Kvantumhasznot ígérő szállítókat érdemes ellenőrizhető előnyre kérdezni (4. tétel). Kockázat: a klasszikus szimuláció javul, így a feltételezett előny elpárologhat.
- Európai támogatások és védelmi pályázatok: reális forrás kutatás-fejlesztésre. Kockázat: hosszú ciklus, bürokrácia, a Quantum Act részletei még nem láthatók ebből az ablakból.

# Kvantum és deep tech – 2026. december 3.

Megjegyzés: az összes tétel a Quantum Computing Report / The Quantum Insider oldalán megtalált és (a teljes cikket lekérve) ellenőrzött hír. A Quantum Insider kategóriaoldala csak nov. 30-i tételeket mutatott. IonQ, Rigetti, D-Wave, PsiQuantum, EU Quantum Act, kínai program: az ablakban nem találtam friss, datált hírt – nem találtam ki.

## 1. **Quantinuum: valós idejű, GPU-dekódolt hibatűrő számítás a 98 qubites Helioson**
Mi történt: A Quantinuum (NASDAQ: QNT) univerzális, hibatűrő logikai számítást mutatott be a 98 qubites Helios ioncsapdás processzoron, NVIDIA NVQLinken és Grace Hopper GPU-n futó dekódolással. Nyolc logikai qubit, [[30,8,3]] hiperbolikus felületi kód. A logikai blokkhiba rétegenként 15-szörösére javult (10,79% → 0,719%); a logikai Toffoli-kapu blokkhűsége 0,6%-ról 54,9%-ra nőtt. A dekódolás mediánja 1,17 ms, a 99. percentilis 11,54 ms, ami a 40 ms-os áramkörmélység alatt van.
Miért fontos: A hibajavítás a kvantumszámítógép használhatóságának fő akadálya; ez a 2029-es „Apollo” hibatűrő gép felé vezető út kézzelfogható lépése. Még mindig kutatási eredmény (arXiv kézirat), a Toffoli-hűség 55% – messze a gyakorlati használattól.
Forrás: Quantum Computing Report, https://quantumcomputingreport.com/quantinuum-demonstrates-real-time-gpu-decoded-universal-fault-tolerant-computation-on-98-qubit-helios-processor/ – 2026. dec. 2.

## 2. **IBM: hat alrendszer haladása a 2029-es Starling hibatűrő gép felé**
Mi történt: Az IBM műszaki jelentést adott ki a Starling (200 logikai qubit, 100 millió művelet, qLDPC-architektúra, kb. 10× kevesebb fizikai qubit a felületi kódhoz képest) alrendszereiről. Két Nighthawk processzort kötöttek össze l-couplerekkel 1% átlagos hibával; a processzorhozam kb. 4×-esére nőtt (1/12-ről 1/3-ra); egyedi, 2 nm-es dekóder-ASIC készült. Cél: 100+ chip-chip összekötés 0,1% hibával.
Miért fontos: Az IBM nyilvános, mérőszámokkal alátámasztott ütemtervet épít; ez a beszállítói lánc (kriogenika, vezetékezés, ASIC) szereplőinek is jelzés. A cél 2029, vagyis kockázatos ígéret, nem kész termék.
Forrás: Quantum Computing Report, https://quantumcomputingreport.com/ibm-details-six-subsystem-hardware-progress-toward-2029-fault-tolerant-quantum-starling-system/ – 2026. dec. 1.

## 3. **NSA: gyorsítsák a poszt-kvantum kriptográfiára (PQC) való átállást; 2027. jan. 1-jétől kötelező az új beszerzéseknél**
Mi történt: Az NSA sürgős tanácsadót adott ki („Immediate Actions to Push Toward Post-Quantum”). A CNSA 2.0 megfelelés 2027. jan. 1-jétől kötelező az új nemzetbiztonsági rendszerek beszerzésénél; a nem megfelelő eszközök kivezetése 2030. dec. 31., a teljes kvantumbiztosság 2031. dec. 31. Jóváhagyott algoritmusok: ML-KEM-1024, ML-DSA-87, AES-256. A QKD-t nem javasolják. Az IBM ugyanekkor háromhullámú PQC-migrációs ütemtervet tett közzé 2029-es célponttal (külön cikk, ugyanott, dec. 2.).
Miért fontos: Ez a kvantum-hatás legkonkrétabb, már most költséget okozó oldala: beszállítóknak (USA-kormányzati ügyfelek) határidő van, és a kriptográfiai leltár (CBOM) vásárlási feltétel lesz.
Forrás: Quantum Computing Report, https://quantumcomputingreport.com/nsa-advises-immediate-acceleration-of-post-quantum-cryptography-transition-ahead-of-2027-cnsa-2-0-procurement-mandate/ – 2026. dec. 2.

## 4. **C12 és Isentroniq: 3,7 M€-s SPINSCALE projekt a kriogén vezetékezés hőterhelésének 100×-os csökkentésére**
Mi történt: Párizsi/Île-de-France-i partnerek hároméves (2026. okt. 1. – 2029. szept. 30.) projektet indítottak, 3,70 M€ költségvetéssel, amelyből 1,99 M€-t a Région Île-de-France ad támogatásként (Isentroniq 999 ezer €, C12 993,5 ezer €). Cél: rugalmas szupravezető szalagkábelek, a 16 qubites Aïdos spinprocesszor skálázása ~30 qubites demonstrátorra, és út 100 000 vezérlővonal felé. Az Isentroniq a kezdeti tesztekben 100×-os hőterhelés-csökkenést jelez.
Miért fontos: A vezetékezés/hűtés az egyik fő skálázási szűk keresztmetszet; kis összegű, regionális támogatás is mutatja, hogy a „csákány és lapát” beszállítói réteg is finanszírozást kap.
Forrás: Quantum Computing Report, https://quantumcomputingreport.com/c12-and-isentroniq-launch-e3-7-million-4-01-million-usd-spinscale-project-to-cut-cryogenic-wiring-heat-load-100x/ – 2026. dec. 2.

## 5. **Francia kvantum-havijelentés: Alice & Bob 200 logikai qubites terv, 14 M€ vezetékezési konzorcium, Pasqal bevételcsökkenés**
Mi történt: A Quantum Insider novemberi francia összefoglalója szerint az Alice & Bob frissített ütemterve: a „Carbon” rendszer 3 600 fizikai cat qubitből 200 logikai qubitet adhat 2030-ra (a korábbi cél duplája). A nemzeti stratégia 14 M€-t ad a QC2030 konzorciumnak (1 000 qubit 2028-ra, 10 000 2030-ra). A Qluster 4,7 M€-t gyűjtött (Quantonation). A Pasqal 3. negyedéves bevétele 3,3 M€ volt (5,7 M€-ről esett vissza). Az összefoglaló szerint az Európai Bizottság akár 50 Md€-t különítene el kvantumra és MI-re (France 24 hivatkozásával – elsődleges forrást nem ellenőriztem).
Miért fontos: Az európai ökoszisztéma sűrű, de a bevétel ingadozó (hardvereladás-függő); az 50 Md€-s szám jelzés, de ellenőrizetlen.
Forrás: The Quantum Insider, https://thequantuminsider.com/2026/11/30/french-national-quantum-update-november-2026/ – 2026. nov. 30.

## 6. **Qarakal Quantum: 68 ns-os feltétel nélküli qubit-reset (45× gyorsabb)**
Mi történt: A Qarakal szupravezető qubiteken fluxusmodulált resetet mutatott: 68 ns alatt 95,3% hűség (a hagyományos 3,1 μs-os, mérésalapú módszerhez képest ~45×), nagy hűségű módban ~150 ns alatt ~99%. Nem kell köztes kiolvasás és klasszikus visszacsatolás.
Miért fontos: A hibajavító ciklusidő csökkentése közvetlenül gyorsítja a hibatűrő számítást. Vállalati közlés alapú eredmény, független replikáció nélkül.
Forrás: Quantum Computing Report, https://quantumcomputingreport.com/qarakal-quantum-demonstrates-unconditional-68-ns-superconducting-qubit-reset-cutting-qec-reset-time-45x/ – 2026. dec. 2.

## Lehetséges összefüggések
- Hibajavítás-dekódolás mint közös téma: Quantinuum (GPU/NVQLink), Qarakal (gyors reset), IBM (dekóder-ASIC) – az NVIDIA-ökoszisztéma (NVQLink, CUDA-Q) a szoftveres-hardveres „ragasztó” (a tegnapi Infleqtion–NVIDIA hírhez is kapcsolódik).
- Skálázási szűk keresztmetszet = kábelezés/hűtés (C12–Isentroniq, QC2030, IBM 0,96 mérföld vezeték/cryostat bay): a beszállítói réteg értéke nő.
- NSA-határidő (2027. jan. 1.) + IBM PQC-ütemterv: a kvantum-kockázat már most beszerzési követelmény, nemcsak távoli fenyegetés.

## Lehetőségek (kockázattal)
- Kezdő vállalkozó: kvantumbiztos (PQC) tanácsadás/leltár-szolgáltatás kis- és középvállalkozóknak, USA-kormányzati beszállítóknak. Kockázat: a kereslet a szabályozói határidőktől függ, nagy szereplők (IBM) is belépnek.
- Beszállítói rések (kábelezés, kriogén alkatrészek, vezérlőelektronika): regionális támogatásokra (pl. Île-de-France példa; hazai/EU források) építhető. Kockázat: hosszú fejlesztési ciklus, kevés vevő.
- Gazdasági szakember: kvantum-részvények (pl. Quantinuum) figyelése; Kockázat: magas volatilitás, a bevétel (Pasqal Q3 csökkenés) még nem követi az ígéreteket, a 2029–2030-as célok csúszhatnak.

# KVANTUM ÉS DEEP TECH – Reggeli Brief nyersanyag (2026. dec. 21., hétfő)
Időablak: 2026. dec. 17–21. reggel. Források: Quantum Computing Report (QCR), The Quantum Insider. Dec. 20–21-i tétel nincs.

**1. A Microsoft előrehozza a poszt-kvantum átállást: 2029 helyett 2027 végére**
· Mi történt: kritikus termékek hibrid (klasszikus + PQC) titkosításra állítása 2029-ről 2027 végére; indok: élvonalbeli MI-laborok eredményei szerint az MI új támadásokat találhat a klasszikus titkosítás ellen. SymCrypt (Windows, Azure Linux, .NET) már PQC-képes; frissített ütemterv 2027 január végén. Közös PQC-nyilatkozat: Amazon, Anthropic, Apple, Cloudflare, Google, Meta, OpenAI, Oracle.
· Forrás: QCR – https://quantumcomputingreport.com/microsoft-accelerates-post-quantum-cryptography-transition-to-end-of-2027-citing-ai-driven-cryptographic-threats/ – 2026. dec. 19.

**2. Google Quantum AI + KTH: párhuzamos kvantumflottával ~21 másodperc alatt törhető a Bitcoin-kulcs (elméleti becslés)**
· Mi történt: preprint (arXiv:2612.13694): secp256k1 kulcs visszafejtése 292 mp-ről ~21 mp-re; 13 hálózatba kötött vagy 37 koordinált gép, gépenként 1457 logikai qubit. Sikeres támadás esélye blokkba kerülés előtt 61,4%-ról 96,6%-ra; Ethereumnál 9,8% (12 mp blokkidő).
· Miért fontos: elméleti becslés, nem hardveres demonstráció; PQC-aláírásra váltás nyomása kriptoszereplőknek.
· Forrás: QCR – https://quantumcomputingreport.com/google-quantum-ai-and-kth-estimate-parallelized-quantum-fleet-could-cut-secp256k1-on-spend-attack-time-to-21-seconds/ – 2026. dec. 18.

**3. RSA-2048: Alice & Bob, EigenOrbit, Zapata becslések**
· Mi történt: Alice & Bob „Shor Cuts": Toffoli-kapuk akár 20%-kal kevesebb; másik változat ~1200 logikai qubit az RSA-2048-hoz. FeMoco-54 alapállapoti energia: 6808 fizikai cat-qubit, 23,6 óra. Zapata „Q-Day Clock": ECC 2030, RSA-2048 2031 (saját modell).
· Forrás: https://quantumcomputingreport.com/alice-bobs-shor-cuts-paper-trims-logical-qubits-toffoli-gates-and-shots-for-factoring-rsa-2048/ ; https://quantumcomputingreport.com/alice-bob-estimates-6808-physical-cat-qubits-can-compute-femoco-54-ground-state-energy-in-under-a-day/ (dec. 19.); https://quantumcomputingreport.com/zapata-quantum-launches-dynamic-q-day-clock-modeling-2030-ecc-and-2031-rsa-2048-threat-horizons/ (dec. 18.); https://thequantuminsider.com/2026/12/18/eigenorbit-quantum-resource-estimates-rsa-2048-lattice-attacks/ (dec. 18.)

**4. Terra Quantum: bizalmas F-4 az SEC-nél (~3,5 milliárd dolláros SPAC)**
· Mi történt: draft F-4 az Axiom Intelligence Acquisition Corp 1-gyel; zárás 2027 elején; kétosztályos részvényszerkezet; Nano OPS szakaszos felvásárlása.
· Forrás: QCR – https://quantumcomputingreport.com/terra-quantum-submits-confidential-form-f-4-for-3-5-billion-business-combination-with-axiom-intelligence-acquisition-corp-1/ – 2026. dec. 17.

**5. Európai állami kvantumpénzek**
· Mi történt: Svájc 30 millió CHF (~34,6 millió USD) négy nemzeti platformra 2029-ig; Németország 9,08 millió eurós OrQa konzorcium (Fraunhofer IOF, PTB, 13 partner, 2030-ig), QUBE II QKD-műhold üzembe, QUBE III 2029; Dánia: Sparrow Quantum 79,75 millió DKK (~11,4 millió USD) fotonikus tesztközpont. KPMG/TRENDONE: az európai pénzügyi cégek 4%-ának van kvantumstratégiája.
· Forrás: https://quantumcomputingreport.com/swiss-quantum-initiative-commits-chf-30-million-34-57-million-usd-across-four-national-trl-enhancing-quantum-platforms/ (dec. 18.); https://quantumcomputingreport.com/germany-launches-e9-08-million-9-7-million-usd-orqa-consortium-to-accelerate-quantum-communication-technology-transfer/ (dec. 19.); https://quantumcomputingreport.com/germany-commissions-qube-ii-quantum-key-distribution-cubesat-and-launches-2029-qube-iii-follow-on-mission/ (dec. 19.); https://quantumcomputingreport.com/sparrow-quantum-to-lead-dkk-79-75-million-11-4-million-usd-optic-copenhagen-photonic-quantum-test-centre/ (dec. 18.); https://quantumcomputingreport.com/kpmg-and-trendone-publish-quantum-action-is-now-financial-services-study-mapping-pqc-compliance-and-hybrid-pilot-benchmarks/ (dec. 19.)

**6. Hardver és ipar: Quantinuum Helios, IBM-tesztágy, IonQ, Quobly–ST**
· Mi történt: Quantinuum három preprint a 98 qubites Heliosról (3D szimuláció, adaptív végrehajtás, felére csökkenő futásidő). Elevate Quantum + Quantum Machines nyílt tesztágy 27 qubites IBM Falcon chippel. IonQ: UAE kiberbiztonsági tanács, IISc (India), Help AG. Quobly + STMicroelectronics: teljes CMOS-platform szilícium spin-qubitekhez (IEDM).
· Forrás: https://quantumcomputingreport.com/quantinuums-three-helios-preprints-signal-shift-from-2d-benchmarking-to-3d-physics-and-adaptive-execution/ (dec. 19.); https://quantumcomputingreport.com/elevate-quantum-and-quantum-machines-establish-open-testbed-pairing-27-qubit-ibm-quantum-falcon-chip-with-third-party-control/ (dec. 18.); https://quantumcomputingreport.com/ionq-and-indian-institute-of-science-sign-mou-to-establish-quantum-centre-of-excellence-in-india/ (dec. 18.); https://quantumcomputingreport.com/ionq-and-uae-cyber-security-council-announce-strategic-collaboration-to-explore-quantum-center-of-excellence/ (dec. 18.); https://quantumcomputingreport.com/help-ag-partners-with-ionq-to-integrate-pqc-and-qkd-into-quantum-360-managed-security-offering/ (dec. 18.); https://thequantuminsider.com/2026/12/18/quobly-details-a-full-cmos-platform-for-silicon-quantum-processors/ (dec. 18.)

## Lehetséges összefüggések
- PQC négy irányból erősödik: Microsoft, Google/KTH, Alice & Bob/Zapata, NSA dec. 2-i tanácsa.
- A kvantumpiac rövid távon biztonsági és tanácsadói szolgáltatásokból él.
- Kriptopénzek sebezhetőbbek (blokkidő, nyilvános kulcsok).
- Európa kisebb pénzzel, technológiatranszferre és kvantumkommunikációra fókuszál.

## Lehetőségek (kockázattal)
- PQC-felkészültségi szolgáltatás kkv-knak – kockázat: változó sztenderdek.
- Kvantumbiztonsági tanácsadás pénzügyi cégeknek (2030/2035 uniós határidők) – kockázat: korai piac.
- Kvantum-SPAC-ok – kockázat: volatilitás, ígéretalapú érték.
- Kriptotárcák aláírás-migrációja – kockázat: a támadás egyelőre elméleti.

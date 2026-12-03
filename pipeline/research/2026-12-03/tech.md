# Tech és AI – kutatási jegyzet, 2026. december 3. (csütörtök)

Időablak: 2026. dec. 2. 06:00 – dec. 3. reggel (Europe/Budapest).
Módszer: TechCrunch és Techmeme oldalak közvetlen lekérése, majd az egyes cikkek elolvasása (WebFetch). Ahol a cikket nem tudtam megnyitni (Reuters, Bloomberg, The Information, FT), ott csak a Techmeme-ben látható cím/lead alapján dolgoztam, és ezt jelzem. A Verge nem volt elérhető. Nem találtam ebben az ablakban TSMC/AMD/Intel/ASML-hírt, ezért ezekről nincs tétel.

---

## 1. **Az AWS és az Anthropic először viszi a Claude-ot ügyfelek saját adatközpontjába**
**Mi történt:** Dec. 2-án, az AWS re:Invent konferencián az AWS és az Anthropic bejelentette, hogy a Claude on-premises is futtatható lesz az AWS „AI Factories" szolgáltatásán (korábbi nevén privát felhő) és a Bedrocken keresztül. Az ügyfél adja az áramot és a helyet, az Amazon a többi infrastruktúrát és üzemeltetést; Trainium chipek, Nvidia GPU-k vagy mindkettő használható. Az új Nitro v7 hardver elszigeteli az ügyfél munkaterheléseit, a cikk szerint sem az AWS, sem az Anthropic nem fér hozzá a promptokhoz és kimenetekhez. Árat, ügyfélszámot a cikk nem közöl.
**Miért fontos:** A szabályozott iparágak (bank, egészségügy, állam) eddig nem tudták zárt modellekkel használni az AI-t; ez megnyitja a piacot, és az open-weight modellekkel szembeni versenyt is mutatja. Vállalkozónak: az adatvédelmi aggály egyre kevésbé kifogás az AI-bevezetés ellen.
**Forrás:** TechCrunch – https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/ – 2026. dec. 2.

## 2. **OpenAI–SpaceX megállapodás: a Cursor-leállítás visszavonva**
**Mi történt:** A SpaceX 60 milliárd dollárért vette meg a Cursort (lezárás: aug. 15.), amely most Grok Build néven fut. Az OpenAI augusztusban bejelentette, hogy nov. 12-től megvonja a Cursor hozzáférését a modelljeihez, majd a határidőt kitolta. Dec. 2-án új megállapodást kötöttek: az OpenAI modellek maradnak a Grok Buildben, az „Astra" modellekhez több fejlesztő és cég kap hozzáférést, és szigorúbb védelem lesz a modellek kimenetének felhasználására. A TechCrunch szerint az Anthropic állítólag havi 1,25 milliárd dollárt fizet a SpaceX-nek számítási kapacitásért.
**Miért fontos:** Az OpenAI a tőzsdei bevezetése előtt nem akar elveszíteni egy népszerű kódoló terméket mint csatornát; a Musk-cégekkel való viszony a hadiállapotból üzleti alkuba fordul. Jól mutatja, hogy az AI-piacon ellenfelek is egymás ügyfelei és szállítói.
**Forrás:** TechCrunch – https://techcrunch.com/2026/12/02/openai-reverses-cursor-cutoff-after-new-deal-with-spacex/ – 2026. dec. 2. (Reuters ugyanerről: https://www.reuters.com/business/media-telecom/openai-spacex-reach-deal-bring-openai-models-grok-build-2026-12-03/ – dec. 3., csak a Techmeme-ben látott cím alapján.)

## 3. **Nvidia: új fejlemények a Huang-ügyben (érdemi új elem, nem ismétlés)**
**Mi történt:** Dec. 2-án Tim Teter, az Nvidia jogi igazgatója zárt ajtós meghallgatáson azt mondta, hogy Alice Huang (a Singapore-i Megaspeed vezetője, akit az amerikai hírszerzés állítólag kínai kémnek gyanít) munkát kért Jensen Huangtól, miközben ő Trumppal Kínában járt. Meeks képviselő szerint Huang ezt dec. 1-jén nem említette; a Mast szerint Teter vallomása ellentmond Huangénak, és Meeks szerint Teter azt mondta, hogy „nem volt valódi felelős személy" a megfelelőségért. Nvidia szerint Teter vallomása „kiegészíti" Huangét. A Techmeme szerint (csak címek alapján, nem olvastam el): a Reuters szerint az Nvidia vállalta, hogy kulcstechnológiát az USA-n kívül tart a kínai Mellanox-jóváhagyásért; a DOJ idézést küldött az Nvidiának; Mast szerint egy Commerce-tisztviselő segített kijátszani az exportkorlátozást. Huang ma (dec. 3.) a Szenátus Banking Bizottsága előtt tanúskodik.
**Miért fontos:** Exportellenőrzési és megfelelőségi kockázat a világ legértékesebb chipcégénél; érintheti a Kínába szállítást, az ellátási láncot és az Nvidia-függő AI-capex-terveket.
**Forrás:** CNBC – https://www.cnbc.com/2026/12/02/nvidia-tim-teter-jensen-huang-china-congress.html – 2026. dec. 2. Kiegészítő (csak cím, Techmeme-n át): Reuters https://www.reuters.com/legal/litigation/nvidia-agreed-keep-key-tech-outside-us-secure-chinas-approval-mellanox-deal-2026-12-03/ – dec. 3.; Axios https://www.axios.com/2026/12/03/brian-mast-huang-nvidia-scandal-larger – dec. 3.

## 4. **Meta a Google TPU-it bérelné – tízmilliárdos nagyságrendű megállapodások közelében** (fizetős források, csak cím/lead)
**Mi történt:** A Bloomberg és a The Information szerint a Meta közel áll ahhoz, hogy chipeket (TPU-kat) béreljen a Google–Blackstone közös vállalkozástól (Crux AI), és Google Cloud kapacitást vásároljon; mindkét üzlet értéke potenciálisan több tízmilliárd dollár. A részleteket nem láttam, mert a cikkek fizetősek / nem voltak elérhetők.
**Miért fontos:** Ha igaz, az Nvidia-függőség lazul: a nagy felhasználók a Google saját chipjére diverzifikálnak, és a Google chipet is „szolgáltatásként" ad el. Az Nvidia árazóerejére és a capex-tervekre is hatással lehet.
**Forrás:** Bloomberg – https://www.bloomberg.com/news/articles/2026-12-02/meta-nears-deal-to-lease-ai-chips-from-google-blackstone-venture – 2026. dec. 2.; The Information – https://www.theinformation.com/briefings/meta-said-near-deal-lease-tpus-google-blackstone-venture – 2026. dec. 2. (Techmeme címek alapján.)

## 5. **Google Gemini 4 Live és Live Translate**
**Mi történt:** Dec. 2-án a Google bemutatta a hangmodellt: az első hang 0,39 másodperc alatt érkezik (a Gemini 3.8 Live-nál még több mint 1 mp), a Tau Voice v2 teszten 79,6% (előtte 65,1%). A Live Translate 70+ nyelvet támogat, a fordítás kezdési ideje 3 mp-ről 2 mp alá csökkent. Elérhető a Gemini appban, a Google Translate appban, Meet-ben, a Live API-n (előzetes), és az okosszemüvegen (dec. 10-től a boltokban). A hang SynthID-vízjelet kap.
**Miért fontos:** A valós idejű hang- és fordítási réteg válik a fogyasztói AI új csatájává; kisvállalkozásnak olcsó nemzetközi ügyfélszolgálat és értékesítés lehet belőle.
**Forrás:** Google Blog – https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/ – 2026. dec. 2.

## 6. **OpenAI Dots ügynök a ChatGPT Plus előfizetőknek**
**Mi történt:** Dec. 2-án az OpenAI a szeptemberben indult Dots ügynököt a Plus előfizetőknek is megnyitotta (az EGT-ben, az Egyesült Királyságban és Svájcban is), üzleti csomagok következnek. Saját virtuális számítógépe van, 10 000+ plugint használ (Slack, Gmail, Google Drive, Figma, Atlassian, Instacart stb.), vásárolni is tud a ChatGPT Walleten át (USA-ban Plus-nak). A cikk szerint a ChatGPT-nek 1,2 milliárd heti aktív felhasználója és 100 millió feletti fizető előfizetője van.
**Miért fontos:** Az ügynökök tömeges piacra lépnek; az EU-s elérhetőség miatt magyar felhasználók és kisvállalkozások is használhatják. A „vásárló ügynök" az e-kereskedelem útvonalait írhatja át.
**Forrás:** TechCrunch – https://techcrunch.com/2026/12/02/openai-rolls-out-dots-agent-to-chatgpt-plus/ – 2026. dec. 2.

## 7. **Szanders „nemzeti szükségállapotnak" nevezte az AI-t, szünetet és szuperintelligencia-tilalmat akar**
**Mi történt:** Dec. 2-án Bernie Sanders szenátor a Szenátusban azt mondta, az AI „az egész emberiséget kiirthatja", és az elkövetkező hetekben törvényt szeretne a fejlett AI szüneteltetéséről és a szuperintelligencia tilalmáról. Háttér: nov. 30-án Amodei (Anthropic) és Altman, Brockman (OpenAI) is azt mondták, hogy az iparágnak lassítania kell. Egy adat a cikkből: 2026-ban 47 helyi szavazás volt AI-adatközpontokról, és csak egy, a fejlesztést támogató ment át.
**Miért fontos:** A politikai szél fordul: a szabályozási kockázat és a helyi adatközpont-ellenállás a capex-hullám fékezője lehet. Nem világos, hogyan lenne megvalósítható egy szünet Kína mellett.
**Forrás:** TechCrunch – https://techcrunch.com/2026/12/02/bernie-sanders-declares-ai-a-national-emergency-and-calls-upon-congress-to-prevent-a-catastrophe-for-humanity/ – 2026. dec. 2.

## 8. **NSA/CISA: gyorsabb átállás kvantumbiztos titkosításra; AI-cégek kriptográfiai felfedezései**
**Mi történt:** Dec. 1-jén az NSA sürgette, hogy a legérzékenyebb hálózatok gyorsítsák az átállást a poszt-kvantum kriptográfiára (PQC); dec. 2-án az NSA, a CISA és az ONCD közös nyilatkozata szerint AI-cégek „a használatban lévő egyes titkosítási rendszerek biztonságát érintő felfedezéseket" jelentettek, de ez nem azonnali, széles körű fenyegetés. Az Anthropic kutatása szerint egy erős modell potenciálisan támadhatja a rácsalapú (lattice) kriptográfiát; gyakorlati következménye ma nincs. Az USA-ban 2026 júniusi rendelet 2035-ig ad határidőt a PQC-migrációra (kulcscsere: 2030, aláírások: 2031). Nyolc nagy cég (Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, Oracle) közösen támogatta az útmutatót (Techmeme-cím alapján).
**Miért fontos:** Az AI először jelenik meg a titkosítás kockázati tényezőjeként; hosszú távon a pénzügyi és adatvédelmi rendszerek frissítési költségeit emeli.
**Forrás:** The Record – https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance – 2026. dec. 2.; Anthropic közlemény (csak Techmeme-cím): https://www.anthropic.com/news/joint-statement-post-quantum-cryptography – dec. 2.

## 9. **Jeff Dean Discovery Loop startupja 1,2 milliárd dolláros seed-kört zárt** (fizetős, csak cím)
**Mi történt:** Az FT szerint (Techmeme-cím alapján) Jeff Dean Discovery Loop nevű cége 1,2 milliárd dolláros seed-kört gyűjtött, a Radical vezetésével. A részleteket nem láttam.
**Miért fontos:** Egy seed-kör, amely a legtöbb kockázati tőkealap teljes méretével vetekszik, mutatja, hogy a tőke továbbra is a csúcsszakemberek köré csoportosul.
**Forrás:** Financial Times – https://www.ft.com/content/58cb20e7-359f-4bc3-a30f-eeb271a57235 – 2026. dec. 2. (Techmeme-cím alapján.)

## 10. **Kínai AI-cégek a Gemini 4 modelleket „desztillálják"; a Google tiltja a gyanús fiókokat** (fizetős, csak cím)
**Mi történt:** A The Information szerint (Techmeme-cím) kínai AI-cégek igyekeznek lemásolni a Google Gemini 4 Carbon és Neon modelljeit desztillációval, a Google pedig gyanús fiókokat tilt le. A részleteket nem láttam.
**Miért fontos:** A chip-exportkorlátozások mellett az „API-n át való másolás" a technológiai verseny új frontja; az IP-védelem a modellárazásra és a hozzáférési szabályokra hat.
**Forrás:** The Information – https://www.theinformation.com/articles/googles-gemini-becomes-hottest-distillation-target-china-rivals-crack – 2026. dec. 2.

## 11. **Jio–Accenture: 480 millió dolláros vállalati AI-vegyesvállalat**
**Mi történt:** A Reliance-hez tartozó Jio Platforms és az Accenture fejenként 240 millió dollárt tesz egy közös cégbe, amely az USA-ban és Európában ad el AI-termékeket vállalati folyamatok automatizálására; működés 2027 közepén-végén indul. A termékeket előbb a Reliance telekom-, kiskereskedelmi és energiaüzletében tesztelik. Az Accenture 9000+ ügyfelet hoz. Az AI-modelleket és árakat nem közölték.
**Miért fontos:** Indiai nagyvállalat az USA/EU vállalati AI-piacra lép; az integrátorok (Accenture) a modellfejlesztők és ügyfelek közti réteget birtokolják.
**Forrás:** TechCrunch – https://techcrunch.com/2026/12/02/ambanis-jio-takes-aim-at-the-u-s-enterprise-ai-market-in-480m-venture-with-accenture/ – 2026. dec. 2.

---

## Lehetséges összefüggések
- **Chip-függetlenedés és Nvidia-kockázat egyszerre:** a Meta–Google TPU-tárgyalás (4.), az AWS Trainium/Nvidia vegyes AI Factories (1.) és a Huang-ügy (3.) együtt azt sugallják, hogy a nagy vevők csökkentik az Nvidia-függőséget, miközben az Nvidia jogi/politikai nyomás alatt áll. Ez a „megfelelőségi kockázat → vevői diverzifikáció" lánc hipotézis, nem bizonyított ok-okozat.
- **Politikai fordulat az AI-val szemben:** Szanders (7.), a vezetők nov. 30-i lassítás-felhívása és a helyi adatközpont-szavazások azt jelzik, hogy a szabályozási és társadalmi ellenállás a capex-hullám legfőbb nem-technikai korlátja lehet.
- **AI mint biztonsági tényező:** a kriptográfiai közlemény (8.) és a desztilláció (10.) mutatja, hogy az AI egyszerre támadási eszköz és védendő eszköz.
- **Szövetségek ellenfelek között:** OpenAI–SpaceX (2.) és az Anthropic–SpaceX számítási szerződés (2.) azt jelzi, hogy a kapacitás szűk keresztmetszet, és ez felülírja a rivalizálást.

## Lehetőségek (kockázattal)
- **On-premises/privát AI kisebb cégeknek és tanácsadóknak** (1.): adatvédelem-érzékeny ügyfelek (jog, egészségügy) kiszolgálása; kockázat: nincs ár- és ügyfélszám-adat, a költség valószínűleg nagyvállalati.
- **Hang- és fordítási AI ügyfélkapcsolatban** (5.): többnyelvű ügyfélszolgálat alacsony költséggel; kockázat: korai/preview állapot, hangklónozási és megfelelőségi kérdések.
- **Ügynök-alapú automatizálás (Dots)** (6.): rutinfeladatok, beszerzés automatizálása EU-ból is; kockázat: ügynök-hibák, jelszó- és fizetési hozzáférés biztonsága, platformfüggés.
- **Poszt-kvantum felkészülés-tanácsadás/auditálás** (8.): kriptográfiai leltár szolgáltatásként; kockázat: a határidők hosszúak (2030-35), a kereslet lassan jöhet.
- **Befektetői/pénzügyi oldal:** az Nvidia és a TPU-alternatívák ügyfélkockázatának figyelése; kockázat: a hírek egy része fizetős vagy csak címből ismert (4., 9., 10.), ezért ellenőrzés nélkül ne épüljön rájuk döntés.

## Kimaradt / nem találtam
- TSMC, AMD, Intel, ASML: nem találtam erre az ablakra vonatkozó hírt (a Techmeme látható része és a keresések nem hoztak).
- Tegnapi témák (Huang tanúskodása, Amazon Ergo, AWS 2M GPU, OpenAI 45 Mrd$): csak a Huang-ügy új elemei kerültek be (3.).
- Nem elérhető oldalak: The Verge, Reuters és Bloomberg cikktörzsek.

# Humanoid robotika és fizikai AI – 2026. december 18.

Megjegyzés: a keresés ezen a héten főleg a humanoidsdaily.com-ra talált friss, dátumozott anyagot (a therobotreport.com 403-at adott). Minden tétel a cikk tényleges oldaláról származik; az eredmények nagy része a gyártók/tesztelők saját közlése, nem független reprodukció. Kihagyva (már adásban volt): π1, Atlas–Hyundai, Digit 5/CES, kínai robotok koreai üzemekben.

## 1. Amazon saját robotalapmodellt építene: FAR-1 és a FAR-Draco robot
**Mi történt:** Az Amazon FAR laborja dec. 16-án bemutatta a FAR-1 Manipulation rendszert, amelyet a dec. 4-én bejelentett, 60 milliárd paraméteres FAR-1 alapmodellből finomhangoltak. Az Amazon szerint az alapmodell már kb. 500 termelésben dolgozó robotot hajt az Amazon Robotics-nál. A „Scan Anything" feladatban (zsúfolt ládából kivenni a terméket, megkeresni a vonalkódot, beolvasni, szortírozni) négy állomás 3 óra 41 perc alatt 1000+ korábban nem látott terméket kezelt; a tesztvonalkódoknak csak 1,29%-a (14/1089) szerepelt a tanításban. A „gondolkodás a cselekvés előtt" lépés a sikeres beolvasások számát 54-ről 114/órára növelte. A saját, kétkarú FAR-Draco robot átlag 7 másodperces ciklusidővel dolgozik (514 ciklus/óra). A súlyokat nem teszik közzé; sikerarányt nem közöltek.
**Miért fontos:** A raktárlogisztika a fizikai AI első valódi, pénzt termelő terepe, és az Amazon most a modell és a hardver felett is saját kontrollt épít, ahelyett, hogy külső robotgyártóktól vásárolna. Két hetente új, 100 000+ GPU-órás tanítási kör fut, vagyis a fejlődés üteme számítási kapacitás (tőke) kérdése.
**Forrás:** Humanoids Daily – https://www.humanoidsdaily.com/news/amazon-far-1-manipulation-far-draco – 2026-12-17 (a bejelentés dec. 16.)

## 2. Az OpenAI Mac-vezérlő eszközével három nap alatt valódi robotokat irányítottak
**Mi történt:** Az OpenAI dec. 14-én indította a „Skydive" képernyő-kezelő módot a ChatGPT Mac-appban (Pro előfizetőknek, API nincs; a $100-os csomagban heti 5 óra). Nem robotikai termék, de négy csapat (Tutor Intelligence, Tuesday Labs, Sharpa, Runtime) robotkarokat és kezet vezérelt vele kamerakép és képernyőn lévő gombok segítségével, robot-specifikus tanítás nélkül. A Runtime egy rajzfeladatot 106 mp alatt oldott meg; az ő becslésük szerint ugyanez imitációs tanulással 6–7 óra betanítást igényelt volna. A demók egyszeri, rövid feladatok, a készítők saját felvételei; erő- vagy finomvezérlést nem bizonyítanak.
**Miért fontos:** Ha egy általános célú modell betanítás nélkül is „elvezet" egy robotot, a robotprogramozás belépési költsége drámaian csökkenhet – kisebb cégek is építhetnek robotos megoldást anélkül, hogy saját adatgyűjtésre milliókat költenének. Egyelőre azonban demó, nem termelési rendszer.
**Forrás:** Humanoids Daily – https://www.humanoidsdaily.com/news/openai-skydive-robots-tuesday-labs-voxel-sharpa – 2026-12-17

## 3. GPT-6.3 Astra: első robotikai tesztek, 45,6%-ról 67,8%-ra ugrott a sikerarány
**Mi történt:** Az OpenAI dec. 11-én kiadott GPT-6.3 Astra modelljét három, robotos benchmarkokkal üzletelő cég tesztelte. A Current Robotics „CurrentDojo" tesztjén (négy robot, 18 feladat, 1000+ próba) az összsiker 45,6%-ról (GPT-6.2) 67,8%-ra nőtt; Unitree G1 humanoidon 66,7% (a Gemini 4 Neon 13,3%, a Claude Fable 5.2 6,7%). A költség próbánként $4,03-ról $7,27-re emelkedett. API-ára változatlan: $8 / $40 millió tokenenként (be/ki). Független reprodukció még nincs; az OpenAI saját közleménye nem tett robotikai állítást.
**Miért fontos:** A robotok „agya" egyre inkább a nagy általános modellek mellékterméke, és a Unitree-féle olcsó kínai hardver ilyen szoftverrel válik használhatóvá. Ez a szoftverréteg felé tolja az értékteremtést.
**Forrás:** Humanoids Daily – https://www.humanoidsdaily.com/news/gpt-6-3-astra-robotics-currentdojo-humanoid-dexterous-hands – 2026-12-15

## 4. Seres (AITO/Huawei) robotikai márkát indított: AIROB
**Mi történt:** A Seres dec. 14-én bejelentette az AIROB márkát ipari, szolgáltatási és fogyasztói robotokra; az első termék, a Brio négylábú robot dec. 17-én debütált a ByteDance Volcengine FORCE konferenciáján, Sanghajban (specifikáció, ár, szállítás nincs közölve). Jelzett modellek: R11 humanoid, W11 kétkaros kerekes robot, D20 kerekes-lábú járőrrobot. A CnEVPost szerint a humanoidjaik már termelési feladatokat végeznek a Seres egyik gyárában (darabszám nincs). A cikk szerint más kínai autógyártók is lépnek: XPeng (IRON), BYD, Xiaomi, Changan (2028-as tömeggyártási cél), Chery (Aimoga, 285 800 jüan).
**Miért fontos:** A kínai autóipar a meglévő gyártókapacitással, beszállítói hálózattal és saját gyáraival lép be a robotpiacra, és belső felhasználóként azonnali első vevő is. Ez árnyomást és gyors skálázást jelent a nyugati startupoknak.
**Forrás:** Humanoids Daily – https://www.humanoidsdaily.com/news/seres-airob-robotics-brand-brio-quadruped – 2026-12-15 (a Brio-debütről szóló beszámolót nem találtam; az még előzetes)

## 5. Donut Robotics: saját AI-chip humanoidokba és havi bérleti konstrukció
**Mi történt:** A tokiói Donut Robotics FPGA-prototípuson mutatta be a „Gamma" inferenciachipet: 4834 token/s egy kis modellen (SmolLM2-360M) szemben az NVIDIA H100 795 token/s-ával (ez a „6x" állítás alapja, egyenkénti kérésekkel mérve), kb. 10 W fogyasztás mellett. A végleges chiptől 15–25 W-ot várnak és a Jetson Thorhoz képest ~20-szor kevesebb energiát tokenenként (saját számítás). Terepi bevezetés 2027 második felében, tömeggyártás 2029-re. A cinnamon 2 humanoidot 50 darabos korlátozott bérletben kínálják havi ¥250 000-ért (kb. ¥3 M/év, szemben a cinnamon 1 kb. ¥18 M-os árával); a végtagok állítólag Kínából jönnek, Japánban szerelik össze.
**Miért fontos:** Megmutatja a bérleti („robot mint szolgáltatás") modellt, ami kisvállalkozásnak kezelhetőbb, mint a több milliós vételár, és azt, hogy az alkatrészfüggőség Kínától valós. A chip-állítások laboratóriumi, specifikáció és független mérés nélküliek.
**Forrás:** Humanoids Daily – https://www.humanoidsdaily.com/news/donut-robotics-gamma-chip-cinnamon-2-lease – 2026-12-15

## 6. Hyundai WIA is imitációs tanulásra állítja gyári robotjait (CarbonSix)
**Mi történt:** A Hyundai-csoport robotgyártója, a Hyundai WIA összekötötte robotplatformját a CarbonSix SigmaKit imitációs-tanulási rendszerével az uijongbui (Uiwang) kutatóközpontban; az integráció kész, a validáció indul. Demó: egy kétujjas karral védőfólia-lehúzás alufelnin. Tömeggyártási projekt még nincs, az ügyfélbemutatóktól függ. A CarbonSix 2024-es alapítású, 2025-ben $4 M seed, 2026 júliusában $40 M kört zárt. A cikk szerint a Hyundai júniusban megállapodott a Boston Dynamics teljes tulajdonlásáról a SoftBank kivásárlása után.
**Miért fontos:** A változatos, kis szériás gyártósorokon (sok típusváltás) a „megmutatom, hogy kell" típusú betanítás olcsóbb, mint a hagyományos robotprogramozás – ez a kisebb gyártók felé is nyíló út. Egyelőre kísérleti állapot.
**Forrás:** Humanoids Daily – https://www.humanoidsdaily.com/news/hyundai-wia-carbonsix-sigmakit-imitation-learning-testbed – 2026-12-16

## Lehetséges összefüggések
- **Szoftver nyel, hardver olcsul:** az Amazon FAR-1, az OpenAI-modellek és a CarbonSix mind azt mutatják, hogy a robot értéke a modellben és az adatban van; a kínai autógyártók (Seres, Chery) közben a hardvert nyomják le az árban. A kettő együtt a robotot árucikké, az AI-t a szűk keresztmetszetté teszi.
- **Számítási kapacitás mint korlát:** FAR-1 kéthetente 100 000+ GPU-órás tanítása és a GPT-6.3 magasabb próbánkénti költsége ($7,27) összekapcsolja a robotikát az AI-adatközpont-építési hullámmal és az energiaárakkal.
- **Kínai ellátási lánc:** a japán Donut Robotics kínai alkatrészekkel dolgozik, ugyanakkor kínai exportengedély-kérdés (előző adás) ezt a függést kockázattá teheti.

## Lehetőségek (kockázattal)
- **Robot mint szolgáltatás (bérlet):** havi ¥250 000 körüli (kb. 1,5–2 M Ft nagyságrend, saját becslés a jelenlegi árfolyamon, ellenőrizendő) konstrukciók kisvállalkozás számára is kipróbálhatók. Kockázat: 50 darabos, specifikáció nélküli pilot, a feladatkör szűk (őrjárat, ellenőrzés).
- **Általános modell + olcsó robotkar integrátori szolgáltatás:** a Skydive-típusú demók alapján kis integrátori vállalkozások építhetnek rá. Kockázat: a demók egyszeri próbák, nincs API, a modell árképzése és elérhetősége az OpenAI kezében van (platformfüggés).
- **Raktári/logisztikai automatizálás beszállítóként:** az Amazon-modell iránya szerint a szkennelés/válogatás érik. Kockázat: az Amazon nem adja ki a modellt, így a piac a nagy szereplők zárt rendszere felé csúszhat.

---

# Kiegészítés (más forrásokból)

Keresési megjegyzés: a Tesla Optimus (electrek/teslarati), Figure, 1X, Apptronik, Unitree-IPO és AgiBot témákban dec. 15–18-i dátumozott hírt nem találtam (a találatok áprilisi–szeptemberi, ill. nem datálható anyagok voltak, ezeket nem használtam). A reuters.com a keresőből nem elérhető. A Seres Brio dec. 17-i debütjéről utólagos, független beszámolót nem találtam, csak előzeteseket (CnEVPost, TechNode, dec. 15).

## 7. UBTech Walker S3: kilenc 3 megapixeles kamera, 2070 TOPS, 30 másodperces akkucsere, de egyelőre csak próbán
**Mi történt:** Öt UBTech Walker S3 humanoid vett részt egy kitalált barlangi mentési gyakorlatban emberi mentők mellett: átkúsztak egy szűk járaton, megtalálták a „bányászokat" és hordágyon segítettek kivinni a sérülteket. A cikk szerint ez képességteszt, nem valódi bevetés. A cég által közölt adatok: 51 szabadságfok, 2 m/s csúcssebesség, 2070 TOPS számítási teljesítmény (az előző verzió 500%-a), legfeljebb 8 óra működés, 30 másodperces akkucsere; az előző változathoz képest 14,29%-kal könnyebb, 66%-kal kevesebb vezetékkel és 50%-kal kevesebb csavarral, a javítási idő 76%-kal rövidebb moduláris cserével. Az új S3 verzió novemberben indult, az UBTech szeptemberben nyitott gyárat, amely évi 10 000+ humanoidot gyárthat.
**Miért fontos:** Az „kevesebb csavar, gyors akkucsere, cserélhető modul" a gyártási és üzemeltetési költségről szól, ami az ipari alkalmazás kulcsa (állásidő, karbantartás). Az évi 10 000 db-os kapacitás kínai léptéket jelez, de a ténylegesen szállított darabszámot a cikk nem közli. Az adatok gyártói állítások.
**Forrás:** Interesting Engineering – https://interestingengineering.com/ai-robotics/ubtech-humanoids-help-rescue-trapped-miners – 2026-12-15

## 8. A tőzsde a robotikai fordulatot jutalmazta: Seres részvénye napi limitig emelkedett az AIROB-bejelentésre
**Mi történt:** A Seres (SHA: 601127) árfolyama dec. 15-én 10%-ot emelkedett, 45,38 jüanra (kb. $7), elérve a napi korlátot, miközben az idén még mindig több mint 60%-kal alacsonyabb. A Yicai szerint több mint 10 kínai autógyártó lépett robotikába. Adatok a cikkből: az XPeng humanoid-egysége augusztusban 900 M dollár fölötti első finanszírozási kört zárt, 6,3 Mrd dollár feletti értékelésen, az Iron tömeggyártását 2027 januárjára tervezik; a Chery AIMOGA szeptemberig 3000+ robotot szállított 60+ országba; a China EV100 kutatóintézetének elnöke szerint az intelligens autók és a testet öltött AI-robotok ellátási lánca több mint 60%-ban átfedi egymást.
**Miért fontos:** Mutatja, hogy a befektetők a robotikát a gyengélkedő autóipari cégek új növekedési történeteként árazzák, és hogy a kínai autóipari ellátási lánc (akkumulátor, motor, szenzor) közvetlenül a robotgyártás alapja. Ez a nyugati startupok költségelőnyét is csökkenti. A napi limit egy napi hangulat, nem érdemi bizonyíték a megtérülésre.
**Forrás:** Yicai Global – https://www.yicaiglobal.com/news/seres-shares-hit-limit-up-as-carmaker-joins-over-10-chinese-peers-in-robotics-push – 2026-12-15. Kiegészítő (nem teljesen megnyitott, csak keresési kivonat): CnEVPost – https://cnevpost.com/2026/12/15/seres-launches-airob-robotics-brand/ – 2026-12-15

### Kiegészítő összefüggés
Az autóipari és a robotikai ellátási lánc 60%-os átfedése (China EV100) magyarázza, miért a kínai autógyártók lépnek a leggyorsabban: a motor-, akkumulátor- és szenzorkapacitás már megvan. Lehetőség magyar beszállítóknak: az autóipari alkatrészgyártás (reduktorok, mechanika) átcsoportosítható; kockázat: a kínai árverseny és a még nem bizonyított darabszámok.

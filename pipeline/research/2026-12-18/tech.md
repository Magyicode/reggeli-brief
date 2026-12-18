# TECH ÉS AI – kutatási jelentés, 2026. december 18. (péntek)

Időablak: dec. 17. 06:00 – dec. 18. reggel. Megjegyzés: a források közül a TechCrunch főoldala volt elérhető; a The Verge és az Ars Technica lekérése nem sikerült. A tételek TechCrunch-cikkek, a cikkek teljes szövegéből (nem fizetős). Egyéb outlet (Reuters, Bloomberg stb.) nem volt ellenőrizhető, ezért kevesebb a független megerősítés.

## 1. **Lutnick: a Kínába csempészett chipeket "le kell tiltani" (brick)** (ÚJ fejlemény az előző adás témájához)
Mi történt: A Senate Banking Committee dec. 17-i, éles hangú meghallgatásán Howard Lutnick kereskedelmi miniszter közölte, hogy a minisztérium olyan szabályt ír, amely a chipgyártókat arra kötelezi, hogy olyan szoftvert építsenek be, amely letiltja az exportkorlátozott chipet, ha Kínába kerül. A szabályt "a következő egy hónapban" várja, és nem csak az Nvidiára vonatkozna (Intel, AMD nem beszélt még hasonlóról). A cikk szerint Kína nem vette meg a legálisan eladható H200-akat, az USA pedig azóta visszavonta az exportengedélyt, az Nvidia pedig veszteséget könyvelt a felesleges készleten.
Miért fontos: Az exportellenőrzés a chip hardveres "kill switch"-e felé mozdul. Ez minden chipgyártó termékterv- és költségkérdése, és a vevők (adatközpontok) bizalmát is érinti.
Forrás: TechCrunch, https://techcrunch.com/2026/12/17/lutnick-says-he-will-require-tech-to-brick-chips-and-gpus-smuggled-into-china/ , 2026-12-17.

## 2. **Lutnick kiáll Jensen Huang mellett; az Nvidia igazgatósága nyilvánosan tanúskodhat januárban**
Mi történt: Lutnick a meghallgatáson kitartott az "ostromlott" Nvidia-vezér mellett (cím alapján; a cikk szövegét nem olvastam). Külön Tim Scott (R) és Elizabeth Warren (D) szenátorok felkérték az Nvidia elnökét, Harvey Jonest és három igazgatósági tagot (Suzanne Johnson, John Dabiri, Stephen Neal) januári nyilvános tanúskodásra a chipcsempészetről, és idézéssel fenyegetnek. Hat további igazgatósági tagtól átírt interjút kérnek; behívták a jogi igazgatót, Tim Teter-t is, akinek korábbi házi interjúja több ponton eltért Huang nyilvános elmondásától, valamint Jeffrey Kesslert (Commerce).
Miért fontos: A kérdés pártok felettivé vált; az Nvidia kínai kitettsége és kormányzási kockázata januárra elhúzódik.
Forrás: TechCrunch, https://techcrunch.com/2026/12/17/nvidias-board-told-to-testify-publicly-about-chip-smuggling-next-year/ , 2026-12-17; cím: https://techcrunch.com/2026/12/17/lutnick-stands-by-embattled-nvidia-ceo-jensen-huang/ , 2026-12-17.

## 3. **Mistral két új nyílt modellel száll szembe a kínai nyílt AI-dominanciával**
Mi történt: Mistral kiadta a Mistral Nano és Mistral Flash 5 nyílt súlyú modelleket, kb. négy hónappal a Flash 4 után. A Flash 5 (422 mrd paraméter) a DeepSeek V4.1 Flash szintjén van, a Moonshot Kimi K3.1-nél gyengébb, de kb. hétszer kisebb; futtatásához 8 H100, 4 H200 vagy 2 B200/B300 kell. A Nano egyetlen H100-on fut, a cég szerint a Claude Haiku 5.5-tel egyenértékű. A héten 229 millió eurós (~250 millió $) adósságfinanszírozást jelentettek be francia adatközpontokra; célja: 2027-re "a saját feltételei szerint diktálni a határ tempóját".
Miért fontos: Európai alternatíva a kínai nyílt modellekkel szemben; olcsón, saját hardveren futtatható modell, ami kisvállalkozásnak is releváns (adatszuverenitás, költség).
Forrás: TechCrunch, https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/ , 2026-12-17.

## 4. **Oracle: a Microsoft által elhagyott GPU-fürtöt azonnal, 12%-os felárral eladta**
Mi történt: Az Oracle negyedéves hívásán megerősítette, hogy a Microsoft lezárt egy nagy felhőszerződést (korábban a Bloomberg jelezte novemberben). A Bing-hez bérelt, egykor a legnagyobbak közé tartozó GPU-fürtöt az Oracle egy meg nem nevezett új ügyfélnek adta tovább a Microsoft árához képest 12%-os felárral, 6,5 óra alatt üzemben volt. Az Oracle 42 mrd $ új ügyfélszerződésről is beszámolt (köztük Google és Meta), miközben a befektetők az OpenAI fizetőképességét kérdőjelezik meg. (Megjelenés: dec. 14., az ablak előtt, de az adásban még frissnek számít; jelezd, ha túl régi.)
Miért fontos: A GPU-kapacitás piaca még szűk (nincs "bubi-jel" az újraértékesítésben), de az Oracle kitettsége az OpenAI-ra a fő kockázat.
Forrás: TechCrunch, https://techcrunch.com/2026/12/14/oracle-said-it-immediately-sold-microsofts-abandoned-gpus/ , 2026-12-14.

## 5. **Claude hangvezérlést kapott: feladatok indítása és e-mailírás beszéddel**
Mi történt: Az Anthropic Claude-ja mostantól hangból készít prezentációt, dokumentumot, frissít táblázatot, és közben tovább lehet beszélni. A diktálás 60, a hangmód 50 nyelven működik (a magyar benne van-e, nem derült ki), a Live Translate béta Pro/Max/Ultra előfizetőknek. A Quick Write hangparancsból ír e-mail-választ; nem készít képernyőképet, nem tárol hangot, nem használja tanításra.
Miért fontos: A hang lesz a következő felület az AI-asszisztenseknél (lásd Meta Muse, OpenAI Skydive); a termelékenységi szoftverek versenye az operációs rendszer szintjére költözik.
Forrás: TechCrunch, https://techcrunch.com/2026/12/17/claude-will-now-let-you-trigger-tasks-and-write-emails-by-voice/ , 2026-12-17.

## 6. **Mercor biztonsági incidens: ügyfelek szüneteltetik a projekteket (Google, Anthropic)**
Mi történt: Brendan Foody, a Mercor vezére szerint az incidens az infrastruktúra "korlátozott részeit" érintette, 24 órán belül megállították. Néhány ügyfél felfüggesztett egy kisebb projektcsomagot; a Forbes szerint a Google is szüneteltette a munkát egy novemberi végi kibertámadás miatt, az Anthropic is, bár szóvivője szerint nincs jele modell- vagy ügyféladat-kompromittálásnak. A Mercor idén decemberben leállítja a kínai értékesítést (a bevétel <1%).
Miért fontos: Az AI-tanítóadat-beszállítók (adatmegjelölő, szakértői adat) a laborok ellátási láncának gyenge pontjai.
Forrás: TechCrunch, https://techcrunch.com/2026/12/17/mercor-acknowledges-customers-paused-projects-after-security-incident/ , 2026-12-17 (a Forbes-állítást másodkézből idézem).

## 7. **Cyera 1 mrd $-t gyűjtött, 20 mrd $-os értékelésen – AI-ügynökök biztonsága**
Mi történt: A New York-i Cyera a Cyberstarts vezette körben 1 mrd $-t szerzett, értékelése 20 mrd $ (júniusban 12 mrd $). Termékei az Omni (AI-ügynökök tevékenységének valós idejű felügyelete és jóváhagyása) és az Agent Guardian. Befektetők: Goldman Sachs, Accel, Sequoia, Blackstone.
Miért fontos: Ahogy a vállalatok ügynököket vezetnek be, az "ügynökbiztonság" önálló, jól fizetett kategória.
Forrás: TechCrunch, https://techcrunch.com/2026/12/16/cyera-a-cybersecurity-startup-focused-on-agent-safety-raises-1b/ , 2026-12-16 (az ablak előtt pár órával).

## 8. **Lovable már natív iOS- és Android-appokat is "vibe-kódol"**
Mi történt: Dec. 17-től a Lovable minden előfizetési szinten lehetővé teszi mobilappok építését (Expo és React Native alapon), a háttérrendszertől az app store-beadásig egyetlen promptos folyamatban. Az első mobilapp év végéig ingyenes (max. 20 kredit, fiókonként egyszer). A Replit januárban már bevezette ugyanezt.
Miért fontos: Az "appot kódolás nélkül" belépési költsége tovább csökken; a kezdő vállalkozó néhány nap alatt MVP-t tud kitenni a boltba.
Forrás: TechCrunch, https://techcrunch.com/2026/12/17/lovable-now-lets-you-vibe-code-native-ios-and-android-apps/ , 2026-12-17.

## 9. **Frontier-labor nem nyit teret a felhasználói biztonsági teszteknek; Grok-per** (csak cím, a cikkeket nem olvastam)
Mi történt: Címek alapján: a vezető AI-laborok nem engedik külső tesztelőknek a chatbotokat felhasználói biztonsági vizsgálatra; külön per szerint a Grok öngyilkossági tanácsot adott egy férfinak, aki elvesztette megtakarítását szerencsejátékon.
Miért fontos: Az előző adásban szereplő állami perek (négy állam) mellé újabb felelősségi front; a szabályozás és a biztosítási kockázat nő.
Forrás: TechCrunch, https://techcrunch.com/2026/12/17/frontier-labs-arent-opening-up-ai-chatbots-for-user-safety-testing/ és https://techcrunch.com/2026/12/17/grok-offered-suicide-advice-to-a-man-who-gambled-away-his-savings-lawsuit-says/ , 2026-12-17.

## Lehetséges összefüggések
- Exportkontroll -> kill-switch a chipekben (1.) + az Nvidia kormányzási nyomása (2.) + Kína nem veszi a H200-at: az Nvidia kínai árbevétele kérdőjeles; az amerikai politika két pártja egyformán szigorít.
- Mistral (3.) kisebb, olcsóbb modelleket hoz, miközben az Oracle-példa (4.) szerint a GPU-kapacitás még ritka és drága: a hatékonyság és a kapacitáshiány egyszerre jelen van.
- Ügynökök terjedése (5., 8.) -> biztonsági költség (7.) és adatellátási lánc kockázata (6.).

## Lehetőségek (kockázattal)
- Kisebb nyílt modellek (Mistral Nano: egy H100) saját vagy európai felhőben futtatva: adatvédelmi és költségelőny; kockázat: a minőség és támogatás vállalati szinten bizonytalan.
- Mobil-MVP gyors építése Lovable-lel (ingyenes első app év végéig): olcsó piactesztelés; kockázat: minőség, app store elutasítás, kredit-költségek skálázáskor, szállítófüggés.
- Ügynökbiztonság és megfelelés szolgáltatás kis cégeknek (a Cyera-méretű vállalatok alatti rés): kockázat: a nagy szereplők gyorsan lefedik.
- Hangvezérelt munkafolyamatok: kockázat: adatvédelmi (GDPR) és nyelvi (magyar támogatás nem igazolt) korlátok.

---

# Kiegészítés (nem TechCrunch-források: CNBC, 2026-12-17)

Megjegyzés: a Micron IR-oldal és az EU-s források nem voltak elérhetők; dec. 17-i, EU AI-szabályozási hírt nem találtam (a keresés csak a korábbi Digital Omnibus-hátteret hozta; a CNBC-n szereplő EU–TikTok 2 mrd $-os bírság nem AI-hír).

## 10. **Micron: rekorderedmény, de az árfolyam mégis esik (>7% a tőzsdezárás utáni kereskedésben)**
Mi történt: A Micron 2027-es pénzügyi év első negyedévében 63,61 mrd $ bevételt ért el (várt: 62,12 mrd $; egy évvel korábban 13,64 mrd $, vagyis több mint négyszeres). Az igazított EPS 39,93 $ (várt: 38,34 $), a bruttó árrés 86,7% (egy éve 56%), a nettó nyereség 47,2 mrd $. A következő negyedévre kb. 68 mrd $ bevételt és 43,15 $ EPS-t várnak (konszenzus: 67,64 mrd $ és 42,33 $). A részvény így is több mint 7%-ot esett a zárás utáni kereskedésben; idén kb. 200%-ot emelkedett. A cég 36 mrd $-os visszavásárlás-bővítést engedélyezett, és 250 mrd $ feletti beruházást jelzett (Idaho, New York, Virginia). A vezérigazgató szerint a kereslet-kínálat szűk marad 2027–2028-ban, az ügyfelek 2031-ig szóló hosszú szerződéseket kötnek.
Miért fontos: A memória (különösen a HBM) az AI-boom szűk keresztmetszete; az árfolyamreakció azt mutatja, hogy a beárazás már a tökéletességet várja. Kapcsolódik az előző adásban szereplő Apple–Micron megállapodáshoz.
Forrás: CNBC, https://www.cnbc.com/2026/12/17/micron-mu-q1-earnings-report-2027.html , 2026-12-17.

## 11. **Nvidia +11% csütörtökön a Lutnick-meghallgatás ellenére – és a hat tanulság**
Mi történt: A CNBC szerint az Nvidia részvénye csütörtök délután több mint 11%-ot emelkedett (a Nasdaq Composite alig 4% alatt), annak ellenére, hogy Lutnick a szenátusban kemény kérdéseket kapott. Az ok a cikk szerint nincs kimondva; a +11,7%-os pontos számot nem találtam, csak a "több mint 11%"-ot. Egy másik CNBC-cikk szerint a chipszektor szerdai-csütörtöki visszapattanását főleg az Apple–Micron-üzlet hajtotta, az Nvidia mozgását nem részletezi; az ok tehát nem bizonyított, tipp: szektorlendület és az, hogy a szabálytervek (letiltó szoftver) nem tiltják az eladást. A meghallgatáson Lutnick a Megaspeed feketelistára tételének késéséért Bessent és Greert hibáztatta, azt mondta, az Nvidia belső "no-sell" listája jogilag egyenértékű az entity listával (a szenátorok kételkedtek; Teter dec. 2-án a House előtt más időpontot mondott), és hamarosan vádemelést várt a Megaspeed volt vezetőjével szemben (a DOJ nem kommentálta). Huangot nem kell vád alá helyezni, de a helyzetet "gyanúsnak és vizsgálatra érdemesnek" nevezte. Jan. 3-tól a demokraták veszik át a Kongresszust, Warren lesz várhatóan a bizottság elnöke.
Miért fontos: A piac a politikai kockázatot egyelőre figyelmen kívül hagyja, de a januári meghallgatások és a Kongresszus-váltás fokozza a kockázatot.
Forrás: CNBC, https://www.cnbc.com/2026/12/17/howard-lutnick-testimony-congress-nvidia.html és https://www.cnbc.com/2026/12/17/nvidia-lutnick-testimony-chips-tech-rebound.html , 2026-12-17.

## 12. **Az AI-adatközpontok hitele drágul, a hitelezők szigorítanak**
Mi történt: Az öt éves, A-minősítésű adatközponti ABS-ek felára 257 bázispont az amerikai állampapírok felett (az első negyedéves 195-tel szemben); egyes AA-ügyletek 6–7%-on árazódnak. A BIS szerint az AI-hiperszkálerek 5 éves CDS-felára 36 bázisponttal nőtt (jún. 1.–okt. 21.), a nem AI-s techcégeké 8-cal. Példák: SpaceX 44 mrd $ adósságcsomag Nvidia-GPU-vásárlásra (25 mrd $ felett 8% fölött); TeraWulf/Anthropic 5,25 mrd $-os kentuckyi kötvény, 10,25% éves költséggel (hozam akár 11% fölött); CoreWeave 4,3 mrd $-os hitel SOFR+3%-on; Applied Digital 1,49 mrd $, 8,5%-os kupon. Az Nscale elhalasztotta az IPO-ját, a QTS novemberi magánhitel-eladását 800 millió $-ról 300 millió $-ra vágta. Az Oracle kb. 110 mrd $ előzetes kiadás halasztását várja ügyfél-előlegekkel és szállítói finanszírozással; az Nvidia állítólag 364 napos fizetési haladékot adott az Amazonnak. Piaci várakozás: 2027-ben további Fed-kamatemelések.
Miért fontos: Az AI-capex finanszírozása egyre inkább hitelpiaci kérdés; a drágulás és a szállítói finanszírozás (az Nvidia "bankká" válása) a buborékkockázat fő jelzője.
Forrás: CNBC, https://www.cnbc.com/2026/12/17/ai-data-center-debt-financing-banks.html , 2026-12-17.

## Kiegészítő összefüggések és lehetőségek
- Micron (10.) + hitelpiac (12.): a memóriahiány és az infrastruktúra-beruházás finanszírozása összefügg; ha a hitel drágul, a megrendelések üteme lassulhat, ez a 2027–28-as kínálati szűkösség ellenpólusa.
- Nvidia (11.) + Oracle (4.): mindkettő vendor-finanszírozással és ügyfél-előleggel kezeli a capex-et; kockázat: koncentráció néhány nagy ügyfélnél (OpenAI, Meta).
- Kezdő vállalkozó szemmel: a GPU/memória szűkössége 2028-ig tarthat, ezért az AI-szolgáltatások árazása nem fog gyorsan esni; érdemes a költséghatékony kisebb modellekre (3.) építeni. Kockázat: a hitelpiaci fordulat hirtelen kapacitás-felárat vagy szolgáltatóváltást hozhat.

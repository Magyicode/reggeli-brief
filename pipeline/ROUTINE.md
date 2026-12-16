# Reggeli Brief – napi rutin (ütemezett Claude-ügynök)

Ez a fájl az ütemezett ügynök utasítása. Hétköznap 02:30-kor (Europe/Budapest) fut, a repó gyökerében; az adásnak reggelre kell elkészülnie.
Cél: 07:00-ra kész legyen a napi adás a PWA-ban.

## 0. Időablak
- Kedd–péntek: az előző nap 06:00-tól ma reggelig megjelent hírek.
- Hétfő: péntek 18:00-tól hétfő reggelig (hétvége).
- `DATE` = a mai dátum (YYYY-MM-DD, Budapest szerint). Ha `docs/episodes/DATE/script.json` már létezik, állj meg.

## Szerkesztési fókusz (a felhasználó kérése, 2026-10-26)
- **Erős tech-fókusz**: a hírek és a podcast-idő kb. fele tech, AI, humanoid robotika és startupok.
- **Humanoid robotika** minden adásban (Tesla Optimus, Figure, Agility, Apptronik, 1X, Boston Dynamics, Unitree, UBTech, AgiBot, Xpeng, Sanctuary; finanszírozás, gyártási volumen, ipari bevezetések, kínai verseny, alkatrész-ellátási lánc).
- **Startup-ökoszisztéma** minden adásban: nagy körök, exitek, VC-trendek, akcelerátorok globálisan + EU/CEE/magyar startupok (pl. Shapr3D, Bitrise, Commsignia, AImotive, Turbine, Hiventures, Lightyear-portfóliók, Startup Hungary, Hungarian Startup University Program).
- Továbbra is: világpolitika, kvantum, politika, pályázatok; mindig EU, Kína, Magyarország, USA.
- **Pályázatok (felhasználói kérés, 2026-10-27, szigorítva 2026-12-16)**: pályázati tétel CSAK akkor kerülhet az adásba, ha (a) ténylegesen ÚJ kiírás jelent meg az időablakban, vagy (b) kezdő vállalkozóknak / ötletfázisú projekteknek szóló, KÖZELI határidejű (kb. 4–5 héten belüli) felhívás van nyitva. Régi hír, folyamatos tőkealap, nagyvállalati/kutatói vagy távoli határidejű program nem szerepelhet pályázatként. Ha egyik feltétel sem teljesül, a pályázati tételek elmaradnak (a podcastban egy mondat: „ma nincs új vagy sürgős pályázat kezdőknek”), a rovatban ekkor csak a politikusi összefoglaló marad. Ha van tétel: magyar korai fázisú lehetőségek elöl; tételenként kinek szól (ötlet / pre-seed / induló cég), mennyi pénz, milyen formában, határidő, mennyire egyszerű beadni.
- **Politikusi posztok a pályázati rovatban (felhasználói kérés, 2026-11-25, bővítve 2026-11-30 és 2026-12-16)**: a pályázati kutató nézze át Tanács Zoltán (tudomány- és technológiapolitikáért felelős miniszter), Kapitány István (gazdasági és energiaügyi miniszter) és Magyar Péter miniszterelnök nyilvános közösségimédia-posztjait az időablakban (Facebook, LinkedIn, X, Instagram, YouTube, TikTok és bármely más felület), ÉS minden róluk szóló hírcikket az időablakban (nyilatkozat, interjú, bejelentés, parlamenti felszólalás, intézkedés, és olyan hír is, amely egy korábbi lépésükhöz kapcsolódik – pl. egy általuk tett feljelentés fejleménye). Keress mindhárom névre külön a portfolio.hu, telex.hu, index.hu, hvg.hu, 444.hu, economx.hu, vg.hu, forbes.hu, qubit.hu, mti.hu oldalakon. MINDEN adásban foglalja össze a posztok tartalmát, témától függetlenül (nem csak a pályázatokat): politikusonként 1–4 érdemi poszt, platform, nap, 1–2 mondatos összefoglaló a gazdasági relevanciával. Ezek a pályázati rovat végén egy „Politikusi posztok” tételben (vagy politikusonként egy-egy tételben) jelennek meg, és a podcast pályázati blokkjában is röviden elhangzanak. Pályázati információ ezekből CSAK akkor kerüljön be, ha ténylegesen új kiírást vagy támogatási programot jelentenek be (konkrét felhívás, keret, célcsoport vagy határidő); általános ígéret vagy tervezett program pályázatként nem szerepelhet. Forrásként a poszt pontos URL-je kell; ha a felület bejelentkezés nélkül nem olvasható, a posztról beszámoló hírcikk (pl. Portfolio, Telex, HVG) URL-je. Az összefoglalóban jelöld, hogy saját poszt vagy róla szóló cikk. Csak akkor mondd, hogy „nem találtunk semmit”, ha sem poszt, sem róla szóló cikk nincs az ablakban.

## 1. Kutatás – 8 párhuzamos kutató ügynök
Indíts EGYSZERRE 8 `general-purpose` ügynököt (Agent tool, egy üzenetben). **Modell (felhasználói döntés, 2026-12-07): minden kutató ügynököt `model: "sonnet"` paraméterrel indíts** – 8 párhuzamos Opus-ügynök kimeríti az 5 órás limitet; a szerkesztést és az írást (2. fejezet) te magad végzed a saját (Opus) modelleddel, hogy a minőség a legjobb maradjon. Mindegyik kapja meg az időablakot, a célközönséget
(„egy kezdő vállalkozó és egy gazdasági szakember, aki látni akarja a világ összefüggéseit”) és ezeket a szabályokat:
- csak olyan hír, amit ténylegesen megtalált, pontos URL-lel és megjelenési dátummal; semmit nem talál ki;
- fizetős cikknél csak a címre/leadre támaszkodik, és ezt jelzi;
- tételenként: Cím (magyarul) · Mi történt (2–4 mondat, konkrét számokkal) · Miért fontos · Forrás: outlet + pontos URL + dátum;
- a végén: „Lehetséges összefüggések” és „Lehetőségek” (kockázattal).

| # | Rovat (`section` id) | Fő források |
|---|---|---|
| 1 | Magyarország + EU gazdaság/politika (`magyarorszag`, `eu`) | portfolio.hu, hvg.hu, telex.hu/g7, penzcentrum.hu, forbes.hu, mnb.hu, hu.euronews.com, politico.eu, spiegel.de |
| 2 | Globális makró és piacok (`piacok`) – pénteki/előző napi zárás, olaj, arany, dollár, hozamok, BTC, a hét naptára | reuters.com, bloomberg.com/europe, ft.com, wsj.com, economist.com, marketwatch.com, finance.yahoo.com, nytimes.com, bbc.com |
| 3 | Tech és AI (`tech`) – modellek, termékek, Big Tech, chipek, AI-szabályozás; 8–12 tétel | techcrunch.com, theinformation.com, bigtechnology.com, stratechery.com, wired.com, forbes.com, theverge.com, arstechnica.com, techmeme.com |
| 7 | Humanoid robotika és fizikai AI (`humanoid`); 4–7 tétel, 3 napos ablak is jó | therobotreport.com, ieee spectrum robotics, techcrunch.com/robotics, humanoidsdaily.com, electrek.co, scmp.com tech, reuters.com |
| 8 | Startup-ökoszisztéma (`startup`) – globális körök/exitek + EU/CEE/magyar startupok; 6–9 tétel | techcrunch.com, news.crunchbase.com, sifted.eu, eu-startups.com, tech.eu, forbes.hu, portfolio.hu, hvg.hu, telex.hu |
| 4 | Kvantum és deep tech (`kvantum`) – szélesebb, 3–4 napos ablak is jó | quantumcomputingreport.com/news/, thequantuminsider.com/category/daily/ |
| 5 | Pályázatok, finanszírozás (`palyazatok`) – **elsőként kezdő startupoknak és ötletfázisú projekteknek szóló, kiemelten MAGYAR lehetőségek** (pre-seed/ötlet-támogatás, inkubátor- és akcelerátorprogramok, kockázati tőke első körök, egyetemi startup-programok, fiatal vállalkozói és induló kkv-támogatások, pitch-versenyek díjakkal), utána EU-s/nemzetközi felhívások; csak az időablakban megjelent ÚJ kiírások és a kezdőknek szóló, ~4–5 héten belüli határidejű nyitott felhívások (ha nincs ilyen, ezt jelentse, ne töltsön ki régi hírekkel) | palyazat.gov.hu, NKFIH (nkfih.gov.hu), Hiventures, MFB, MVA/HIPA, Startup Hungary, Hungarian Startup University Program (HSUP), egyetemi inkubátorok (BME, ELTE, Corvinus, SZTE, DE), akcelerátorok és pitch-versenyek, forbes.hu, portfolio.hu, penzcentrum.hu; EU: EIC, EIT, Horizon Europe, Digital Europe, ec.europa.eu funding & tenders; politikusok: Tanács Zoltán, Kapitány István és Magyar Péter közösségimédia-posztjai (Facebook, LinkedIn, X és minden más felület) ÉS minden róluk szóló hírcikk az időablakban (tartalmi összefoglaló minden adásban; pályázatként csak új kiírás, lásd a szerkesztési fókuszt) |
| 6 | Kína, USA, EU, világpolitika (`kina`, `usa`, `eu`, `vilag`) | reuters.com, bbc.com, ft.com, economist.com, nytimes.com, politico.eu, spiegel.de, scmp.com, caixinglobal.com |

Mentsd a 6 jelentést: `pipeline/research/DATE/<rovat>.md` (a későbbi ellenőrizhetőségért).

### 1b. Minőségi kör (a jelentések után, a szerkesztés előtt)
- Olvasd át a 8 jelentést. Ha egy rovat gyenge (a kértnél jóval kevesebb tétel, sok „csak cím/lead”, hiányzó záróárak/forint, vagy az időablakon kívüli hírek), az adott ügynököt folytasd a SendMessage toollal (ha nincs betöltve: ToolSearch „select:SendMessage”) célzott kéréssel és konkrét oldalakkal (pl. portfolio.hu/deviza, investrade.com market review, telex.hu/cimke/…), legfeljebb ~6 perc munkára. Ne indíts helyette új ügynököt.
- Nézd meg az előző adás episode.json-ját (docs/episodes/ legutóbbi dátuma), és ne ismételd a már elhangzott híreket; ha egy témában új fejlemény van, csak az újat mondd el.
- Szám csak a jelentésekből kerülhet a szövegbe; a napnevet a dátumokhoz ellenőrizd (python3 -c "import datetime; ...").

## 2. Szerkesztés – főszerkesztő (te magad)
Profi gazdasági és üzleti elemzőként dolgozz. Szűrd ki az ismétlődést, ellenőrizd, hogy minden tételnek van URL-je és dátuma,
és keresd az összefüggéseket a rovatok között (energia → infláció → jegybankok → forint; AI-capex → chipek → áram; Kína → EU-vámok → magyar gyárak).
Fókusz: tech, AI, világpolitika, kvantum, politika, pályázatok; mindig érintsd az EU-t, Kínát, Magyarországot és az USA-t.

### 2a. `docs/episodes/DATE/episode.json` (az írott, részletes változat)
```json
{
 "date": "DATE",
 "title": "Rövid, ütős cím (max ~70 karakter)",
 "coverage": "Lefedett időszak, pl. 2026. okt. 23. (péntek este) – okt. 26. (hétfő reggel)",
 "headline": "1–2 mondatos összefoglaló: a nap fő története és miért számít",
 "markets": [{"label": "EUR/HUF", "value": "367,4", "change": "+0,25%"}],
 "sections": [
  {"id": "piacok|magyarorszag|eu|usa|kina|vilag|tech|kvantum|palyazatok", "title": "Rovatcím",
   "items": [{"title": "…", "body": "3–5 mondat, konkrét számokkal", "why": "1–2 mondat",
              "sources": [{"name": "Portfolio", "url": "https://…", "date": "okt. 26."}]}]}
 ],
 "connections": [{"title": "…", "body": "…"}],
 "opportunities": [{"title": "…", "body": "…", "risk": "…"}],
 "calendar": [{"when": "Szerda", "what": "Fed kamatdöntés"}]
}
```
- Összesen 30–45 hír, rovatonként 3–6. Minden hírnél legalább 1 forrás pontos URL-lel.
- `markets`: csak a jelentésekben szereplő számok.

### 2b. `docs/episodes/DATE/script.json` (a podcast szövege, ~15 perc)
Két műsorvezető: **Noémi** (`noemi`, vezeti a műsort) és **Tamás** (`tamas`, elemző). Természetes, élőbeszédszerű magyar párbeszéd.
- Összesen **1900–2100 szó** (≈15 perc). Szegmensenként 40–160 szó.
- Szerkezet és `section`/`chapter`: Bevezető (intro) → Piacok (röviden) → Tech & AI → Humanoid robotika (`humanoid`) → Startup-ökoszisztéma (`startup`) → Kvantum → Magyarország → EU → USA → Kína → Világpolitika → Pályázatok → Összefüggések (`osszefugges`) → Lehetőségek (`lehetoseg`) → Zárás (`zaras`).
- Szóköltség: tech + humanoid + startup + kvantum ≈ 45–50%; a `sections` tömb is ebben a sorrendben legyen.
- Felolvasásra írj: a számokat szóval vagy egyszerű alakban („három egész kilenc tized százalék”, „367 forint”), rövidítéseket bontsd ki első előforduláskor, kerüld a zárójeleket és URL-eket. A forrásokat névvel említsd („a Portfolio szerint”).
- A zárásban mondd el, hogy a pontos forráslinkek az appban vannak, és hogy ez nem befektetési tanácsadás.

## 3. Ellenőrzés
- `python3 -c "import json;json.load(open('docs/episodes/DATE/episode.json'));json.load(open('docs/episodes/DATE/script.json'))"`
- Szószám ellenőrzés a script.json-ra (1900–2100).

## 4a. Publikálás claude.ai Artifactként (jelenlegi, helyi mód – amíg nincs GitHub)
1. `.venv/bin/python pipeline/build_episode.py DATE` (hang + fejezetek + index.json; ~15 perc legyen)
2. `python3 pipeline/build_artifact.py` → kiírja a `files` térképet
3. Artifact tool publish: `file_path` = `/Users/magyarpeter/Claude/reggeli-brief/artifact/index.html`,
   `url` = `https://claude.ai/artifact/9JdpEASFYcadpm14CamXUr`, `root` = `/Users/magyarpeter/Claude/reggeli-brief`,
   `files` = a 2. lépés kimenete (az új nap episode.json + audio.mp3 fájljaival együtt). Ne adj `icon`-t.
4. PushNotification: a nap címe + „kész”.

## 4b. Publikálás GitHubra (ha már van repó)
```
git add docs/episodes/DATE pipeline/research/DATE
git commit -m "episode: DATE"
git push origin main
```
A push elindítja a „Build episode audio” GitHub Actiont: legenerálja az `audio.mp3`-at (edge-tts, Noémi + Tamás hang),
a fejezetjelölőket és az animációs burkológörbét, frissíti az `index.json`-t, majd a GitHub Pages kiszolgálja.

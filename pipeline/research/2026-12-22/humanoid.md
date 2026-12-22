# Humanoid robotika és fizikai AI: jelentés a dec. 22-i adáshoz

**Forrásmegjegyzés:** a therobotreport.com 403-at adott. A reuters.com nem érhető el a kereső számára. A tételek a humanoidsdaily.com cikkeiből és a humanoid.guide híroldaláról származnak. Nem találtam Tesla Optimus, Figure, Boston Dynamics vagy Xpeng újdonságot a 3 napos ablakban, ezeket nem találtam ki. A cikkek teljes szövegét olvastam. A Generative Bionics és a SoftBank–Daiwa House tételnél csak a címet láttam.

---

**1. Az OpenAI robotikai modellt mutatott: GPT-Ada a Voyager programban**
- **Mi történt:** Az OpenAI hétfőn (dec. 22-i beszámoló szerint) elindította a Voyager programot. Ebben korlátozott partnerkör kap hozzáférést a még nem publikus modellekhez. Az első modell a GPT-Ada, és az OpenAI szerint 50 belső feladaton, valódi laborrobotokon és szimulátorban is jobb a korábbi modelleknél. A robotot és gyártóját nem nevezték meg. A demókban a robot eltávolított egy kinyomtatott vázát a 3D-nyomtatóból, és Csajkovszkij-darabot játszott zongorán. Hangjegyből a hiányzó 12-ből (59-ből) 20 percen belül mind a 59-et eltalálta. Az OpenAI valós idejű robotikai API-t tervez, de dátumot és árat nem közölt. A modellt kiberbiztonsági kockázatban „Critical" besorolásúnak minősítették.
- **Miért fontos:** A robotok „agya" egyre inkább általános célú AI-modell lesz, nem robotspecifikus szoftver. Ez a Nvidia, a Google és a startupok versenytársa. Az indulópartnerek (AMD, Shopify, Epic Games, Higgsfield, Diode Computers) közül egyik sem robotgyártó, vagyis egyelőre bemutató, nem termék. Az OpenAI saját humanoidot is tervez: a Fortune szerint az első nyilvános demó célja 2027.
- **Forrás:** Humanoids Daily, https://www.humanoidsdaily.com/news/openai-voyager-gpt-ada-robotics, 2026. dec. 22.

**2. Az LG robot-AI modellje elsőként kapott UL 3115 tanúsítást**
- **Mi történt:** A UL Solutions tanúsította az LG CLOiD robotjait vezérlő látás-nyelv-akció (VLA) modellt. Az LG ezt dec. 14-én jelentette be, és szerinte ez az első UL 3115 tanúsítvány ipari robotok AI-szoftverére. A modell az Nvidia Isaac GR00T 1.7-re épül. A bizonyítékok jó része a tennessee-i gyár gyártósoros próbájából jön, de az LG nem publikált feladatokat, robotszámot vagy eredményt. A tanúsítvány csak a szoftvert és az adatkezelést fedi le, a hardvert külön kell értékelni. Az LG 2027. jan. 5-én, Las Vegasban mutat be kétlábú CLOiD-ot.
- **Miért fontos:** Az ipari bevezetés egyik gátja a biztonsági és megfelelőségi bizonyíték. Az első szabványos „pecsét" az AI-szoftverre belépési feltétel lehet a gyáraknál. A hardvertanúsítás hiánya miatt még nem teljes a kép.
- **Forrás:** Humanoids Daily, https://www.humanoidsdaily.com/news/lg-ul-3115-certification-cloid-vla-model, 2026. dec. 22.

**3. Rhoda AI: gyártásban dolgozó robot egy német autógyártónál**
- **Mi történt:** A Rhoda AI szerint a Direct Video-Action (DVA) modellel működő robotja éles gyártásban dolgozik egy nagy német autógyártónál (dec. 18-i bejelentés). Golyóscsapágyakat csomagol ki egy hajtótengely-gyártósornál, amely naponta több tízezer tengelyt gyárt. A vevő neve jövő évben derül ki. A cég „nem pilot, nem POC, nem demó" jelzővel illette. A robot dobozonként tucatnyi lépést végez, de a cég nem közölt beavatkozási arányt, ciklusidőt vagy üzemidőt, és azt sem, hány robot fut. A Humanoids Daily kérdéseire még nem válaszolt.
- **Miért fontos:** Valódi fizetős bevezetés, de nem humanoid: két karos, kerekes bázisú robot. Az ipari áttörés valószínűleg nem emberszerű formában jön. A távoli emberi beavatkozás (monitorozó központ) a modell része, ezért a „autonómia" állítást óvatosan kell kezelni.
- **Forrás:** Humanoids Daily, https://www.humanoidsdaily.com/news/rhoda-ai-dva-production-german-automaker-ball-bearings, 2026. dec. 19. (listázva; a cég bejelentése dec. 18.)

**4. Aktoria: 6 millió dolláros magfinanszírozás a távvezérléses adatüzletre**
- **Mi történt:** Az Accel vezetésével 6 millió dolláros seed kört zárt az Aktoria (2026-ban alapított, San Francisco), a Y Combinator és üzleti angyalok részvételével. Mexikóból, Marokkóból és Indiából operátorok vezérelnek távolról robotokat, és minden munkamenetet, a hibákat és az átvételeket is felveszik tanítóadatnak. Jan.-tól öt platformot (köztük Unitree G1) vesznek fel. A cég szerint nyereséges és hetente hat számjegyű szerződéses bevételt hoz, de ezt nem igazolta, vevőt és árat nem közölt. Saját számításuk: 95%-os sikerráta mellett 1000 feladat/órán 50 emberi korrekció kell óránként, nagy léptékhez ~99,99% kellene.
- **Miért fontos:** A szűk keresztmetszet az adat és a megbízhatóság. Érdekes üzleti réteg, hogy olcsó munkaerő távolról „tanítja" a robotokat. Az állításokat érdemes hitelesítésig fenntartással kezelni.
- **Forrás:** Humanoids Daily, https://www.humanoidsdaily.com/news/aktoria-robotics-6m-seed-accel-teleoperation-intervention-data, 2026. dec. 22.

**5. Unitree nyílt forráskódúvá tette a RobotSkills könyvtárat**
- **Mi történt:** A 13 készségből álló, Apache 2.0 licencű könyvtárral kereskedelmi AI-modellek (Claude, GPT, DeepSeek) vezérelhetik az R1-D, R1-7a és G1-D robotokat, adatgyűjtés és tanítás nélkül, egy leírt „skill" alapján. Az R1-7a ára 1650 dollártól indul. A markerrendezési tesztben a futási idő modellenként 20,6–43,6 perc, az API-költség 1,42–5,93 dollár volt. A demók gyorsítottak, a beállításhoz vészleállító és ember kell a robot mellett. A tárhely dec. 19-én 355 csillagnál tartott. Az nyilvánosságra hozatal időpontjai (okt. 28 repo, dec. 11 X-poszt) a cikk szerint korábbiak, így a dec. 19-i dátum a listázásé.
- **Miért fontos:** A kínai gyártó az árversenyen túl a szoftveroldalt is nyitja: aki olcsó hardverre rááll, bármelyik nyugati modellt használhatja. Ez a hardver árucikké válását erősíti.
- **Forrás:** Humanoids Daily, https://www.humanoidsdaily.com/news/unitree-robotskills-open-source-agent-skills-claude-gpt, 2026. dec. 19.

**6. Nvidia SuperSONIC: egy szabályzat lépcsőre, ajtóra, felvételre a Unitree G1-en**
- **Mi történt:** Csak cím/lead alapján (a cikket nem nyitottam meg): egyetlen policy kezeli a navigációt, lépcsőzést, tárgyfelvételt és ajtónyitást, és a Jetson Thor chipen fut a roboton.
- **Miért fontos:** Az Nvidia az „agy és chip" csomagot kínálja, kínai hardverre is. A GR00T-ökoszisztéma (lásd az LG-tételt) így egyre szélesebb.
- **Forrás:** Humanoids Daily, https://www.humanoidsdaily.com/news/nvidia-supersonic-unitree-g1-single-policy-loco-manipulation, 2026. dec. 19.

**7. Kórházi és építőipari tesztek Európában és Japánban**
- **Mi történt:** Csak cím alapján: a Generative Bionics két genovai kórházban tesztel humanoidokat (Humanoids Daily, https://www.humanoidsdaily.com/news/generative-bionics-gaslini-san-martino-hospital-humanoids, dec. 21.). A SoftBank és a Daiwa House padlóburkolási munkára próbál humanoidokat (humanoid.guide, https://humanoid.guide/softbank-and-daiwa-house-test-humanoids-for-flooring-work/, dec. 22.).
- **Miért fontos:** A bevezetések a gyártósoron túl kórházakba és építkezésre is terjednek, de még tesztszinten.

---

## Lehetséges összefüggések
- **Modellréteg harca:** az OpenAI (GPT-Ada), az Nvidia (GR00T, SuperSONIC) és a Unitree nyílt skill-könyvtára ugyanarra utal: a robot szoftvere olyan versenyterep, ahol a hardver cserélhető.
- **Adat és megbízhatóság:** az Aktoria és a Rhoda is távoli emberi beavatkozásra épít. A „99,99%-os" megbízhatóság hiánya magyarázza, miért tesztek, nem tömeges bevezetések a hírek.
- **Szabványosítás:** az UL 3115 és az eddig ismert dec. 29-i kínai exportengedély-szabályozás is azt mutatja, hogy a szabályozói keret formálódik, de külön a biztonság (nyugat) és a kereskedelem (Kína) oldalán.

## Lehetőségek (kockázattal)
- **Kezdő vállalkozónak:** integrátori vagy betanítási szolgáltatás olcsó platformokra (pl. Unitree R1 ~1650 dollár) egy konkrét ágazatban. Kockázat: a hardver- és modellszolgáltató gyorsan válthat, a biztonsági felelősség és a vészleállító-követelmény költséget jelent.
- **Gazdasági szakembernek:** az adatgyűjtés/távvezérlés mint szolgáltatás (Aktoria-típus) és a tanúsítási szolgáltatások figyelése. Kockázat: az Aktoria bevételi állításai ellenőrizetlenek, az ár- és nyereségadatok hiányoznak.
- **Figyelni:** az LG jan. 5-i bemutatóját és a Rhoda vevőjének nevét (jan.), mert ezek eldönthetik, mennyire valóságos az ipari áttörés.

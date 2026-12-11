# WoodPlast 3D konfigurátor – dokumentácia pre správcu webu

Ako meniť ceny, dekory, videá a texty bez programátora. Konfigurátor je jeden súbor `index.html`; upravuje sa v textovom editore
(Visual Studio Code, Notepad++, na Macu TextEdit v režime obyčajného textu). Súbor má ~4,7 MB – väčšinu tvoria fotky dekorov a 3D knižnica,
texty a ceny sú v prehľadných blokoch, ktoré nájdete vyhľadaním (Ctrl+F).

**Zlaté pravidlo:** pred každou zmenou si odložte kópiu súboru (napr. `index-v120.html`) a po zmene otvorte konfigurátor v prehliadači – ak by sa
nenačítal (biela stránka), je v úprave preklep (najčastejšie chýbajúca čiarka alebo úvodzovka) a vrátite kópiu.

---

## 1. Nastavenia správcu (hlavička súboru)

Hore v súbore je blok označený **NASTAVENIA PRE SPRÁVCU WEBU**:

```js
window.WP3D_CONFIG = {
  advisorEndpoint: "",   // adresa služby AI poradcu (viď poradca-worker/README.md)
  videos: "",            // videonávody pri krokoch montáže
  embedLink: "",         // adresa stránky webu, kde je konfigurátor vložený cez iframe
  rules: {},             // úpravy cenníka bez zásahu do kódu
  makeWebhooks: null,    // iné webhooky Make pre dopyty
  makeOwnHook: [],       // produkty s vlastným scenárom Make, napr. ["terrace", "facade"]; prázdne = všetko cez „Iný tvar“ (kap. 6)
  inquiryCopyWebhook: "https://hook.eu1.make.com/…", // kópia každého dopytu do vlastného scenára Make – upozornenie e-mailom + evidencia (kap. 6)
  inquiryEndpoint: "",   // vlastná služba pre dopyty
  photoEndpoint: "",     // služba na rozpoznanie okien z fotky
  forceMake: false,      // true = dopyty cez Make aj mimo domény woodplast.sk (hosting na GitHub Pages)
  offerEmailWebhook: "", // webhook Make „Ponuka zákazníkovi“ – e-mail s PDF hneď po dopyte (kap. 6.1)
  analytics: { ga4: "", consent: "", webhook: "", sheetCsv: "" } // štatistiky (kap. 6.2)
};
```

Toto je jediné miesto, ktoré sa pri nasadení musí upraviť. Hodnoty sú v úvodzovkách, položky oddelené čiarkou.

---

## 2. Ceny (cenník)

### 2.1 Rýchle skúšanie – panel obchodníka
Otvorte konfigurátor s parametrom **`?obchod`** (napr. `https://www.woodplast.sk/konfigurator/?obchod`). V paneli vpravo úplne dole je
**Pravidlá výpočtu** – každá cena z cenníka ako pole. Zmena sa hneď prejaví v cene, ukladá sa len v tomto prehliadači (zákazníci ju nevidia)
a rozpis aj ponuka sa označia ako „podľa upravených pravidiel“. Slúži na skúšanie a na výpočet individuálnej ponuky obchodníkom.
„Obnoviť pravidlá z cenníka“ vráti pôvodné hodnoty; „Ukončiť režim obchodníka“ panel schová.

### 2.2 Trvalá zmena pre všetkých zákazníkov
Dve možnosti:

**a) Cez nastavenia správcu** (odporúčané – bez zásahu do kódu): do `rules` vpíšte kľúč a novú hodnotu, napr.
```js
rules: { boardBm: 10.5, boardBmSelf: 12.2, montazBeton: 24, dph: 23 },
```
Kľúče sú v tabuľke nižšie (alebo v paneli ?obchod: podržte myš nad poľom). Desatinná bodka, nie čiarka.

**b) Priamo v kóde**: vyhľadajte `var RULE_DEFS` – zoznam riadkov `{k:'boardBm', label:'Terasová doska s montážou (€/bm)', v:9.9, p:'terrace'}`;
zmeňte číslo `v:`.

| Kľúč | Význam | Predvolené |
|---|---|---|
| `boardBm` / `boardBmSelf` | WPC doska s montážou / rezaná bez montáže (€/bm) | 9,9 / 11,5 |
| `montazBeton`, `montazStrk`, `montazDlazba`, `montazPasy` | montáž terasy podľa podkladu (€/m²) | 23 / 25 / 23 / 23 |
| `montazCustom`, `montazCustomStrk` | montáž na vlastnú konštrukciu (€/m²) | 21 / 23 |
| `montazSchod` | montáž schodu (€/m² stupňov) | 35 |
| `faMontBoard`, `faMontLamel`, `faMontLamelIns`, `faMontCustom` | montáž fasády (€/m²): terasové dosky WPC / Renolit / Natura, lamely, lamely so zateplením, lamely na vlastnej konštrukcii (od v144, 5. 12. 2026; predtým 50 / 32 / 37 / 25 ako pôvodný web) | 53 / 33 / 38 / 25 |
| `montazMin` | minimálna cena montáže (€) | 250 |
| `dph` | DPH na materiál (%) – montáž a doprava sú bez DPH | 23 |
| `listaPrice`, `listaWidePrice`, `listaScrewPrice` | lišta 2,9 m, široká lišta 5,8 m, skrutka k lište | 16 / 55 / 0,33 |
| `terceScrew` | skrutka k terču 4,8 × 22 mm (od v149, 11. 12. 2026: 0,11 € bez zľavy ako verejný cenník; predtým 0,05 € ako pôvodný konfigurátor) | 0,11 |
| `joistMax`, `joistMaxPiece` | rozostup hranolov WPC / Renolit a Natura (cm) | 38 / 35 |
| `strkMinH`, `obrubnikyPerM2` | štrk: min. výška (mm), obrubníky (ks/m²) | 100 / 1,5 |
| `doprava50`, `doprava100`, `dopravaViac` | doprava €/km podľa plochy (tam aj späť) | 0,6 / 1,1 / 1,65 |
| `montHodTer`, `montHodFas`, `montHodPlot`, `montHodSln`, `montHodInt`, `montDen` | odhad času montáže (h na m², bm, ks; dĺžka dňa) | 1 / 1,3 / 1,6 / 0,5 / 0,7 / 8 |
| `drevoM2`, `drevoM2Mat`, `drevoUdrzbaM2`, `drevoHodM2`, `drevoOprava`, `wpcUdrzbaM2` | porovnanie s drevom na 10 rokov | 85 / 55 / 6 / 0,25 / 15 / 0,2 |
| `inMontAk`, `inMontFx`, `inMontFxBath`, `inMontSd`, `inGlue`, `inGluePer*` | interiér: montáž panelov, lepidlo | 27 / 53 / 93 / 53 / 10,2 / 1 |
| `lnFull`, `lnHalf`, `lnFoot`, `lnRail`, `lnMont`, `lnTrip`, `lnDeduct` | slnolamy (hranol `lnRail` od v148, 11. 12. 2026: 180 €, predtým 156 €) | 85 / 43 / 13,4 / 180 / 25 / 50 / 6 |
| `feB58`, `feB29`, `feB19`, `feB144`, `fePostS/M/L`, `feU2525`, `feU`, `feUCoat`, `feBottom`, `feSeal`, `feDeckBm`, `feMontM2` | plot (práškovanie účka `feUCoat` od v148, 11. 12. 2026: 8 €/bm s DPH, predtým 6 €/bm) | viď panel ?obchod |

**DPH v súčtoch (od v147, 9. 12. 2026):** materiál je s DPH, montáž a doprava sú vždy bez DPH – sumy sa preto ukazujú zvlášť. Nad súčtom sú
dva medzisúčty „Materiál s DPH“ a „Montáž a doprava bez DPH“ (bez obce len „Montáž bez DPH“) a súčet sa volá „Spolu“, nie „Spolu s DPH“ –
v súhrne, v lište ceny, v cenovej ponuke, v PDF, v e-maile s ponukou aj v texte dopytu (riadky „Materiál s DPH: …“ a „Montáž a doprava bez
DPH: …“ pred „Spolu: …“). Bez montáže a dopravy (svojpomocne) je celý súčet materiál a volá sa „Spolu s DPH“; pri prepínači pre firmy
„Materiál bez DPH“ a „Spolu bez DPH“. Zostava: „Materiál spolu s DPH“, „Montáž spolu bez DPH“, „Zostava spolu“. Sumy sa nezmenili.
Kód: `vatSplitRows`, `vatTotalLabel`, `vatSplitRender` (pri `vatLabel`), preklady v `I18N`.

### 2.3 Ceny, ktoré nie sú v pravidlách
Niektoré ceny sú pri materiáli – vyhľadajte v kóde:
- `var TER_MATS` – Renolit a Natura: `piecePrice` (cena dosky 5,8 m), `listaPrice` (lišta z dosky).
- `var HRANOLY` – hranoly 15×30, 20×30, 60×20: `price`.
- `var TERCE` – terče po pásmach: `price`.
- `var SPOJKY` – klipy (plastový, nerezový, ClipFix): `price`, `gap` (medzera v mm).
- `var FA_MAT` – fasádne materiály (lamely Solo, ProDuo, WPC, Renolit, Natura): ceny za bm / ks, rozmery.
- `var IN_MAT` – interiérové panely (akustické `ak`, Flexy `fx`, kamenná dyha `sd`): cena za panel, rozmery, dekory.

Po zmene v kóde sa cena zmení pre všetkých a v rozpise sa nič neoznačuje (je to „cenník“).

---

## 3. Dekory a fotky

### 3.1 Zoznam dekorov
- Terasa WPC: `var DECORS = [ {id:'dub', name:'Dub', c1:'#8E6A47', c2:'#7…'}, … ]` – `id` (nemení sa, viaže fotku a odkazy), `name` (zobrazený názov),
  `c1`/`c2` (farby pre náčrt a 3D bez fotky). Renolit a Natura majú dekory v `TER_MATS` → `colors`.
- Široká lišta 14 cm je len pre dekory v `var WIDE_DECORS={breza:1, dub:1, dubsedy:1, smrek:1}` – nový dekor so širokou lištou sem pridajte.
- Fasáda: `var FA_COL` (názov, farba) a v `FA_MAT` pri každom materiáli `colors` (ktoré dekory má).
- Plot: `var FE_DECORS`; slnolamy: `var LN_DECORS`; interiér: v `IN_MAT` pri každom materiáli `decors`.

Pridanie nového dekoru = nový riadok do zoznamu (skopírujte existujúci, zmeňte `id`, `name`, farby) + fotka (3.2). Odstránenie = riadok zmazať
(staré odkazy s týmto dekorom sa otvoria s prvým dekorom v zozname).

### 3.2 Fotky dekorov
Fotky sú uložené priamo v súbore (blok `<script type="application/json" id="wpTex">`), každá ako pás 1024 × 192 px. Vymeníte ich nástrojom:
```bash
python3 nastroje/nahrad_dekor.py index.html --zoznam           # zoznam dekorov a ich fotiek
python3 nastroje/nahrad_dekor.py index.html dub nova_fotka.jpg  # vymení fotku dekoru „dub“
```
Nástroj fotku oreže a zmenší na správny rozmer a urobí zálohu `index.html.zaloha`. Pre fasádne lamely je kľúč `lam|lamel-solo|oak`,
pre plot `fe-dub`, pre interiér `ak-dub`, `fx-blanco`, `sd-…`. Fotka má byť záber dosky pozdĺžne (vlákno vodorovne), dobre osvetlená, bez lesku.

### 3.3 Fotky realizácií na úvodnej obrazovke
Dlaždice produktov (`<button class="ptile" data-pick="terrace">` …) majú `<img src="data:image/jpeg;base64,…">`. Novú fotku prevediete na
base64 (napr. `base64 -w0 fotka.jpg` alebo online nástroj) a vložíte namiesto pôvodného reťazca. Odporúčaný rozmer 1200 × 800 px, JPEG do 150 kB.

---

## 4. Videonávody pri krokoch montáže
V nastaveniach správcu do `videos` vpíšte riadky „názov kroku = odkaz YouTube“; `*` platí pre všetky kroky:
```js
videos: "Pripraviť podklad = https://youtu.be/XXXXXXXXXXX\nKlásť dosky a klipy = https://youtu.be/YYYYYYYYYYY\n* = https://youtu.be/ZZZZZZZZZZZ",
```
`\n` oddeľuje riadky. Názvy krokov sú v pláne montáže (stačí začiatok názvu, bez ohľadu na veľkosť písmen). Video sa načíta až po kliknutí
na „▶ Pozrieť video k tomuto kroku“ (youtube-nocookie). Obchodník si môže videá nastaviť aj dočasne v paneli ?obchod → Videonávody.

---

## 5. Texty

- **Texty v paneli a na obrazovkách** sú priamo v HTML (`<h3>Tvar terasy</h3>`, `<p class="note">…`) – vyhľadajte presnú vetu a prepíšte ju.
- **Texty, ktoré sa skladajú z častí** (voľby, popisy materiálov, hlášky, rozpis ceny) sú v JavaScripte v úvodzovkách `'…'` – hľadajte tiež presnú vetu.
  Pozor na apostrof vnútri textu: v `'…'` ho zapíšte ako `\'`.
- **Montážny návod** (kroky „Pripraviť podklad“ …) – vyhľadajte `function planSteps` – každý krok je `{h:'nadpis', p:'text', k:'poznámka', m:[…]}`.
- **Rezný plán (od v139, 5. 12. 2026)** v pláne montáže terasy a fasády nahradil graf „Využitie dosiek a hranolov“: z ktorej dosky 5,8 m a hranola 6 m
  sa narežú ktoré kusy – označenie D1, H1 … ako v zozname materiálu a v nákrese, dĺžky v mm, rovnaké dosky jedným riadkom („20× D1 4000 mm“),
  zvyšok a pás v mierke; pri fasáde dosky cez všetky steny (zvyšky idú zo steny na stenu). V tlači je na vlastnom liste. Texty sú vo `function cutPlanHtml`
  (poznámka pod zoznamom: dĺžky sú bez prerezu pílou, dosky sú o pár milimetrov dlhšie ako 5,8 m), preklady v `I18N`, `I18N_RE` a `CUT_NOTE_TR`.
  Nič sa neprepočítava – rezný plán len ukazuje priradenie kusov k doskám z plánovača, počet dosiek je ten istý ako v cene.
  Od v146 (9. 12. 2026) poznámka pri montáži od WoodPlast a pri doskách narezaných na mieru dodáva „Pri doskách platíte len použité metre – zvyšky
  dosiek v cene nie sú.“ (tam sa dosky účtujú podľa použitých metrov; pri celých doskách 5,8 m a pri Renolite a Nature veta nie je).
- **Texty poradcu**: pravidlá pre AI sú v `var ADVISOR_SYS`, vstavané odpovede na časté otázky v `var ADVISOR_FAQ` (kľúčové slová + odpoveď –
  stačí doplniť riadok v rovnakom tvare).
- **Preklady EN / DE / HU**: slovník `var I18N={ "Slovenský text":["English","Deutsch","Magyar"], … }` (dva bloky – `I18N` a doplnok v `i18n2`).
  Keď zmeníte slovenský text v rozhraní, zmeňte rovnako aj kľúč v slovníku, inak sa prestane prekladať. Dlhé texty návodu sa neprekladajú
  (prehliadač ich preloží sám).
- **Kontakt**: e-mail `predaj@woodplast.sk` je v `var INQUIRY_EMAIL`, telefón `+421 949 606 767` a adresa `Lieskovská cesta 4379` sú v HTML a
  v niekoľkých textoch – vyhľadajte ich.

---

## 6. Dopyty (Make / e-mail)
- Na doméne woodplast.sk idú dopyty na webhooky Make (`var MAKE_WEBHOOKS` – terasa, fasáda, „atypical“). Iné adresy nastavíte
  v `makeWebhooks` v nastaveniach správcu. Na inej doméne sa otvorí e-mailový program zákazníka.
- **Od v137 (2. 12. 2026) ide každý dopyt – aj terasa a fasáda s cenou – cez scenár „Iný tvar“ (`atypical-shape-contact`)**: celý rozpis,
  suma a odkaz na konfiguráciu sú v správe, obrázok 3D v prílohe. Dôvod (overené skúšobnými dopytmi): scenár terasy dopyt prijal („Accepted“),
  ale e-mail neposlal zákazníkovi ani na predaj@; scenár fasády poslal e-mail s prázdnym rozpisom a sumou delenou 100 („Spolu 9,52 €“ pri 952,21 €).
  Cez „Iný tvar“ príde e-mail s celým rozpisom do pár sekúnd. Keď budú scenáre terasy a fasády v Make opravené, vrátite ich nastavením
  `makeOwnHook: ["terrace", "facade"]` – dopyt s cenou potom pôjde na vlastný webhook produktu ako `wizard-final-submit`.
- **Kópia každého dopytu do vlastného Make (od v138, 2. 12. 2026):** popri hlavnom dopyte pošle konfigurátor na `inquiryCopyWebhook` malú kópiu
  (`kind: "inquiry-copy"` – `form {name, email, phone, note}`, `product`, `title`, `total`, `totalText`, `priceStatus`, `city`, `callback`, `link`, `code`,
  `text` = celý rozpis; bez obrázkov a príloh, ~2 kB). Ide nezávisle od hlavného dopytu a jej chyba sa zákazníkovi neukáže. V Make účte WoodPlast
  ju spracuje scenár „WoodPlast – kópia dopytov z konfigurátora (upozornenie + evidencia)“: e-mail majiteľovi účtu a záznam v dátovom sklade
  „WoodPlast – dopyty z konfigurátora“ (3 operácie na dopyt). Ak e-mail s kópiou príde a v predaj@ dopyt nie je, hlavný scenár zlyhal a zákazníka
  treba kontaktovať priamo. Prázdna hodnota kópiu vypne.
- Tvar dopytu je zhodný s pôvodným konfigurátorom (`wizard-final-submit`, `atypical-shape-contact`); nové polia sú v `NAVOD-NASADENIE.md` → Krok 5.
- Čas hovoru („Zavolajte mi“): pracovné dni 8:30 – 15:30, najbližších `CALL_DAYS` dní (vyhľadajte `CALL_FROM`, `CALL_TO`, `CALL_DAYS`).
- Vzorky zdarma: najviac `SAMPLES_MAX` (3) dekory; fotky miesta: najviac `SITE_MAX` (4), zmenšené na 1600 px.
- **PDF ponuky v dopyte (od v122; len pri produkte v `makeOwnHook`, cez „Iný tvar“ sa PDF neprikladá):** pri dopyte s cenou konfigurátor zostaví cenovú ponuku ako PDF priamo v prehliadači (logo, parametre,
  obrázok 3D, rozpis, DPH, QR kód) a pošle ju v dopyte ako `offerPdf` (`{name, mimeType, base64}`) aj v `attachments`. Rovnaké PDF si zákazník
  stiahne tlačidlom „Stiahnuť PDF“ v cenovej ponuke. Spolu s ním ide `offerEmail` – hotový e-mail pre zákazníka (`to, subject, html, text`).

### 6.1 Automatická ponuka zákazníkovi e-mailom (Make, 5 minút)

Zákazník dostane PDF ponuku a odkaz na konfiguráciu hneď po odoslaní dopytu (kým je „horúci“). Treba jeden nový scenár Make:

1. **Nový scenár → Webhooks → Custom webhook** (napr. „WP3D ponuka zákazníkovi“). Skopírujte adresu webhooku.
2. Pridajte modul **Email → Send an email** (alebo Gmail → Send an email) a namapujte:

| Pole | Hodnota |
|---|---|
| To | `{{1.email.to}}` |
| Subject | `{{1.email.subject}}` |
| Content type | HTML |
| Content | `{{1.email.html}}` |
| Attachments → File name | `{{1.pdf.name}}` |
| Attachments → Data | `{{toBinary(1.pdf.base64; "base64")}}` |
| BCC (voliteľné) | predaj@woodplast.sk – kópia pre obchodníka |

3. Scenár zapnite (Scheduling: Immediately) a adresu webhooku vložte do `offerEmailWebhook` v nastaveniach správcu.
4. Skúška: pošlite testovací dopyt s vlastným e-mailom – do minúty príde e-mail „Vaša cenová ponuka WoodPlast – …“ s PDF.

Konfigurátor na webhook posiela `{kind:"offer-email", email:{to,name,subject,html,text,link,code,total,totalText,product,title}, pdf:{name,mimeType,base64}, form:{…}, url}`.
Pri dopyte bez ceny (iný tvar, chyba zadania) sa e-mail neposiela – ponuku pripraví obchodník. Ak `offerEmailWebhook` ostane prázdny,
PDF je aj tak v hlavnom dopyte a môže ho poslať existujúci scenár.

### 6.2 Štatistiky – čo ľudia konfigurujú, odkiaľ sú, koľko pošle dopyt

Dve nezávislé cesty, obe bez cookies a bez osobných údajov (obec je tá, ktorú zákazník zadal pre dopravu):

**A) Vlastný prehľad cez Make → Google tabuľka → panel `?obchod` → Štatistiky**

1. Vytvorte Google tabuľku s prvým riadkom (názvy stĺpcov presne takto):
   `ts, event, session, product, shape, decor, mat, area, total, priced, city, km, lang, device, ref, utm, embed, reason, samples, photos, kind`
2. Make: **Webhooks → Custom webhook** → **Google Sheets → Add a row**; každý stĺpec namapujte na rovnomenné pole z webhooku (`{{1.ts}}`, `{{1.event}}`, …).
3. Adresu webhooku vložte do `analytics.webhook`. Konfigurátor posiela 1–4 riadky na návštevu: `visit` (otvorenie), `product_open` (produkt),
   `config` (snímka konfigurácie pri odchode zo stránky alebo zmene produktu – tvar, dekor, plocha, cena, obec), `inquiry` (dopyt),
   plus `offer_open`, `offer_pdf`, `offer_print`, `share`, `advisor`, `ar`, `guide`, `pwa`, `lang`. Pri bezplatnom pláne Make (1 000 operácií/mesiac)
   to stačí na ~250–300 návštev mesačne; pri väčšej návštevnosti použite GA4 (B) alebo platený plán.
4. Tabuľku publikujte: **Súbor → Zdieľať → Publikovať na webe → Celý dokument → CSV** a adresu vložte do `analytics.sheetCsv`
   (alebo ju vložte priamo v paneli `?obchod` → **Štatistiky** – uloží sa v prehliadači).
5. Panel ukáže: návštevy, otvorené konfigurácie, dopyty a konverziu, návštevy po dňoch, produkty, dekory, tvary, priemernú cenu a plochu,
   obce zákazníkov, zariadenia, jazyky a odkazujúce stránky; obdobie 7 / 30 / 90 dní / všetko.

**B) Google Analytics 4** – do `analytics.ga4` vložte meracie ID („G-…“). Konfigurátor posiela tie isté udalosti ako vlastné udalosti GA
(v GA → Správa → Udalosti ich označte ako konverzie, napr. `inquiry`). GA doplní mapu podľa miest, zariadenia a zdroje návštev.
Súhlas s cookies: bez súhlasu beží GA v režime consent mode (bez cookies, modelované údaje). Ak má web vlastnú lištu súhlasu,
po súhlase pošle stránka do iframe `postMessage({type:"wp3d", cmd:"consent", analytics:true}, "*")`, alebo nastavte `analytics.consent: "granted"`,
ak sa konfigurátor zobrazuje až po súhlase. V ukážke na claude.ai sa GA nenačítava.

---

## 7. Doprava a mapa
Vzdialenosti zo Zvolena sú podľa okresov v `var MAP_OKRES` (súradnice) a `kmOkres` (km po ceste). Nová obec = pridať okres alebo opraviť
vzdialenosť. Sadzby za km sú v pravidlách (`doprava50`, `doprava100`, `dopravaViac`).

**Vlastná montáž („Urobím si sám“, od v142, 5. 12. 2026):** v kroku Doprava sú len dve voľby – „Doprava na miesto realizácie“ a „Osobný odber“
(vo Zvolene). Pri doprave zákazník píše rovno **adresu doručenia** (ulica, číslo, PSČ a obec – pole v kroku Doprava aj vo formulári dopytu),
sadzba za km sa neukazuje a v cene doprava nie je; pod poľom je poznámka „Dopravu počítame na základe objemu tovaru. Cenu za dopravu overíme
u externého prepravcu a následne vás budeme o cene informovať.“ (text v `function renderDelivery`, preklady v `I18N`). V texte dopytu a v ponuke
je riadok „Adresa doručenia: …“, pri osobnom odbere „Doprava: osobný odber vo Zvolene“ (`function configHead`). Pri montáži od WoodPlast ostáva
„Miesto realizácie“ a doprava podľa km.

---

## 8. Poradca, PWA, jazyky, embed
- **AI poradca**: služba v `poradca-worker/` + `advisorEndpoint`. Bez služby odpovedá vstavaný poradca (`ADVISOR_FAQ`).
- **Pridať na plochu / offline**: potrebuje `sw.js` vedľa `index.html`. Pri každej novej verzii zmeňte v `sw.js` `CACHE='wp3d-v1'` na vyššie číslo.
  Ikona aplikácie je v `var PWA_ICONS` (PNG v base64) – vymeníte rovnakým postupom ako fotky realizácií.
- **Jazyky**: prepínač v hlavičke; predvolený jazyk sa dá vnútiť parametrom `?lang=en`.
- **Vloženie na stránku**: kód v `konfigurator/embed-priklad.html` alebo v konfigurátore `?obchod` → „Vložiť na web (embed)“.
  `?embed=1` skryje hornú lištu.

---

## 9. Parametre v adrese
| Parameter | Význam |
|---|---|
| `?obchod` | panel obchodníka (pravidlá výpočtu, videonávody, embed, štatistiky, produktové stránky, import z pôvodného konfigurátora `?cw=`) |
| `?embed=1` | bez hornej lišty (pre iframe) |
| `?lang=en` / `de` / `hu` | jazyk rozhrania |
| `#k=WP2…` | otvorí uloženú konfiguráciu (odkaz na zdieľanie, QR) |
| `#z=WP2….WP2….WP2…` | otvorí **zostavu** – viac konfigurácií v jednej zákazke, kódy oddelené bodkou (kap. 12) |
| `#terasa`, `#fasada`, `#plot`, `#slnolamy`, `#interier` | priamo otvorí produkt |
| `?p=terrace&mat=wpc&decor=dub` (alebo `#p=…`) | otvorí produkt s materiálom a dekorom predvoleným – odkazy z produktových stránok a reklám (`p`: terrace / facade / fence / louvers / interior, aj slovensky terasa / fasada / plot / slnolamy / interier; pre terasu aj `shape=rect|L|U|T`, `a=400`, `b=300`) |
| `?widget=1&p=…&decor=…` | **widget pre produktové stránky**: iba 3D model s pomalým obletom, prepínač dekorov a tlačidlo „Nakonfigurovať“ (vkladá sa cez iframe, kap. 11) |

---

## 11. Produktové stránky – 3D model a tlačidlo „Nakonfigurovať“

Na každú produktovú stránku webu (terasy, fasády, ploty, slnolamy, interiér; prípadne na stránku dekoru) sa dá vložiť živý 3D model
s prepínačom dekorov a tlačidlom, ktoré otvorí konfigurátor rovno s týmto produktom a dekorom.

1. V konfigurátore otvorte `?obchod` → **Produktové stránky**. Vyberte produkt, materiál a dekor – zobrazí sa hotový kód (HTML).
2. **Obrázky (poster):** tlačidlo „Obrázky pre tento materiál (ZIP)“ nafotí 3D model vo všetkých dekoroch (1600 × 900 px). Nahrajte ich na web
   do priečinka, ktorý je v poli „Priečinok s obrázkami“ (predvolene `/konfigurator/img/`). Stránka tak zobrazí obrázok okamžite a 3D model
   (4,9 MB) sa načíta až po kliknutí – stránka ostane rýchla a dobrá pre vyhľadávače.
3. **Kód:** „Kopírovať kód“ (jeden dekor) alebo „Všetky dekory tohto materiálu“ (celý zoznam + skript). Web woodplast.sk beží na Webflow: kód vložte do prvku **Embed** (WordPress: blok „Vlastné HTML“).
   Skript stačí raz na stránku (Webflow: Page settings → Custom code → Before </body>; je aj v kóde „Všetky dekory“).
4. Tlačidlo „Nakonfigurovať“ vedie na stránku s konfigurátorom (`embedLink`) s `#p=produkt&mat=…&decor=…` – skript z `embed-priklad.html`
   ho odovzdá do iframe (preposiela `#k=` aj `#p=`). Bez `embedLink` vedie priamo na adresu konfigurátora s `?p=…`.
5. Widget má vlastné udalosti v štatistikách: `widget` (zobrazenie), `widget_decor` (zmena dekoru), `widget_cta` (klik na Nakonfigurovať).

Adresa widgetu: `…/Konfigurator/?widget=1&p=terrace&mat=wpc&decor=dub` – dá sa použiť aj samostatne (napr. v newsletteri cez obrázok s odkazom).
Odporúčaný rozmer iframe: pomer 16 : 9, min. výška 320 px; na mobile sa prispôsobí šírke.

---

## 12. Zostava – viac konfigurácií v jednej zákazke (od v141, 5. 12. 2026)

Zákazník chce naceniť dve či tri terasy, alebo terasu s fasádou, plotom či slnolamami naraz. V kroku „Zhrnutie a dopyt“ je pod cenou okno
**Zostava**: „Pridať do zostavy“ uloží konfiguráciu na obrazovke ako položku, zákazník potom zmení rozmery alebo zvolí iný produkt a pridá ďalšiu
(najviac 8). Každá položka má vlastný tvar, rozmery, materiál, dekor, výšku aj podklad a dá sa otvoriť, upraviť („Uložiť zmeny položky N“) alebo odstrániť.

**Ako sa ráta zákazka spolu** (`function zTotals`):
- materiál sa sčíta,
- montáž: súčet montáží položiek, **minimálna cena montáže (`montazMin`) platí raz** za celú zostavu,
- doprava **raz**: 2 × km zo Zvolena × sadzba podľa **spoločnej plochy** všetkých položiek s montážou (do 50 m² `doprava50`, do 100 m² `doprava100`,
  nad 100 m² `dopravaViac`); slnolamy podľa počtu ciest (`lnTrip` kusov na jednu cestu), cesty navyše za `doprava50`,
- položky s rôznym miestom realizácie: doprava sa nespája (súčet dopráv položiek),
- čo nie je v cene položiek (vlastná montáž – doprava cez prepravcu, brány po dohode…), je pod súčtom ako „Nie je v cene“.

**Kde sa zostava ukáže:** v okne Zostava, a keď je konfigurácia na obrazovke jej položkou, aj v cenovej ponuke a PDF (oddiel „Celá zákazka“ pod
rozpisom položky), v e-maile zákazníkovi, v skopírovanom rozpise a v dopyte – text „ZOSTAVA – …“ so sumou a odkazom je v správe pre obchodníka,
v dopyte je aj pole `zostava` (`count`, `total`, `link`, `items`).

**Odkaz na zostavu** `…/#z=KÓD.KÓD.KÓD` („Kopírovať odkaz na zostavu“; kódy sú bežné kódy konfigurácie WP2). Zostava poskladaná v konfigurátore sa
ukladá v prehliadači zákazníka. Zostava otvorená z odkazu platí len pre kartu prehliadača, v ktorej sa otvorila – neprepíše uloženú zostavu a neukáže
sa pri inej konfigurácii otvorenej v ďalšej karte (obchodník tak môže mať otvorené ponuky viacerých zákazníkov naraz). Odkaz sa dá vložiť aj do
„Mám kód alebo odkaz na konfiguráciu“. Odkazy na zostavu pripravuje aj agent na dopyty v Make (viac položiek v jednom dopyte).

Kód: blok `/* ---------- Zostava …` (`zCapture`, `zTotals`, `zRender`, `zOfferHtml`, `zLoadLink`), preklady hlavných textov v `I18N` a `I18N_RE`.

---

## 13. Fasáda – šikmý vrch steny a štít (od v145, 5. 12. 2026)

Stena fasády nemusí byť obdĺžnik. V kroku „Rozmery“ je pri každej stene prepínač **Vrch steny**:
- **Rovný** – obdĺžnik dĺžka × výška (ako doteraz),
- **Šikmý** – stena pod pultovou strechou: zadáva sa výška vľavo a výška vpravo,
- **Štít** – stena po odkvap rovná a nad ním do trojuholníka: zadáva sa výška po odkvap a výška v hrebeni (hrebeň je v strede steny).

**Čo sa pri takej stene ráta:**
- plocha = dĺžka × (prvá výška + druhá výška) / 2, mínus okná a dvere – z nej montáž a sadzba dopravy,
- lamely a dosky: každý pás je taký dlhý, aká je stena v najvyššom mieste pásu (šikmý odrezok je odpad). Lamely a WPC sa platia za metre,
  Renolit a Natura za celé dosky po rozreze (rovnaký výber spájania ako pri rovnej stene),
- hranoly: rozostup ako pri rovnej stene, končia pri **šikmom hranole**, ktorý vedie pozdĺž šikmého okraja (165 mm pod ním),
- skrutky / klipy: v každom krížení dosky s hranolom a jedna na každú dosku na šikmom hranole; hmoždinky pri vlastnej montáži rovnako ako inde,
- lišty: horná strana = šikmé úseky (pri štíte dva), boky podľa skutočnej výšky vľavo a vpravo; plochá aj rohová po 2,9 m,
- okná a dvere musia byť celé pod šikmým okrajom – inak konfigurátor ukáže hlášku pri otvore.

Tvar je v 3D, v pláne montáže (šikmý hranol, orezané dosky), v ponuke, PDF aj v texte dopytu („Stena A: 800 × 290 cm, štít – po odkvap 290 cm,
v hrebeni 490 cm“). V kóde konfigurácie má taká stena navyše `"t":"s"` (šikmý) alebo `"t":"g"` (štít) a druhú výšku `"h2"`; rovná stena tieto
kľúče nemá, staré odkazy sa preto načítajú rovnako.

**Obmedzenia:** jeden sklon na stenu alebo súmerný štít (hrebeň v strede). Nesúmerný štít, valba, vikier a podobné tvary konfigurátor neráta –
zákazník zvolí „Iný tvar / neviem“ a pošle popis, alebo sa stena rozdelí na viac jednoduchších stien. Rozrez v pláne montáže je návrh; rezy
do sklonu sa robia podľa skutočnej strechy na stavbe.

**Kód:** blok `/* ---------- Šikmý vrch steny a štít (v145)` – `faSl`, `faTopAt`, `faAreaCm2`, `faSideLens` (tvar a rozmery), `faSlopeSkirt`
(lišty), `faSlopeCut` (orez plánu). Plánovač pôvodného webu pozná len obdĺžnik, preto sa stena naplánuje ako obdĺžnik dĺžka × najväčšia výška
a plán sa oreže podľa šikmého okraja – ceny rovných stien sa tým nemenia.

---

## 10. Časté otázky správcu
- **Číslo verzie** je v hlavičke súboru: `<meta name="wp3d-version" content="145">` – pri každej novej verzii ho zvýšte (posiela sa v kópii dopytu,
  podľa neho viete, z ktorej verzie dopyt prišiel).
- **Fasáda – dĺžka steny** je najviac 70 m (`FA_WALL_LMAX=7000`, od v140 – 200 m² pri výške 2,9 m na jednej stene), výška najviac 10 m (`FA_WALL_HMAX`).
- **Po úprave je biela stránka** → preklep v JavaScripte; otvorte konzolu prehliadača (F12 → Console), ukáže riadok s chybou. Vráťte zálohu.
- **Cena na webe sa nezmenila** → prehliadač má starú verziu v pamäti; obnovte s Ctrl+F5, pri PWA zmeňte `CACHE` v `sw.js`.
- **Dopyt neprišiel** → skontrolujte doménu (Make len na woodplast.sk) a scenár v Make (webhook aktívny; webhook odpovie „Accepted“ aj vtedy,
  keď je scenár vypnutý alebo padá – pozrite jeho históriu a frontu webhooku). Text dopytu si zákazník vie aj
  skopírovať – v okne „Dopyt“ je po odoslaní.
- **Obchodník vidí „upravené pravidlá“** → v paneli ?obchod klikol do cien; „Obnoviť pravidlá z cenníka“ to vráti (ukladá sa len v jeho prehliadači).
- **Chcem inú predvolenú terasu** → vyhľadajte `var CFG_BASE` (základná konfigurácia: tvar, rozmery, dekor, podklad…) – pozor, mení aj
  kódovanie odkazov; staré odkazy ostanú platné (ukladajú rozdiely oproti základni).

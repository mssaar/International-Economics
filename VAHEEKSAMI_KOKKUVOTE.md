# 📚 RAHVUSVAHELINE MAJANDUSTEADUS — VAHEEKSAMI KIIRKONSPEKT JA SPIKKER

> **Kuidas seda faili kõige mugavamalt lugeda?**
> 1. 🌐 **Interaktiivne veebivaade (kaardid, otsing, mälukaardid, test):** ava **[index.html](index.html)** otse brauseris!
> 2. 📄 **Trükivalmis PDF / Word:** ava **[VAHEEKSAMI_KOKKUVOTE.pdf](VAHEEKSAMI_KOKKUVOTE.pdf)** või **[VAHEEKSAMI_KOKKUVOTE.docx](VAHEEKSAMI_KOKKUVOTE.docx)**.
> 3. 📖 **See Markdown-fail:** kõik valemid on kirjutatud puhaste sümbolitega (`→`, `Δ`, `β`, `π`, `₁`, `₂`), et tekst oleks kergesti loetav nii telefonis, GitHubis kui ka koodiredaktoris ilma LaTeXi mürata.

---

## 🧭 KIIRE SISUKORD
1. [⚡ Eksamispikker 2 minutiga (Kõik põhiseosed ühes tabelis)](#1--eksamispikker-2-minutiga)
2. [🌍 Kaubandusteooria põhitõed (Rivera-Batiz et al. 2020)](#2--kaubandusteooria-rivera-batiz-et-al-2020)
3. [⏳ Intertemporaalne kaubandus ja jooksevkonto (O&R 1. ptk)](#3--intertemporaalne-kaubandus-ja-jooksevkonto-or-1-ptk)
4. [💇 Balassa-Samuelsoni efekt ja reaalne kurss (O&R 4. ptk: 4.1–4.2.3)](#4--balassa-samuelsoni-efekt-or-4-ptk-41423)
5. [🛡️ Määramatus ja riskijagamine finantsturgudel (O&R 5. ptk)](#5--määramatus-ja-riskijagamine-or-5-ptk)
6. [💱 Hinnatasemed (PPP) ja intressipariteedid (Levi 7. ja 8. ptk)](#6--hinnatasemed-ja-intressipariteedid-levi-7-ja-8-ptk)
7. [📊 Seitse empiirilist teadusartiklit (Gräbner, Bussière, Demyanyk, Begg, Degler & Staehr, Filipozzi & Staehr, Meese & Rogoff)](#7--seitse-empiirilist-teadustööd)
8. [🧮 Harjutusülesannete lahendusspikker (Exercise sets 1–6)](#8--harjutusülesannete-tüüpülesanded-ja-nipid)

---

## 1. ⚡ Eksamispikker 2 minutiga

| Teema / Mudel | Põhivalem / Reegel | Majanduslik sisu ühe lausega |
| :--- | :--- | :--- |
| **Suhteline eelis (Ricardo)** | `MRT = \|ΔGood 2 / ΔGood 1\|` | Spetsialiseeru kaubale, mille alternatiivkulu (`MRT`) on sinu riigis madalaim — isegi kui teine riik on kõiges parem. |
| **Heckscher-Ohlin** | `Rikkalik tegur → Eksport` | Kui riigis on palju tööjõudu, tooda ja ekspordi töömahukaid kaupu; kui kapitali, siis kapitalimahukaid. |
| **Jooksevkonto (CA)** | `CA = S - I = B(t+1) - B(t)` | Kui säästad rohkem kui investeerid (`S > I`), laenad ülejäägi välismaale (`CA > 0`) ja välisvarad kasvavad. |
| **Euleri võrrand** | `u'(C₁) = β(1+r) · u'(C₂)` | Tarbimise silumine: tänase ja homse tarbimise piirkasulikkus peab olema tasakaalus. |
| **Metzleri diagramm** | `A₁↑ ⇒ CA₁↑`  \|  `A₂↑ ⇒ CA₁↓` | Ajutine hea aeg täna → säästad → `CA` paraneb. Oodatav buum tulevikus → investeerid ja laenad täna → `CA` puudujääk. |
| **Balassa-Samuelson** | `A_T↑ ⇒ W↑ ⇒ P_N↑ ⇒ P↑` | Eksportsektori tootlikkuse kasv tõstab palku igal pool → teenuste (juuksur) hind tõuseb → hinnatase kallineb. |
| **AD-väärtpaberid (Risk)** | `C₂(1) = C₂(2)` (Täiskindlustus) | Aktuaarselt õiglase hinna korral maandatakse riigiriskid täielikult; tarbimine sõltub vaid maailma toodangust. |
| **Levi: Suhteline PPP** | `ΔS / S ≈ π - π*` | Kõrgema inflatsiooniga riigi valuuta odavneb täpselt inflatsioonide vahe võrra. |
| **Levi: CIP (Kaetud)** | `r_$ - r_£ ≈ (F - S) / S` | Intressierinevus kaetakse forvardlepinguga ära (puudub valuutarisk, arbitraaž välistab kasumi). |
| **Levi: UIP (Katmata)** | `r_$ - r_£ ≈ (Sᵉ - S) / S` | Intressierinevus võrdub kursi oodatava muutusega (eeldab riskineutraalsust!). |

---

## 2. 🌍 Kaubandusteooria (Rivera-Batiz et al. 2020)

### 2.1. Klassikaline kaubandusteooria: Smith vs Ricardo
* **Merkantilism ("Trumpism"):** Eksport on hea, import on halb; kaubandusülejääk toob riiki kulda.
  * *Tänapäeva tõlgendus:* See on tegelikult **intertemporaalne kaubandus** (laenamine/säästmine üle aja, vt O&R 1. ptk), mitte ühe perioodi heaolu!
* **Adam Smith (1776) – Absoluutne eelis:** Kaubandus suurendab heaolu ka ühe perioodi sees (kus kaubandusbilanss = 0). Inglismaa on efektiivsem riides, Portugal veinis → mõlemad võidavad.
* **Marginaalne asendusmäär tootmises (`MRT` / Alternatiivkulu):**
  ```text
  MRT = |ΔGood 2 / ΔGood 1|
  ```
  Näitab, mitmest ühikust veinist pead loobuma, et toota 1 lisariie. Kaubandusest tekib kasu seni, kuni riikide `MRT`-d on erinevad (`MRT_EN ≠ MRT_PT`).
* **David Ricardo – Suhteline eelis (Comparative Advantage):**
  * Isegi kui üks riik on **kõigi** toodete valmistamises absoluutselt produktiivsem, on kaubandus ikkagi kasulik mõlemale!
  * **Kuldreegel:** Riik toodab ja ekspordib seda toodet, milles tal on **madalaim alternatiivkulu (`MRT`)** ehk suhteliselt suurim tootlikkus.

---

### 2.2. Heckscher-Ohlini (H-O) teooria ja 4 suurt teoreemi
* **Eeldused:** 2 riiki, 2 tootmistegurit (tööjõud `L`, kapital `K`), 2 kaupa. Riikidel on erinev tegurite varustatus (nt Saksamaal palju kapitali `K`, Keenias palju tööjõudu `L`).

| # | Teoreemi nimi | Mida see ütleb (väga lihtsalt)? |
| :--- | :--- | :--- |
| **1.** | **Heckscher-Ohlini teoreem** | Riik ekspordib toodet, mille valmistamine kasutab intensiivselt riigis **külluslikult leiduvat (odavat) tootmistegurit**. |
| **2.** | **Stolper-Samuelsoni teoreem** | Kui kauba suhteline hind tõuseb, siis selle kauba tootmisel intensiivselt kasutatava **teguri reaalpalk/tulu tõuseb** (ja teise teguri tulu langeb). |
| **3.** | **Tegurihindade ühtlustumine (FPE)** | Vabakaubandus **ühtlustab riikide vahel palgad ja kapitali rendi**, isegi kui töölised ja kapital riigist riiki ei liigu. |
| **4.** | **Rybczynski teoreem** | Kui ühe tootmisteguri varu riigis kasvab (püsivate hindade juures), **suureneb seda tegurit intensiivselt kasutava kauba toodang** ja teise kauba toodang kahaneb. |

* **Leontieffi paradoks (1947):** Empiiriline kontroll näitas, et kapitalirikas USA eksportis hoopis töömahukaid kaupu!
  * *Miks?* USA töölised olid väga haritud (**inimkapital / oskustööjõud**, mitte lihtne tööjõud) + mõõtmisprobleemid.

---

### 2.3. Uus kaubandusteooria (Krugman)
* **Tarbijad:** Armastavad mitmekesisust (*love of variety* — tahetakse nii VW-d, Peugeot'd kui ka Fiatit).
* **Tootjad:** Kasvav mastaabisääst (suured püsikulud `FC` + püsiv piirkulu `MC`) → monopolistlik konkurents (`p > MC`).
* **Tulemus:** Pole mõtet igas riigis kõiki automudeleid ise toota (muidu makstakse püsikulu `FC` topelt). Tekib **sisesharuline kaubandus (intra-industry trade)**: riigid vahetavad sarnaseid tooteid (Saksamaa müüb Prantsusmaale BMW-sid ja ostab vastu Renault'sid).

---

### 2.4. "Uus uus" kaubandusteooria (Melitz), GVC ja Stiglitz
* **Ettevõtete heterogeensus (Melitz):** Firmad on erineva tootlikkusega. Kaubanduse avanemisel toimub **loov hävitamine**:
  * Madala tootlikkusega firmad lähevad pankrotti ja lahkuvad turult.
  * Kõrge tootlikkusega firmad laienevad ja hakkavad eksportima → **kogu majanduse keskmine tootlikkus tõuseb!**
* **Globaalsed väärtusahelad (GVC):** ~70% maailmakaubandusest on vahesisendid ja teenused (mitte lõpptooted).
* **Dünaamiline suhteline eelis (Stiglitz):** Suhtelist eelist saab pikaajaliselt kujundada **tööstuspoliitikaga**, suunates majandust suure kasvupotentsiaaliga harudesse.

---

## 3. ⏳ Intertemporaalne kaubandus ja jooksevkonto (O&R 1. ptk)

### 3.1. Jooksevkonto (`CA`) definitsioonid ja SKP vs RKP
* **SKP (GDP) vs RKP (GNP):**
  ```text
  GNP = GDP + r · B_t
  ```
  *(RKP = kodumaine toodang + netotulud välisvaradelt).*
* **Jooksevkonto (Current Account, `CA`) kaks samaväärset valemit:**
  1. **Netovälisvarade (`B`) muutus:**
     ```text
     CA_t = B_{t+1} - B_t
     ```
  2. **Rahvuslik säästmine miinus investeeringud:**
     ```text
     CA_t = S_t - I_t = (Y_t + r·B_t - C_t - G_t) - I_t
     ```
  * Kui **`CA > 0` (ülejääk):** riik säästab rohkem kui investeerib → laenab raha välismaale (`NFA ↑`).
  * Kui **`CA < 0` (puudujääk):** riik tarbib/investeerib rohkem kui toodab → laenab välismaalt sisse (`NFA ↓`).

---

### 3.2. Kaheperioodiline mudel ja Euleri võrrand (1.1)
* **Eluea eelarvepiirang (kui algvarad `B₁ = 0` ja lõppvarad `B₃ = 0`):**
  ```text
  C₁ + C₂ / (1 + r) = Y₁ + Y₂ / (1 + r)
  ```
* **Euleri võrrand (optimaalse tarbimise tingimus üle aja):**
  ```text
  u'(C₁) = β(1 + r) · u'(C₂)      ehk      u'(C₁) / [β · u'(C₂)] = 1 + r
  ```
  * **Intuitsioon:** Kui loobud täna 1 ühikust tarbimisest, kaotad kasulikkust `u'(C₁)`. Säästetud ühik kasvab homseks `(1+r)` ühikuks, mis annab tänases väärtuses juurde `β(1+r)u'(C₂)`. Optimumis peavad need olema võrdsed!
  * **Täielik tarbimise silumine:** Kui `β(1 + r) = 1`, siis `u'(C₁) = u'(C₂)`, mis tähendab **`C₁ = C₂ = konstantne`**.

---

### 3.3. Autarkia intressimäär (`rᴬ`) ja kaubanduse heaolu (1.1.4)
* **Autarkias (suletud majandus):** laenata ei saa (`C₁ = Y₁` ja `C₂ = Y₂`). Autarkia intressimäär:
  ```text
  1 + rᴬ = u'(Y₁) / [β · u'(Y₂)]
  ```
* **Mis juhtub piiride avamisel?**
  * Kui **`r < rᴬ`** (maailmaturul on laenamine odav): riik laenab ja tarbib 1. perioodil rohkem (`C₁ > Y₁` ⇒ **`CA₁ < 0`**).
  * Kui **`r > rᴬ`** (maailmaturul on kõrge intress): riik säästab ja laenab välja (`C₁ < Y₁` ⇒ **`CA₁ > 0`**).
  * **Heaolu kasv:** Intertemporaalne kaubandus suurendab alati heaolu võrreldes autarkiaga (ka siis, kui riigil on jooksevkonto puudujääk!).

---

### 3.4. Investeeringute lisamine ja Eraldumise printsiip (1.2)
* Tootmisfunktsioon: `Y = F(K)`, kus piirtootlikkus `F'(K) > 0` on kahanev (`F''(K) < 0`).
* **Eraldumise printsiip (Separation theorem):**
  * Väikeses avatud majanduses on **investeerimisotsus ja tarbimisotsus teineteisest täielikult lahus!**
  * **1) Kui palju investeerida?** Ettevõtted investeerivad seni, kuni kapitali piirtootlikkus võrdub maailma intressimääraga:
    ```text
    F'(K₂) = r
    ```
  * **2) Kui palju tarbida?** Tarbijad valivad `C₁` ja `C₂` Euleri võrrandi järgi. Vahe `S - I` kaetakse rahvusvahelise laenamisega.

---

### 3.5. Intressimäära tõusu (`r ↑`) 3 efekti ja Metzleri diagramm (1.3.2–1.3.3)

#### A. Kuidas intressimäära tõus (`r ↑`) mõjutab säästmist (`S₁`)?
1. **Asendusefekt (`+`):** Tänane tarbimine muutub homse suhtes kallimaks → `C₁ ↓` ja säästmine `S₁ ↑`.
2. **Sissetulekuefekt (`-` netolaenuandjale):** Kui riik on laenuandja (`S₁ > 0`), teeb kõrgem intress ta rikkamaks → `C₁ ↑` ja `S₁ ↓`.
3. **Rikkusefekt (`+`):** Tulevase toodangu `Y₂ / (1 + r)` nüüdisväärtus väheneb → `C₁ ↓` ja `S₁ ↑`.
* *Isoelastse (CEIS) kasulikkuse korral:* kui asenduselastsus **`σ > 1`**, domineerib asendusefekt.

#### B. Metzleri diagramm (Kahe suure riigi tasakaal: `S - I = I* - S*`)
Suures maailmamudelis määrab maailma intressimäära `r` see, et ühe riigi jooksevkonto ülejääk võrdub teise riigi puudujäägiga.

| Šokk Kodu riigis | Mis toimub majanduses? | Mõju jooksevkontole (`CA₁`) ja intressile (`r`) |
| :--- | :--- | :--- |
| **1. perioodi tootlikkuse tõus (`A₁ ↑`)** *(Ajutine hea aeg)* | Inimesed soovivad tarbimist siluda ja säästavad suure osa tänasest lisatulust (`S₁ ↑`). | **`CA₁` paraneb (ülejääk ↑)**, maailma intress `r ↓`. |
| **2. perioodi tootlikkuse tõus (`A₂ ↑`)** *(Oodatav buum tulevikus)* | Oodatakse tulevast rikkust → täna säästetakse vähem (`S₁ ↓`) ja investeeritakse rohkem (`I₁ ↑`). | **`CA₁` halveneb (puudujääk ↓)**, maailma intress `r ↑`. *(Nt USA 90ndate IT-buum või Eesti enne EL-iga liitumist).* |

---

## 4. 💇 Balassa-Samuelsoni efekt (O&R 4. ptk: 4.1–4.2.3)

* **Küsimus:** Miks on teenused ja üldine hinnatase vaesemates riikides odavamad kui rikastes ning miks kiiresti kasvavates riikides (nt Eestis) hinnatase pidevalt tõuseb?
* **Mudeli loogika (4 sammu):**
  1. Majanduses on **kaubeldav sektor (`T`)** (tööstus, kus hind tuleb maailmaturult) ja **mittekaubeldav sektor (`N`)** (juuksur, restoranid, ehitus).
  2. Arenevas riigis kasvab tootlikkus kiiresti kaubeldavas sektoris (**`A_T ↑`**) → seal tõusevad palgad (**`W ↑`**).
  3. Kuna töötajad saavad riigisiseselt vabalt töökohta vahetada, peab ka teenindussektor (`N`) maksma sama kõrget palka (**`W ↑`**).
  4. Aga juuksuri tootlikkus (**`A_N`**) ei ole kasvanud! Kõrgema palga maksmiseks peab juuksur tõstma teenuse hinda (**`P_N ↑`**).
* **Tulemus:**
  ```text
  A_T ↑   ⇒   W ↑ (kogu majanduses)   ⇒   P_N ↑   ⇒   Üldine hinnatase P ↑ (Reaalne kallinemine)
  ```

---

## 5. 🛡️ Määramatus ja riskijagamine (O&R 5. ptk)

### 5.1. Arrow-Debreu (AD) väärtpaberid ja Täielik kindlustus (5.1)
* **Olukord:** 2. perioodi sissetulek `Y₂(s)` on ebakindel ja sõltub looduse seisundist `s` (nt `s = 1` hea saak tõenäosusega `π(1)`, `s = 2` ikaldus tõenäosusega `π(2)`).
* **Arrow-Debreu väärtpaber:** Maksab 1 ühiku kaupa perioodil 2 **ainult siis**, kui realiseerub seisund `s` (muidu maksab 0). Väärtpaberi hind täna on `p(s)`.
* **Arbitraažitingimus riskivaba võlakirjaga:**
  Kui osta 1 AD-väärtpaber iga võimaliku seisundi jaoks, saame kindla 1 ühiku (nagu tavaline võlakiri):
  ```text
  p(1) + p(2) = 1 / (1 + r)
  ```
* **Aktuaarselt õiglane hind (Actuarially fair pricing):**
  ```text
  p(1) / p(2) = π(1) / π(2)
  ```
* **Täielik kindlustus (Full insurance):**
  * Kui AD-väärtpaberite hinnad on aktuaarselt õiglased, valib riskikartlik inimene **täieliku kindlustuse**:
    ```text
    C₂(1) = C₂(2)
    ```
  * Tarbimine on igas tulevikuseisundis täpselt sama — kogu risk on maandatud!

---

### 5.2. Globaalne mudel, tarbimise lahtisidumine ja Home Bias (5.2.1 & 5.3)
* **Riigispetsiifiline vs globaalne risk:**
  * Rahvusvahelistel finantsturgudel kaubeldakse riigispetsiifilised (idiosünkraatilised) riskid täielikult minema.
  * Alles jääb ainult **maailma kogurisk** (`Y_2^w(s)`), mida riigid jagavad proportsionaalselt.
* **Tarbimise lahtisidumine (Decoupling):**
  ```text
  C₂(s) = μ · Y₂^w(s)
  ```
  * Riigi tarbimine on fikseeritud osakaal `μ` maailma kogutoodangust ega sõltu enam riigi enda SKP šokkidest!
  * **Teooria ennustus:** Finantsintegratsiooni korral peab riikide tarbimise korrelatsioon olema palju kõrgem kui SKP-de korrelatsioon.
* **Empiiriline paradoks ja Home Equity Bias Puzzle (lk 304–306):**
  * Tegelikkuses ei ole riikide tarbimine nii tugevalt korreleeritud ja investorid hoiavad lõviosa rahast kodumaistes aktsiates (*Home Bias*).
  * *Põhjused:* Tehingukulud, infoprobleemid, juriidilised barjäärid, valuutarisk.

---

## 6. 💱 Hinnatasemed ja intressipariteedid (Levi 7. ja 8. ptk)

### 6.1. Ostujõu pariteet (PPP — Levi 7. ptk)
1. **Ühe hinna seadus (Law of One Price – LOOP):**
   ```text
   P_i($) = S($/£) · P_i(£)
   ```
   Üksik kaubeldav toode maksab samas valuutas igal pool sama palju (kui pole transpordikulusid ega tolle).
2. **Absoluutne PPP:**
   ```text
   P($) = S($/£) · P(£)
   ```
   Üldised hinnatasemed (tarbijakorvid) on võrdsed. *Praktikas ei kehti* (erinevad tarbimiskorvid, transpordikulud, maksud, mittekaubeldavad teenused / Balassa-Samuelson).
3. **Suhteline PPP (Relative PPP):**
   ```text
   ΔS / S ≈ π_US - π_UK
   ```
   Valuuta odavnemise määr võrdub riikide inflatsioonimäärade vahega. Võib kehtida ka siis, kui absoluutne PPP ei kehti (kui hinnatasemete suhe püsib ajas konstantne).
4. **Efektiivsete turgude (ootustel põhinev) PPP:**
   ```text
   ΔSᵉ / S ≈ π_USᵉ - π_UKᵉ
   ```
   Põhineb ootustel (*ex-ante*).

---

### 6.2. Intressipariteedid (CIP ja UIP — Levi 8. ptk)

#### A. Kaetud intressipariteet (Covered Interest Parity – CIP)
Investor võrdleb dollaris hoiustamist ja naelas hoiustamist, **maandades valuutariski kohe forvardlepinguga (`F`)**:
```text
Täpne valem (1 a):       1 + r_$ = (F / S) · (1 + r_£)
Ligikaudne valem:        r_$ - r_£ ≈ (F - S) / S = f
```
* `f = (F - S) / S` on **forvardpreemia** (kui `f > 0`, on välisvaluuta forvardis kallim; kui `f < 0`, on forvard-soodustus ehk *discount*).
* **Arbitraaž:** Kui CIP ei kehti, tekib riskivaba kasumivõimalus (laena ühes valuutas, investeeri teises, lukusta kurss forvardiga), mis surub turu kohe tasakaalu tagasi.
* **4 põhjust, miks CIP-st võivad tekkida väikesed kõrvalekalded:**
  1. **Tehingukulud:** *bid-ask spread* tekitab pariteedi ümber "tegevusetuse tsooni" (*band of inactivity*).
  2. **Poliitiline risk:** oht, et välisriik külmutab varad või kehtestab kapitalikontrolli.
  3. **Erinevad maksud:** kui kapitalikasumit (`F - S`) maksustatakse madalama määraga kui intressitulu (`r`), eelistatakse forvardpreemiaga valuutat.
  4. **Likviidsuserinevused:** välisvarade ennetähtaegne müük tekitab tähtaegade ebakõla.

#### B. Katmata intressipariteet (Uncovered Interest Parity – UIP) ja Fisher-Open
* **UIP:** Investor ei sõlmi forvardlepingut, vaid lähtub **oodatavast spot-kursist `Sᵉ`**:
  ```text
  r_$ - r_£ ≈ (Sᵉ - S) / S
  ```
  *NB! Eeldab **riskineutraalsust** (kus `F = Sᵉ`). Kui investorid on riskikartlikud, lisandub riskipreemia!*
* **Fisher-Open tingimus (UIP + ootustel põhinev PPP):**
  ```text
  r_$ - π_USᵉ ≈ r_£ - π_UKᵉ
  ```
  Oodatavad **reaalintressimäärad** on riikide vahel võrdsed!

---

## 7. 📊 Seitse empiirilist teadustööd

| Artikkel | Uurimisküsimus | Andmed ja Meetod | Peamised tulemused (Mida eksamil küsitakse!) |
| :--- | :--- | :--- | :--- |
| **1. Gräbner et al. (2021)**<br>*Understanding Economic Openness* | Kuidas mõõta majanduslikku avatust? Kas mõõdikud korreleeruvad ja kas avatus toob majanduskasvu? | Ülevaade *de jure* (tariifid, reeglid) vs *de facto* (kaubamaht, kapitalivood), reaal- vs finantsmõõdikutest ja KOF hübriidindeksist.<br>Kasvuregressioonid (5-a tasemed + 1. diferentsid FD). | 1. **Nõrk korrelatsioon:** kaubandus- ja finantsavatus ning muutused (`Δ`) korreleeruvad omavahel väga vähe.<br>2. **Bruto vs lisandväärtus:** auto import ja triibu peale värvimine näitab suurt brutokaubandust, kuid väikest lisandväärtust.<br>3. **Kasvuseos on habras:** tulemused sõltuvad täielikult valitud mõõdikust, palju ebaloogilisi märke ja ökonomeetrilisi probleeme (pöördkusaalsus). |
| **2. Bussière et al. (2006)**<br>*Current Account Dynamics in OECD & New EU* | Kas O&R intertemporaalne jooksevkonto mudel kehtib OECD ja uutes EL riikides? | 33 riiki (21 OECD + 12 uut EL/kandidaatriiki), 1980–2002.<br>**Dünaamiline paneel** (`CA_{t-1}`). Kuna LSDV annab *Nickelli nihke*, kasutatakse **Anderson-Hsiao IV** ja **Arellano-Bond GMM** hinnanguid. | 1. **Kinnitab intertemporaalset mudelit:** `Δnet_surplus` (ajutine vaba tulu) tõstab jooksevkonto ülejääki (`CA ↑`).<br>2. **Tugev püsivus (persistence):** `CA_{t-1}` on oluline (tarbimisharjumused / *habit formation*).<br>3. **Eelarve loeb:** riigieelarve ülejääk parandab `CA`-d (*Ricardian equivalence* ei kehti). |
| **3. Demyanyk et al. (2008)**<br>*Risk Sharing in EMU* | Kas EL ja euroala finantsintegratsioon (ja euro tulek) suurendas sissetuleku ja tarbimise riskijagamist? | Ristandmete ja paneelregressioonid (enne eurot 1995–1999 vs pärast eurot 2000–2006).<br>Võrreldakse sissetuleku silumist (`GDP` vs `GNI`) ja tarbimise silumist (`GDP` vs `C`). Täielik silumine: `β = 1` (100%). | 1. **Riskijagamine on madal:** nii EL-is kui ka euroalal on riskijagamine piiratud.<br>2. Tarbimist silutakse rohkem kui sissetulekut.<br>3. **PÕHILEID:** **Euro kasutuselevõtt EI suurendanud riskijagamist!** Põhjused on ebaselged. |
| **4. Begg (1998)**<br>*Pegging Out: Lessons from the Czech Exchange Rate Crisis* | Miks kukkus mais 1997 Tšehhi kroon (koruna) fikseeritud kursist välja: halvad fundamentaalid või isetäituvad ootused? | Juhtumiuuring (*case study*): makronäitajad 1991–1997 (inflatsioon, `CA`, reaalne efektiivne kurss `REER`, reservid, rahapoliitika) ja nende võrdlus valuutakriiside teooriatega. | 1. **Nõrkused olid olemas, aga mitte katastroofilised:** palgad kasvasid kiiremini kui tootlikkus (`REER ↑`), `CA` puudujääk 1996 ≈ −8% SKP-st, reservid kahanesid.<br>2. Pärast kriisi taastus kõik kiiresti (`REER` peaaegu kriisieelsel tasemel) → **Begg kaldub isetäituva (2. põlvkonna) kriisi poole**.<br>3. **Õppetund:** fikseeritud kursi juures ei piisa tasakaalus eelarvest — vaja võib olla **eelarve ülejääki**. |
| **5. Degler & Staehr (2021)**<br>*Price and Income Convergence and the Dynamic Penn Effect in CEE* | Kas 11 Kesk- ja Ida-Euroopa (KIE) EL-riigis kasvavad sissetulek ja hinnatase koos (**dünaamiline Penni efekt**)? | 11 KIE riiki, 1995–2018, võrdlus EL15-ga (SKP elaniku kohta PPS-is ja SKP hinnatase ühises valuutas, logaritmid).<br>**Pooled Mean Group (PMG)** paneel: ühine pikaajaline seos, aga igal riigil oma lühiajaline kohanemiskiirus. | 1. **Dünaamiline Penni efekt on olemas:** sissetuleku kasv ~ hinnataseme kasv (reaalne kallinemine).<br>2. **Pikaajaline elastsus ≈ 0,5** (sissetulek +10% → hinnatase ~+5%).<br>3. **Kohanemine on aeglane** (~30% vahest kaob aastas, vahe poolitub ~2 aastaga) ja riigiti väga erinev.<br>4. Lisamuutujad (fikseeritud kurss, avatus, valitsuse suurus) tulemust ei muuda. |
| **6. Filipozzi & Staehr (2013)**<br>*CIP and the Global Financial Crisis in Four CEE Countries* | Kas **kaetud intressipariteet (CIP)** kehtib ujuva kursiga KIE riikides enne ja pärast globaalset finantskriisi? | Tšehhi, Ungari, Poola, Rumeenia; kuuandmed 2004–2011 (Bloomberg), 3-kuu forvard ja intressid vs Euribor.<br>`DEV = forvardpreemia − intressivahe`; OLS: `DEV` seletatakse **globaalse riskiga (`VIX`)** ja **kohaliku riskiga (`CDS`)**. | 1. **Enne kriisi** kehtis CIP Tšehhis, Ungaris ja Poolas üsna hästi; **Rumeenias mitte kunagi** (repressiivne finantssüsteem).<br>2. **Kriisi ajal ja pärast** suured kõrvalekalded kõigis riikides.<br>3. **Ungari ja Poola:** globaalse riski kasv → kõrgem kodumaine riskipreemia (*flight to quality*).<br>4. **Tšehhi:** globaalse riski kasv → madalam riskipreemia (**"turvasadam"** / *safe haven*). |
| **7. Meese & Rogoff (1983)**<br>*Empirical Exchange Rate Models of the Seventies* | Kui hästi suudavad vahetuskursimudelid **valimiväliselt (out-of-sample)** kursse prognoosida? | Kuuandmed 1973–1981 ($ vs DM, ¥, £ ja kaalutud kurss). Struktuursed mudelid (**Frenkel-Bilson, Dornbusch-Frankel, Hooper-Morton**), aegreamudelid (AR, VAR) ja forvardkurss vs **juhuslik ekslemine (random walk)**.<br>Libisev (*rolling*) hindamine; prognoosid 1, 3, 6, 12 kuud ette; võrdlus `ME`, `MAE`, `RMSE` järgi. | 1. **Parim prognoos on juhuslik ekslemine:** homne kurss = tänane kurss!<br>2. Isegi kui mudelitele antakse **tegelikud (ex-post) seletavate muutujate väärtused**, ei löö nad random walk'i.<br>3. Loogika: kui kurssi saaks ette ennustada, teeniks kauplejad sellega ja kurss muutuks kohe → efektiivsel turul jääb random walk.<br>4. Tulemus kehtib suures osas tänini. |

### 7.1. Iga töö kahe lausega (kiireks kordamiseks)
1. **Gräbner et al. (2021):** Majanduslikku avatust saab mõõta väga erinevalt (*de jure* vs *de facto*, kaubandus vs finants) ja need mõõdikud annavad riikide kohta sageli erineva pildi. Seetõttu sõltub järeldus "avatus kasvatab majandust" suuresti valitud mõõdikust ja see seos on habras.
2. **Bussière et al. (2006):** Dünaamilise paneeli (GMM) hinnangud 33 OECD ja uue EL-riigi kohta kinnitavad intertemporaalset lähenemist: ajutised tulumuutused kanduvad jooksevkontosse, sest inimesed siluvad tarbimist. Jooksevkonto on lisaks väga püsiv ja riigieelarve ülejääk parandab seda, seega Ricardo ekvivalentsus täielikult ei kehti.
3. **Demyanyk et al. (2008):** Teooria järgi peaks finantsintegratsioon laskma riikidel riske jagada, nii et tarbimine ei sõltuks riigi enda SKP šokkidest. Andmed näitavad aga, et riskijagamine EL-is ja euroalal on piiratud ega kasvanud pärast euro tulekut.
4. **Begg (1998):** Tšehhi kaitses fikseeritud kurssi 1997. aasta maini, kuigi palgad kasvasid kiiremini kui tootlikkus ja jooksevkonto puudujääk paisus umbes 8%-ni SKP-st. Kuna majandus taastus pärast kursi vabastamist kiiresti, peab Begg kriisi pigem isetäituvaks ja rõhutab, et fikseeritud kurss vajab väga tugevat eelarvepoliitikat.
5. **Degler & Staehr (2021):** Kesk- ja Ida-Euroopa riikides tõuseb hinnatase (võrreldes EL15-ga) koos sissetulekuga: 10% suurem suhteline sissetulek tähendab pikas plaanis umbes 5% kõrgemat hinnataset. Hinnad kohanduvad aga aeglaselt ja riigiti erinevalt, mistõttu kiire kasv võib tekitada raskusi euro kasutuselevõtu inflatsioonikriteeriumiga.
6. **Filipozzi & Staehr (2013):** Kaetud intressipariteet kehtis Tšehhis, Ungaris ja Poolas enne globaalset finantskriisi hästi, kuid kriisi ajal ja pärast tekkisid suured kõrvalekalded; Rumeenias ei kehtinud see kunagi. Kõrvalekaldeid seostati globaalse (`VIX`) ja kohaliku (`CDS`) riskiga: Ungaris ja Poolas tõstis globaalne risk riskipreemiat, Tšehhi aga toimis turvasadamana.
7. **Meese & Rogoff (1983):** Autorid võrdlesid 1970. aastate vahetuskursimudelite valimiväliseid prognoose 1–12 kuu peale lihtsa eeldusega, et kurss jääb samaks (random walk). Ükski mudel ei olnud täpsem kui random walk, isegi kui mudelitele anti seletavate muutujate tegelikud tulevikuväärtused.

### 7.2. Uute artiklite põhimõisted (eksamil kasulik teada)
* **1. vs 2. põlvkonna valuutakriis (Begg):**
  * **1. põlvkond (Krugman 1979):** poliitika on jätkusuutmatu (nt eelarvepuudujääk rahastatakse rahaga) → reservid sulavad → rünnak on vältimatu.
  * **2. põlvkond (Obstfeld 1995/96):** **mitu tasakaalu** — kui turg *usub*, et kurssi ei kaitsta, ründab ta ja kriis täitub ise (*self-fulfilling*).
  * **Nakkus (contagion):** kriisid kipuvad ajas kobaruma (1997 Aasia kriis).
* **Penni efekt (Degler & Staehr):**
  * **Staatiline:** rikkamates riikides on hinnatase (samas valuutas) kõrgem.
  * **Dünaamiline:** kui riik rikastub, tõuseb ka tema suhteline hinnatase → **reaalne kallinemine** kas nominaalse kursi tugevnemise või kõrgema inflatsiooni kaudu (euro kandidaatidel probleem **Maastrichti inflatsioonikriteeriumiga**).
  * Seletused: Balassa-Samuelson (O&R 4. ptk), Bhagwati, *pricing to market*, kvaliteedi paranemine, maksude kasv.
* **CIP hälve (Filipozzi & Staehr):** `DEV > 0` → välisvarade kaetud tootlus suurem (kodumaine risk-/likviidsuspreemia). CIP on peaaegu riskivaba arbitraaž → hea **efektiivse turu hüpoteesi (EMH)** test; kriisis aga tekivad vastaspoole risk, likviidsuspuudus ja infosegadus.
* **Random walk (Meese & Rogoff):** `S_{t+1} = S_t + ε`. Vahetuskurssi on lühiajaliselt (1–12 kuud) võimatu fundamentaalidega paremini prognoosida kui "ei muutu" eeldusega.

---

## 8. 🧮 Harjutusülesannete tüüpülesanded ja nipid

### 8.1. MRT ja suhtelise eelise arvutamine (Harjutused 1 & 2)
* **Valem:** `MRT = |ΔGood 2 / ΔGood 1|`
* **Näide:**
  * Inglismaa: `MRT_EN = 0.5` (1 riide tootmiseks loobutakse 0.5 veinist).
  * Portugal: `MRT_PT = 2.0` (1 riide tootmiseks loobutakse 2 veinist).
* **Järeldus:**
  * Inglismaal on riide tootmise alternatiivkulu madalam (`0.5 < 2.0`) → **Inglismaa toodab ja ekspordib riiet**.
  * **Portugal toodab ja ekspordib veini**.
  * Vabakaubanduse maailmaturu hind kujuneb vahemikus `0.5 ≤ P_riie / P_vein ≤ 2.0`.

---

### 8.2. O&R kaheperioodilise mudeli ja jooksevkonto arvutus (Harjutused 3 & 4)
* **Ülesanne:** Antud `Y₁`, `Y₂`, `r`, diskontotegur `β` ja logaritmiline kasulikkus `U = ln(C₁) + β·ln(C₂)`.
* **Lahenduskäik 4 sammuga:**
  1. **Euleri võrrand:**
     ```text
     1 / C₁ = β(1 + r) · (1 / C₂)   ⇒   C₂ = β(1 + r) · C₁
     ```
  2. **Asenda eelarvepiirangusse `C₁ + C₂/(1+r) = Y₁ + Y₂/(1+r)`:**
     ```text
     C₁ = [1 / (1 + β)] · [Y₁ + Y₂ / (1 + r)]
     ```
  3. **Arvuta 1. perioodi jooksevkonto:**
     ```text
     CA₁ = Y₁ - C₁
     ```
  4. **Arvuta autarkia intressimäär `rᴬ` (kus `C₁ = Y₁` ja `C₂ = Y₂`):**
     ```text
     1 + rᴬ = Y₂ / (β · Y₁)
     ```

---

### 8.3. Levi CIP intressipariteedi ja arbitraaži arvutus (Harjutused 5 & 6)
* **Ülesanne:** 3-kuuline (`1/4` aastat) investeering. Aastane intress `r_$ = 5%`, `r_£ = 7%`. 3-kuu forvard-soodustus naelale on `-0.7%`. Kuhu investeerida?
* **Lahenduskäik:**
  1. 3-kuu tootlus dollaris: `5% / 4 = 1.25%`.
  2. 3-kuu kaetud tootlus naelas: `(7% / 4) - 0.7% = 1.75% - 0.7% = 1.05%`.
  3. Kuna `1.25% > 1.05%`, on **kasulikum investeerida dollarisse** (ja laenata naelas)!
  4. CIP kehtiks täpselt siis, kui 3-kuu forvard-soodustus oleks `1.25% - 1.75% = -0.5%`.

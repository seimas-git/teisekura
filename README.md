# Lietuvos įstatymų pakeitimų istorija

Šioje git saugykloje **kiekvienas Lietuvos Respublikos įstatymo pakeitimas yra „siūlomi pakeitimai“**:
šaka `pakeitimai/<akto numeris>`, kurioje matomas tikslus teksto skirtumas, ir sujungimo įrašas
(`--no-ff`) į pagrindinę šaką `main`, jei pakeitimas priimtas. Nepriimti projektai lieka nesujungtomis
šakomis `pakeitimai/nepriimti/<projekto numeris>`. Istorija prasideda 1990-03-11.

## Kaip skaityti

```sh
git log --graph --oneline --first-parent        # chronologinė pakeitimų seka
git log --merges --format='%cs  %s'             # tik priimti pakeitimai
git show <sujungimo-įrašas> -m --first-parent   # pakeitimo skirtumas
git diff --word-diff <įrašas>^1 <įrašas>        # pakeisti žodžiai
git branch -a --no-merged main                  # nepriimti / nagrinėjami projektai
git log --all --author="Razma"                  # ką pateikė Seimo narys
```

## Struktūra

* `konstitucija/` – Konstitucija ir konstituciniai įstatymai.
* `kodeksai/` – kodeksai.
* `istatymai/<sritis>/` – įstatymai, sugrupuoti pagal sritį (mokesčiai ir finansai, socialinė apsauga, sveikata ir kt.).
  Kiekvienas įstatymas yra vienas `.md` failas, kuriame suvestinė redakcija galioja nuo paskutinio sujungimo įrašo.
  Pakeitimų numeriai tekste (pvz. `Nr. XIII-3087`) yra nuorodos į atitinkamų siūlomų pakeitimų aprašą.
* `pakeitimai/<metai>/<akto numeris>.md` – priimtų pakeitimų aprašai: akto duomenys, pateikėjai, visų etapų balsavimų lentelė, kaip balsavo kiekvienas Seimo narys.
  Jei vienas aktas keičia kelis įstatymus ar kelias redakcijas, numeris papildomas (`XV-548--keliu-istatymas-i-891`).
* `pakeitimai/nepriimti/<metai>/<projekto numeris>.md` – nepriimtų ar dar nagrinėjamų projektų aprašai (tas pats failas yra ir šakoje).
* `pakeitimai/README.md` – visų siūlomų pakeitimų sąrašas pagal metus.
* `nariai/<pavardės raidė>/<vardas-pavardė>.md` – Seimo nario statistika. `nariai/README.md` – visų narių lentelė,
  `nariai/statistika.csv` – ta pati lentelė mašininiu formatu.

## Datos

* **Autoriaus data** – Seimo priėmimo data (balsavimo laikas), **autorius** – projekto pateikėjas (Seimo narys / institucija).
* **Įrašo (sujungimo) data** – pakeitimo įsigaliojimo data (nauja suvestinė redakcija).
* Pirmasis įrašas aktui – jo priėmimas, paskutinis – netekimas galios (jei toks buvo). Priėmimo įrašo tekstas yra Seimo priimtas
  (pirminis) tekstas, kai Teisės aktų registras jį teikia; kitu atveju – pirmoji turima suvestinė redakcija.

## Duomenų šaltiniai

[Seimo Kanceliarijos atvirieji duomenys](https://get.data.gov.lt/datasets/gov/lrsk/): `teises_aktai`
(Teisės aktų registras, suvestinės), `pasiulyti_ta` (projektai ir pateikėjai), `balsavimai`.

## Apribojimai

* Į saugyklą įtraukti įstatymai, kodeksai ir Konstitucija, priimti nuo 1990-03-11. Pačių „pakeitimo įstatymų“ tekstų
  atskirai nėra: jie yra siūlomi pakeitimai, o jų poveikis matomas pakeistų įstatymų skirtume.
* Teisės aktų registras suvestines kuria tik pakeistiems įstatymams. Niekada nekeisti įstatymai turi tik priimtą tekstą ir
  įtraukti kaip vienas priėmimo įrašas. Tarptautinių sutarčių ratifikavimo įstatymai, neturintys suvestinių, neįtraukti.
* Pirminis (priimtas) ir suvestinių tekstai šaltinyje formatuojami skirtingai (senesnių suvestinių eilutės laužomos ties
  ~80 simbolių), todėl pirmasis pakeitimas po priėmimo gali rodyti didelį eilučių skirtumą; žodžių skirtumą rodo
  `git diff --word-diff`. Pirmasis pakeitimas po priėmimo gali jungti kelis tarpinius aktus, kurių tarpinių suvestinių nėra.
* Kiekvieni siūlomi pakeitimai atitinka vieną naują suvestinę redakciją. Jei kelis aktus sujungia ta pati
  įsigaliojimo data, jie patenka į tuos pačius siūlomus pakeitimus (aprašas išvardija kiekvieną aktą ir jo balsavimus).
* Balsavimų duomenys prasideda 1997-09, todėl ankstesniems aktams balsavimų ir pateikėjų nėra.
* Pateikėjai ir balsavimai surišami pagal projekto Nr. ir pavadinimą; kai ryšio rasti nepavyko, tai aiškiai pažymėta.
  „Pateikėjas nerastas“ – šaltinyje pateikėjo nėra arba jis užtemdytas („CENZŪRUOTA“).
* Nepriimtų projektų tekstų šaltinis neteikia, todėl jų šakose yra tik aprašas.
* Seimo narių statistika apima tik šioje saugykloje esančius aktus. Teikimo skaičiai yra apatinė riba (pateikėjas nustatytas
  ne visiems pakeitimams), dalyvavimas apytikslis. Šaltinyje nėra stabilaus Seimo nario asmens kodo pateikėjams, todėl
  pasikeitus pavardei narys sujungiamas pagal vardų sutapimą, kai variantas vienintelis; kitais atvejais tas pats žmogus
  gali būti suskaičiuotas du kartus.
* Balsavimo rezultato kodas `P` pateikiamas kaip šaltinyje (reikšmė nepaaiškinta).
* Sugeneruota automatiškai; tai ne oficialus teisės aktų šaltinis.

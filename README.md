# 🌳 Analiza przestrzenna terenów zieleni we Wrocławiu

**Gdzie we Wrocławiu brakuje zieleni i czy jej rozmieszczenie jest losowe?**
Projekt z pracy inżynierskiej: analiza rozkładu i struktury zieleni miejskiej w 48 osiedlach Wrocławia z wykorzystaniem statystyki przestrzennej, metryk krajobrazowych i kartografii tematycznej.

![Hot-spoty zieleni we Wrocławiu (Getis-Ord Gi*)](images/06_hotspot_getis_ord.jpg)

---

## 📌 Najważniejsze wyniki

| | |
|---|---|
| **Zakres danych** | 1 963 poligony zieleni (63,2 km²), 14 form zieleni z BDOT10k |
| **Jednostka analizy** | ponad 9 000 pól siatki 200 × 200 m, agregacja do 48 osiedli |
| **Autokorelacja globalna** | Moran's I = 0,38, z-score = 144,2, p < 0,01. Zieleń tworzy wyraźne skupiska, nie jest rozmieszczona losowo |
| **Średni udział zieleni** | 20,7% (mediana: 2,6%). Rozkład silnie skośny, w ponad 5 000 pól brak zieleni |
| **Osiedla deficytowe** | 5 osiedli w min. 85% pokrytych cold-spotami i bez ani jednego hot-spotu |

**Osiedla z deficytem zieleni** (udział powierzchni w cold-spotach Gi*, poziom ufności ≥ 95%):

| Osiedle | Cold-spoty | Hot-spoty |
|---|---|---|
| Przedmieście Świdnickie | 100% | 0% |
| Powstańców Śląskich | 93,2% | 0% |
| Nadodrze | 93,1% | 0% |
| Kleczków | 91,7% | 0% |
| Plac Grunwaldzki | 85,3% | 0% |

Najlepiej zazielenione są osiedla na obrzeżach miasta: Grabiszyn-Grabiszynek (47,9% hot-spotów), Leśnica, Muchobór Mały, Brochów. Wyraźnie widać gradient: od gęsto zabudowanego centrum z niedoborem zieleni do zielonych obrzeży.

---

## 🗺️ Mapy

### Udział zieleni w siatce 200 × 200 m
Współczynnik pokrycia zielenią (GCR) dla każdego pola siatki. Kartogram dazymetryczny, klasy wyznaczone metodą Natural Breaks (Jenks), dobraną do silnie skośnego rozkładu.

![Współczynnik powierzchni zielonej – siatka](images/03_gcr_siatka_200m.jpg)

### Udział zieleni w osiedlach
Średni GCR zagregowany do granic osiedli. Liczbę klas (7) wyznaczyłem regułą Sturgesa, a metodę klasyfikacji wybrałem po porównaniu wskaźnika TAI dla 5 metod.

![Współczynnik powierzchni zielonej – osiedla](images/04_gcr_osiedla.jpg)

### Hot-spoty i cold-spoty (Getis-Ord Gi*)
Najważniejsza mapa projektu. Czerwone obszary to istotne statystycznie skupiska zieleni, niebieskie to skupiska jej braku (poziomy ufności 90/95/99%).

![Hot-spoty Getis-Ord Gi*](images/06_hotspot_getis_ord.jpg)

### Wpływ parametru odległości na wynik
Ta sama analiza dla pasm 300 m, 600 m, 1000 m i wartości domyślnej. Przy 300 m model nie wykrywał cold-spotów, a przy 1000 m różnice lokalne zanikały. Ostatecznie wybrałem 600 m.

![Porównanie Distance Band](images/05_hotspot_porownanie_odleglosci.jpg)

### Klastry i wartości odstające (Anselin Local Moran's I)
Uzupełnienie analizy hot-spot o wartości odstające: miejsca z dużą ilością zieleni otoczone jej brakiem (High-Low) i odwrotnie (Low-High).

![Anselin Local Moran's I](images/07_lisa_anselin.jpg)

### Dane wejściowe: zieleń w BDOT10k
Klasy obiektów związanych z zielenią wyselekcjonowane z BDOT10k, ze zbliżeniami w skalach 1:70 000 i 1:30 000.

![Zieleń w BDOT10k](images/01_bdot10k_zielen.jpg)

### Baza danych przestrzennych
Ujednolicona warstwa zieleni (14 form) złączona przestrzennie z siatką fishnet i granicami osiedli.

![Baza danych](images/02_baza_danych.jpg)

### Korelacja metryk krajobrazowych
Macierz korelacji Pearsona wykonana w Pythonie (seaborn). Posłużyła do wychwycenia metryk niosących tę samą informację, np. SHAPE_MN i FRAC_MN (r = 0,93).

<img src="images/08_korelacja_metryk.jpg" width="550" alt="Macierz korelacji metryk krajobrazowych">

---

## 🔄 Przebieg analizy

![Schemat metodyki](images/00_schemat_metodyki.jpg)

1. **Pozyskanie danych:** BDOT10k (zieleń), PRG (granice miasta), SIP Wrocławia (granice osiedli)
2. **Przygotowanie danych:** selekcja klas, usunięcie nakładających się poligonów, ujednolicenie do PL-1992 (EPSG:2180), kontrola geometrii
3. **Jednostki odniesienia:** siatka fishnet 200 × 200 m przycięta do granic osiedli (7 638 → 9 011 pól)
4. **Analizy:** współczynnik powierzchni zielonej, autokorelacja przestrzenna (Moran's I, Gi*, Local Moran's I), metryki krajobrazowe
5. **Wizualizacja i wnioski:** kompozycje mapowe, tabele i wykresy, wskazanie osiedli do zazielenienia

---

## 🧩 Rozwiązane problemy

**1. Nakładające się warstwy BDOT10k zawyżały powierzchnię zieleni**
Warstwy BDOT10k są tworzone niezależnie, więc ten sam teren bywa np. jednocześnie parkiem i lasem. W efekcie narzędzia takie jak Tabulate Intersection liczyłyby go kilka razy.
→ Ustaliłem hierarchię klas (parki i ogrody > cmentarze > uprawy trwałe > lasy > krzewy) i napisałem skrypt w **ArcPy**, który przycina warstwy o niższym priorytecie narzędziem *Erase*. Powstała jedna spójna warstwa bez nakładania się obiektów.

**2. Wynik zależał od wyboru jednostki przestrzennej (MAUP)**
Osiedla Wrocławia bardzo różnią się powierzchnią, więc ich porównywanie wprost byłoby obciążone tym efektem.
→ Wprowadziłem regularną siatkę 200 × 200 m. To kompromis między szczegółowością a stabilnością statystyczną: przy 50–100 m pojawiał się szum, a przy 500 m wyniki były zbyt wygładzone. Każde pole ma przypisane osiedle, dzięki czemu wyniki da się agregować.

**3. Domyślny parametr odległości w ArcGIS Pro był nieodpowiedni**
Program automatycznie ustawił Distance Band na 200 m. Narzędzie Incremental Spatial Autocorrelation wskazało szczyt z-score przy 1000 m, ale tak duże pasmo zacierało lokalne różnice.
→ Przetestowałem pasma 100–1500 m oraz różne koncepcje relacji przestrzennych (odległościowe i topologiczne). Wybrałem *Fixed Distance Band* 600 m, który daje silną autokorelację (z-score ≈ 144) bez nadmiernej regionalizacji.

**4. Niewiarygodne klasy danych źródłowych**
Część terenów trawiastych w BDOT10k była błędnie sklasyfikowana, a park krajobrazowy obejmował też zabudowę i wody.
→ Po weryfikacji wykluczyłem te klasy oraz obiekty punktowe i liniowe, żeby nie zacierały różnic między osiedlami.

**5. Brzegowe pola siatki zniekształcały statystyki**
Małe skrawki pól przy granicach osiedli mogły zawyżać udział hot- i cold-spotów.
→ Przy zestawieniu wyników (Python, geopandas) uwzględniłem tylko pola o powierzchni co najmniej 20 000 m² i poziomie ufności co najmniej 95%.

**6. Wybór źródła danych**
Porównałem 4 ogólnodostępne bazy pod kątem szczegółowości, dokładności i aktualności:

| Baza | Wniosek |
|---|---|
| **BDOT10k** | ✅ najwięcej obiektów, jednolita klasyfikacja, dokładność 1:10 000. Wybrana do analizy |
| OpenStreetMap | dane niejednorodne, najmniej obiektów zieleni dla Wrocławia |
| Urban Atlas | minimalna jednostka kartowania 0,25 ha pomija drobną zieleń, aktualizacja co 6 lat |
| GUS BDL | tylko dane tabelaryczne w granicach administracyjnych, bez geometrii |

---

## 🛠️ Narzędzia

| Narzędzie | Zastosowanie |
|---|---|
| **ArcGIS Pro** | przygotowanie bazy danych, Spatial Join, Tabulate Intersection, Create Fishnet, Spatial Statistics (Global Moran's I, Hot Spot Analysis, Cluster and Outlier Analysis, Incremental Spatial Autocorrelation), kompozycje mapowe |
| **Python** | ArcPy (automatyzacja przycinania warstw), pandas, numpy, geopandas (statystyki opisowe, filtrowanie wyników), seaborn (macierz korelacji) |
| **R** | landscapemetrics, sf, terra, dplyr (metryki krajobrazowe), histogram, wykres kwantyl-kwantyl, semiwariogram |
| **QGIS** | pobieranie danych OSM (QuickOSM) do porównania baz |

**Metody:** współczynnik powierzchni zielonej (GCR) · Global Moran's I · Getis-Ord Gi* · Anselin Local Moran's I (LISA) · metryki krajobrazowe (NP, PD, ED, LPI, SHAPE_MN, FRAC_MN, CONTAG, SHDI) · eksploracyjna analiza danych · kartografia tematyczna (kartogram, wskaźnik TAI)

---

## 💻 Przykład kodu: metryki krajobrazowe dla osiedli (R)

```r
library(sf); library(terra); library(dplyr); library(landscapemetrics)

lu_vec <- st_read("tereny_zieleni.shp") |> st_transform(2180)
lu_spat <- vect(lu_vec)

# rasteryzacja wektora zieleni (5 m) według formy zieleni
landuse <- rasterize(lu_spat, rast(lu_spat, res = 5), field = "RODZAJ")

osiedla <- lu_vec |>
  group_by(NAZWAOSIED) |>
  summarise(geometry = st_union(geometry), .groups = "drop") |>
  vect()

calc_metrics <- function(name) {
  pol  <- osiedla[osiedla$NAZWAOSIED == name, ]
  r_os <- mask(crop(landuse, pol), pol)
  if (all(is.na(values(r_os)))) return(NULL)

  m <- calculate_lsm(r_os, level = "landscape",
         what = c("lsm_l_np", "lsm_l_pd", "lsm_l_ed", "lsm_l_lpi",
                  "lsm_l_contag", "lsm_l_shdi", "lsm_l_frac_mn", "lsm_l_shape_mn"))
  m$NAZWAOSIED <- name
  m
}

wyniki <- do.call(rbind, Filter(Negate(is.null), lapply(osiedla$NAZWAOSIED, calc_metrics)))
write.csv(wyniki, "metryki_osiedla.csv", row.names = FALSE)
```

---

## 📂 Dane źródłowe

- **BDOT10k**: Baza Danych Obiektów Topograficznych, [Geoportal](https://mapy.geoportal.gov.pl/), pobrano 13.09.2025
- **PRG**: Państwowy Rejestr Granic, [Geoportal](https://www.geoportal.gov.pl/pl/dane/panstwowy-rejestr-granic-prg/), 2024
- **Granice osiedli**: [SIP Wrocławia](https://geoportal.wroclaw.pl/osiedla/)
- Układ współrzędnych: **PL-1992 (EPSG:2180)**

---

## 👤 Autor

**Piotr Nowak**
Praca inżynierska *„Analiza terenów zieleni we Wrocławiu z wykorzystaniem technik geoprzestrzennych”*
Wydział Geoinżynierii, Górnictwa i Geologii · promotor: dr inż. Barbara Wiatkowska

📧 [twój e-mail] · 💼 [LinkedIn]

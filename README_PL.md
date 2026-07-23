# Predykcja chorób serca z wykorzystaniem uczenia maszynowego i sieci neuronowych

## Opis projektu

Projekt poświęcony jest problemowi klasyfikacji binarnej polegającemu na przewidywaniu, czy pacjent cierpi na chorobę serca na podstawie wybranych parametrów klinicznych i diagnostycznych. Celem było porównanie różnych algorytmów uczenia maszynowego oraz sieci neuronowej pod względem skuteczności klasyfikacji.

Projekt obejmuje pełny proces analizy danych, począwszy od eksploracyjnej analizy danych (EDA), poprzez przygotowanie danych, trenowanie modeli, aż po ocenę i porównanie uzyskanych wyników.

## Cele projektu

* Analiza zależności pomiędzy cechami medycznymi a występowaniem chorób serca.
* Przeprowadzenie eksploracyjnej analizy danych.
* Przygotowanie i standaryzacja danych.
* Trenowanie i ocena różnych modeli uczenia maszynowego.
* Implementacja i trenowanie sieci neuronowej do klasyfikacji binarnej.
* Porównanie skuteczności modeli na podstawie dokładności klasyfikacji.
* Wskazanie najbardziej efektywnej metody predykcji chorób serca.

## Opis zbioru danych

Zbiór danych zawiera informacje medyczne oraz wyniki badań diagnostycznych pacjentów wraz z etykietą określającą obecność lub brak choroby serca.

### Cechy

| Cecha      | Opis                                                       |
| ---------- | ---------------------------------------------------------- |
| `cp`       | Typ bólu w klatce piersiowej (0–3)                         |
| `trestbps` | Ciśnienie tętnicze w spoczynku                             |
| `chol`     | Poziom cholesterolu we krwi                                |
| `fbs`      | Poziom cukru we krwi na czczo                              |
| `restecg`  | Wyniki elektrokardiogramu spoczynkowego                    |
| `thalach`  | Maksymalna osiągnięta częstość akcji serca                 |
| `exang`    | Dusznica wywołana wysiłkiem (0 – nie, 1 – tak)             |
| `oldpeak`  | Wskaźnik niedokrwienia mięśnia sercowego                   |
| `slope`    | Nachylenie odcinka ST podczas wysiłku                      |
| `ca`       | Liczba głównych naczyń uwidocznionych podczas fluoroskopii |
| `thal`     | Wynik badania talasemii                                    |
| `target`   | Zmienna docelowa (1 – choroba serca, 0 – brak choroby)     |

### Nachylenie odcinka ST

* `0` – poziome
* `1` – rosnące (zwykle charakterystyczne dla zdrowego serca)
* `2` – opadające (często wskazujące na chorobę serca)

### Wynik badania talasemii

* `1` – trwały defekt
* `2` – odwracalny defekt
* `3` – wynik prawidłowy

## Eksploracyjna analiza danych

W celu lepszego poznania zbioru danych przeprowadzono analizę eksploracyjną.

### Analiza korelacji

Wygenerowano macierz korelacji przedstawiającą zależności pomiędzy poszczególnymi zmiennymi oraz ich wpływ na zmienną docelową.

### Analiza rozkładów cech

Przygotowano wykresy rozkładów dla wybranych zmiennych numerycznych:

* wiek (`age`),
* poziom cholesterolu (`chol`),
* ciśnienie tętnicze w spoczynku (`trestbps`).

Wizualizacje umożliwiły identyfikację rozkładów danych, potencjalnych wartości odstających oraz ogólnych zależności występujących w zbiorze.

## Przygotowanie danych

Przed rozpoczęciem procesu uczenia dane zostały podzielone na:

* zbiór treningowy,
* zbiór testowy.

Następnie zastosowano standaryzację cech przy użyciu **StandardScaler**, co pozwoliło ujednolicić skalę danych wejściowych i poprawić skuteczność niektórych modeli.

## Zaimplementowane modele

W projekcie wytrenowano i porównano sześć modeli klasyfikacyjnych.

### Model 1 – Random Forest

Metoda zespołowa oparta na wielu drzewach decyzyjnych.

### Model 2 – Regresja logistyczna

Klasyczny model statystyczny często wykorzystywany do klasyfikacji binarnej.

### Model 3 – K-Nearest Neighbors (KNN)

Algorytm klasyfikacji oparty na analizie najbliższych sąsiadów.

### Model 4 – Support Vector Machine (SVM)

Metoda klasyfikacji wyznaczająca optymalną granicę decyzyjną pomiędzy klasami.

### Model 5 – XGBoost

Zaawansowany algorytm gradient boosting, powszechnie wykorzystywany w zadaniach klasyfikacyjnych dla danych tabelarycznych.

### Model 6 – Sieć neuronowa

Wielowarstwowa sieć neuronowa zaimplementowana z wykorzystaniem TensorFlow i Keras.

Architektura sieci:

* warstwa wejściowa,
* warstwa gęsta (64 neurony, aktywacja ReLU),
* Dropout (30%),
* warstwa gęsta (32 neurony, aktywacja ReLU),
* Dropout (30%),
* warstwa wyjściowa (1 neuron, aktywacja Sigmoid).

Do optymalizacji wykorzystano algorytm Adam, natomiast funkcją kosztu była binarna entropia krzyżowa (Binary Cross-Entropy).

## Ocena modeli

Modele oceniano przy użyciu następujących metryk:

* Accuracy Score,
* Classification Report,
* Confusion Matrix.

Wszystkie metryki zostały wyznaczone na zbiorze testowym.

## Wyniki

Wszystkie modele zostały wytrenowane i porównane pod względem dokładności klasyfikacji.

W celu wizualizacji wyników przygotowano wykres słupkowy przedstawiający dokładność następujących metod:

* Random Forest,
* Regresja logistyczna,
* K-Nearest Neighbors,
* Support Vector Machine,
* XGBoost,
* Sieć neuronowa.

Porównanie pozwala ocenić skuteczność klasycznych metod uczenia maszynowego względem podejścia opartego na sieciach neuronowych w zadaniu diagnostyki medycznej.

## Wykorzystane technologie

* Python
* NumPy
* Pandas
* Seaborn
* Matplotlib
* Scikit-learn
* TensorFlow
* Keras
* SciKeras
* XGBoost

## Zaprezentowane umiejętności

* eksploracyjna analiza danych (EDA),
* analiza korelacji pomiędzy cechami,
* przygotowanie i standaryzacja danych,
* klasyfikacja binarna,
* porównywanie i ocena modeli uczenia maszynowego,
* wykorzystanie metod zespołowych,
* implementacja sieci neuronowych w TensorFlow/Keras,
* analiza danych medycznych,
* wizualizacja danych,
* realizacja kompletnego procesu uczenia maszynowego.

## Możliwe kierunki rozwoju

* optymalizacja hiperparametrów wszystkich modeli,
* zastosowanie walidacji krzyżowej,
* analiza ważności cech i selekcja zmiennych,
* wykorzystanie metod Explainable AI (SHAP, LIME),
* wdrożenie modelu jako aplikacji webowej lub API,
* testy na większych zbiorach danych medycznych.

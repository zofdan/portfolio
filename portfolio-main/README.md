# Zofia Danek – portfolio projektów analitycznych ☀️

## Spis treści

1. [Airbnb w Paryżu – analiza ofert najmu krótkoterminowego](#1-airbnb-w-paryżu--analiza-ofert-najmu-krótkoterminowego)
2. [Modele uczenia maszynowego w warunkach niezbalansowanych danych: analiza porównawcza na przykładzie determinant wykształcenia (praca licencjacka)](#2-modele-uczenia-maszynowego-w-warunkach-niezbalansowanych-danych-analiza-por%C3%B3wnawcza-na-przyk%C5%82adzie-determinant-wykszta%C5%82cenia-praca-licencjacka)

---

## 1. Airbnb w Paryżu – analiza ofert najmu krótkoterminowego

![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white) ![Power BI](https://img.shields.io/badge/-Power%20BI-F2C811?logo=powerbi&logoColor=black)

Projekt oparty na danych Inside Airbnb dla Paryża (stan na 16.06.2026). Celem było 
przećwiczenie pełnego procesu pracy z danymi: czyszczenie i przygotowanie w Pythonie, 
a następnie budowa interaktywnego dashboardu w Power BI z mapą, rankingiem hostów 
oraz rozkładami cen i minimalnej liczby nocy.

**Zawartość folderu [`1_airbnb`](./1_airbnb):**
- [`airbnb_czyszczenie.ipynb`](./1_airbnb/airbnb_czyszczenie.ipynb) – notebook z czyszczeniem danych w Pythonie
- [`airbnb_komentarz.qmd`](./1_airbnb/airbnb_komentarz.qmd) – pełny opis decyzji i ograniczeń analizy
- [`airbnb_powerbi.pbix`](./1_airbnb/airbnb_powerbi.pbix) – plik dashboardu Power BI (do pobrania i otwarcia w Power BI Desktop)

**Podgląd dashboardu:**

![Dashboard - widok ogólny](./1_airbnb/images/dashboard_overview.png)

![Dashboard - filtrowanie](./1_airbnb/images/dashboard_filtered.png)

---

## 2. Modele uczenia maszynowego w warunkach niezbalansowanych danych: analiza porównawcza na przykładzie determinant wykształcenia (praca licencjacka)

![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white)

Praca licencjacka napisana pod opieką dr Alicji Jajko-Siwek, prof. UEP (Uniwersytet Ekonomiczny 
w Poznaniu), nagrodzona I miejscem w XXX edycji Konkursu na najlepszą pracę licencjacką i inżynierską obronioną na Uniwersytecie Ekonomicznym w Poznaniu w roku akademickim 2024/2025
pod patronatem firmy Biofarm Sp. z o.o..

Praca łączy analizę metodologiczną technik radzenia sobie z niezbalansowanymi danymi 
z identyfikacją determinant poziomu wykształcenia w Polsce, na podstawie danych z badania 
SHARE (polscy respondenci powyżej 50. roku życia). Porównano skuteczność nadpróbkowania 
i podpróbkowania w czterech modelach opartych na drzewach decyzyjnych (drzewo decyzyjne, 
las losowy, XGBoost, LightGBM), wykazując przewagę metryk w wersji makro nad samą dokładnością przy 
ocenie modeli budowanych na niezbalansowanych zbiorach. Analiza, oparta na teorii 
kapitałów Bourdieu, wykazała dominującą rolę kapitału kulturowego (nad ekonomicznym i społecznym) 
w kształtowaniu trajektorii edukacyjnych, potwierdzając mechanizm międzypokoleniowej 
transmisji statusu społecznego poprzez zasoby kulturowe rodziny.

**Zawartość folderu [`2_praca_licencjacka`](./2_praca_licencjacka):**
- [`praca_licencjacka.pdf`](./2_praca_licencjacka/praca_licencjacka.pdf) – pełny tekst pracy

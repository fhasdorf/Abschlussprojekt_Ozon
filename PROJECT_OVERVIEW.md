# PROJECT_OVERVIEW – Ozonparadoxon: Wetter- und Luftqualitätsanalyse Nürnberg

> Automatisch generiert am 2026-06-01

---

## 1. Projektübersicht

Das Projekt ist ein interaktives Streamlit-Dashboard, das das **Ozon-Paradoxon** im Großraum Nürnberg datenbasiert untersucht: Warum sind Ozonwerte in der Stadt trotz intensiverer Schadstoffemissionen oft niedriger als auf dem Land? Kern der Analyse ist die photochemische Titration von O₃ durch frisches NO aus dem Kfz-Verkehr. Der Datensatz umfasst stündliche Wetter- und Schadstoffmessungen von 1980 bis 2024 (ca. 394.000 Zeilen), ergänzt durch DWD-Referenzdaten der ländlichen Station Tiefenbach/Bayern.

Die App gliedert sich in neun vollständig implementierte Tabs: Jahreskennzahlen im Vergleich zu WHO-Grenzwerten, Datenbasis-Inspektion, Langzeitentwicklung mit integrierter Korrelationsanalyse, Ozon-Paradoxon-Visualisierung mit Stadt-Land-Vergleich, Verteilung & Form (Boxplot + Hexbin-Scatter), Multiple lineare Regression (OLS-Modellvergleich), Random-Forest-Modell mit Permutation-Importance, RSS-News-Feed sowie ein Technische-Insights-Tab. Alle ehemals geplanten Analyse-Tabs (Korrelation, Regression, Random Forest) sind vollständig implementiert.

Die App wurde von einer flachen Dateistruktur auf ein `src/`-Package-Layout refaktoriert: Charts, Styling, ETL-Skript und Pfadkonstanten liegen jetzt in dedizierten Untermodulen unter `src/`.

### Sprachen, Frameworks und Dependencies

| Kategorie | Technologie |
|---|---|
| Sprache | Python 3.x |
| Dashboard / UI | Streamlit ≥ 1.57, < 1.59 |
| Datenverarbeitung | pandas ≥ 2.0, pyarrow ≥ 14.0 |
| Visualisierung | matplotlib ≥ 3.10 |
| Numerik | numpy ≥ 2.0, < 2.5 |
| Datenformat | Apache Parquet (snappy-komprimiert) |
| Maschinelles Lernen | scikit-learn ≥ 1.4, < 1.9 (RandomForest, OLS-Vergleich, Permutation Importance) |
| Statistik | statsmodels ≥ 0.14 (OLS-Regression) |
| News-Tab | feedparser ≥ 6.0, requests ≥ 2.31 |
| Notebooks / API | jupyter, requests-cache, retry-requests (nur API-Notebook) |
| Konfiguration | Streamlit TOML (`.streamlit/config.toml`) |

### Einstiegspunkte

| Datei | Befehl | Zweck |
|---|---|---|
| [app.py](app.py) | `streamlit run app.py` | Startet das interaktive Dashboard |
| [src/etl/convert_to_parquet.py](src/etl/convert_to_parquet.py) | `python -m src.etl.convert_to_parquet` | Einmalige CSV→Parquet-Konvertierung (Hauptdatensatz) |
| [src/test_feeds.py](src/test_feeds.py) | `python src/test_feeds.py` | Health-Check aller RSS-Feed-URLs |
| [src/test_urls.py](src/test_urls.py) | `python src/test_urls.py` | Erweiterter URL-Check (BMUKN, Euractiv) |

---

## 2. Ordner- und Dateistruktur

```text
Abschlussprojekt_Ozon/
│
├── app.py                          # Streamlit-Haupt-App, Tab-Struktur, Daten-Loader, RF-Training
├── news.py                         # RSS-Feed-Loader (feedparser + requests), Feed-Definitionen
├── requirements.txt                # Dependencies mit Versionsgrenzen
├── Technische_Insights_Lessons_Learned.md  # Technische Dokumentation (wird in Tab 9 gerendert)
│
├── data/
│   ├── raw/                        # Rohdaten (CSV, unveränderter Input)
│   │   └── data.csv                # Stündliche Wetter- + Schadstoffwerte 1980–2024
│   └── processed/                  # Konvertierte Parquet-Dateien (Ausgabe von src/etl/)
│       ├── data.parquet            # Hauptdatensatz (aus data.csv erzeugt)
│       ├── o3_dailymax_2016_2025_station_tiefenbach_bayern.parquet   # O₃-Tagesmaxima DWD-Station Tiefenbach
│       ├── o3_hitzetage_2018_station_tiefenbach_bayern.parquet       # Hitzetage 2018, Tiefenbach
│       └── o3_stundenwerte_2018_station_tiefenbach.parquet           # Stündliche O₃-Werte 2018, Tiefenbach
│
├── src/                            # Projektpaket (installierbar, testbar unabhängig von app.py)
│   ├── __init__.py
│   ├── etl/                        # Extract-Transform-Load
│   │   ├── __init__.py
│   │   └── convert_to_parquet.py   # CSV→Parquet-Konvertierung (ersetzt Root-Skript)
│   ├── processing/                 # Reserviert für zukünftige Datenverarbeitungsschritte
│   │   └── __init__.py
│   ├── utils/                      # Projektweite Hilfsmittel
│   │   ├── __init__.py
│   │   ├── paths.py                # Zentrale Pfadkonstanten (BASE_DIR, DATA_RAW, DATA_PROCESSED, …)
│   │   └── styling.py              # Globale matplotlib-rcParams, Farbpalette COLORS
│   ├── visualization/              # Alle Chart-Funktionen (kein Streamlit-Code)
│   │   ├── __init__.py
│   │   └── charts_ozon.py          # matplotlib-Charts: Langzeittrends, Korrelation, OLS, RF, Boxplot
│   ├── test_feeds.py               # Health-Check aller RSS-Feed-Kandidaten
│   └── test_urls.py                # Erweiterter HTTP-Check einzelner Feed-URLs
│
├── notebooks/                      # Explorative Jupyter-Notebooks
│   ├── 1.2_Analyse.ipynb           # Allgemeines Analyse-Notebook
│   ├── fh_df_info.ipynb            # Datenstruktur-Inspektion: Schema, dtypes, Spaltenliste
│   ├── fh_ozon_abfrage_api_open_meteo.ipynb   # Open-Meteo-API-Abfrage (historische Wetter-/Ozondaten)
│   ├── fh_chart_hitzetage_1980_2023.ipynb     # Balkendiagramm Hitzetage (>30 °C) pro Jahr
│   ├── fh_chart_ozonparadoxon.ipynb           # Explorativer Prototyp: Stadt vs. Land O₃-Vergleich
│   ├── fh_chart_ozonschere.ipynb              # Scatter-Regression: Temperatur vs. Ozon-Peaks (Sommer)
│   ├── fh_chart_schadstoffe_langzeitentwicklung.ipynb  # Langzeitreihe Schadstoffe + Temperaturanomalie
│   ├── fh_chart_titrationseffekt_rushhour_3tage.ipynb  # Titrationseffekt Sonntag vs. Werktag 2018
│   └── fh_ozon_korrelationsmatrix_titration.ipynb      # Korrelationsmatrix + O₃/NO-Scatter (simuliertes NO)
│
├── .streamlit/
│   ├── config.toml                 # Streamlit Dark-Theme (Farben synchron mit styling.py)
│   └── prompt_struktur_und_funktionen.md   # Interne Entwicklungsnotizen / Prompt-Dokumentation
│
└── .claude/
    └── settings.local.json         # Lokale Claude-Code-Konfiguration
```

---

## 3. Funktionen, Klassen und Module

### [app.py](app.py)

#### Funktionen

| Name | Typ | Signatur | Kurzbeschreibung |
|---|---|---|---|
| `load` | Function | `load() -> pd.DataFrame` | Lädt `data/processed/data.parquet` (Hauptdatensatz, gecacht) |
| `load_tiefenbach_tagesmax` | Function | `load_tiefenbach_tagesmax() -> pd.DataFrame` | Lädt O₃-Tagesmaxima Tiefenbach 2016–2025 (gecacht) |
| `load_tiefenbach_stunden` | Function | `load_tiefenbach_stunden() -> pd.DataFrame` | Lädt stündliche O₃-Werte Tiefenbach 2018 (gecacht) |
| `load_all_parquets` | Function | `load_all_parquets() -> dict[str, pd.DataFrame]` | Lädt alle Parquet-Dateien aus `data/processed/` als Dictionary |
| `train_random_forest` | Function | `train_random_forest(_df: pd.DataFrame) -> dict` | Trainiert RandomForest + OLS auf zeitbasiertem Split; Permutation Importance; `@st.cache_resource` |
| `showTab1` | Function | `showTab1() -> None` | Tab „Startseite": Jahres-Slider, Wetter- und Schadstoff-Kennzahlen vs. WHO |
| `showTab2` | Function | `showTab2() -> None` | Tab „Datenbasis": Parquet-Vorschau, Schema, Statistik und Missing Values |
| `showTab3` | Function | `showTab3() -> None` | Tab „Explorative Analyse": Langzeittrend Schadstoffe + Temperatur/Ozon + Korrelationsmatrix + Langzeittrend-Tabelle |
| `showTab4` | Function | `showTab4() -> None` | Tab „Ozon-Paradoxon": Stadt-Land-Vergleich + Titrationseffekt Werktag vs. Sonntag |
| `showTab5` | Function | `showTab5() -> None` | Tab „Verteilung & Form": Boxplot O₃ Stadt vs. Land je Saison + Hexbin-Scatter O₃/Temperatur |
| `showTab6` | Function | `showTab6() -> None` | Tab „Multiple Regression": OLS-Modellvergleich (nur Wetter vs. Wetter+Schadstoffe) |
| `showTab7` | Function | `showTab7() -> None` | Tab „Random Forest": Feature Importance (Permutation) + R²-Vergleich OLS vs. RF |
| `showTab8` | Function | `showTab8() -> None` | Tab „News-API": RSS-Feeds mit Sprach- und Quellenauswahl |
| `showTab9` | Function | `showTab9() -> None` | Tab „Technische Insights": rendert `Technische_Insights_Lessons_Learned.md` |

#### Modulkonstanten

| Name | Typ | Beschreibung |
|---|---|---|
| `custom_svg` | `str` | Inline-SVG für das Streamlit-Page-Icon (Balkendiagramm-Symbol) |
| `dfOrginal` | `pd.DataFrame` | Globaler Haupt-DataFrame (aus `load()`) – von allen Tab-Funktionen genutzt |

---

### [src/visualization/charts_ozon.py](src/visualization/charts_ozon.py)

#### Funktionen

| Name | Typ | Signatur | Kurzbeschreibung |
|---|---|---|---|
| `_saison_aus_monat` | Function | `_saison_aus_monat(monat: int) -> str` | Bildet meteorologische Saison aus Monatszahl ab |
| `berechne_langzeit_veraenderung` | Function | `berechne_langzeit_veraenderung(df, spalte, fenster=3) -> dict` | Berechnet prozentuale Veränderung über den Messzeitraum (Fenster-Mittelwert) |
| `tagesgang_nach_saison` | Function | `tagesgang_nach_saison(df) -> plt.Figure` | Liniendiagramm: mittlere O₃-Konzentration je Tagesstunde, nach Jahreszeit |
| `langzeit_primaere_schadstoffe` | Function | `langzeit_primaere_schadstoffe(df) -> plt.Figure` | Liniendiagramm: Jahresmittel NO₂, PM10, PM2.5 über gesamte Zeitspanne |
| `langzeit_temperatur_ozon` | Function | `langzeit_temperatur_ozon(df) -> plt.Figure` | Doppelachsen-Liniendiagramm: Jahresmittel Temperatur + Ozon |
| `ozonparadoxon` | Function | `ozonparadoxon(df_stadt, df_land, jahr_von=2016, jahr_bis=2025, rolling_window=30) -> plt.Figure` | Langzeitvergleich O₃ Stadt (Nürnberg) vs. Land (Tiefenbach) mit NO₂ und Temperatur |
| `_titration_zweitageplot` | Function | `_titration_zweitageplot(df_merged, tage) -> plt.Figure` | Interner Helper: rendert zwei Tage nebeneinander mit O₃/NO₂/Sonnenschein |
| `_baue_titrationsdaten` | Function | `_baue_titrationsdaten(df_stadt, df_land) -> pd.DataFrame` | Bereitet das Merge-DataFrame für Titrations-Plots vor (Timestamp-Join) |
| `titration_wettergematcht` | Function | `titration_wettergematcht(df_stadt, df_land) -> plt.Figure` | Titrationseffekt bei nahezu identischem Wetter: Di 24.07. vs. So 19.08.2018 |
| `box_ozon_stadt_land_nach_saison` | Function | `box_ozon_stadt_land_nach_saison(df_stadt, df_land, jahr_von=2016, jahr_bis=2025) -> plt.Figure` | Boxplot: O₃-Tagesmaxima nach Jahreszeit, Stadt vs. Land nebeneinander |
| `scatter_ozon_temperatur` | Function | `scatter_ozon_temperatur(df, anzahl_bins=20) -> plt.Figure` | Hexbin-Dichte O₃ vs. Temperatur + Bin-Mittelwert-Kurve (nichtlinearer Zusammenhang) |
| `korrelationsmatrix_ganzjahr_vs_sommer` | Function | `korrelationsmatrix_ganzjahr_vs_sommer(df) -> plt.Figure` | Zwei Spearman-Heatmaps nebeneinander: gesamtes Jahr vs. Sommerregime (Jun–Aug) |
| `langzeit_korrelation_jahresmittel` | Function | `langzeit_korrelation_jahresmittel(df) -> pd.Series` | Spearman-Korrelation O₃/NO₂/Temperatur auf Jahresmitteln gegen die Zeitachse |
| `ols_modellvergleich` | Function | `ols_modellvergleich(df) -> tuple[plt.Figure, pd.DataFrame]` | Zwei standardisierte OLS-Modelle (nur Wetter vs. Wetter+Schadstoffe); Koeffizientenplot + R²-Tabelle |
| `rf_feature_importance_und_vergleich` | Function | `rf_feature_importance_und_vergleich(importances, r2_ols, r2_rf) -> plt.Figure` | Feature-Importance-Balken (Permutation) + R²-Vergleich OLS vs. RF als Zwei-Panel-Plot |

#### Modulkonstanten

| Name | Typ | Beschreibung |
|---|---|---|
| `SAISON_REIHENFOLGE` | `list[str]` | Feste Reihenfolge der Jahreszeiten für Plot-Legenden |
| `SAISON_FARBEN` | `dict[str, str]` | Farbzuordnung Jahreszeit → Hex-Farbe (aus `COLORS` des Styling-Moduls) |
| `COLORS` | `dict` | Re-Export aus `src.utils.styling.COLORS` (Kurzimport für Farbkonsistenz) |

---

### [src/utils/styling.py](src/utils/styling.py)

#### Funktionen

| Name | Typ | Signatur | Kurzbeschreibung |
|---|---|---|---|
| `apply_global_style` | Function | `apply_global_style() -> None` | Setzt alle globalen matplotlib-rcParams einmalig für die gesamte App |

#### Modulkonstanten

| Name | Typ | Beschreibung |
|---|---|---|
| `COLORS` | `dict[str, str]` | Zentrales Farbschema (Dark Mode): background, surface, text, accent, good, bad, … |
| `PALETTE` | `list[str]` | Standardfarbzyklus (8 Farben) für mehrere Serien im selben Plot |

---

### [src/utils/paths.py](src/utils/paths.py)

#### Modulkonstanten

| Name | Typ | Beschreibung |
|---|---|---|
| `BASE_DIR` | `Path` | Projekt-Root (aufgelöst aus `__file__` per `parents[2]`) |
| `DATA_RAW` | `Path` | Verzeichnis `data/raw/` – Original-CSV-Rohdaten |
| `DATA_PROCESSED` | `Path` | Verzeichnis `data/processed/` – Parquet-Ausgabeverzeichnis |
| `CSV_HAUPTDATEN` | `Path` | `data/raw/data.csv` |
| `PARQUET_HAUPTDATEN` | `Path` | `data/processed/data.parquet` |
| `PARQUET_TIEFENBACH_TAGESMAX` | `Path` | `data/processed/o3_dailymax_2016_2025_station_tiefenbach_bayern.parquet` |
| `PARQUET_TIEFENBACH_HITZETAGE` | `Path` | `data/processed/o3_hitzetage_2018_station_tiefenbach_bayern.parquet` |
| `PARQUET_TIEFENBACH_STUNDEN` | `Path` | `data/processed/o3_stundenwerte_2018_station_tiefenbach.parquet` |

---

### [news.py](news.py)

#### Klassen

| Name | Typ | Signatur | Kurzbeschreibung |
|---|---|---|---|
| `Feed` | Class | `@dataclass Feed` | Datenklasse für einen RSS-Feed: `name`, `url`, `sprache`, `quelle` |

#### Funktionen

| Name | Typ | Signatur | Kurzbeschreibung |
|---|---|---|---|
| `lade_feed` | Function | `lade_feed(url: str, max_eintraege: int = 5) -> list[dict]` | Lädt einen RSS-Feed und gibt normalisierte Einträge zurück (gecacht, TTL 1 h) |
| `feeds_nach_sprache` | Function | `feeds_nach_sprache(sprache: Sprache) -> list[Feed]` | Filtert die globale Feed-Liste nach Sprache |

#### Modulkonstanten

| Name | Typ | Beschreibung |
|---|---|---|
| `Sprache` | `TypeAlias` | `Literal["de", "en"]` – erlaubte Sprachcodes |
| `FEEDS` | `list[Feed]` | Verifizierte RSS-Feeds (tagesschau, DW, Carbon Brief, The Guardian) |
| `_HEADERS` | `dict[str, str]` | Browser-User-Agent-Header für HTTP-Requests (umgeht Cloudflare-Blocks) |

---

### [src/etl/convert_to_parquet.py](src/etl/convert_to_parquet.py)

#### Funktionen

| Name | Typ | Signatur | Kurzbeschreibung |
|---|---|---|---|
| `konvertiere` | Function | `konvertiere() -> None` | Liest `data/raw/data.csv`, setzt Datentypen, validiert Spalten und schreibt `data/processed/data.parquet` |

---

### Notebooks in [notebooks/](notebooks/)

| Notebook | Inhalt |
|---|---|
| [1.2_Analyse.ipynb](notebooks/1.2_Analyse.ipynb) | Allgemeines Analyse-Notebook |
| [fh_df_info.ipynb](notebooks/fh_df_info.ipynb) | Datenstruktur-Inspektion des Rohdatensatzes: Schema, dtypes, Spaltenliste, `.info()` |
| [fh_ozon_abfrage_api_open_meteo.ipynb](notebooks/fh_ozon_abfrage_api_open_meteo.ipynb) | Abruf historischer Wetter- und Ozondaten (1980–2026) über die Open-Meteo Archive API; Zusammenführung mit CSV-Altdaten |
| [fh_chart_hitzetage_1980_2023.ipynb](notebooks/fh_chart_hitzetage_1980_2023.ipynb) | Balkendiagramm: Anzahl Hitzetage (>30 °C) pro Jahr in Nürnberg 1980–2024 |
| [fh_chart_ozonparadoxon.ipynb](notebooks/fh_chart_ozonparadoxon.ipynb) | Explorativer Prototyp des Stadt-Land-Vergleichs (Nürnberg vs. Tiefenbach), 30-Tage-Rolling-Mean |
| [fh_chart_ozonschere.ipynb](notebooks/fh_chart_ozonschere.ipynb) | Scatter-Regression Tagestemperatur vs. O₃-Tagesmaxima (Sommermonate); Ozonschere-Visualisierung |
| [fh_chart_schadstoffe_langzeitentwicklung.ipynb](notebooks/fh_chart_schadstoffe_langzeitentwicklung.ipynb) | Langzeitreihe aller Schadstoffe + Temperaturanomalie (Referenz 1980–1989); drei Visualisierungsvarianten |
| [fh_chart_titrationseffekt_rushhour_3tage.ipynb](notebooks/fh_chart_titrationseffekt_rushhour_3tage.ipynb) | Titrationseffekt: Sonntag vs. Werktag (August 2018), stündlicher O₃/NO₂-Verlauf mit Rushhour-Markierungen |
| [fh_ozon_korrelationsmatrix_titration.ipynb](notebooks/fh_ozon_korrelationsmatrix_titration.ipynb) | Korrelationsmatrix (Temperatur, Sonnenschein, O₃, NO₂, synthetisches NO) + O₃/NO-Scatter |

---

## 4. Abhängigkeiten zwischen Modulen

```text
app.py
├── intern: src.utils.styling        (apply_global_style)
├── intern: src.visualization.charts_ozon  (alle Chart-Funktionen, berechne_langzeit_veraenderung,
│                                          ols_modellvergleich, rf_feature_importance_und_vergleich)
├── intern: src.utils.paths          (PARQUET_HAUPTDATEN, PARQUET_TIEFENBACH_*, DATA_PROCESSED)
├── intern: news                     (Feed, FEEDS, lade_feed, feeds_nach_sprache, Sprache)
├── extern: streamlit                (UI, Caching, Tabs, Metriken, Fragments)
├── extern: pandas                   (DataFrame-Laden aus Parquet)
├── extern: sklearn                  (RandomForestRegressor, LinearRegression, permutation_importance,
│                                    r2_score, mean_absolute_error, mean_squared_error, StandardScaler)
└── extern: pathlib                  (Pfadkonstruktion für Technische-Insights-Datei)

src/visualization/charts_ozon.py
├── intern: src.utils.styling        (COLORS, PALETTE – für konsistente Farben)
├── extern: matplotlib               (Figure-Erstellung, Axes, rcParams)
├── extern: matplotlib.dates         (Achsenformatierung für Zeitreihen)
├── extern: matplotlib.patches       (mpatches.Patch für Legenden-Proxy-Handles)
├── extern: pandas                   (DataFrame-Operationen, Groupby, Merge, Rolling)
├── extern: statsmodels              (OLS-Regression via statsmodels.api in ols_modellvergleich)
└── extern: sklearn                  (StandardScaler in ols_modellvergleich)

src/utils/styling.py
├── extern: matplotlib               (plt.rcParams.update)
└── extern: cycler                   (cycler() für Farbzyklus)

src/utils/paths.py
└── stdlib: pathlib

news.py
├── extern: feedparser               (RSS-Feed-Parsing)
├── extern: requests                 (HTTP-Requests mit Browser-Headers)
├── extern: streamlit                (st.cache_data, st.warning)
└── stdlib: dataclasses, datetime, typing

src/etl/convert_to_parquet.py
├── intern: src.utils.paths          (CSV_HAUPTDATEN, PARQUET_HAUPTDATEN)
├── extern: pandas                   (CSV lesen, Parquet schreiben mit pyarrow/snappy)
└── stdlib: sys, pathlib

src/test_feeds.py
├── extern: requests                 (HTTP Health-Check)
└── extern: feedparser               (Entry-Count-Prüfung)

src/test_urls.py
├── extern: requests
└── extern: feedparser

Notebooks (notebooks/*.ipynb)
├── extern: pandas, matplotlib, seaborn, numpy
├── extern: requests, requests_cache, retry_requests  (nur API-Notebook)
└── Daten: data/raw/data.csv, data/processed/*.parquet (relative Pfade aus notebooks/)
```

---

## 5. Offene TODOs / FIXMEs

### Sonstige Hinweise

| Datei | Befund |
|---|---|
| [src/visualization/charts_ozon.py](src/visualization/charts_ozon.py) | `tagesgang_nach_saison` wird in keinem Tab aufgerufen (Beispiel-/Prototyp-Funktion) |
| [notebooks/fh_ozon_korrelationsmatrix_titration.ipynb](notebooks/fh_ozon_korrelationsmatrix_titration.ipynb) | NO-Werte werden synthetisch simuliert (`no2 * 0.8 - o3 * 0.2 + Rauschen`), da keine echten NO-Messdaten vorliegen |
| [src/processing/](src/processing/) | Verzeichnis angelegt, aber noch keine Implementierung – reserviert für künftige Datenverarbeitungsschritte |

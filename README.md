# Guide d'utilisation — Analyse Concurrentielle du Marche Marocain de l'Electromenager

## Presentation du projet

Ce projet est compose de trois notebooks Jupyter a executer dans l'ordre. Il collecte des donnees de prix sur six sites e-commerce marocains specialises en electromenager, nettoie ces donnees, puis produit une analyse concurrentielle complete avec visualisations.

Sites scrapes : Jumia, Electroplanet, Tangerois, ElectroMall, Iris, ElectroBousfiha

Categories de produits : refrigerateurs, machines a laver, televiseurs, climatiseurs, micro-ondes, aspirateurs, lave-vaisselle

---

## Prerequis

### Environnement Python

Python 3.9 ou superieur est requis. Il est recommande de travailler dans un environnement virtuel.

```bash
python -m venv venv
source venv/bin/activate        # Linux / macOS
venv\Scripts\activate           # Windows
```

### Installation des dependances

```bash
pip install requests beautifulsoup4 lxml cloudscraper pandas numpy matplotlib seaborn openpyxl
```

### Structure des dossiers attendue

Le projet cree automatiquement les dossiers necessaires a l'execution. Il suffit de placer les trois notebooks dans le meme repertoire de travail.

```
projet/
    01_scraping.ipynb
    02_nettoyage.ipynb
    03_analyse_visualisation.ipynb
    data_raw/              (cree automatiquement)
    data_clean/            (cree automatiquement)
```

---

## Execution pas a pas

### Notebook 1 — Scraping (`01_scraping.ipynb`)

Ce notebook se connecte aux six sites e-commerce et collecte les donnees brutes.

**Duree estimee** : 20 a 45 minutes selon la vitesse de connexion et la disponibilite des sites. Des delais intentionnels sont integres entre chaque requete pour respecter les serveurs.

**Comment l'executer** : Ouvrir le notebook dans Jupyter et lancer toutes les cellules dans l'ordre (`Run All`).

**Parametres ajustables** : Chaque fonction de scraping accepte un parametre `max_pages` (par defaut `5`). Reduire cette valeur accelere l'execution ; l'augmenter collecte davantage de produits par categorie.

```python
jumia_products = scrape_jumia(max_pages=3)   # exemple avec 3 pages
```

**Sortie produite** :
- `data_raw/electro_maroc_raw_AAAAMMJJ_HHMMSS.csv` — fichier horodate
- `data_raw/electro_maroc_raw_AAAAMMJJ_HHMMSS.json` — meme donnees en JSON
- `data_raw/electro_maroc_raw_latest.csv` — fichier mis a jour a chaque execution (utilise par le notebook suivant)

**Note sur les echecs reseau** : Certains sites peuvent retourner un code HTTP 403 (protection anti-robot). Dans ce cas, le scraper passe automatiquement a la categorie suivante et affiche un message dans la sortie. Cela ne bloque pas l'execution globale.

---

### Notebook 2 — Nettoyage (`02_nettoyage.ipynb`)

Ce notebook charge le fichier brut produit par le notebook 1 et le transforme en dataset propre pret pour l'analyse.

**Prerequis** : Le notebook 1 doit avoir ete execute et le fichier `data_raw/electro_maroc_raw_latest.csv` doit exister.

**Comment l'executer** : Ouvrir le notebook et lancer toutes les cellules dans l'ordre.

**Operations realisees** :
1. Chargement du fichier brut
2. Extraction des prix numeriques depuis les chaines de texte (formats MAD, DH, Dhs, Dirham)
3. Filtrage des prix aberrants (seuil : 100 MAD minimum, 100 000 MAD maximum)
4. Calcul des remises et indicateurs de promotion
5. Normalisation des noms de produits
6. Detection automatique des marques a partir des noms
7. Segmentation par gamme de prix (Entree de gamme / Milieu de gamme / Premium)
8. Extraction et normalisation des notes clients (Jumia uniquement)

**Sortie produite** :
- `data_clean/electro_maroc_clean_AAAAMMJJ_HHMMSS.csv`
- `data_clean/electro_maroc_clean_latest.csv` — utilise par le notebook suivant
- `data_clean/electro_maroc_clean_latest.xlsx` — version Excel

---

### Notebook 3 — Analyse et Visualisations (`03_analyse_visualisation.ipynb`)

Ce notebook charge le dataset propre et produit l'ensemble des analyses et graphiques.

**Prerequis** : Le notebook 2 doit avoir ete execute et le fichier `data_clean/electro_maroc_clean_latest.csv` doit exister.

**Comment l'executer** : Ouvrir le notebook et lancer toutes les cellules dans l'ordre.

**Analyses produites** :

| Figure | Contenu |
|--------|---------|
| `fig01_dashboard.png` | Tableau de bord KPIs : nombre de produits, prix moyen, taux de promotion, segmentation |
| `fig02_boxplots_prix.png` | Distribution des prix par site pour chaque categorie |
| `fig03_heatmap_prix.png` | Prix median et classement par site et categorie |
| `fig04_promotions.png` | Taux de promotion, remise moyenne, distribution des remises |
| `fig05_moins_cher.png` | Classement des sites par competitivite prix par categorie |
| `fig06_cross_site.png` | Comparaison de la meme marque sur plusieurs sites |
| `fig07_marques.png` | Parts de marche, prix median et presence par marque |
| `fig08_radar.png` | Radar de positionnement concurrentiel des sites |

**Export final** : Un fichier Excel multi-feuilles `analyse_concurrentielle_electro_maroc.xlsx` est genere dans `data_clean/`. Il contient le dataset complet, les prix medians, l'analyse des promotions, les ecarts cross-site et les scores concurrentiels.

---

## Relancer le projet avec des donnees fraiches

Il suffit de reexecuter les trois notebooks dans l'ordre. Les fichiers horodates sont conserves, et les fichiers `_latest` sont ecrases. Cela permet de comparer les donnees dans le temps en conservant l'historique.

---

## Problemes courants

**Erreur `ModuleNotFoundError`** : Une dependance manque. Installer le module indique avec `pip install <nom_du_module>`.

**Erreur `FileNotFoundError: electro_maroc_raw_latest.csv`** : Le notebook 1 n'a pas encore ete execute ou aucun produit n'a ete collecte. Verifier la connexion internet et relancer le notebook 1.

**Le fichier CSV est vide ou ne contient que quelques lignes** : Les sites ont probablement bloque les requetes (code 403). Attendre quelques heures et relancer, ou reduire la frequence des requetes en augmentant les delais dans les fonctions `time.sleep()`.

**Les graphiques ne s'affichent pas dans Jupyter** : S'assurer que le backend matplotlib est actif. Ajouter `%matplotlib inline` en debut de cellule si necessaire.

---

## Remarques techniques

- Le scraping utilise la bibliotheque `cloudscraper` pour contourner les protections Cloudflare de base. Cela ne garantit pas le succes sur tous les sites en toutes circonstances.
- Les donnees de notation et d'avis clients ne sont disponibles que pour Jumia. Les colonnes `rating` et `reviews` seront vides pour les autres sites.
- La detection de marque repose sur une liste de marques connues comparee aux noms de produits. Les produits non identifies sont classes sous `Autre`.
- Les seuils de segmentation de gamme sont definis par categorie dans le notebook 2 et peuvent etre ajustes selon les besoins d'analyse.
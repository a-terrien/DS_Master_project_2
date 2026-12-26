# DS_Master_project_2
This repository contains everything related to the second project of OpenClassrooms' Data Scientist program.

## Faire tourner le notebook

Le notebook `P2_01_notebook.ipynb` s'exécute avec ces versions :

| Outil | Version |
|---|---|
| Python | 3.11.9 |
| pandas | 1.5.3 |
| numpy | 1.26.4 |
| matplotlib | 3.7.5 |
| seaborn | 0.12.2 |
| missingno | 0.5.2 |
| scipy | 1.17.1 |
| ipython | 8.39.0 |
| ipykernel | 7.4.0 |
| jupyterlab | 4.7.0 |

La liste complète, dépendances indirectes comprises, est dans `requirements.txt`.

Les versions comptent :

- **Python** : 3.11.5 au minimum, et pas 3.12 ou plus, car pandas 1.5.3 n'y est pas disponible.
- **pandas** : le notebook utilise des appels supprimés à partir de pandas 2.

### 1. Récupérer le projet

Avec [Git](https://git-scm.com/downloads) :

```
git clone https://github.com/a-terrien/DS_Master_project_2.git
cd DS_Master_project_2
```

Sans Git : bouton **Code > Download ZIP** sur la page GitHub du projet, puis décompressez le fichier téléchargé et ouvrez un terminal dans le dossier obtenu.

### 2. Décompresser les données

Les cinq fichiers de données sont dans un seul zip, `data/Projet+Python_Dataset_Edstats_csv.zip`. Décompressez-le directement dans le dossier `data`.

macOS ou Linux :

```bash
unzip "data/Projet+Python_Dataset_Edstats_csv.zip" -d data
```

Windows (PowerShell) :

```powershell
Expand-Archive "data\Projet+Python_Dataset_Edstats_csv.zip" -DestinationPath data
```

Vous devez obtenir ceci :

```
DS_Master_project_2/
├── P2_01_notebook.ipynb
├── requirements.txt
└── data/
    ├── Projet+Python_Dataset_Edstats_csv.zip
    ├── EdStatsCountry.csv
    ├── EdStatsCountry-Series.csv
    ├── EdStatsData.csv
    ├── EdStatsFootNote.csv
    └── EdStatsSeries.csv
```

Les fichiers CSV doivent être directement dans `data/`, pas dans un sous-dossier, et garder leur nom : c'est là que le notebook les lit. Ils occupent environ 370 Mo et sont exclus de Git, car `EdStatsData.csv` dépasse la limite de 100 Mo de GitHub.

### 3. Installer l'environnement et lancer Jupyter

Choisissez l'une des trois options, puis ouvrez `P2_01_notebook.ipynb` dans JupyterLab. Si un noyau est demandé, prenez **Python 3 (ipykernel)**. Comptez quelques minutes pour tout exécuter.

#### Option A : Windows

Installez [Python 3.11.9 (64 bits)](https://www.python.org/downloads/release/python-3119/), puis dans PowerShell :

```powershell
py -3.11 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m jupyterlab
```

#### Option B : macOS ou Linux

Installez Python 3.11.9, par exemple avec [pyenv](https://github.com/pyenv/pyenv) (`pyenv install 3.11.9`, puis `pyenv shell 3.11.9`). Ensuite :

```bash
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m jupyterlab
```

#### Option C : Docker (tous systèmes)

Avec [Docker Desktop](https://www.docker.com/products/docker-desktop/) démarré, dans un terminal macOS ou Linux, ou dans PowerShell sous Windows :

```
docker build -t projet2 .
docker run --rm -it -p 127.0.0.1:8888:8888 -v "${PWD}:/projet" projet2
```

Ouvrez ensuite l'adresse affichée dans le terminal qui commence par `http://127.0.0.1:8888/lab?token=`. Le dossier du projet est partagé avec le conteneur : vos modifications sont donc conservées. Si le noyau s'arrête pendant l'exécution, augmentez la mémoire allouée à Docker dans ses réglages.

#### Utiliser VS Code à la place de JupyterLab

1. Suivez l'option A ou B, sans la dernière commande (celle qui lance `jupyterlab`).
2. Dans VS Code, installez les extensions **Python** et **Jupyter** de Microsoft.
3. Ouvrez le dossier `DS_Master_project_2` lui-même (**File > Open Folder**), et non un dossier parent : VS Code peut ne pas détecter un environnement placé dans un sous-dossier.
4. Ouvrez `P2_01_notebook.ipynb`, puis cliquez sur le nom du noyau (ou **Select Kernel**) en haut à droite.
5. Choisissez **Python Environments**, puis `.venv` (Python 3.11.9).
6. Cliquez sur **Run All**.

Si `.venv` n'apparaît pas, ouvrez la palette de commandes (`Ctrl+Shift+P`, ou `Cmd+Shift+P` sur Mac), lancez **Developer: Reload Window**, puis recommencez à l'étape 4.

### Vérifier l'environnement

Dans une cellule du notebook :

```python
import sys, IPython, pandas, numpy, matplotlib, seaborn
print(sys.version.split()[0], IPython.__version__, pandas.__version__,
      numpy.__version__, matplotlib.__version__, seaborn.__version__)
```

Résultat attendu : `3.11.9 8.39.0 1.5.3 1.26.4 3.7.5 0.12.2`

## Erratum de la présentation

La présentation (`P2_02_support.pdf`, `.ppt` et `.pptx`) est conservée dans sa version d'origine, du 08/12/2021. Une relecture du notebook a depuis fait apparaître les erreurs ci-dessous. Le notebook et son export HTML sont corrigés : en cas de différence, ce sont eux qui font foi.

| Diapo | Ce qui est écrit ou affiché | Correction |
|---|---|---|
| 8 | `EdStatsSeries.csv` : aucune valeur manquante | 71,72 % de valeurs manquantes, dont 6 colonnes entièrement vides |
| 10 | 241 zones géographiques, dont 113 pays | 242 zones dans `EdStatsData.csv`, 217 après retrait des regroupements (régions, niveaux de revenu), puis 165 pays dans la sélection finale |
| 10 | Années de 1970 à 2050, prédites à partir de 2015 | Années de 1970 à 2100 : données jusqu'en 2017, projections à partir de 2020 |
| 21 | L'Indonésie est citée en Asie du Sud | Elle est classée dans la région Asie de l'Est et Pacifique |
| 33 | Le graphique du ratio élèves/professeur montre les pays qui dépensent le plus pour l'éducation (Cuba, Lesotho, Timor-Leste, São Tomé-et-Principe, Botswana) | Les pays aux ratios les plus bas en 2010 sont l'Arménie, l'Azerbaïdjan, les Bermudes, la Géorgie et le Portugal (secondaire), Cuba, le Luxembourg, les Maldives, les Seychelles et les Tonga (tertiaire) |
| 34 | Même erreur pour le taux de scolarisation, avec la conclusion « petits pays et assez pauvre » | Les taux les plus élevés en 2010 sont ceux de l'Australie, du Danemark, de l'Espagne, de l'Irlande et des Pays-Bas (secondaire), de la Corée, de Cuba, des États-Unis, de la Finlande et de la Grèce (tertiaire). La conclusion ne s'applique donc pas |
| 35 | Population des 15-24 ans stable au Pakistan et aux États-Unis | Entre 2000 et 2013 : +39 % au Pakistan et +15 % aux États-Unis, avec une stabilisation à partir de 2010 environ |

Précision sur la diapo 28 : les cinq pays choisis pour leur PIB par habitant sont les premiers du classement de 2010, sans les Bermudes (2e), non retenues.

Les pays recommandés en conclusion ne changent pas : ils reposent sur la population des 15-24 ans et le PIB par habitant, pas sur les graphiques des diapos 33 et 34.

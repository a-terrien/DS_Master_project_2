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
- **ipython** : les versions 9 récentes refusent la cellule « Variables communes entres les bases de données », dont les lignes commencent par `...`.

### 1. Récupérer le projet

Il faut [Git](https://git-scm.com/downloads) et [Git LFS](https://git-lfs.com), car `data/EdStatsFootNote.csv` est stocké avec LFS.

```
git lfs install
git clone https://github.com/a-terrien/DS_Master_project_2.git
cd DS_Master_project_2
```

Évitez le bouton « Download ZIP » de GitHub : il peut fournir un simple pointeur à la place du fichier LFS.

### 2. Décompresser les données

Décompressez `data/EdStatsData.csv.zip` dans le dossier `data`. Le fichier obtenu, `data/EdStatsData.csv`, pèse environ 326 Mo.

macOS ou Linux :

```bash
unzip data/EdStatsData.csv.zip -d data
```

Windows (PowerShell) :

```powershell
Expand-Archive data\EdStatsData.csv.zip -DestinationPath data
```

Ne l'ajoutez pas à un commit : GitHub refuse les fichiers de plus de 100 Mo.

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

### Vérifier l'environnement

Dans une cellule du notebook :

```python
import sys, IPython, pandas, numpy, matplotlib, seaborn
print(sys.version.split()[0], IPython.__version__, pandas.__version__,
      numpy.__version__, matplotlib.__version__, seaborn.__version__)
```

Résultat attendu : `3.11.9 8.39.0 1.5.3 1.26.4 3.7.5 0.12.2`

# Phase 0 — Setup Environnement Mac M1 + Docker + OpenFOAM 11

> **Objectif :** Stack reproductible Docker + VS Code + Python + ParaView fonctionnel sur MacBook Air M1 (Apple Silicon).  
> **Durée estimée :** ~8h · Semaine 1

---

## Sommaire

1. [Docker Desktop (Apple Silicon)](#1-docker-desktop-apple-silicon)
2. [Image OpenFOAM 11](#2-image-openfoam-11)
3. [Alias `of11` dans ~/.zshrc](#3-alias-of11-dans-zshrc)
4. [VS Code — extensions et coloration](#4-vs-code--extensions-et-coloration)
5. [Structure de répertoires BFS](#5-structure-de-répertoires-bfs)
6. [Miniconda + environnement `cfd`](#6-miniconda--environnement-cfd)
7. [ParaView pour Mac ARM](#7-paraview-pour-mac-arm)
8. [Test final — tutorial `cavity`](#8-test-final--tutorial-cavity)
9. [Initialisation du repo Git](#9-initialisation-du-repo-git)

---

## 1. Docker Desktop (Apple Silicon)

### Installation

1. Télécharger **Docker Desktop for Mac — Apple Silicon** :  
   → https://www.docker.com/products/docker-desktop/

2. Ouvrir le `.dmg` → glisser Docker dans `/Applications` → lancer Docker Desktop.

3. Activer **Rosetta 2** si ce n'est pas déjà fait (requis pour les images `linux/amd64`) :
   ```bash
   softwareupdate --install-rosetta
   ```

### Allocation des ressources

Dans Docker Desktop → **Settings → Resources** :

| Ressource | Valeur recommandée (M1 8 GB) |
|-----------|------------------------------|
| CPU       | 4–5 cœurs                   |
| Memory    | **4 GB**                     |
| Swap      | 1 GB                         |
| Disk      | 60 GB minimum                |

> **Note (MacBook Air M1 8 GB) :** Les simulations LES tournant sur le cluster de l'école, Docker ne sert ici que pour les cas RANS 2D (~50k cellules) et le pré-traitement. 4 GB est amplement suffisant et laisse 4 GB libres pour macOS + VS Code + ParaView natif. Allouer plus provoquerait du swap et ralentirait la machine.

### Vérification

```bash
docker --version
# Docker version 25.x.x ou supérieur
docker run --rm hello-world
```

---

## 2. Image OpenFOAM 11

L'image officielle OpenFOAM Foundation inclut OpenFOAM 11 + ParaView 5.10.

```bash
docker pull openfoam/openfoam11-paraview510
```

> Sur M1, cette image est `linux/amd64` — Docker la fait tourner via la couche d'émulation x86 de Rosetta 2.  
> Les performances RANS (~2D) restent tout à fait acceptables. La LES nécessitera plus de patience.

**Vérification de l'image :**

```bash
docker images | grep openfoam
```

Sortie attendue (exemple) :
```
openfoam/openfoam11-paraview510   latest   fd10956e0b1e   ...   ~4GB
```

---

## 3. Alias `of11` dans ~/.zshrc

L'alias `of11` lance un conteneur Docker interactif avec votre répertoire `~/OpenFOAM` monté en volume.

### Ajout dans ~/.zshrc

Ouvrir `~/.zshrc` (créer le fichier s'il n'existe pas) et ajouter à la fin :

```bash
# ─── OpenFOAM 11 via Docker ────────────────────────────────────────────────
alias of11='docker run -it --rm \
  --platform linux/amd64 \
  -v $HOME/OpenFOAM:/root/OpenFOAM \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  -e DISPLAY=host.docker.internal:0 \
  -w /root/OpenFOAM \
  openfoam/openfoam11-paraview510 \
  bash'

# Variante avec nom de répertoire de travail explicite
of11_case() {
  docker run -it --rm \
    --platform linux/amd64 \
    -v "$1":/case \
    -w /case \
    openfoam/openfoam11-paraview510 \
    bash
}
# Usage : of11_case ~/OpenFOAM/BFS/RANS/Re5100
```

### Prise en compte immédiate

```bash
source ~/.zshrc
# Test
of11
# → Vous devez voir le prompt du conteneur : root@<container_id>:~/OpenFOAM#
```

> **Note ParaView GUI :** Pour lancer l'interface graphique de ParaView depuis le conteneur sur Mac, installer **XQuartz** (https://www.xquartz.org), puis dans la barre de menus de XQuartz → **Settings → Security** → cocher **"Allow connections from network clients"**. Redémarrer XQuartz après.

---

## 4. VS Code — Extensions et coloration

### Extensions à installer

Ouvrir VS Code → `Cmd+Shift+X` → rechercher et installer :

| Extension | ID | Utilité |
|-----------|-----|---------|
| OpenFOAM | `zhiquanchen.openfoam` | Coloration dictionnaires OF |
| Docker | `ms-azuretools.vscode-docker` | Gestion conteneurs |
| Dev Containers | `ms-vscode-remote.remote-containers` | Développement dans le conteneur |
| Python | `ms-python.python` | Scripts post-traitement |
| GitLens | `eamodio.gitlens` | Historique Git enrichi |

### Associations de fichiers OpenFOAM

Ajouter dans `settings.json` (via `Cmd+Shift+P` → "Open User Settings (JSON)") :

```json
{
  "files.associations": {
    "**/0/*":              "plaintext",
    "**/0.orig/*":         "plaintext",
    "**/constant/polyMesh/*": "plaintext",
    "**/system/blockMeshDict": "plaintext",
    "**/system/controlDict": "plaintext",
    "**/system/fvSchemes":  "plaintext",
    "**/system/fvSolution": "plaintext",
    "**/system/sampleDict": "plaintext",
    "**/system/topoSetDict": "plaintext"
  }
}
```

---

## 5. Structure de répertoires BFS

Créer la structure de travail depuis votre terminal :

```bash
mkdir -p ~/OpenFOAM/BFS/{RANS/{Re2000,Re5100,Re10000,Re20000,Re37000,Re60000},LES,parametric,postProcessing/{figures,data,reports}}
mkdir -p ~/OpenFOAM/BFS/RANS/template
mkdir -p ~/OpenFOAM/BFS/data
mkdir -p ~/OpenFOAM/BFS/scripts
```

Structure finale attendue :

```
~/OpenFOAM/BFS/
├── RANS/
│   ├── template/          ← cas OpenFOAM de référence (copié pour le sweep)
│   ├── Re2000/
│   ├── Re5100/            ← cas de validation DNS
│   ├── Re10000/
│   ├── Re20000/
│   ├── Re37000/
│   └── Re60000/
├── LES/                   ← simulation haute-fidélité Phase 5
├── parametric/            ← résultats consolidés du sweep
├── postProcessing/
│   ├── figures/           ← plots matplotlib/pyvista
│   ├── data/              ← CSV, VTK extraits
│   └── reports/           ← LaTeX, Markdown
├── data/
│   ├── exp_armaly.csv     ← données expérimentales (Phase 1)
│   └── dns_le1997.csv     ← données DNS de référence (Phase 1)
└── scripts/
    ├── sweep_re.sh        ← script de balayage paramétrique (Phase 4)
    └── extract_results.py ← extraction post-batch (Phase 4)
```

> Le script `setup_env.sh` livré avec ce document crée automatiquement cette structure.

---

## 6. Miniconda + environnement `cfd`

### Installation de Miniconda (ARM natif)

```bash
# Télécharger l'installateur ARM64 pour macOS
curl -O https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-arm64.sh
bash Miniconda3-latest-MacOSX-arm64.sh
# → Accepter la licence, confirmer le chemin d'installation, dire "yes" à l'init shell
source ~/.zshrc
```

### Création de l'environnement `cfd`

```bash
conda create -n cfd python=3.11 -y
conda activate cfd

# Packages scientifiques
pip install numpy scipy pandas matplotlib
pip install pyvista vtk
pip install jupyter jupyterlab
pip install scikit-learn
pip install PyYAML

# Vérification
python -c "import numpy, scipy, pandas, matplotlib, pyvista, sklearn; print('OK')"
```


---

## 7. ParaView pour Mac ARM

Télécharger la version native **Apple Silicon (arm64)** de ParaView :  
→ https://www.paraview.org/download/

Choisir : `ParaView-5.13.x-MPI-OSX12.0-Python3.10-arm64.dmg` (ou version la plus récente compatible arm64).

```bash
# Après installation, vérifier le lancement
open /Applications/ParaView-5.13.x.app
```

> **Alternative dans Docker :** ParaView 5.10 est inclus dans l'image OpenFOAM. Pour le post-traitement visuel, préférer la version native Mac qui sera plus rapide. Pour le batch et les scripts `paraFoam`, l'image Docker suffit.

---

## 8. Test final — Tutorial `cavity`

Ce test valide l'ensemble de la chaîne : Docker → OpenFOAM → calcul → visualisation.

### Depuis votre terminal Mac

```bash
of11    # démarre le conteneur Docker
```

### Dans le conteneur Docker

```bash
# Copier le tutorial cavity dans le volume monté
cp -r $FOAM_TUTORIALS/incompressible/icoFoam/cavity/cavity ~/OpenFOAM/cavity_test
cd ~/OpenFOAM/cavity_test

# Générer le maillage
blockMesh

# Lancer la simulation
icoFoam

# Vérifier les résultats (sans GUI)
ls postProcessing/    # doit contenir des dossiers de temps
```

### Vérification checkMesh

```bash
checkMesh
# → "Mesh OK." attendu en fin de sortie
```

### Visualisation dans ParaView (natif Mac)

1. Dans le conteneur, créer un fichier `.foam` :
   ```bash
   touch cavity_test.foam
   ```
2. Fermer le conteneur (`exit`)
3. Ouvrir ParaView natif → `File → Open` → naviguer vers `~/OpenFOAM/cavity_test/cavity_test.foam`
4. Vérifier que les champs `U` et `p` sont bien chargés et visualisables.

### Critères de validation Phase 0

- [ ] `blockMesh` se termine sans erreur
- [ ] `icoFoam` converge (résidus décroissants dans le log)
- [ ] `checkMesh` : "Mesh OK."
- [ ] ParaView charge les champs `U` et `p` correctement

---

## 9. Initialisation du repo Git

```bash
cd ~/OpenFOAM/BFS

# Initialiser le repo
git init
git branch -M main

# Créer le .gitignore (voir fichier .gitignore livré)
cp /chemin/vers/.gitignore .

# Premier commit
git add SETUP.md .gitignore
git commit -m "feat(phase0): init repo + stack setup documentée"
```

### Optionnel — connexion GitHub

```bash
# Créer un repo vide sur github.com/TON_USERNAME/BFS-multifidelite
git remote add origin git@github.com:TON_USERNAME/BFS-multifidelite.git
git push -u origin main
```

---

## Récapitulatif des livrables Phase 0

| Livrable | Statut |
|---------|--------|
| Docker Desktop M1 fonctionnel, 8GB RAM alloués | ☐ |
| `docker pull openfoam/openfoam11-paraview510` OK | ☐ |
| Alias `of11` dans `~/.zshrc` fonctionnel | ☐ |
| Extensions VS Code installées, coloration OF active | ☐ |
| Structure `~/OpenFOAM/BFS/` créée | ☐ |
| Env conda `cfd` (Python 3.11) avec tous les packages | ☐ |
| ParaView ARM natif installé | ☐ |
| Tutorial `cavity` : `blockMesh` + `icoFoam` + ParaView ✓ | ☐ |
| Repo Git initialisé, premier commit | ☐ |
| Ce `SETUP.md` versionné dans le repo | ☐ |

---

*Document généré pour le projet CFD Multi-fidélité BFS — Roadmap Phase 0 · MacBook Air M1 · OpenFOAM 11 via Docker*

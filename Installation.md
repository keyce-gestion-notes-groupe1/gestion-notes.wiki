# Installation

## Prérequis
- Python 3.10 ou plus récent
- Git

## Récupérer le projet
```bash
git clone https://github.com/keyce-gestion-notes-groupe1/gestion-notes.git
cd gestion-notes
python -m venv .venv
```

## Activer l'environnement virtuel
| Système | Commande |
|---|---|
| Windows (PowerShell) | `.venv\Scripts\Activate.ps1` |
| Windows (Invite de commandes) | `.venv\Scripts\activate.bat` |
| Windows (Git Bash, MSYS2) | `source .venv/Scripts/activate` |
| Linux / macOS | `source .venv/bin/activate` |

## Installer et vérifier
```bash
pip install -e ".[dev]"
git config core.hooksPath .githooks
pytest
python -m gestion_notes donnees/exemple.csv
```

## Installer seulement la version publiée
Télécharger le fichier `.tar.gz` joint à la dernière release, puis :
```bash
pip install gestion_notes-*.tar.gz
```

## Problèmes fréquents
- `python` introuvable sous Linux/macOS : utiliser `python3`.
- Activation bloquée sous PowerShell : `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.
- `pytest` refusé sous MSYS2 (« Permission denied ») : lancer `python -m pytest`.

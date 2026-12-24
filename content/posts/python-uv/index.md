---
title: "Python: Utiliser UV pour la gestion des environnements sous windows"
date: 2026-12-20T12:08:23+01:00
draft: false
comment: false
---

Il y a quelques mois, on m'a vaguement parlé de uv pour la gestion des projets python, j'avais déja entendu parlé d'uv mais sans m'y intéresser cependant avec mes besoins sur pyinfra j'ai décidé d'essayer uv et... c'est une super surprise! Pour windows en tout cas.  

> Il n'y aura pour le moment aucune configuration pour linux, n'ayant pas encore expérimenté uv sur ce système

## La problématique de l'installation de pyhton sur windows

Pour commencer, un bref résumé de l'état actuel de l'installation de python sur windows:
- On a l'installation "à l'ancienne", avec un fichier .exe ou msi qui installe une version précise de python, pour chaque version supérieure il faut réinstaller python en téléchargeant python sur le site officiel puis en executant l'installation.
- L'autre moyen est de passer par le python manager "moderne", il s'agit d'un msix qui installe le launcher et python avec le même problème que l'ancienne version: pas de mise à jour automatique

Au dela de ca, le principe de dépendance:
- Sur windows python installe pip et tout peux être faire sans venv ce qui crée facilement des conflits si on ne connais pas
- Sur linux c'est pareil: certains paquets sont chargés via pip, d'autres via le système de paquet du système: il faut mieux utiliser les venv

Les venv c'est bien maiiiiiiiiiiis rien ne nous indique de les utiliser, pourtant c'est tellement pratique pour la gestion des dépendances, tout est en local dans le projet: executable python, dépendances... Le projet et ses dépendances devient donc facilement reproductible. Il faut également noter que l'entrée dans le venv doit être faite à chaque ouverture de terminal... bref sans IDE c'est galère. Et c'est ici qu'uv entre en jeux.

## Un outil pour dominer l'écosystème

UV permet de multiple choses:
- Gérer l'installation de python (et automatiser ses mises à jours)
- Crée un projet python avec initialisation de dépot git et préparation des fichiers de base
- Gérer les dépendances python installées
- Gérer les venv

## Installer uv

Je n'aime pas la manière indiquée sur le site officiel avec le `` | bash `` ou `` | iex ``

Sous linux, sur archlinux il existe un package python-uv, UTILISEZ LE. Pour les autres distributions il faut passer par pip ou utiliser la manière officielle.

Sous Windows, on peux passer par winget avec la commande:

> Avant d'effectuer l'installation, désinstaller les versions de python natives déja installées

```cmd
winget install -e -i --id astral-sh.uv
```

## Windows: Installer python Configurer uv

Maintenant que uv est installé, nous pouvons installer python pour l'utiliser via uv:
```cmd
uv python install 3.15 --default --preview
```

Note: Pour mettre à jour la version de python installée dans le futur:
```cmd
uv python upgrade
```

Maintenant il faut lancer un terminal et lancer la commande ``python --version``
Si elle n'est pas reconnue, ou si la version n'est pas la bonne, il faut ajouter au PATH l'emplacement d'installation de python par uv avec la commande:
```cmd
uv python update-shell
```

> Attention si MSYS2 est présent dans le PATH, il faut que MSYS2 soit dans l'environnement utilisateur ET que la variable d'uv (~/.local/bin) soit au dessus de celle de MSYS2.

## Gérer un projet avec uv

Pour crée un projet, on utilise la commande:
```cmd
uv init mon-projet --no-package
```

Note sur l'argument ``--no-package``: Cette option sert à éviter la création d'un dossier ``src`` dans le projet. Ce dossier ne sert que si vous souhaitez créer un package.

Voici la liste des options disponible :
| Option | Effet |
|---|---|
| `--bare` | Ne crée qu'un `pyproject.toml` minimal |
| `--app` / `--lib` | Force le type projet (application ou bibliothèque) |
| `--no-package` | Ne crée pas de package dans le projet |
| `--python 3.12` | Épingle une version de Python précise |
| `--build-backend hatch\|flit\|pdm\|...` | Choisir le backend de build |
| `--no-readme` | Ne pas créer `README.md` |
| `--no-pin-python` | Ne pas créer `.python-version` |
| `--vcs git\|none` | Initialiser (ou non) le dépôt Git |

## Gérer les dépendances du projet

> Les commandes sont à lancer dans un terminal ouvert dans le dossier du projet, le fichier uv.lock sera automatiquement mis à jour

## Ajouter une dépendance au projet

```cmd
uv add <Nom de la dépendance>
```

## Retirer une dépendance au projet

```cmd
uv remove <nom de la dépendance>
```

## Synchroniser les dépendances du projet

Pour synchroniser les dépendances du projet (retirer les dépendances inutiles, ajouter celles qui sont utilisées...):

```cmd
uv sync
```

## Installer les dépendances

Pour installer les dépendances, il faut utiliser la commande:
```cmd
uv lock
```

## Lancer un script python avec uv

```cmd
uv run script-python.py 
```

## Pour aller plus loin

La doc de uv est très fournie et accesible [via ce lien](https://pydevtools.com/handbook/reference/uv/)
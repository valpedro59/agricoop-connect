# Spécifications Techniques - AgriCoop-Connect

## 1. Technologies Utilisees

- **Frontend** : HTML5, CSS3, Javscript Vanilla (Sans framework).
- **Backend** : Python 3 (Flask ou FastAPI).

## 2. Architecture Globale

Le projet utilise une architecture decouplee **Client-Serveur**.

- Le **Frontend** communique avec le **Backend** exclusivement via des requetes HTTP asynchrones (`Fetch API`).
- Le **Backend** traite les donnees recu , interagit avec la logique metier (`utils.py`), et retourne des reponses au format `JSON`.

## 3. Structure des Scripts Backend

- `app.py` : Point d'entree du serveur , configuration des routes de l'API et gestion des requetes HTTP.
- `utils.py` : Regroupe les fonctions utilitaires reutilisable (calculs, validation des donnees, connexions externes).

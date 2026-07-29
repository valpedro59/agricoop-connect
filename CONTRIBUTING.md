# Contribuer au projet AgriCoop Connect

Ce document décrit comment on travaille ensemble sur ce repo. Merci de le lire avant ta première PR.

## 1. Branches

- `main` — toujours stable, déployable. Personne ne push directement dessus.
- `develop` — branche d'intégration, c'est là que les fonctionnalités se retrouvent avant de partir vers `main`.
- `feature/nom-court` — une branche par fonctionnalité ou tâche, créée à partir de `develop`.
- `fix/nom-court` — une branche par correction de bug.

Exemples : `feature/enregistrement-livraisons`, `feature/dashboard`, `fix/calcul-solde-membre`.

À la fin d'une tâche, ouvre une Pull Request vers `develop` (pas vers `main`).

## 2. Commits

Format recommandé :

```
type: description courte au présent
```

Types utilisés :

- `feat:` nouvelle fonctionnalité
- `fix:` correction de bug
- `refactor:` changement de code sans changement de comportement
- `style:` mise en forme, CSS uniquement
- `docs:` documentation
- `chore:` config, dépendances, tâches techniques

Exemples :

```
feat: ajout formulaire d'enregistrement de livraison
fix: blocage paiement supérieur au solde dû
docs: mise à jour README installation backend
```

## 3. Ouvrir une issue

Utilise le bon template selon le cas :

- **Bug** — quelque chose ne fonctionne pas comme prévu
- **Fonctionnalité** — un des 6 modules du cahier des charges, ou une évolution
- **Tâche** — travail technique sans lien direct avec une fonctionnalité métier (CI, config, doc)

Une issue = une tâche assignable à une seule personne. Si une fonctionnalité est trop grosse, découpe-la en plusieurs issues.

## 4. Ouvrir une Pull Request

- Une PR doit être liée à une issue (`Closes #12` dans la description).
- Garde les PR petites et ciblées — plus facile à review, moins de risque de conflit.
- Remplis la checklist du template de PR avant de demander une review.
- Au moins **une review approuvée** est nécessaire avant de merger.
- Le lead fullstack est automatiquement demandé en review sur les zones sensibles (règles métier, backend).

## 5. Règles métier critiques — toujours tester avant de merger

Ces règles viennent directement du cahier des charges et ne doivent jamais régresser :

- ❌ Pas de livraison à quantité nulle/négative ou produit invalide
- ❌ Pas de paiement supérieur au solde dû à un membre
- ❌ Pas de vente supérieure au stock disponible
- ❌ Aucun nom de membre dans le rapport destiné aux partenaires

Si ta PR touche à l'une de ces règles, précise-le explicitement dans la description et dans les notes pour le reviewer.

## 6. Style de code

### Frontend (HTML/CSS/JS vanilla)

- Indentation cohérente (2 espaces).
- Noms de classes CSS explicites, éviter les styles inline.
- JS : pas de dépendance externe sans discussion préalable en équipe — le projet reste volontairement vanilla.

### Backend (Python)

- Respecter PEP 8.
- Fonctions courtes, une responsabilité claire.
- Toute règle métier critique (section 5) doit être couverte par un test.

## 7. Avant de pousser du code

- [ ] Le code tourne en local sans erreur
- [ ] Pas de fichier `.env` ou de secret dans le commit
- [ ] Les messages de commit suivent la convention ci-dessus
- [ ] La branche est à jour avec `develop` (rebase ou merge si besoin)

## 8. Questions

Pour toute question qui n'est ni un bug ni une fonctionnalité, utilise les Discussions du repo plutôt que d'ouvrir une issue.

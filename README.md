# AgriCoop Connect

Digitalisation de la gestion de la **COMAKI** (Coopérative Maraîchère et Manioc de Kintélé) : livraisons, paiements, ventes et stock, à la place des cahiers papier.

> 📄 Le besoin complet est décrit dans le cahier des charges du projet (fourni par le bureau exécutif de la COMAKI, juillet 2026).

## Le projet en bref

La COMAKI regroupe 42 producteurs autour de Kintélé (manioc, maïs, arachide). Aujourd'hui, tout est géré sur cahiers papier, ce qui génère des erreurs, des litiges avec les membres, et l'impossibilité de présenter des données fiables aux partenaires (banques, ONG).

AgriCoop Connect couvre 6 fonctions principales :

1. **Tableau de bord** — vue d'ensemble (stock, dettes envers les membres, activité récente)
2. **Suivi des membres** — liste, recherche, historique de livraisons et paiements
3. **Enregistrement des livraisons** — qui a livré, quoi, combien, quand
4. **Gestion des paiements** — versements aux membres, avec blocage si le montant dépasse ce qui est dû
5. **Ventes et stock** — suivi du stock disponible, blocage si une vente dépasse le stock
6. **Statistiques et rapport partenaires** — chiffres globaux et anonymisés (aucun nom de membre)

## Stack technique

| Partie   | Technologie                                         |
| -------- | --------------------------------------------------- |
| Frontend | HTML / CSS / JavaScript (vanilla, pas de framework) |
| Backend  | Python                                              |

## Structure du repo

```

├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   ├── config.yml
│   │   ├── feature_request.md
│   │   └── task.md
│   └── PULL_REQUEST_TEMPLATE.md
├── backend/
│   ├── app.py
│   └── utils.py
├── docs/
│   ├── fonctionnelle/
│   │   └── cahier_des_charges.md
│   └── technique/
│       ├── api_endpoints.md
│       └── architecture.md
├── frontend/
│   ├── pages/
│   │   ├── deliveries.html
│   │   ├── members.html
│   │   ├── payments.html
│   │   ├── sales.html
│   │   └── stats.html
│   ├── src/
│   │   ├── assets/
│   │   ├── css/
│   │   │   └── style.css
│   │   └── js/
│   │       └── main.js
│   └── index.html
├── CONTRIBUTING.md
└── README.md
```

## Installation et lancement en local

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate   # Windows : venv\Scripts\activate
pip install -r requirements.txt
python app.py               # ou la commande de lancement définie par l'équipe backend
```

Copie `.env.example` en `.env` et renseigne les valeurs nécessaires (base de données, etc.) avant de lancer le serveur.

### Frontend

Le frontend est en HTML/CSS/JS pur : pas de build nécessaire. Ouvre les fichiers dans `frontend/` avec un serveur local (ex. l'extension Live Server, ou `python -m http.server` depuis le dossier `frontend/`) pour éviter les soucis liés à l'ouverture directe des fichiers.

## Règles métier importantes à ne jamais casser

- Une livraison ne peut pas avoir une quantité nulle ou négative, ni un produit hors manioc/maïs/arachide.
- Un paiement ne peut jamais dépasser le montant restant dû à un membre.
- Une vente ne peut jamais dépasser le stock réellement disponible.
- Le rapport destiné aux partenaires ne doit **jamais** contenir de nom de membre — uniquement des totaux.

## Contribuer

Avant d'ouvrir une PR, lis [CONTRIBUTING.md](./CONTRIBUTING.md) pour les conventions de branches, de commits et le processus de review.

## Équipe

**_Val PEDRO_** - Lead du Groupe & Repo Admin

**_Luc M'Voula_** - PO/BA

**_Rodrigue Mopati_** - Lead Data Scientist

**_Jaures Mvoueta_** - Lead Marketing & Communication

**_Gilles Bitemo_** - Lead Fullstack

**_Joseph ONKA_** - Développeurs Fullstack

**_Alain INIENGO_** - Développeurs Fullstack

**_Exaucé IBARA_** - Développeurs Fullstack

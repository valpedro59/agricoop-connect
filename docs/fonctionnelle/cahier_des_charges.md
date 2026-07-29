# Spécifications Fonctionnelles - AgriCoop-Connect

## 1. Présentation du Projet

- **Objectif**: Remplacer ses cahiers papier par un outil numérique pour gérer ses livraisons, paiements,
  ventes et stocks.

- **Public Cible**: Les 4 Membres du bureau de la COMAKI.

## 2. Parcours Utilisateurs du Projet & Pages

L'application se compose de ecrans principaux:

1. **Dashboard (`index.html`)** : Présentation generale et accès au fonctionnalite.

2. **Membres (`members.html`)** : Suivi et gestion des membres.

3. **livraisons (`deliveries.html`)** : Gestion des livraison.

4. **paiements (`payments.html`)** : Gestion des paiements.

5. **ventes (`sales.html`)** : Gestion des ventes et du stock.

6. **statistiques (`stats.html`)** : Rapport.

## 3. Fonctionnalites Cles (User Stories)

## 4. Regles de Gestion

- Une livraison ne peut pas avoir une quantité nulle ou négative, ni un produit hors manioc/maïs/arachide.

- Un paiement ne peut jamais dépasser le montant restant dû à un membre.
- Une vente ne peut jamais dépasser le stock réellement disponible.
- Le rapport destiné aux partenaires ne doit **jamais** contenir de nom de membre — uniquement des totaux.

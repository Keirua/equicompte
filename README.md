# Équicompte

[![Licence MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)

Application web de partage de dépenses en groupe. Saisissez les dépenses, obtenez la liste minimale de virements pour tout rembourser.

![Screenshot](docs/screenshot.png)

## Fonctionnalités

- Ajout de dépenses avec payeur, motif et montant
- Calcul automatique des soldes par participant
- Liste minimale de remboursements (algorithme glouton)
- Persistance locale via `localStorage` (aucun serveur requis)
- Interface responsive, zéro dépendance

## Utilisation

Ouvrir `index.html` dans un navigateur. Aucune installation, aucun serveur requis.

## Algorithme de remboursement

Tous les montants sont convertis en centimes entiers pour éviter les erreurs de virgule flottante. La part de chaque participant est calculée en distribuant les centimes restants un par un. L'algorithme glouton apparie ensuite les créanciers et les débiteurs en ordre décroissant de solde jusqu'à annuler toutes les dettes, minimisant le nombre de virements.

## Licence

MIT — voir le fichier [LICENSE](LICENSE).

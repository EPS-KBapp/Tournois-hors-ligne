# Multi Tournoi V2 — QR 100 % hors ligne

## Principe
La V2 fonctionne sans serveur, sans Wi-Fi local et sans base de données.

### Avant le cours
Chaque appareil qui sera utilisé doit avoir ouvert l’adresse de la V2 au moins une fois avec Internet. La PWA et le générateur QR sont alors enregistrés hors ligne.

### Dans le gymnase
1. Le professeur crée les poules sur la tablette.
2. Il affiche le QR d’une poule.
3. Le téléphone élève scanne ce QR et ouvre uniquement sa feuille de poule.
4. Les élèves saisissent les résultats.
5. Le téléphone affiche un QR résultat.
6. Le professeur scanne ce QR avec l’appareil photo de la tablette.
7. La PWA s’ouvre depuis son cache et importe automatiquement les scores dans la bonne poule.

Aucun échange réseau n’a lieu pendant ces étapes.

## Sécurité des poules
Chaque poule et chaque match possèdent un identifiant unique. Un résultat provenant d’une autre poule n’écrase donc pas les matchs de la poule courante.

## Installation GitHub Pages
Déposer tout le dossier `v2` à la racine du dépôt, puis ouvrir :

`https://eps-kbapp.github.io/Tournoi/v2/`

Ouvrir ensuite cette adresse sur la tablette et les téléphones avant le cours afin d’activer le cache hors ligne.

## Point indispensable
Un téléphone qui n’a jamais ouvert la V2 auparavant ne peut pas télécharger l’application sans Internet. Une fois chargée au moins une fois, elle reste utilisable hors ligne.

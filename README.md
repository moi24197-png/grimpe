# Carnet de grimpe

Carnet d'escalade pour téléphone : séances en salle et en falaise, voies et résultats (pas topé, topé, enchaîné, flash, à vue), progression, fréquence cardiaque et vue satellite à partir du GPX de la montre, topos redressés et pages de topo numérisé (images ou PDF).

Les données restent sur le téléphone (stockage du navigateur). Ce dépôt ne contient que le code de l'appli, jamais les données.

## Installation sur Android

1. Ouvrir l'adresse GitHub Pages du dépôt dans Chrome.
2. Menu ⋮, puis « Installer l'application » ou « Ajouter à l'écran d'accueil ».
3. Pour reprendre des données existantes : onglet Ma salle, « Restaurer ou importer une sauvegarde ».

L'appli fonctionne ensuite hors ligne, en falaise comme en salle.

## Sauvegarde

Onglet Ma salle, « Télécharger une sauvegarde » : un fichier `.json` avec séances, réglages, topos et photos. Un rappel apparaît après 30 jours sans sauvegarde. La restauration fusionne : rien n'est effacé.

## Développement

Aucune dépendance, aucune étape de compilation.

```
python3 -m http.server 8000   # puis http://localhost:8000
```

À chaque modification des fichiers servis, augmenter `VERSION` dans `sw.js`.

| Fichier | Rôle |
|---|---|
| `index.html` | Toute l'appli : interface, calculs, stockage, sauvegarde |
| `sw.js` | Mise en cache pour l'usage hors ligne |
| `manifest.webmanifest` | Installation sur l'écran d'accueil |
| `fonts/` | Polices Barlow et Barlow Condensed (licence SIL OFL) |
| `icons/` | Icônes de l'appli |
| `lib/` | pdf.js 4.10 (Mozilla, licence Apache 2.0) pour les topos en PDF ; `lib/tess/` Tesseract.js 5 avec le modèle français (licence Apache 2.0) pour lire le texte des photos de topo ; `lib/fr-mots.txt` 30 000 mots français les plus fréquents, tirés de FrequencyWords d'Hermit Dave (licence CC BY-SA 4.0), pour redécouper les noms de voies dont les espaces ont été perdus. Chargés seulement à l'usage |

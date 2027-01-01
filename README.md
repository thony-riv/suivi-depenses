# Suivi de dépenses

Application web mobile (un seul fichier HTML) pour suivre ses dépenses en déplacement ou par projet.

## Fonctionnalités

- Projets avec devise par défaut et catégories modifiables par projet
- Saisie : date, catégorie, montant en monnaie locale, devise
- Conversion automatique en euros à la date de la dépense (API gratuite Frankfurter, taux modifiable manuellement)
- Scan de ticket par photo (caméra Android) : extraction automatique de la date, du montant et de la devise par OCR (Tesseract.js), dépense créée en attente de validation
- Synthèse : totaux en euros, répartition par catégorie et par devise, export CSV
- Sauvegarde / restauration JSON pour transférer les données entre appareils (Google Drive, etc.)
- Données stockées localement dans le navigateur (localStorage), aucune donnée personnelle dans ce dépôt

## Utilisation

- Sur ordinateur : ouvrir index.html dans un navigateur.
- Sur Android : ouvrir l'URL GitHub Pages dans Chrome, puis menu → « Ajouter à l'écran d'accueil ».
- Internet est requis pour les taux de change et le scan OCR ; le reste fonctionne hors ligne.

## Mise en ligne (GitHub Pages)

Settings → Pages → Source : « Deploy from a branch » → Branch : main, dossier / (root) → Save.
L'application est ensuite disponible sur https://thony-riv.github.io/suivi-depenses/.

## Structure

- index.html : l'application complète (HTML + CSS + JavaScript, aucune installation)

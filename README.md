# Verif-Stock-Nissan

## Téléchargement des convertisseurs

Les convertisseurs Nissan et MG permettent d’envoyer les fichiers vers l’emplacement par défaut du navigateur ou de choisir un dossier. Le dernier dossier sélectionné peut être réutilisé depuis le navigateur et le site utilisés lors de ce choix ; une autorisation d’écriture peut être redemandée par le navigateur.

## Mode local sans connexion

Le portail ne demande plus de connexion. Les notes, l’annuaire client, le catalogue DCSnet et les favoris du menu d’accueil sont enregistrés dans le stockage local du navigateur utilisé ; ils ne sont ni partagés avec les collègues ni synchronisés entre appareils. Les favoris ouvrent leur adresse dans un nouvel onglet. Les anciennes notes locales sont reprises automatiquement. Les données déjà présentes dans Supabase ne sont pas supprimées, mais elles ne sont plus affichées dans ce mode.

## Recherche manuelle d'une désignation

Pour une référence sans désignation, les boutons Google et Bing ouvrent une recherche contenant la référence et le modèle du véhicule. Choisir le résultat pertinent, copier sa désignation dans le champ de la référence, puis cliquer sur « Enregistrer ». Cette recherche manuelle n’utilise ni API, ni clé, ni service payant.

Dans le bloc-notes, utiliser « Importer catalogue DCSnet » et sélectionner le fichier Excel/CSV. Seules les références et désignations sont conservées localement ; prix et casiers sont ignorés. Lorsqu’une référence sans désignation est ajoutée au bloc-notes, le catalogue local est consulté automatiquement. En cas d’absence, la recherche manuelle et la saisie restent disponibles.

Le CSV DCSnet de l’annuaire client est également conservé localement pour la recherche par nom/code. Le bouton « Traduire en français » apparaît pour les désignations contenant des termes anglais reconnus et est masqué pour celles contenant des termes français reconnus. Il affiche la proposition directement dans le bloc-notes. Seule la désignation est transmise au service Google Translate ; il faut vérifier la traduction avant de l’utiliser. Le service gratuit peut être limité ou indisponible.

Chaque note locale a un statut. Une fenêtre demande le statut à chaque enregistrement ou mise à jour. L’onglet « Notes enregistrées » permet de filtrer par Commandé, Attente Mail, Devis ou Attente téléphone.

Lorsqu’une note est enregistrée avec le statut « Commandé », choisir la marque et un délai de J+1 à J+30. Le délai compte les jours ouvrés (hors samedi et dimanche) et le rappel apparaît à 9 h 30 dans le portail, y compris au prochain chargement du site s’il était fermé à l’échéance. Le rappel local reste affiché jusqu’à ce qu’il soit marqué comme traité ou que la note soit mise à jour.

Dans le formulaire du bloc-notes, une capture de catalogue peut être copiée avec `Windows + Maj + S`, puis collée avec `Ctrl + V`. Si l’OCR détecte la plaque, le modèle et le VIN, une fenêtre permet de vérifier et d’intégrer ces valeurs à la note en cours. L’intégration ne sauvegarde pas la note : il faut ensuite utiliser le bouton habituel « Sauvegarder ». La capture est traitée dans le navigateur.
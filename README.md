# Verif-Stock-Nissan

## Téléchargement des convertisseurs

Les convertisseurs Nissan et MG permettent d’envoyer les fichiers vers l’emplacement par défaut du navigateur ou de choisir un dossier. Le dernier dossier sélectionné peut être réutilisé depuis le navigateur et le site utilisés lors de ce choix ; une autorisation d’écriture peut être redemandée par le navigateur.

## Connexion et données partagées

Le portail requiert une connexion avec un compte `@sofibrie.fr` et doit être hébergé en HTTPS. Les notes, l’annuaire client et le catalogue DCSnet sont partagés entre les utilisateurs connectés via Supabase. Les favoris du menu d’accueil restent personnels à chaque navigateur ; leur favicon est d’abord chargé directement en HTTPS, puis via Icon Horse si le site ne le fournit pas. En secours, seul le nom de domaine du favori est transmis à Icon Horse. Pour les sites sans icône publique, utiliser le bouton crayon sur le favori pour choisir une image PNG, JPG, WebP ou GIF (2 Mo maximum). Cette image est conservée localement dans le navigateur et n’est envoyée à aucun service. Les favoris ouvrent leur adresse dans un nouvel onglet. Les notes enregistrées localement avant la réactivation du partage restent sur l’appareil ; après connexion, utiliser « Importer anciennes fiches » pour les ajouter à l’espace partagé. Le bouton de partage de l’annuaire local demande confirmation car il remplace la liste commune. Le catalogue local peut également être partagé depuis le bloc-notes. Ces imports ne suppriment pas les copies locales.

## Recherche manuelle d'une désignation

Pour une référence sans désignation, les boutons Google et Bing ouvrent une recherche contenant la référence et le modèle du véhicule. Choisir le résultat pertinent, copier sa désignation dans le champ de la référence, puis cliquer sur « Enregistrer ». Cette recherche manuelle n’utilise ni API, ni clé, ni service payant.

Avant le premier import du catalogue partagé, exécuter `supabase/atelier-part-catalog.sql` dans le SQL Editor du projet Supabase. Dans le bloc-notes, utiliser « Importer catalogue DCSnet » et sélectionner le fichier Excel/CSV. Seules les références et désignations sont envoyées ; prix et casiers sont ignorés. Lorsqu’une référence sans désignation est ajoutée au bloc-notes, le catalogue partagé est consulté automatiquement. En cas d’absence, la recherche manuelle et la saisie restent disponibles.

Le CSV DCSnet de l’annuaire client est enregistré dans l’espace partagé pour la recherche par nom/code. Utiliser « Importer / mettre à jour (.csv) » pour remplacer l’annuaire partagé. Le bouton « Traduire en français » apparaît pour les désignations contenant des termes anglais reconnus et est masqué pour celles contenant des termes français reconnus. Il affiche la proposition directement dans le bloc-notes. Seule la désignation est transmise au service Google Translate ; il faut vérifier la traduction avant de l’utiliser. Le service gratuit peut être limité ou indisponible.

Chaque note partagée a un statut. Une fenêtre demande le statut à chaque enregistrement ou mise à jour. L’onglet « Notes enregistrées » permet de filtrer par Commandé, Attente Mail, Devis ou Attente téléphone.

Lorsqu’une note est enregistrée avec le statut « Commandé », choisir la marque et un délai de J+1 à J+30. Le délai compte les jours ouvrés (hors samedi et dimanche) et le rappel partagé apparaît à 9 h 30 dans le portail, y compris au prochain chargement du site s’il était fermé à l’échéance. Le rappel reste affiché à l’équipe jusqu’à ce qu’il soit marqué comme traité ou que la note soit mise à jour.

Dans le formulaire du bloc-notes, une capture de catalogue peut être copiée avec `Windows + Maj + S`, puis collée avec `Ctrl + V`. Si l’OCR détecte la plaque, le modèle et le VIN, une fenêtre permet de vérifier et d’intégrer ces valeurs à la note en cours. L’intégration ne sauvegarde pas la note : il faut ensuite utiliser le bouton habituel « Sauvegarder ». La capture est traitée dans le navigateur.
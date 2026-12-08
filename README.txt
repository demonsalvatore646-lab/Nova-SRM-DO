NOVA PWA - SRM-DO

Pour installer:
1. Publier les fichiers index.html, manifest.webmanifest et sw.js sur un hébergement HTTPS statique.
2. Ouvrir l'adresse HTTPS dans Chrome Android.
3. Menu ⋮ > Installer l'application / Ajouter à l'écran d'accueil.

L'application stocke les factures localement sur le téléphone (IndexedDB). Elle ne transmet pas les données. Après le premier chargement, elle peut fonctionner hors ligne.
L'export crée un CSV UTF-8 séparé par des points-virgules, ouvrable dans Excel.
Tous les champs sont saisis manuellement; aucun montant, durée ou délai n'est calculé automatiquement.
Conservez des exports de sauvegarde réguliers.
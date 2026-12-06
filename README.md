# Cairn – carnet de trail

Application web (installable sur téléphone) qui analyse une archive Strava : carte de tes sorties sur fond IGN, forme et VO2max estimée, préparation de course et carnet de route.

**Tes données restent sur ton appareil.** L'archive Strava est lue dans ton navigateur et stockée uniquement sur ton téléphone ou ton ordinateur. Rien n'est envoyé sur ce site.

## Utiliser Cairn

1. Demande ton archive Strava : sur strava.com, Paramètres → Mon compte → « Télécharger ou supprimer votre compte » → « Demander une archive ». Tu reçois un lien par e-mail (fichier `export_….zip`).
2. Ouvre l'adresse de Cairn et installe-le :
   - **iPhone (Safari)** : bouton Partager → « Sur l'écran d'accueil ».
   - **Android (Chrome)** : menu ⋮ → « Installer l'application ».
3. Dans Cairn, importe ton fichier `export_….zip` (de préférence en Wi-Fi, l'archive est lourde).

Pour mettre tes données à jour, refais une archive Strava et utilise « ⟳ Données ».

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | L'application |
| `manifest.webmanifest` | Nom, icône et couleurs de l'app installée |
| `sw.js` | Fonctionnement hors ligne et mises à jour automatiques |
| `icons/` | Icônes |
| `.nojekyll` | Indique à GitHub Pages de publier les fichiers tels quels |

## Versions

| Version | Date | Contenu |
|---|---|---|
| v2.6 | 06/12/2026 | Présentation en 5 étapes à la première ouverture (concept + 4 onglets mis en évidence), à revoir depuis l'écran Données |
| v2.5.3 | 05/12/2026 | Adresse du relais Garmin pré-remplie : il ne reste que la clé API à coller |
| v2.5.2 | 05/12/2026 | Écran Données réorganisé : 1) historique Strava, 2) mise à jour automatique Garmin avec un pas-à-pas pour créer la clé API |
| v2.5.1 | 05/12/2026 | Cardio : retrait du graphique « FC selon la durée de l'effort » et du tableau de toutes les sorties |
| v2.5 | 04/12/2026 | Onglet Forme simplifié : écran « En bref » (5 chiffres clés), 5 catégories (Forme du moment, Progression, Format, Terrain, Cardio) avec un graphique clé chacune et « Voir le détail » ; filtres regroupés en une ligne (12 mois par défaut) ; « Mes courses » rangé dans le détail de Format |
| v2.4 | 23/11/2026 | Synchro Garmin automatique (via relais) : nouvelles sorties, ceinture ou poignet, profils de pente, zones ; type de sortie (course, séance, endurance, récup) et filtre dans les analyses ; vitesse/FC sur les sorties d'endurance ; points forts par pente avec une courbe de vitesse réaliste ; forme d'endurance dans les estimations ; fraîcheur prévue le jour J ; ajout de courses au calendrier |
| v2.4 β2 | 23/11/2026 | Test Garmin : champ « Adresse du relais » (Cloudflare Worker, Garmin bloquant l'accès direct depuis le navigateur) |
| v2.4 β | 23/11/2026 | Écran « Tester ma clé Garmin » (expérimental) : vérifie l'accès à l'API personnelle Garmin depuis le téléphone, l'historique disponible et le contenu des fichiers .FIT |
| v2.3 | 21/11/2026 | Mise à jour rapide : bouton « Ajouter mes dernières sorties » (fichier cairn_maj_….json), sans réimporter l'archive |
| v2.2 | 17/11/2026 | Première mise en ligne : version installable (affichage téléphone, hors ligne, mises à jour automatiques) ; FC sur toutes les sorties, VO2max par la FC, charge d'entraînement, calendrier de 621 formats de course |

# Presence

Application de gestion des feuilles d'appel. Le site est servi depuis `index.html`.

## Martinews Scribe

Dans **Admin > Martinews Scribe**, la création utilise la session Presence de l'enseignant déjà connecté. L'adresse API est définie dans le code; aucune adresse serveur ni clé secrète n'est demandée dans le formulaire. Le serveur Scribe vérifie la session auprès de l'API Presence et récupère lui-même les personnes actives de la feuille. Un seul espace est créé par feuille : l'onglet vérifie l'état et affiche la date, le nombre de comptes et l'identifiant admin si l'espace existe déjà. L'identifiant et le mot de passe Scribe sont obligatoires; l'e-mail de notification est facultatif. Le serveur Scribe doit autoriser l'origine du site Presence dans `CORS_ORIGINS`.

Les codes initiaux s'affichent une seule fois. Utilisez le bouton d'impression puis « Enregistrer en PDF » pour remettre un code à chaque personne. Le fichier `index.html` est la page publiée; `presence.html` dans le dossier de sortie est une copie prête à transmettre.

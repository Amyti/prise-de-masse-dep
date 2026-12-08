# Prise de masse

Appli web pour téléphone : menu de la semaine, recettes, suivi du poids, liste de courses.
Site statique : pas de serveur, pas de base de données. Les données restent dans le téléphone.

## Mettre en ligne sur Vercel

1. Va sur https://vercel.com/new et connecte-toi.
2. Glisse le dossier `prise-de-masse` dans la page (ou pousse-le sur GitHub et importe le dépôt).
3. Framework : "Other". Pas de commande de build. Dossier de sortie : la racine.
4. Deploy. Tu obtiens une adresse en `.vercel.app`.

En ligne de commande : `cd prise-de-masse && npx vercel --prod`

## L'installer sur le téléphone

- iPhone : ouvre l'adresse dans Safari, Partager, puis "Sur l'écran d'accueil".
- Android : ouvre l'adresse dans Chrome, menu ⋮, puis "Installer l'application".

## Changer le menu chaque semaine (aucun redéploiement)

1. Dans l'app : Réglages > Nouveau menu de la semaine > "Copier la demande".
2. Colle la demande dans la conversation Claude habituelle et envoie.
3. Claude répond avec un bloc de code : appuie sur "Copier" en haut du bloc.
4. Retourne dans l'app, colle dans la case, puis "Importer".

L'app vérifie le menu avant de l'accepter : texte incomplet, ingrédient manquant ou aliment
interdit (banane, kiwi, avocat par défaut, modifiable dans Réglages) sont refusés avec un message clair.
La liste de courses se recalcule et se décoche toute seule. Un bouton "Annuler" apparaît
quelques secondes après l'import, et "Revenir au menu de départ" remet le menu d'origine.

Le format du texte est `menu-prise-de-masse-v1` : voir `menu-de-depart.json` pour un exemple complet.

## Bon à savoir

- Pesées, profil, menu importé et liste cochée sont enregistrés dans le navigateur du téléphone.
  Si on vide les données de Safari ou Chrome, tout part : utilise "Copier ma sauvegarde" dans Réglages de temps en temps.
- Après un redéploiement, l'app prend la nouvelle version dès que le téléphone a du réseau.

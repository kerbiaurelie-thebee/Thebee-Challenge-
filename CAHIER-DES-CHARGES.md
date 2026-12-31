# Thebee challenge — cahier des charges V5

## Modifications V5
- Participantes : Aurélie, Kerbi et Kéo (remplacement des anciens noms Marine et Julie).
- Bloc de motivation simplifié : « Petit boost », bouton « Encore ».
- Mascotte : abeille sportive minimaliste au trait fin, non enfantine, dans la palette olive et sauge.
- Avant le 1er janvier 2027, l’accueil se cale sur le jour 1 du challenge au lieu d’afficher le jour 365.

## Fonctionnalités présentes dans ce prototype
- Défi quotidien : pompes et squats, progression de +1 répétition par jour, validation séparée.
- Calendrier 2027 avec état quotidien.
- Course collective : +1 km pour toutes ; objectifs mensuels progressifs de 15 à 50 km.
- Activités : sports par tuiles emoji, durée, distance, date d’intégration automatique et sport favori calculé.
- Profil : blaze et poids de référence, poids non affiché dans le classement.
- Points, série, trophées et BZZZ tous les 15 jours.

## Éléments encore manquants / limites à traiter avant usage réel à trois
- Pas de comptes individuels ni d’authentification.
- Pas de base de données partagée : chaque téléphone conserve ses propres données dans son navigateur ; les points et kilomètres ne se synchronisent pas entre Aurélie, Kerbi et Kéo.
- Le classement affiche les trois noms mais, dans cette version locale, seuls les points du profil actif sont calculés ; les deux autres restent à zéro sur cet appareil. Le classement réel et l’identification automatique de la dernière ne peuvent donc pas être fiables entre trois appareils.
- Le poids est conservé dans le stockage local du navigateur ; il n’est pas synchronisé ni protégé par un compte.
- Le bouton BZZZ enregistre localement qu’un rendez-vous a eu lieu ; il n’envoie pas d’invitation.
- Le profil est encore un profil local unique par navigateur ; il faut un compte par participante pour isoler correctement les données.

Le prototype reste autonome et sans backend. Ces limites ne doivent pas être présentées comme des fonctions déjà opérationnelles.


## Langage et pronoms — V6
- Vocabulaire collectif neutre : « les athlètes », « l'équipe », « les sportifs » lorsque le contexte s'y prête.
- Formulations individuelles neutres : « l'athlète », « ton profil », « ta séance ».
- Éviter les accords féminins ou masculins adressés à une personne lorsque le prénom/profil peut être Aurélie, Kerbi ou Kéo.
- Noms fixes de l'équipe : Aurélie, Kerbi et Kéo.


## Règles d’or détaillées — version mise à jour
- Ambiance : esprit d’équipe, humour bienveillant, encouragement, respect des capacités et du repos ; le classement reste ludique.
- Défis quotidiens : le nombre de pompes et de squats correspond au numéro du jour dans l’année (1 le 1er janvier, 2 le 2 janvier, etc.). Validation séparée ; 10 points par défi validé.
- Régularité : la série augmente lorsque les deux défis sont validés deux jours consécutifs.
- Course collective : objectif mensuel progressif de 15 km en janvier à 50 km en décembre. Le bouton +1 km ajoute un kilomètre au compteur commun du mois affiché ; il ne crédite pas 1 km à chaque participante et ne rapporte pas de points.
- Activités : environ 1 point par tranche de 10 minutes, calcul arrondi automatiquement, avec un minimum de 1 point par activité.
- BZZZ : tous les 15 jours, la personne en dernière position au classement invite les deux autres à un moment convivial (café, goûter, apéro, repas, sortie…), avec ou sans alcool. Le BZZZ est marqué comme réalisé après le rendez-vous. Choisir une formule simple et abordable ; ce n’est pas une punition.
- Limite technique : dans le prototype actuel, les données restent locales à chaque navigateur. Le classement entre les trois téléphones n’est donc pas synchronisé et ne peut pas déterminer de façon fiable la dernière du classement partagé.

## Implémentation connectée — 31 décembre 2026
- Authentification Supabase par e-mail et mot de passe.
- Inscription autonome avec code d'invitation à usage unique lié à une place nominative.
- Sauvegarde des données personnelles dans `participant_app_state`, avec RLS activée.
- Classement partagé via `get_thebee_leaderboard`.
- Cumul des contributions kilométriques de l'équipe via `get_thebee_shared_state`.
- Statut BZZZ partagé entre les comptes.
- Poids de référence stocké dans `profiles` et privé par défaut.
- L'interface attend une URL publique autorisée dans Supabase Auth > URL Configuration pour les liens de confirmation d'e-mail.

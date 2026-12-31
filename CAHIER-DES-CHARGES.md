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

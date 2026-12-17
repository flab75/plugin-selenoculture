# Changelog

## 0.9
- Lune du jour : l'image de la NASA s'affiche de nouveau. L'ancien service (svs.gsfc.nasa.gov/api/dialamoon) ne répond plus ; le plugin lit maintenant, comme l'appli Dial-A-Moon de la NASA, le fichier de l'année (téléchargé une fois) et les images d'assets.science.nasa.gov.

## 0.8
- Commande « Conseil du jour » mise à jour dans les 5 min qui suivent la fin d'un créneau (et non plus à l'heure pleine suivante).
- Après 21 h, le jour à éviter (commande et raison) et les « prochains bons jours » portent sur la journée de demain, comme les préconisations (« Demain, … »).
- Commentaires et précision annoncée du calcul mis à jour ; contrôles internes plus stricts (sans effet sur les résultats).

## 0.7
- Commande « Conseil du jour » : le créneau en cours, et non plus toujours celui de 06:00.
- Les préconisations portent toujours sur la journée de jardinage (6 h-21 h), même consultées la nuit ; après 21 h, sur celle du lendemain (« Demain »).
- Plus de créneau de quelques minutes : un changement à moins de 30 min de 6 h, de 21 h ou du précédent n'en ouvre pas.
- Calendrier : élément et sens majoritaires de 6 h à 21 h, comme les préconisations (et non plus sur 24 h et à midi).
- Distance Terre-Lune plus juste (série complète) : périgée et apogée plus précis.
- Test intégré indépendant du fuseau horaire de la box.

## 0.6
- Préconisations par créneau horaire quand la Lune change de constellation ou de sens dans la journée (6 h-21 h), au lieu de l'état du moment.
- Heures plus justes : début de lune montante ou descendante à la minute (5 min près contre 33), périgée et apogée affinés (27 min contre 45).
- Jour racine : la récolte est conseillée en lune descendante et non plus en montante (règle commune des calendriers lunaires).
- Explications et documentation : la règle des jours à éviter (± 6 h touchant 6 h-21 h, veille comprise) est décrite.

## 0.5
- Abris : les préconisations des serres et châssis (aérer au-dessus de 25 °C ou 85 %, protéger sous 3 °C) s'affichent enfin ; la configuration n'était pas transmise depuis la 0.1.
- Documentation : ce que disent les essais sur les jours racine, feuille, fleur et fruit et sur les jours à éviter, avec les références.

## 0.4
- Explications et documentation : ce que disent les études (marée lunisolaire et croissance en laboratoire, champignons et pleine lune), avec les références ; les champignons dans un paragraphe à part.

## 0.3
- Clic sur la Lune de la tuile : image de la Lune pour l'heure en cours (NASA Dial-A-Moon, vue calculée) et ses paramètres, ceux du plugin (calculés à la même heure) à côté de ceux de la NASA ; si la NASA ne répond pas, les paramètres du plugin s'affichent quand même.

## 0.2
- Nœud descendant : heure exacte (décalée jusqu'à 1 h en 0.1).
- Âge de la Lune compté depuis la vraie nouvelle lune (écart jusqu'à 0,9 jour en 0.1).
- Nouvelle lune, premier quartier, pleine lune, dernier quartier affichés seulement le jour même ; les autres jours, croissant ou gibbeuse.
- Juillet : planter (et non semer) les choux d'hiver.

## 0.1
- Première version : calcul lunaire local, tuile, calendrier 30 jours, journal, préconisations (lune, saison, météo, abris, journal), commandes historisées.

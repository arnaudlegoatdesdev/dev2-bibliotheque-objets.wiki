# Compte rendu de la démonstration

**Date** : Jeudi 26 novembre 2026  
**Groupe** : 2TL1-6  
**Représentant du client** : Alhssanesanée Diallo

## Déroulement et retour du stagiaire

Nous avons présenté la première itération fonctionnelle de l’application de La Remise. La démonstration se faisait dans le terminal. Le périmètre prévu couvrait le catalogue, la consultation des membres et de leur abonnement, ainsi que l’enregistrement des emprunts et des retours. [Périmètre de la démonstration](https://github.com/arnaudlegoatdesdev/dev2-bibliotheque-objets/wiki/Premi%C3%A8re-it%C3%A9ration-fonctionnelle)

Le stagiaire a apprécié la présentation soignée de l’interface. Il a pu effectuer les essais qu’il souhaitait et les fonctions testées ont réagi comme prévue.

## Demande concernant les réservations

Le stagiaire a ensuite présenté le cas du matériel de fête que Nadia prévoit d’acheter, notamment des tonnelle et des tables pliantes. Ce matériel devrait pouvoir être réservé jusqu’à 3 mois à l’avance, avec un retrait le samedi et un retour le mercredi suivant. Il a demandé comment l’application pourrait gérer ce cas.

La gestion des réservations figurait déjà dans le cahier des charges (F-07), avec un contrôle des réservations qui se chevauchent pour un même exemplaire (EF-07.5). La demande précises le délai de réservation et la durée du prêt pour ce matériel. [Cahier des charges](https://github.com/arnaudlegoatdesdev/dev2-bibliotheque-objets/wiki/Cahier-des-charges)

## Suite prévue pour la version finale

- Le bénévole choisirait le membre, l’exemplaire et le samedi de retrait. L’application vérifierait que ce samedi se situe dans les trois mois à venir et calculerait le retour au mercredi d'après.
- Le controle de disponibilité couvrirait toute la période du samedi au mercredi. L’application refuserait la réservation si un autre prêt ou une autre réservation occupe déjà le même exemplaire pendant cette période.
- Pour intégrer ce cas au cahier des charges, nous proposons de préciser ce délai dans F-07 et RM-03, d’ajouter le retour prévu à la réservation (D-07) et de reprendre cette date lors de l’enregistrement du prêt (F-08). Le retour du mercredi serait une règle particulière pour le matériel de fête à ajouté à RM-02.

Pour vérifier cette adaptation, nous prévoyons de tester trois cas. Une réservation dans le délai doit être acceptée si l’exemplaire est libre. Une réservation à plus de trois mois doit être refusée. Une réservation qui chevauche une période déjà prise pour le même exemplaire doit aussi être refusée.

#### IAG : ChatGPT à corriger et reformuler quelques phrase ainsi qu'une vérification général
# Première itération fonctionnelle

## Périmètre de la démo

- Consulter le catalogue, ajouter un objet et modifier ses données.
- Consulter les membres préchargés et vérifier la validité d’un abonnement.
- Enregistrer un prêt, refuser un deuxième prêt du même objet et enregistrer son retour.

Par rapport au MVP décrit dans le cahier des charge, on montre aussi
l’ajout et la modification des objets ainsi que la vérification d’abonnement.

## Scénario pour la démonstration

Le bénévole consulte le catalogue, prête la perceuse à David, tente de
la prêter une deuxième fois, puis enregistre son retour en état endommagé et ensuite on vérifie que cette perceuse ne peux être re-prêtée.

## Limites de la version actuelle

Les données sont réinitialisées au redémarrage. La recherche par nom
et l’échéance à sept jours restent à intégrer. Un objet rendu endommagé
est bloqué au prêt, mais s’affiche encore à tort comme disponible.
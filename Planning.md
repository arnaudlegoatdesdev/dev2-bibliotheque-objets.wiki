# Planning du projet

Groupe: 2TL1-6

Updated: 8/12/2026

## Première démonstration (terminé le 26 novembre)

- [x] Présenter le catalogue, les membres préchargés et la vérification d’abonnement dans le terminal.
- [x] Présenter un emprunt, le refus d’un double prêt et l’enregistrement d’un retour.
- [x] Publier le compte rendu et intégrer la demande sur le matériel de fête au cahier des charges v0.3. [Compte rendu](https://github.com/arnaudlegoatdesdev/dev2-bibliotheque-objets/wiki/Compte-rendu-de-la-d%C3%A9monstration) & [Cahier des charges](https://github.com/arnaudlegoatdesdev/dev2-bibliotheque-objets/wiki/Cahier-des-charges)

## Sprint 1, Stabiliser la branche de travail et valider les tests (S11)

- [x] Aligner l’identifiant du membre entre le modèle, le service de prêt et les tests (F-01, EF-08.1).
- [ ] Vérifier que le catalogue se charge sans déclencher de retrait et que l’état et la disponibilité sont conservés au rechargement (EF-03.5, EF-03.6, EF-03.8).
- [ ] Identifier les trois méthodes non triviales testées par chaque membre du groupe et compléter les tests manquants.

## Sprint 2, Intégrer les parcours et préparer la deuxième démo (S12)

- [ ] Relier les écrans du terminal aux membres, au catalogue et aux emprunts. Rejouer le parcours de la première démo et ajouter une nouveauté visible, par exemple la recherche d’un objet par nom (EF-03.10).
- [x] Vérifier l’abonnement, le quota de la formule et les retards dans le service d’emprunt (EF-08.3, EF-08.5, RM-05).
- [ ] Relier la vérification d’abonnement à la fiche membre et au parcours d’emprunt dans les écrans (EF-01.8, EF-06.10, EF-08.3).
- [x] Enregistrer et relire les prêts et les retours en JSON dans le service d’emprunt (EF-08.12).
- [ ] Brancher le dépôt JSON dans l’application et vérifier que les prêts et les retours sont conservés après redémarrage (EF-08.12).
- [ ] Préparer une interface graphique fonctionnelle qui utilise les mêmes services. Viser un parcours court, de la consultation d’un objet à son emprunt et à son retour.

## Sprint 3, Réservations et finalisation (S13 & défense en janvier)

- [x] Ajouter la date de retour prévue et le statut des réservations, puis sauvegarder et relire les réservations en JSON (D-07, EF-07.10, EF-07.12).
- [ ] Permettre la réservation du matériel de fête jusqu’à trois mois avant le retrait du samedi, prévoir le retour le mercredi suivant et refuser les chevauchements pour un même exemplaire (RM-02, RM-03, EF-07.5).
- [ ] Reprendre la date de retour de la réservation lors de l’enregistrement du prêt (EF-08.2).
- [ ] Au bilan S13, valider le calendrier des autres exigences indispensables, notamment les types d’objets, les formules d’abonnement, la sauvegarde et l’import des données (F-04, F-05, F-09, F-10).

## Répartition déjà prévu

| Personne | Tache |
|---|---|
| Arnaud | Emprunts, retours et réservation|
| Ulrich| Membres et catalogue|
| Césaire | Comptes, sécurité et données|
| Gauthier | mise à jour des diagrammes|
| Tout le groupe |relecture et répétition de la démo|

## État d’avancement global au 8 décembre

| Fonctionnalité | État observé |
|---|---|
| F-01: Membres | Gestion des membres reliée au menu Textual sur Models. Le formulaire de création d’un membre avec abonnement a été corrigé. |
| F-02: Comptes | Services, stockage JSON et écrans Textual sur Models. Le lancement sur données vierges a été corrigé. |
| F-03: Catalogue | Consultation, ajout et modification dans la démo sur main. Services en cours sur Models. Recherche par nom, rechargement et intégration à faire. |
| F-04 -> F-06: Types, formules & abonnements | Classe des types d’objets présente. Services et écrans Textual pour les formules et les abonnements sur Models. Le service d’emprunt utilise les données d’abonnement pour ses contrôles. |
| F-07: Réservations | Date de retour prévue, statut et dépôt JSON ajoutés sur Models. Création avec contrôle des chevauchements et règle samedi–mercredi à mettre en œuvre. |
| F-08: Emprunts et retours | Cycle de prêt disponible dans la démo sur main. Sur Models, appels par identifiant, contrôles avant le prêt et stockage JSON prêts côté service. Raccordement au catalogue et aux écrans à faire. |
| F-09 & F-10: Sauvegarde & import | Gestion de la sauvegarde et import des données existantes à réaliser. |
| F-11 -> F-14: Notifications et reçus | Fonctionnalités souhaitables à planifier selon le temps disponible. |

[Version de démonstration sur main](https://github.com/arnaudlegoatdesdev/dev2-bibliotheque-objets/tree/0adaa3a8874aa9c5d400702d6998dd0e8c7be1e2) & [Branche de travail Models](https://github.com/arnaudlegoatdesdev/dev2-bibliotheque-objets/tree/14631af7cda2652f6a4f385369719c1737c257b0)

## Utilisation de l’IA

ChatGPT a aidé à reformuler et examiner la cohérence globale
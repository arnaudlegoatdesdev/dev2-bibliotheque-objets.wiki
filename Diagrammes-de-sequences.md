# F-08 : Ajouter un nouvel emprunt – Diagramme de séquence

<img width="701" height="801" alt="Capture d’écran 2026-11-03 à 13 22 35" src="https://github.com/user-attachments/assets/d6998c32-4581-4590-a5ec-25215dd6ee77" />

*Réalisé par Kamga Noubissi Césaire*

## Justification des choix de conception

Le diagramme de séquence repose sur une architecture en couches afin de séparer les responsabilités entre l'interface utilisateur, la logique métier et l'accès aux données.

Le choix des participants est justifié par leurs rôles respectifs : le **Bénévole** initie l'opération, l'**InterfaceTUI** gère les interactions avec l'utilisateur, l'**Emprunt_Vérification** orchestre le traitement, tandis que les objets **Membre**, **Objet** et **Emprunt_Enregistrement** assurent respectivement la récupération des données et l'enregistrement de l'emprunt.

Le scénario commence par le chargement des membres et des objets nécessaires à l'affichage du formulaire. Après la sélection du membre et de l'objet par le bénévole, le contrôleur vérifie l'existence du membre, la validité de son abonnement et son éligibilité à l'emprunt (moins de 3 emprunts en cours).

Il vérifie ensuite l'existence de l'objet, sa disponibilité ainsi que son état physique afin de s'assurer qu'il n'est ni endommagé ni incomplet.

Des fragments conditionnels (`alt`) permettent de représenter les différents cas de refus, notamment lorsqu'un membre ou un objet est inexistant, lorsque l'abonnement du membre n'est pas valide, lorsque le membre n'est pas éligible ou lorsque l'objet ne peut pas être emprunté.

Lorsque toutes les conditions sont réunies, le système enregistre l'emprunt et met à jour la disponibilité de l'objet en le marquant comme non disponible. Une confirmation est ensuite affichée au bénévole.

# F-03 : Consulter la liste d'objets – Diagramme de séquence

<img width="702" height="482" alt="Sequence" src="https://github.com/user-attachments/assets/78111e0d-92b1-4464-9669-c041085373a0" />

- Le catalogue fournit la liste des objets.

- L’interface terminal l’affiche avec l’état et la disponibilité de chaque objet.

*Réalisé par Flion Arnaud*
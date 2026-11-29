# Version final

<img width="1654" height="4677" alt="Use Case Diagramme drawio" src="https://github.com/user-attachments/assets/79c2d4ac-6532-4497-9830-a5ca27fd879a" />



# Version MVP
<img width="701" height="801" alt="Capture d’écran 2026-11-03 à 12 56 09" src="https://github.com/user-attachments/assets/d92f9a2a-243d-422b-ac5b-53f82b09f7a1" />




# F-08.a : Ajouter un nouvel emprunt d'un objet dans le système

*Réalisé par Kamga Noubissi Césaire*

## Informations générales

| Champ | Valeur |
|---|---|
| **Version** | v0.1 |
| **Date** | 02/11/2026 |
| **Modification** | Version initiale F-08a |
| **Usage IA** | Aucun |

## Résumé

Le bénévole souhaite enregistrer l'emprunt d'un objet du catalogue par un membre. Le système vérifie que le membre est autorisé à emprunter et que l'objet peut être prêté, puis enregistre l'emprunt et rend l'objet indisponible.

## Acteurs

- **Acteur principal :** Bénévole
- **Acteurs secondaires :** Aucun

## Déclencheur

- Le bénévole demande l'enregistrement d'un nouvel emprunt depuis l'interface.

## Préconditions

- Le bénévole accède à l'application.
- Au moins un membre et au moins un objet sont enregistrés dans le système.

## Postconditions

- **En cas de succès :**
  - L'emprunt est enregistré et associé au membre et à l'objet.
  - L'objet est marqué comme non disponible.
  - Une confirmation est affichée au bénévole.

- **En cas d'échec :**
  - Aucune donnée n'est modifiée.
  - Le bénévole est informé de la cause du refus par un message explicatif.

## Scénario nominal

1. Le bénévole demande l'enregistrement d'un nouvel emprunt.
2. Le système récupère la liste des membres et la liste des objets, puis affiche le formulaire d'emprunt.
3. Le bénévole sélectionne le membre et l'objet concernés, puis valide le formulaire.
4. Le système recherche le membre sélectionné et vérifie qu'il existe, que son abonnement est valide et qu'il est éligible à l'emprunt (moins de 3 emprunts en cours).
5. Le système recherche l'objet sélectionné et vérifie qu'il existe, qu'il est disponible et qu'il n'est ni endommagé ni incomplet.
6. Le système enregistre l'emprunt (membre, objet), puis modifie la disponibilité de l'objet (non disponible).
7. Le système affiche la confirmation de l'emprunt enregistré.

## Scénarios alternatifs

### 4.a. Membre introuvable, abonnement non valide ou membre inéligible

Le système refuse l'emprunt et affiche un message d'erreur (ex. : « Membre introuvable »).

**Fin du cas :** aucune donnée n'est modifiée.

### 5.a. Objet introuvable

Le système refuse l'emprunt et affiche un message d'erreur (« Objet introuvable »).

**Fin du cas :** aucune donnée n'est modifiée.

### 5.b. Objet non disponible

L'objet est déjà emprunté. Le système refuse l'emprunt et en informe le bénévole (« Objet déjà emprunté »).

**Fin du cas :** aucune donnée n'est modifiée.

### 5.c. Objet endommagé ou incomplet

Le système refuse l'emprunt et en informe le bénévole.

**Fin du cas :** aucune donnée n'est modifiée.

## Traçabilité

- **Exigences couvertes :** EF-08.1, EF-08.2, EF-08.3, EF-08.4, EF-08.5, EF-08.8.
- **Données impliquées :**
  - D-01 : lecture.
  - D-03 : lecture et modification de la disponibilité.
  - D0-08 : création.
- **Cas d'utilisation parent :** Gérer les emprunts et les retours.
- **Diagramme associé :** Diagramme de séquence « Ajouter un nouvel emprunt ».![alt](url)
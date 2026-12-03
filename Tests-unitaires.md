## Arnaud Flion

Les tests sont dans [test_emprunt.py](https://github.com/arnaudlegoatdesdev/dev2-bibliotheque-objets/blob/Models/Tests/test_emprunt.py)

### est_en_retard(self, date_du_jour: date | None = None) -> bool

**PRE :** L’emprunt a une date de retour prévue. Si `date_du_jour` est absente, on prend la date d’aujourd’hui.

**POST :** Renvoie `True` si l’emprunt est toujours en cours et que l’échéance est dépassée, `False` sinon.

| Date de retour prévue | Date de retour réelle | `date_du_jour` | Résultat attendu |
| --- | --- | --- | --- |
| 07/12/2026 | `None` | 06/12/2026 | `False`, l’échéance est demain. |
| 07/12/2026 | `None` | 07/12/2026 | `False`, c’est le jour de l’échéance. |
| 07/12/2026 | `None` | 08/12/2026 | `True`, l’emprunt est toujours en cours après l’échéance. |
| 07/12/2026 | 07/12/2026 | 08/12/2026 | `False`, l’objet a déjà été rendu. |
| 07/12/2026 | `None` | `None` (date du jour fixée au 08/12/2026) | `True`, la méthode utilise la date du jour. |

### enregistrer_retour(self, date_du_retour: date) -> None

**PRE :** Une date de retour est fournie.

**POST :** Enregistre la date et passe le statut à `RETOURNE`. Si le retour a déjà été enregistré, lève `ValueError` et garde la première date.

| Date de retour prévue | Date de retour déjà enregistrée | `date_du_retour` | Résultat attendu |
| --- | --- | --- | --- |
| 07/12/2026 | `None` | 07/12/2026 | Enregistre le 07/12/2026, passe le statut à `RETOURNE` et renvoie `None`. |
| 07/12/2026 | `None` | 08/12/2026 | Enregistre le retour tardif le 08/12/2026, passe le statut à `RETOURNE` et renvoie `None`. |
| 07/12/2026 | 07/12/2026 | 08/12/2026 | Lève `ValueError`. La date reste le 07/12/2026 et le statut reste `RETOURNE`. |

### creer_emprunt(self, membre, objet, id_benevole, date_debut=None)

**PRE :** Le membre, l’objet et l’identifiant du bénévole sont fournis. Si la date de début est absente, on prend la date d’aujourd’hui.

**POST :** Crée et renvoie l’emprunt avec une échéance à sept jours. L’objet devient indisponible. Si l’objet est indisponible ou dans un état non prêtable, lève `ValueError`.

| Membre, objet et bénévole | Disponibilité de l’objet | État de l’objet | `date_debut` | Résultat attendu |
| --- | --- | --- | --- | --- |
| `M1`, `O1`, `1` | Disponible | `BON_ETAT` | 30/11/2026 | Renvoie un prêt pour `M1` et `O1` avec une échéance au 07/12/2026. L’objet devient indisponible. |
| `M1`, `O1`, `1` | Disponible | `USURE_NORMALE` | 30/11/2026 | Renvoie un prêt avec une échéance au 07/12/2026. L’objet devient indisponible. |
| `M1`, `O1`, `1` | Indisponible après un premier prêt | `BON_ETAT` | 30/11/2026 | Lève `ValueError`. Aucun deuxième prêt n’est ajouté. |
| `M1`, `O1`, `1` | Disponible | `ENDOMMAGE` | 30/11/2026 | Lève `ValueError`. Aucun prêt n’est créé. |
| `M1`, `O1`, `1` | Disponible | `INCOMPLETE` | 30/11/2026 | Lève `ValueError`. Aucun prêt n’est créé. |
| `M1`, `O1`, `1` | Disponible | `EN_REPARATION` | 30/11/2026 | Lève `ValueError`. Aucun prêt n’est créé. |
| `M1`, `O1`, `1` | Disponible | `HORS_SERVICE` | 30/11/2026 | Lève `ValueError`. Aucun prêt n’est créé. |
| `M1`, `O1`, `1` | Disponible | `BON_ETAT` | `None` (date du jour fixée au 30/11/2026) | Enregistre le départ au 30/11/2026 et l’échéance au 07/12/2026. L’objet devient indisponible. |

### Utilisation de l’IA

J’ai utilisé Gemini pour m’aider à écrire la forme
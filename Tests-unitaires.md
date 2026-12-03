## Arnaud Flion

Les tests sont dans [test_emprunt.py](https://github.com/arnaudlegoatdesdev/dev2-bibliotheque-objets/blob/Models/Tests/test_emprunt.py)

### est_en_retard(self, date_du_jour: date | None = None) -> bool

**PRE :** L’emprunt a une date de retour prévue. Si `date_du_jour` est absente, on prend la date d’aujourd’hui.

**POST :** Renvoie `True` si l’emprunt est toujours en cours et que l’échéance est dépassée, `False` sinon.

| État avant le test | Date donnée | Résultat attendu |
| --- | --- | --- |
| Aucun retour, échéance le 07/12/2026 | 07/12/2026 | `False` |
| Aucun retour, échéance le 07/12/2026 | 08/12/2026 | `True` |

### enregistrer_retour(self, date_du_retour: date) -> None

**PRE :** Une date de retour est fournie.

**POST :** Enregistre la date et passe le statut à `RETOURNE`. Si le retour a déjà été enregistré, lève `ValueError` et garde la première date.

| État avant le test | Date donnée | Résultat attendu |
| --- | --- | --- |
| Aucun retour enregistré | 07/12/2026 | Date de retour au 07/12/2026 et statut `RETOURNE` |
| Retour déjà enregistré le 07/12/2026 | 08/12/2026 | `ValueError`. La date reste le 07/12/2026. |

### creer_emprunt(self, membre, objet, id_benevole, date_debut=None)

**PRE :** Le membre, l’objet et l’identifiant du bénévole sont fournis. Si la date de début est absente, on prend la date d’aujourd’hui.

**POST :** Crée et renvoie l’emprunt avec une échéance à sept jours. L’objet devient indisponible. Si l’objet est indisponible ou dans un état non prêtable, lève `ValueError`.

| Entrées | Résultat attendu |
| --- | --- |
| Membre `M1`, perceuse `O1` disponible et en bon état, bénévole `1`, départ le 30/11/2026 | Emprunt associé à `M1` et `O1`, échéance le 07/12/2026. La perceuse devient indisponible. |
| Même membre, même perceuse et même date après le premier prêt | `ValueError` |

### Utilisation de l’IA

J’ai utilisé Gemini pour m’aider à écrire la forme
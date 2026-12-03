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



## KAMGA NOUBISSI Césaire

# Tests unitaires du module utilisateur

## 1. Test de création d'un utilisateur

**Nom du test :** `test_creation_ok_et_mot_de_passe_hache`

### 1.1. Signature de la méthode

Fichier : `Services/user_service.py`

```python
def create_user(
    self,
    nom: str,
    prenom: str,
    date_naissance: date | str,
    email: str,
    password: str,
    telephone: int | str,
    image: str | None = None,
    role: RoleUser | None = None,
) -> dict[str, Any]:
```

**Pointeur vers le code :**

`dev2-bibliotheque-objets/Services/user_service.py` — méthode `create_user()`.

Lien GitHub :  
[Voir sur GitHub](https://github.com/arnaudlegoatdesdev/dev2-bibliotheque-objets/blob/Models/Services/user_service.py#L314)

### 1.2. Tableau des valeurs d'entrée et de sortie

#### Cas de réussite

| Type | Paramètre | Valeur |
|---|---|---|
| Entrée | `nom` | `"Martin"` |
| Entrée | `prenom` | `"Lucas"` |
| Entrée | `date_naissance` | `"1999-03-10"` |
| Entrée | `email` | `"Lucas.Martin@Example.com"` |
| Entrée | `password` | `"SecretPass2026!"` |
| Entrée | `telephone` | `"0471223344"` |
| Entrée | `image` | `"img/lucas.png"` |
| Entrée | `role` | `RoleUser.BENEVOLE` |
| Sortie | `success` | `True` |
| Sortie | `email` | `"lucas.martin@example.com"` |
| Sortie | `statut` | `StatutUser.ACTIF` |
| Sortie | `password` | Absent du profil public |
| Sortie | `password` dans le JSON | Hash différent du mot de passe en clair |
| Sortie | `id_user` | Identifiant unique généré |

#### Cas d'erreur

| Situation | Valeur d'entrée | Résultat attendu |
|---|---|---|
| Nom vide | `nom=""` | `ValidationException` |
| Prénom vide | `prenom=""` | `ValidationException` |
| Email invalide | `email="lucas.gmail.com"` | `ValidationException` |
| Email déjà utilisé | Email existant | `UserAlreadyExistsException` |
| Mot de passe faible | `password="123"` | `InvalidPasswordException`, si la politique est vérifiée |
| Téléphone invalide | `telephone="abc123"` | `ValidationException` |
| Stockage inaccessible | Erreur du repository | `StorageException`, selon le repository |
| JSON mal formaté | Fichier JSON invalide | `JsonFormatException`, selon le repository |

En cas d'erreur, la fonction lève une exception et ne retourne pas le dictionnaire de succès.

### 1.3. Spécification PRE/POST

**PRE (Préconditions)**

- Le nom et le prénom doivent être renseignés.
- La date de naissance doit être valide.
- L'adresse e-mail doit respecter le format attendu et ne pas déjà être utilisée.
- Le mot de passe doit respecter la politique de sécurité.
- Le numéro de téléphone doit être valide.
- L'image est facultative.
- Le repository doit permettre la consultation et l'enregistrement des utilisateurs.

**POST (Postconditions)**

- Un identifiant unique est généré.
- Le mot de passe est enregistré sous forme de hash.
- Un matricule est généré pour les rôles `ADMINISTRATEUR` et `BENEVOLE`.
- L'image est enregistrée si elle est fournie ; sinon, sa valeur est `None`.
- L'utilisateur est enregistré dans le stockage JSON.
- Un profil public est retourné sans mot de passe ni hash.

---

## 2. Test d'authentification d'un utilisateur

**Nom du test :** `test_login_ok`

### 2.1. Signature de la méthode

Fichier : `Services/auth_service.py`

```python
def login(
    self,
    email: str,
    password: str
) -> dict[str, Any]:
```

**Pointeur vers le code :**

`dev2-bibliotheque-objets/Services/auth_service.py` — méthode `login()`.

Lien GitHub :  
[Voir sur GitHub](https://github.com/arnaudlegoatdesdev/dev2-bibliotheque-objets/blob/Models/Services/auth_service.py#L175)

### 2.2. Tableau des valeurs d'entrée et de sortie

#### Cas de réussite

| Type | Paramètre | Valeur |
|---|---|---|
| Entrée | `email` | `"auth@example.com"` |
| Entrée | `password` | `"ValidPassword99"` |
| État initial | Utilisateur | Existe dans le JSON |
| État initial | Statut | `StatutUser.ACTIF` |
| État initial | Mot de passe | Correspond au hash enregistré |
| Sortie | `authenticated` | `True` |
| Sortie | `session_id` | Identifiant de session généré |
| Sortie | `user.id_user` | Identifiant de l'utilisateur |
| Sortie | `user.password` | Absent |
| Sortie | `user.password_hash` | Absent |

#### Cas d'erreur

| Situation | Valeur d'entrée / état | Résultat attendu |
|---|---|---|
| Email vide | `email=""` | `AuthenticationException` |
| Mot de passe vide | `password=""` | `AuthenticationException` |
| Utilisateur inexistant | `"inconnu@example.com"` | `AuthenticationException` |
| Mot de passe incorrect | `"MauvaisPassword123"` | `AuthenticationException` |
| Compte inactif | Statut différent de `ACTIF` | `AuthenticationException` |
| Hash invalide | Hash impossible à vérifier | `AuthenticationException` |
| Erreur de stockage | Lecture JSON impossible | Exception de stockage propagée |
| JSON mal formaté | Contenu JSON invalide | `JsonFormatException`, selon le repository |

En cas d'erreur, aucune session ne doit être créée.

### 2.3. Spécification PRE/POST

**PRE (Préconditions)**

- L'adresse e-mail et le mot de passe doivent être fournis sous forme de chaînes non vides.
- L'utilisateur doit exister dans le stockage.
- Le stockage doit être accessible et exploitable.
- Le mot de passe doit correspondre au hash enregistré.
- Le compte utilisateur doit être actif.

**POST (Postconditions)**

- Si les identifiants sont valides et le compte actif, une session est créée.
- L'identifiant de session est généré de manière sécurisée.
- La session est enregistrée dans `_active_sessions`.
- Les informations publiques de l'utilisateur sont retournées.
- Le mot de passe et son hash ne sont pas présents dans les informations retournées.
- En cas d'échec, aucune session n'est créée.

---

## 3. Test de réinitialisation du mot de passe par un administrateur

**Nom du test :** `test_admin_reset_mot_de_passe_ok`

### 3.1. Signature de la méthode

Fichier : `Services/password_service.py`

```python
def admin_reset_password(
    self,
    session_id: str,
    target_user_id: str,
    new_password: str,
) -> dict[str, Any]:
```

**Pointeur vers le code :**

`dev2-bibliotheque-objets/Services/password_service.py` — méthode `admin_reset_password()`.

Lien GitHub :  
[Voir sur GitHub](https://github.com/arnaudlegoatdesdev/dev2-bibliotheque-objets/blob/Models/Services/password_service.py#L218)

### 3.2. Tableau des valeurs d'entrée et de sortie

#### Cas de réussite

| Type | Paramètre | Valeur |
|---|---|---|
| Entrée | `session_id` | `"SESSION_ADMIN"` |
| Entrée | `target_user_id` | `"ID_CIBLE"` |
| Entrée | `new_password` | `"ResetPassword789"` |
| État initial | Email administrateur | `"admin@example.com"` |
| État initial | Rôle administrateur | `ADMINISTRATEUR` |
| État initial | Statut administrateur | `ACTIF` |
| État initial | Email cible | `"cible@example.com"` |
| État initial | Ancien mot de passe | `"AncienPassword123"` |
| Sortie | `success` | `True` |
| Sortie | `message` | `"Mot de passe réinitialisé avec succès."` |
| Sortie | `id_user` | `"ID_CIBLE"` |
| Sortie | `update_at` | Date de modification au format ISO |

**Vérifications complémentaires après l'opération**

| Opération | Valeur fournie | Résultat attendu |
|---|---|---|
| Connexion avec l'ancien mot de passe | `"AncienPassword123"` | `AuthenticationException` |
| Connexion avec le nouveau mot de passe | `"ResetPassword789"` | Authentification réussie |
| Vérification du stockage | Hash du nouveau mot de passe | Hash différent du mot de passe en clair |

#### Cas d'erreur

| Situation | Valeur d'entrée / état | Résultat attendu |
|---|---|---|
| Service d'authentification absent | `_auth_service = None` | `AuthenticationException` |
| Session invalide | Session inconnue | Exception issue de `get_current_user()` |
| Identifiant administrateur invalide | `actor_id=None` ou vide | `AuthenticationException` |
| Administrateur inactif | Statut différent de `ACTIF` | `AuthenticationException` |
| Utilisateur non administrateur | Rôle `BENEVOLE` | `AuthenticationException` |
| Identifiant cible vide | `target_user_id=""` | `ValidationException` |
| Mot de passe faible | `new_password="123"` | Exception issue de `validate_password_policy()` |
| Utilisateur cible inexistant | ID inconnu | Exception issue du repository |
| Erreur de stockage | Échec de mise à jour JSON | Exception issue du repository |

En cas d'erreur, le dictionnaire de succès n'est pas retourné et la réinitialisation n'est pas considérée comme réussie.

### 3.3. Spécification PRE/POST

Cette spécification est déduite de l'implémentation fournie, car la documentation PRE/POST n'était pas présente dans l'extrait initial.

**PRE (Préconditions)**

- Le service d'authentification doit être configuré.
- L'identifiant de session doit correspondre à un utilisateur connecté.
- L'utilisateur connecté doit exister.
- Le compte administrateur doit être actif.
- L'utilisateur connecté doit posséder le rôle `ADMINISTRATEUR`.
- L'identifiant de l'utilisateur cible doit être renseigné.
- L'utilisateur cible doit exister.
- Le nouveau mot de passe doit respecter la politique de sécurité.

**POST (Postconditions)**

- Le nouveau mot de passe est haché.
- Le hash du mot de passe de l'utilisateur cible est remplacé.
- La date de dernière modification est actualisée.
- Les modifications sont enregistrées dans le JSON.
- Un dictionnaire confirmant la réussite de l'opération est retourné.
- L'ancien mot de passe ne permet plus de s'authentifier et le nouveau mot de passe permet l'authentification.

### Utilisation de l’IA

J’ai utilisé Gemini pour m’aider à mettre le travail sous format markdown pour le wiki

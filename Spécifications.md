# Kamga Noubissi Césaire

## 1. Méthode `ajouter()` de la classe GestionEmprunts

### Signature

```python
def ajouter(self, id_membre, id_objet):
```

**Code :** `GestionEmprunts.ajouter()` ([voir sur GitHub](https://github.com/arnaudlegoatdesdev/dev2-bibliotheque-objets/blob/main/Services.py#L119))

### Entrées / sortie

| Type | Nom | Type de données | Description |
|---|---|---|---|
| Entrée | `id_membre` | int | Identifiant du membre qui veut emprunter un objet |
| Entrée | `id_objet` | int | Identifiant de l'objet qu'il veut emprunter |
| Sortie | `emprunt` | Emprunt | L'emprunt qui vient d'être créé et ajouté à la liste des emprunts |

### PRE

- Le membre existe.
- Son abonnement est valide.
- Il a le droit d'emprunter (il est éligible).
- L'objet existe dans le catalogue.
- L'objet est disponible.
- L'objet est en bon état.

### POST

- Un nouvel `Emprunt` est créé.
- Cet emprunt est lié au membre et à l'objet.
- Il est ajouté à la collection des emprunts.
- Le compteur d'identifiants est augmenté de 1 pour le prochain emprunt.
- L'objet n'est plus disponible (`False`).
- La méthode renvoie l'emprunt créé.

**En cas d'échec :** si une des vérifications ne passe pas, une `ErreurMetier` est levée et aucun emprunt n'est enregistré.

---

## 2. Méthode `verifier_pour_emprunt()` de la classe GestionMembres

### Signature

```python
def verifier_pour_emprunt(self, id_membre):
```

**Code :** `GestionMembres.verifier_pour_emprunt()` ([voir sur GitHub](https://github.com/arnaudlegoatdesdev/dev2-bibliotheque-objets/blob/main/Services.py#L30))

### Entrées / sortie

| Type | Nom | Type de données | Description |
|---|---|---|---|
| Entrée | `id_membre` | int | Identifiant du membre à vérifier |
| Sortie | `membre` | Membre | Le membre, si toutes les vérifications sont bonnes |

### PRE

- `id_membre` est bien fourni.
- La collection des membres est initialisée.
- Le membre cherché se trouve dans la collection.
- Son abonnement est valide.
- Il est éligible à l'emprunt.

### POST

- Si tout est bon, on renvoie le membre.
- La méthode ne modifie aucun attribut du membre.
- Si le membre n'existe pas, une `ErreurMetier` est levée avec le message « Membre introuvable ».
- Si l'abonnement n'est plus valide, une `ErreurMetier` est levée.
- Si le membre n'est pas éligible, une `ErreurMetier` est levée.

---

## 3. Méthode `verifier_pour_emprunt()` de la classe GestionCatalogue

### Signature

```python
def verifier_pour_emprunt(self, id_objet):
```

**Code :** `GestionCatalogue.verifier_pour_emprunt()` ([voir sur GitHub](https://github.com/arnaudlegoatdesdev/dev2-bibliotheque-objets/blob/main/Services.py#L90))

### Entrées / sortie

| Type | Nom | Type de données | Description |
|---|---|---|---|
| Entrée | `id_objet` | int | Identifiant de l'objet à vérifier dans le catalogue |
| Sortie | `objet` | Objet | L'objet, s'il peut être emprunté |

### PRE

- `id_objet` est bien fourni.
- La collection des objets du catalogue est initialisée.
- L'objet existe dans le catalogue.
- L'objet est disponible.
- L'objet est en bon état.

### POST

- Si tout est bon, on renvoie l'objet.
- La méthode ne modifie aucun attribut de l'objet.
- Si l'objet n'existe pas, une `ErreurMetier` est levée avec le message « Objet introuvable ».
- Si l'objet est déjà emprunté, une `ErreurMetier` est levée.
- Si l'objet n'est pas en bon état, une `ErreurMetier` est levée et le message indique son état actuel.

# Flion Arnaud

## 1. Méthode `modifier_infos()` de la classe GestionCatalogue

### Signature

```python
def modifier_infos(self, id_objet, nom, description):
```

**Code :** `GestionCatalogue.modifier_infos()` ([voir sur GitHub](https://github.com/arnaudlegoatdesdev/dev2-bibliotheque-objets/blob/main/Services.py#L65))

### Entrées / sortie

| Type | Nom | Type de données | Description |
|---|---|---|---|
| Entrée | `id_objet` | int | Identifiant de l'objet à modifier |
| Entrée | `nom` | str | Nouveau nom de l'objet, ou chaîne vide pour conserver le nom actuel |
| Entrée | `description` | str | Nouvelle description, ou chaîne vide pour conserver la description actuelle |
| Sortie | `objet` | Objet | L'objet après la modification de ses informations |

### PRE

- La collection des objets du catalogue est initialisée.
- `id_objet` est un entier.
- `nom` et `description` sont des chaînes de caractères, éventuellement vides.

### POST

- Si `nom` n'est pas une chaîne vide, le nom de l'objet est remplacé par cette valeur.
- Si `description` n'est pas une chaîne vide, la description de l'objet est remplacée par cette valeur.
- Une chaîne vide laisse l'information correspondante inchangée.
- Si les deux chaînes sont vides, l'objet reste inchangé.
- Les autres attributs de l'objet restent inchangés.
- La méthode renvoie l'objet concerné, sans créer de nouvel objet.

**En cas d'échec :** si l'objet n'existe pas, une `ErreurMetier` est levée avec le message « Objet introuvable. ». Aucun objet n'est modifié.

---

## 2. Méthode `modifier_etat()` de la classe GestionCatalogue

### Signature

```python
def modifier_etat(self, id_objet, etat):
```

**Code :** `GestionCatalogue.modifier_etat()` ([voir sur GitHub](https://github.com/arnaudlegoatdesdev/dev2-bibliotheque-objets/blob/main/Services.py#L73))

### Entrées / sortie

| Type | Nom | Type de données | Description |
|---|---|---|---|
| Entrée | `id_objet` | int | Identifiant de l'objet dont on souhaite modifier l'état |
| Entrée | `etat` | str | Nouvel état demandé pour l'objet |
| Sortie | `objet` | Objet | L'objet après la modification de son état |

### PRE

- La collection des objets du catalogue est initialisée.
- `id_objet` est un entier.
- `etat` est une chaîne de caractères.

### POST

- Si l'état appartient à la liste `ETATS` et que l'objet existe, son état est remplacé par la valeur fournie.
- Les autres attributs de l'objet, notamment sa disponibilité, restent inchangés.
- La méthode renvoie l'objet concerné, sans créer de nouvel objet.

**En cas d'échec :**

- Si l'état n'appartient pas à la liste `ETATS`, une `ErreurMetier` est levée avec le message « État inconnu. ».
- Si l'état est autorisé mais que l'objet n'existe pas, une `ErreurMetier` est levée avec le message « Objet introuvable. ».
- Dans les deux cas, aucun objet n'est modifié.

---

## 3. Méthode `retirer()` de la classe GestionCatalogue

### Signature

```python
def retirer(self, id_objet):
```

**Code :** `GestionCatalogue.retirer()` ([voir sur GitHub](https://github.com/arnaudlegoatdesdev/dev2-bibliotheque-objets/blob/main/Services.py#L83))

### Entrées / sortie

| Type | Nom | Type de données | Description |
|---|---|---|---|
| Entrée | `id_objet` | int | Identifiant de l'objet à retirer du catalogue |
| Sortie | `objet` | Objet | L'objet qui vient d'être retiré du catalogue |

### PRE

- La collection des objets du catalogue est initialisée.
- `id_objet` est un entier.

### POST

- Si l'objet existe et est disponible, il est retiré de la collection des objets du catalogue.
- La méthode renvoie l'objet retiré.
- Les attributs de l'objet retiré ne sont pas modifiés.
- Les autres objets du catalogue restent inchangés.

**En cas d'échec :**

- Si l'objet n'existe pas, une `ErreurMetier` est levée avec le message « Objet introuvable. ».
- Si l'objet n'est pas disponible, une `ErreurMetier` est levée avec le message « Impossible de retirer un objet actuellement emprunté. ».
- Dans les deux cas, le catalogue reste inchangé.
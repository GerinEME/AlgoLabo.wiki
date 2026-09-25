# Syntaxe du pseudo-code AlgoLabo

## Structure générale

Tout algorithme respecte cette structure :

```
VARIABLES
  nomVariable EST_DU_TYPE TYPE

DEBUT_ALGORITHME
  ... instructions ...
FIN_ALGORITHME
```

Le bloc `VARIABLES` est obligatoire, même si une seule variable est déclarée.  
Les fonctions utilisateur, si présentes, se placent **avant** le bloc `VARIABLES`.

---

## Types de variables

| Type | Valeur par défaut | Exemples de valeurs |
|---|---|---|
| `NOMBRE` | 0 | `42`, `3.14`, `-7` |
| `TEXTE` | `""` | `"Bonjour"`, `"123"` |
| `BOOLEEN` | `FAUX` | `VRAI`, `FAUX` |
| `LISTE` | vide | éléments accessibles par indice |

### Déclaration

```
VARIABLES
  age EST_DU_TYPE NOMBRE
  prenom EST_DU_TYPE TEXTE
  majeur EST_DU_TYPE BOOLEEN
  notes EST_DU_TYPE LISTE
```

### Règles de nommage

- Commence par une lettre (accents autorisés) ou un underscore `_`
- Peut contenir des lettres, chiffres et underscores
- Ne peut pas être un mot-clé réservé (`SI`, `POUR`, `NOMBRE`...)

---

## Instructions de base

### Affectation

```
nomVariable PREND_LA_VALEUR expression
```

```
age PREND_LA_VALEUR 18
prenom PREND_LA_VALEUR "Alice"
majeur PREND_LA_VALEUR VRAI
notes[0] PREND_LA_VALEUR 14
```

Le type de la valeur doit correspondre au type déclaré - AlgoLabo signale une erreur sinon.

### Lecture (saisie clavier)

```
LIRE nomVariable
LIRE nomListe[indice]
```

Pour une `LISTE`, l'indice est obligatoire :
```
LIRE notes[0]
```

### Affichage

```
ECRIRE expression
AFFICHER expression
```

`ECRIRE` et `AFFICHER` sont synonymes. On peut afficher n'importe quelle expression :

```
ECRIRE age
ECRIRE "Bonjour " + prenom
ECRIRE 2 * age + 1
```

---

## Structures de contrôle

### Condition SI

```
SI (condition) ALORS
  DEBUT_SI
    ... instructions si vrai ...
  FIN_SI
```

Avec branche SINON :

```
SI (condition) ALORS
  DEBUT_SI
    ... instructions si vrai ...
  FIN_SI
SINON
  DEBUT_SINON
    ... instructions si faux ...
  FIN_SINON
```

### Boucle TANT QUE

```
TANT_QUE (condition) FAIRE
  DEBUT_TANT_QUE
    ... instructions ...
  FIN_TANT_QUE
```

La condition est vérifiée **avant** chaque tour. Si elle est fausse dès le départ, le bloc n'est jamais exécuté.

### Boucle POUR

```
POUR variable ALLANT_DE debut A fin FAIRE
  DEBUT_POUR
    ... instructions ...
  FIN_POUR
```

La variable doit être déclarée dans `VARIABLES`. Les bornes sont incluses :  
`POUR i ALLANT_DE 1 A 5` parcourt 1, 2, 3, 4, 5.

---

## Opérateurs

### Arithmétiques

| Opérateur | Opération |
|---|---|
| `+` | Addition (ou concaténation si l'un des opérandes est du texte) |
| `-` | Soustraction |
| `*` | Multiplication |
| `/` | Division réelle |
| `DIV` | Division entière |
| `MOD` | Reste de la division (modulo) |

### Comparaison

| Opérateur | Signification |
|---|---|
| `<` | Inférieur strict |
| `>` | Supérieur strict |
| `<=` | Inférieur ou égal |
| `>=` | Supérieur ou égal |
| `==` | Egal |
| `!=` | Différent |

### Logiques

| Opérateur | Signification |
|---|---|
| `ET` | Et logique |
| `OU` | Ou logique |
| `NON` | Négation (unaire) |

---

## Fonctions intégrées

### ALEA

```
ALEA()            // nombre décimal aléatoire entre 0 et 1
ALEA(min, max)    // entier aléatoire entre min et max inclus
```

```
x PREND_LA_VALEUR ALEA(1, 6)   // simule un dé
```

### LONGUEUR

```
LONGUEUR(variable)
```

Retourne le nombre d'éléments d'une `LISTE` ou le nombre de caractères d'un `TEXTE`.

---

## Fonctions utilisateur

Les fonctions se déclarent **avant** le bloc `VARIABLES` :

```
FONCTION nomFonction(param1, param2)
  DEBUT_FONCTION
    ... instructions ...
    RETOUR expression
  FIN_FONCTION

VARIABLES
  ...

DEBUT_ALGORITHME
  ...
FIN_ALGORITHME
```

- `RETOUR` sans expression retourne rien
- Les paramètres sont passés par valeur
- Un appel de fonction seul (sans affectation) est autorisé

---

## Commentaires

```
// Ceci est un commentaire - ignoré à l'exécution
x PREND_LA_VALEUR 5  // commentaire en fin de ligne
```

---

## Listes

Les listes s'utilisent toujours avec un indice (les indices commencent à 0) :

```
VARIABLES
  notes EST_DU_TYPE LISTE
  i EST_DU_TYPE NOMBRE
  n EST_DU_TYPE NOMBRE

DEBUT_ALGORITHME
  n PREND_LA_VALEUR 5
  POUR i ALLANT_DE 0 A n - 1 FAIRE
    DEBUT_POUR
      LIRE notes[i]
    FIN_POUR
  ECRIRE LONGUEUR(notes)
FIN_ALGORITHME
```

---

## Raccourcis clavier

| Raccourci | Action |
|---|---|
| `Ctrl+Entree` | Exécuter l'algorithme |
| `Ctrl+/` | Commenter / décommenter la ligne |
| `Tab` | Indenter les lignes sélectionnées |
| `Shift+Tab` | Désindenter les lignes sélectionnées |
| `Ctrl+Z` | Annuler |
| `Ctrl+S` | Insérer un snippet SI |
| `Ctrl+P` | Insérer un snippet POUR |
| `Ctrl+W` | Insérer un snippet TANT QUE |
| `Ctrl+E` | Insérer un snippet ECRIRE |
| `Ctrl+L` | Dialogue LIRE |
| `Ctrl+V` | Dialogue déclaration de variable |
| `Ctrl+A` | Dialogue affectation |

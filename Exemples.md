# Exemples d'algorithmes

## 1. Bonjour monde

```
VARIABLES
  prenom EST_DU_TYPE TEXTE

DEBUT_ALGORITHME
  LIRE prenom
  ECRIRE "Bonjour " + prenom + " !"
FIN_ALGORITHME
```

---

## 2. Maximum de deux nombres

```
VARIABLES
  a EST_DU_TYPE NOMBRE
  b EST_DU_TYPE NOMBRE

DEBUT_ALGORITHME
  LIRE a
  LIRE b
  SI (a > b) ALORS
    DEBUT_SI
      ECRIRE "Le maximum est " + a
    FIN_SI
  SINON
    DEBUT_SINON
      ECRIRE "Le maximum est " + b
    FIN_SINON
FIN_ALGORITHME
```

---

## 3. Compte a rebours

```
VARIABLES
  i EST_DU_TYPE NOMBRE

DEBUT_ALGORITHME
  i PREND_LA_VALEUR 10
  TANT_QUE (i > 0) FAIRE
    DEBUT_TANT_QUE
      ECRIRE i
      i PREND_LA_VALEUR i - 1
    FIN_TANT_QUE
  ECRIRE "Partez !"
FIN_ALGORITHME
```

---

## 4. Table de multiplication

```
VARIABLES
  n EST_DU_TYPE NOMBRE
  i EST_DU_TYPE NOMBRE

DEBUT_ALGORITHME
  LIRE n
  POUR i ALLANT_DE 1 A 10 FAIRE
    DEBUT_POUR
      ECRIRE n + " x " + i + " = " + n * i
    FIN_POUR
FIN_ALGORITHME
```

---

## 5. Moyenne d'une liste de notes

```
VARIABLES
  notes EST_DU_TYPE LISTE
  i EST_DU_TYPE NOMBRE
  n EST_DU_TYPE NOMBRE
  somme EST_DU_TYPE NOMBRE
  moyenne EST_DU_TYPE NOMBRE

DEBUT_ALGORITHME
  n PREND_LA_VALEUR 5
  somme PREND_LA_VALEUR 0
  POUR i ALLANT_DE 0 A n - 1 FAIRE
    DEBUT_POUR
      LIRE notes[i]
      somme PREND_LA_VALEUR somme + notes[i]
    FIN_POUR
  moyenne PREND_LA_VALEUR somme / n
  ECRIRE "Moyenne : " + moyenne
FIN_ALGORITHME
```

---

## 6. Simulation de lancer de dé

```
VARIABLES
  resultat EST_DU_TYPE NOMBRE
  rejouer EST_DU_TYPE TEXTE

DEBUT_ALGORITHME
  rejouer PREND_LA_VALEUR "oui"
  TANT_QUE (rejouer == "oui") FAIRE
    DEBUT_TANT_QUE
      resultat PREND_LA_VALEUR ALEA(1, 6)
      ECRIRE "Vous avez obtenu : " + resultat
      LIRE rejouer
    FIN_TANT_QUE
  ECRIRE "Au revoir !"
FIN_ALGORITHME
```

---

## 7. Fonction - valeur absolue

```
FONCTION valeurAbsolue(x)
  DEBUT_FONCTION
    SI (x < 0) ALORS
      DEBUT_SI
        RETOUR x * -1
      FIN_SI
    RETOUR x
  FIN_FONCTION

VARIABLES
  nombre EST_DU_TYPE NOMBRE
  resultat EST_DU_TYPE NOMBRE

DEBUT_ALGORITHME
  LIRE nombre
  resultat PREND_LA_VALEUR valeurAbsolue(nombre)
  ECRIRE "Valeur absolue : " + resultat
FIN_ALGORITHME
```

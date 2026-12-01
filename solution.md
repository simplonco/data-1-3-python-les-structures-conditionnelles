---
title: "1.3 Python - Les structures conditionnelles - Solution"
description: "Apprends à utiliser les structures conditionnelles en Python et comprends l'importance de l'indentation."
show_toc: true
parent: "1.3 Python - Les structures conditionnelles"
---

Voici une solution pour chaque exercice du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-1-3-python-les-structures-conditionnelles/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si ton code produit le même résultat, il est tout aussi valable !

## 1. Calcul du montant d'une remise

> Un commerçant accorde une remise de 5 % pour tout achat d'un montant compris entre 100 et 500 € (bornes incluses), et de 8 % au-delà de 500 €. Écris un programme qui calcule le montant de la remise pour un achat donné. Affiche le montant de la remise.

```python
montant = float(input("Entre le montant de l'achat (en €) : "))

if montant > 500:
    remise = montant * 8 / 100
elif montant >= 100:
    remise = montant * 5 / 100
else:
    remise = 0          # pas de remise en dessous de 100 €

print("Le montant de la remise est de", round(remise, 2), "€")
```

L'ordre des conditions compte : on teste d'abord le cas le plus élevé (`> 500`). Le `elif` n'est évalué que si le `if` est faux, donc `montant >= 100` correspond bien à un montant compris entre 100 et 500 €.

## 2. Savoir si trois entiers sont triés

> Écris un programme qui demande trois entiers `x`, `y` et `z` à l'utilisateur, puis qui lui indique si ces nombres sont dans l'ordre croissant (`x <= y <= z`).

```python
x = int(input("Entre x : "))
y = int(input("Entre y : "))
z = int(input("Entre z : "))

if x <= y and y <= z:
    print("Les nombres sont dans l'ordre croissant")
else:
    print("Les nombres ne sont pas dans l'ordre croissant")
```

Python accepte aussi l'écriture raccourcie `if x <= y <= z:`, équivalente à `x <= y and y <= z`.

## 3. Tri de trois réels

> Écris un programme qui demande trois nombres réels `x`, `y` et `z` à l'utilisateur, puis qui les trie par ordre croissant : à la fin du programme, on doit avoir `x <= y <= z`. Affiche `x`, `y` et `z`.

```python
x = float(input("Entre x : "))
y = float(input("Entre y : "))
z = float(input("Entre z : "))

# Étape 1 : on s'assure que x <= y
if x > y:
    temporaire = x
    x = y
    y = temporaire

# Étape 2 : on s'assure que y <= z (la plus grande valeur se retrouve dans z)
if y > z:
    temporaire = y
    y = z
    z = temporaire

# Étape 3 : l'étape 2 a pu placer dans y une valeur plus petite que x, on revérifie
if x > y:
    temporaire = x
    x = y
    y = temporaire

print("x =", x, ", y =", y, ", z =", z)
```

Trois comparaisons suffisent : après les deux premières, la plus grande valeur est forcément dans `z`. La troisième range les deux autres.

## 4. Signe d'un produit

> Écris un programme qui affiche le signe du produit de deux nombres réels, **sans calculer** ce produit. Le signe peut être positif, négatif ou nul.

```python
a = float(input("Entre le premier nombre : "))
b = float(input("Entre le deuxième nombre : "))

if a == 0 or b == 0:
    print("Le produit est nul")
elif (a > 0 and b > 0) or (a < 0 and b < 0):
    print("Le produit est positif")     # deux nombres de même signe
else:
    print("Le produit est négatif")     # deux nombres de signes contraires
```

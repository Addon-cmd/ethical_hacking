# Python Basics — TryHackMe - Jules Morice

## Introduction  

Dans cette room « Python Basics » de TryHackMe, j’ai revu les bases du langage Python à travers plusieurs petits exercices pratiques.  
On travaille directement dans un éditeur de code en ligne, et chaque question affiche un flag lorsqu’on écrit le bon code.  

Les notions vues :  
- les instructions simples (`print`) ;  
- les opérateurs mathématiques ;  
- les variables ;  
- les opérateurs logiques et booléens ;  
- les conditions `if` ;  
- les boucles ;  
- les fonctions ;  
- la lecture de fichiers.  

---

## tache 2 – Hello World  

Question : dans l’éditeur de code, afficher « Hello World ».  

Code Python :  
```python
print("Hello World")
```

Explication technique :  
- `print()` est une fonction intégrée de Python qui affiche une valeur à l’écran.  
- Ce qu’on met entre les parenthèses est ce qui sera affiché.  
- Ici, `"Hello World"` est une chaîne de caractères (string), donc on la met entre guillemets.  

Lorsque le code est correct, le flag obtenu est : `THM{PRINT_STATEMENTS}`.    

---

## tache 3 – Opérateurs mathématiques  

On doit utiliser Python comme une calculatrice en écrivant des expressions dans `print()`.

### Addition  
```python
print(21 + 43)
```
- Le symbole `+` effectue une addition.  
- Python commence par calculer `21 + 43`, puis affiche le résultat avec `print`.  
Flag : `THM{ADDITI0N}`.  

### Soustraction  
```python
print(142 - 52)
```
- Le symbole `-` effectue une soustraction.  
Flag : `THM{SUBTRCT}`.  

### Multiplication  
```python
print(10 * 342)
```
- Le symbole `*` effectue une multiplication.  
Flag : `THM{MULTIPLICATION_PYTHON}`.  

### Puissance (exponentiation)  
```python
print(5 ** 2)
```
- Le symbole `**` signifie “à la puissance” en Python.  
- Ici, `5 ** 2` = 5 au carré = 25.  
Flag : `THM{EXP0N3NT_POWER}`.  

---

## tache 4 – Variables  

Ici, on manipule une variable `height`.  

Code Python typique :  
```python
height = 200
height = height + 50
print(height)
```

Explication technique :  
- `height = 200` : on crée une variable appelée `height` et on lui affecte la valeur 200.  
- `height = height + 50` : on relit la valeur actuelle de `height` (200), on lui ajoute 50 (→ 250), puis on réaffecte le résultat à `height`.  
- `print(height)` affiche la nouvelle valeur (250).  

On peut aussi écrire :  
```python
height = 200
height += 50      # équivalent à height = height + 50
print(height)
```

Flag obtenu : `THM{VARIABL3S}`.  

---

## tache 5 – Opérateurs logiques et booléens  

Dans la room, on voit la différence entre :  
- opérateurs de comparaison : `>`, `>=`, `<`, `<=`, `==`, `!=` ;  
- opérateurs booléens : `and`, `or`, `not`.  

Exemple :  
```python
a = 1
if a == 1 or a > 10:
    print("a est soit égal à 1 soit supérieur à 10")
```

Explication :  
- `a == 1` : teste si `a` est égal à 1.  
- `a > 10` : teste si `a` est strictement supérieur à 10.  
- `or` : l’expression est vraie si au moins une des deux conditions est vraie.  

Autre exemple avec `and` et `not` :  
```python
name = "bob"
hungry = True

if name == "bob" and hungry == True:
    print("Bob a faim")
elif name == "bob" and not hungry:
    print("Bob n'a pas faim")
else:
    print("Je ne sais pas qui c'est ou s'il a faim")
```

---

## tache 6 – If statements et mini application de livraison  

On code une petite application qui calcule les frais de port en fonction du coût du panier.  

Premier cas (panier à 34) :  
```python
customer_basket_cost = 34
customer_basket_weight = 44

if customer_basket_cost > 100:
    print("free shipping")
else:
    shipping = 1.20 * customer_basket_weight
    total = customer_basket_cost + shipping
    print(total)
```

Explication détaillée :  
- `customer_basket_cost` : coût du panier du client.  
- `customer_basket_weight` : poids total du panier.  
- `if customer_basket_cost > 100:` :  
  - si le panier dépasse 100, les frais de port sont gratuits → on imprime `"free shipping"`.  
- `else:` :  
  - sinon, on calcule les frais de port : `shipping = 1.20 * customer_basket_weight` (1,20 € par kg),  
  - puis le total : `total = customer_basket_cost + shipping`,  
  - et on affiche ce total.  

Ce code donne le flag `THM{IF_STATEMENT_SHOPPING}`.  

Deuxième cas (panier à 101) :  
```python
customer_basket_cost = 101
customer_basket_weight = 44

if customer_basket_cost > 100:
    print("free shipping")
else:
    shipping = 1.20 * customer_basket_weight
    total = customer_basket_cost + shipping
    print(total)
```

Cette fois, comme `customer_basket_cost` est supérieur à 100, l’if passe dans la première branche.  
Le flag obtenu dans la room est : `THM{MY_FIRST_APP}`.  

---

## tache 7 – Boucles (loops)  

On doit afficher tous les nombres de 0 à 50 dans l’éditeur.  

Exemple avec une boucle `for` :  
```python
for i in range(51):
    print(i)
```

Explication :  
- `range(51)` génère les nombres de 0 à 50 inclus.  
- À chaque tour de boucle, `i` prend une valeur différente (0, 1, 2, ..., 50).  
- `print(i)` affiche la valeur courante.  

On aurait aussi pu utiliser une boucle `while`, mais `for` avec `range` est la méthode la plus simple ici.  

Flag : `THM{L00PS_WHILE_FOR}`.  

---

## tache 8 – Fonctions et mini projet Bitcoin  

On écrit une fonction qui convertit un montant de Bitcoin en dollars, puis on teste si la valeur est en dessous de 30 000 $.  

Exemple de code :  
```python
investment_in_bitcoin = 1.2
bitcoin_to_usd = 40000

# 1) écrire une fonction qui calcule la valeur en USD
def bitcoinToUSD(bitcoin_amount, bitcoin_value_usd):
    usd_value = bitcoin_amount * bitcoin_value_usd
    return usd_value

investment_in_usd = bitcoinToUSD(investment_in_bitcoin, bitcoin_to_usd)

if investment_in_usd <= 30000:
    print("Investment below $30,000! SELL!")
else:
    print("Investment above $30,000")
```

Explication technique :  
- `def bitcoinToUSD(...):` : on définit une fonction nommée `bitcoinToUSD`.  
- `bitcoin_amount` et `bitcoin_value_usd` sont des paramètres (valeurs passées à la fonction).  
- `usd_value = bitcoin_amount * bitcoin_value_usd` : calcul de la valeur totale en dollars.  
- `return usd_value` : la fonction renvoie le résultat, qui pourra être réutilisé ailleurs dans le code.  
- Ensuite, on stocke le résultat dans `investment_in_usd` et on utilise un `if` pour vérifier si la valeur est inférieure ou égale à 30 000.  

Flag associé : `THM{BITC0IN_INVESTOR}`.  

![alt text](image-15.png)
![alt text](image-16.png)
---

## tache 9 – Lecture de fichiers  

Dernière étape : lire le contenu d’un fichier `flag.txt` avec Python.  

Code :  
```python
f = open("flag.txt", "r")
print(f.read())
```

Explication :  
- `open("flag.txt", "r")` ouvre le fichier `flag.txt` en mode lecture (`"r"`).  
- L’objet retourné est stocké dans la variable `f`.  
- `f.read()` lit tout le contenu du fichier.  
- `print(f.read())` affiche ce contenu à l’écran.  

Le contenu retourné contient le flag : `THM{F1LE_R3AD}`.  
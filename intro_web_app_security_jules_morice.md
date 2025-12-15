# Intro Web Application Security — TryHackMe - Jules Morice
---

## Introduction  

Dans cette room “Intro Web Application Security”, j’ai étudié les bases de la sécurité des applications web.  
L’objectif principal est de comprendre ce qu’est une application web, comment elle fonctionne, et quelles sont les vulnérabilités les plus courantes.  

---

## Qu’est-ce qu’une Web Application  

Une web app est une application accessible depuis un navigateur, sans installation locale.  
Le navigateur envoie des requêtes HTTP ou HTTPS au serveur web, qui renvoie du contenu (pages HTML, données, fichiers).  

Points essentiels :  
- L’utilisateur accède à l’application uniquement via son navigateur.  
- Le serveur gère les requêtes et fournit les réponses.  
- Toute faille dans la logique de l’application peut exposer des données sensibles ou même le système entier.  

![alt text](image-9.png)

---

## Principales vulnérabilités vues dans la room  

La room regroupe plusieurs familles de vulnérabilités fréquentes dans les applications web.

### Identification et Authentication Failure  
Une mauvaise gestion de l’authentification peut permettre :  
- un contournement de login,  
- des attaques par brute-force,  
- l’utilisation de mots de passe faibles.  

### Cryptographic Failures  
Exemple : transmission de données sensibles (mots de passe, données personnelles) sans chiffrement.  
Si les données passent en clair, un attaquant sur le réseau peut les intercepter.  

### Broken Access Control  
C’est une des failles les plus critiques.  
Elle apparaît lorsqu’un utilisateur peut accéder à des données ou fonctionnalités qui ne lui sont pas destinées.  

Un exemple typique est l’IDOR (Insecure Direct Object Reference), expliqué plus bas.

### Injection  
Si l’application ne filtre pas correctement les entrées, un attaquant peut injecter du code (SQL, commandes système, scripts).  
Cela peut permettre l’accès à des données privées ou la compromission totale du serveur.

![alt text](image-10.png)

---

## Exemple détaillé : la faille IDOR  

IDOR signifie Insecure Direct Object Reference.  
C’est une faille dans laquelle l’application permet d’accéder directement à des ressources via un identifiant manipulable.

Exemple :  
L’URL suivante affiche le profil d’un utilisateur :  
```
/profile?id=100
```  
Si je remplace l’identifiant par 101 :  
```
/profile?id=101
```  
et que j’accède au profil de quelqu’un d’autre, alors l’application ne vérifie pas correctement les permissions.

![alt text](image-11.png)

En jouant avec l’utilisateur_id dans l’URL, j'ai découvert qu’Alya (user_id=9) était celui qui a apporté les modifications indésirables aux expéditions.

![alt text](image-12.png)
![alt text](image-13.png)
![alt text](image-14.png)

Dans la room :  
Il fallait tester plusieurs identifiants et identifier l’utilisateur qui avait effectué une action malveillante, puis corriger la situation.

---

## Utilité des concepts vus

Dans ce TP, j’ai constaté que :  

- Une mauvaise gestion de l’authentification peut permettre à quelqu’un d’accéder à un compte sans autorisation.  
- Le manque de chiffrement expose les données en transit.  
- Un mauvais contrôle des accès permet de consulter ou modifier des informations privées.  
- Le manque de filtrage des entrées permet d’injecter du code dangereux.

Ces notions sont essentielles, car elles représentent les failles les plus fréquemment exploitées contre les sites web.  
Cela montre que la sécurité d’une application ne dépend pas seulement du code, mais aussi de la configuration et de la logique d’accès. 

---

## Exercice pratique de la room  

Dans les manipulations demandées, j’ai dû :  

1. Examiner comment l’application gérait les utilisateurs.  
2. Tester la modification d’un identifiant dans l’URL pour vérifier une potentielle faille IDOR.  
3. Identifier quel utilisateur avait effectué une action anormale.  
4. Révoquer l’action, comme le ferait un administrateur.  

Ces exercices montrent comment, dans un contexte professionnel, un testeur de sécurité inspecte et vérifie les mécanismes d'accès. 

---

## Conclusion  

Ce TP m’a permis de comprendre :  
- le fonctionnement global des applications web,  
- les vulnérabilités les plus courantes,  
- l’importance de vérifier les permissions d’accès,  
- le lien entre une mauvaise validation des entrées et des attaques plus graves.

Pour moi, c’est une introduction solide au pentest web, car elle présente des failles simples mais très répandues dans le monde réel.

---
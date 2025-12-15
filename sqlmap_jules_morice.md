# SQLMap — TryHackMe - Jules Morice  
## Introduction  

Sqlmap est un outil de test d'intrusion open source conçu pour automatiser la détection et l'exploitation des vulnérabilités d'injection SQL dans les applications web. L'injection SQL est une faille de sécurité critique qui permet aux attaquants de manipuler les requêtes qu'une application effectue sur sa base de données. Cela peut entraîner un accès non autorisé aux données, leur modification, voire une prise de contrôle totale de la base de données. En automatisant le processus, sqlmap aide les professionnels de la sécurité à identifier et à corriger efficacement ces vulnérabilités, renforçant ainsi la sécurité des applications web.

## Task 3.SQLMap Challenge

Commencé par l'exécution de Rustscan par défaut.

![alt text](image-29.png)

![alt text](image-30.png)

![alt text](image-31.png)

J'ai constaté que le port 80 était ouvert.

J'ai accédé au site web et j'ai découvert ceci.

![alt text](image-32.png)

Ensuite, j'ai exécuté l'outil Gobuster pour trouver les répertoires disponibles.

![alt text](image-33.png)

![alt text](image-34.png)

J'ai trouvé /blood

![alt text](image-35.png)

Il y avait une page de connexion et une option d'inscription. J'ai cliqué sur « Se connecter », puis j'ai utilisé Burp Suite pour intercepter la page de connexion et l'enregistrer dans un fichier TXT.

Nous utilisons maintenant SQLMap pour parcourir les bases de données et y trouver les noms d'utilisateur, les mots de passe et toutes les autres données qu'elles contiennent.

Pour parcourir la base de données actuelle

![alt text](image-36.png)
![alt text](image-37.png)
![alt text](image-38.png)
![alt text](image-39.png)
![alt text](image-40.png)
![alt text](image-41.png)
![alt text](image-42.png)
![alt text](image-43.png)
![alt text](image-44.png)
![alt text](image-45.png)
![alt text](image-46.png)
![alt text](image-47.png)

J'ai trouvé le drapeau thm{sqlmap_is_love}
## Risques & bonnes pratiques  

- Une SQLi peut permettre d’accéder, de modifier ou supprimer toutes les données.  
- Contre‑mesures :  
  - Validation des entrées  
  - Requêtes paramétrées  
  - Privileges DB limités  

## Conclusion  

SQLMap met en évidence la dangerosité d’une injection SQL lorsqu’un site ne protège pas son interaction avec la base de données.  


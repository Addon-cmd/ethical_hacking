# Introduction to DevSecOps — TryHackMe - Jules Morice

---

## Introduction  

Dans cette room “Introduction to DevSecOps”, j’ai étudié l’évolution des méthodes de développement logiciel et l’intégration de la sécurité dans le cycle DevOps.  
Le but : comprendre pourquoi DevSecOps est devenu indispensable aujourd’hui.

---

## Évolution des méthodologies : du Waterfall à DevSecOps  

### Waterfall  
- Processus linéaire : analyse → conception → développement → test → déploiement.  
- Les équipes (Dev, Test, Ops) travaillent séparément.  
- Inconvénients : communication faible, corrections tardives, accumulation de bugs et failles.

![alt text](image-17.png)

### Agile  
- Introduit pour corriger les limites du Waterfall.  
- Itérations courtes, flexibilité, collaboration accrue.  
- Mais la sécurité reste souvent à la fin du cycle.

![alt text](image-18.png)
![alt text](image-21.png)

### DevOps  
- Fait disparaître le mur entre Dev et Ops.  
- Automatisation : CI/CD, tests continus, infrastructure as code.  
- Déploiements plus rapides, mais nouveaux risques : erreurs rapides, failles déployées en production.

![alt text](image-19.png)
![alt text](image-22.png)

---

## DevSecOps : intégrer la sécurité dans tout le cycle  

### Pourquoi intégrer la sécurité tôt ?  
- Dans DevOps, les cycles sont rapides → risque d’introduire des vulnérabilités en production.  
- DevSecOps met la sécurité au même niveau que Dev et Ops.  
- Objectif : détecter et corriger les failles le plus tôt possible (principe du Shift Left).

![alt text](image-20.png)

### Le concept de Shift Left  
- Déplacer les contrôles de sécurité “à gauche”, c’est‑à‑dire dans les premières étapes du développement.  
- Avantages :  
  - Moins de corrections coûteuses  
  - Meilleure qualité logicielle  
  - Développement plus sécurisé  
  - Moins de blocages en fin de cycle

  ![alt text](image-23.png)

### Composants clés d’une culture DevSecOps  
- Responsabilité partagée entre Dev, Sec et Ops.  
- Transparence et communication constante.  
- Automatisation de la sécurité : SAST, DAST, scans de dépendances, audits d’infrastructure.  
- Autonomie des équipes pour corriger rapidement les failles.

![alt text](image-24.png)
![alt text](image-25.png)
---

## Contenu de la room TryHackMe — Points essentiels  

- Historique : Waterfall → Agile → DevOps → DevSecOps.  
- Concepts DevOps : CI/CD, infrastructure as code, conteneurs, pipelines automatisés.  
- Notions DevSecOps : Shift Left, automatisation de la sécurité, revue de code, gestion des dépendances.  
- Importance de la sécurité comme un processus continu.

![alt text](image-27.png)

---

## Retour étudiant — Ce que j'ai appris (par Jules Morice)

- DevOps accélère les cycles mais augmente les risques si la sécurité n’est pas intégrée.  
- DevSecOps place la sécurité au cœur du cycle, et pas comme une étape finale.  
- Les outils automatisés sont essentiels pour identifier les failles avant le déploiement.  
- La collaboration entre les équipes est le vrai moteur de la sécurité moderne.

![alt text](image-26.png)

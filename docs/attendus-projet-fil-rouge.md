# Projet fil-rouge — Attendus

> Module **Architecture logicielle & design patterns** — Mastère Ynov (Archi Log M2 LBP CGI 26/27)
> Intervenante : Marie-Eugénie Mechain
> Source : support de cours *Architecture Logicielle V2*, slides 3 à 8

---

## Sujet

Concevoir un projet à partir des notions vues en cours :

- diagramme C4
- styles architecturaux
- DDD
- design patterns
- testing

---

## Évaluation orale — 20 points

| Consigne | Barème |
|---|---|
| Présentation fonctionnelle du projet (besoin utilisateur, découpage fonctionnel du projet) | 4 |
| Présentation du diagramme C4 du projet | 6 |
| Présentation technique du projet (frameworks/langages utilisés, dépendances externes, découpage technique du projet) | 4 |
| Présentation de la modélisation DDD du domaine métier du projet | 6 |
| **Total** | **20** |

---

## Évaluation écrite — 20 points

L'évaluation écrite porte sur le projet rendu (dépôt Git).

### Compétences architecture logicielle / développement — 14,5 points

| Consigne | Barème |
|---|---|
| Le projet est réalisé dans un des langages autorisés : Java, C#, TypeScript, Python, Golang | 0,5 |
| Le projet est modélisé grâce à un diagramme C4 | 3 |
| Le projet est conçu avec un des styles architecturaux vus en cours | 4 |
| Le domaine métier du projet est clairement identifié (bounded contexts, value objects, entités, services, aggregates) | 2 |
| Le projet utilise a minima 3 design patterns | 3 |
| Les tests unitaires couvrent 30 % (minimum) du code du projet | 2 |
| **Sous-total** | **14,5** |

### Compétences conception / documentation de projet — 4 points

| Consigne | Barème |
|---|---|
| Le projet contient un manuel technique descriptif permettant de comprendre et maintenir le projet (pour les développeurs) | 1,5 |
| Une description technique du projet est disponible : langage utilisé, frameworks/librairies principaux, dépendances externes (s'il y en a) | 0,5 |
| Le projet contient un manuel utilisateur permettant aux futurs utilisateurs de l'utiliser | 1,5 |
| Une description fonctionnelle du projet est disponible (besoin métier) | 0,5 |
| **Sous-total** | **4** |

### Compétences infrastructure / livraison — 1,5 point

| Consigne | Barème |
|---|---|
| Le projet est conteneurisé (Docker) | 0,5 |
| Un pipeline de CI qui lance les tests unitaires de façon automatisée est mis en place sur le projet et est passant | 1 |
| **Sous-total** | **1,5** |

---

## Checklist

### Oral
- [ ] Présentation fonctionnelle : besoin utilisateur, découpage fonctionnel
- [ ] Présentation du diagramme C4
- [ ] Présentation technique : langages, frameworks, dépendances externes, découpage technique
- [ ] Présentation de la modélisation DDD

### Dépôt
- [ ] Langage autorisé
- [ ] Diagramme C4
- [ ] Style architectural vu en cours
- [ ] Domaine métier identifié : bounded contexts, value objects, entités, services, aggregates
- [ ] 3 design patterns minimum
- [ ] Couverture des tests unitaires ≥ 30 %
- [ ] Manuel technique (développeurs)
- [ ] Description technique
- [ ] Manuel utilisateur
- [ ] Description fonctionnelle
- [ ] Conteneurisation Docker
- [ ] Pipeline de CI lançant les tests unitaires, passant

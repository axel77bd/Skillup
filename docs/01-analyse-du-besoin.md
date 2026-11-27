# SkillUp — Analyse du besoin

> Séance 1 — 19/11/2026
> Projet transversal EPSI Bac+2 — Développement d'une application Web orientée métier
> Groupe : _(à compléter : nom 1, nom 2, nom 3)_

---

## 1. Contexte

SkillUp est un **organisme de formation** qui propose des formations professionnelles à des **entreprises** et à des **particuliers**.

Aujourd'hui, les informations (catalogue, formateurs, apprenants, sessions, inscriptions) sont réparties dans **plusieurs fichiers et outils distincts**.

### Problèmes constatés

| Problème | Conséquence |
|---|---|
| Données éparpillées (tableurs, mails, papier) | Perte de temps, informations en double ou contradictoires |
| Pas de vue d'ensemble des sessions | Difficile de savoir quelles sessions sont pleines, à venir ou terminées |
| Suivi pédagogique manuel | Présences et évaluations difficiles à retrouver, parcours des apprenants non tracé |
| Planning des formateurs non centralisé | Risque de conflits (un formateur sur deux sessions en même temps) |
| Aucune statistique | La direction n'a pas de vision globale de l'activité |

### Objectif

Développer une **application Web centralisée** permettant de gérer le catalogue de formations, les formateurs, les apprenants, les sessions et les inscriptions, avec un suivi pédagogique et une vision globale de l'activité.

---

## 2. Acteurs et responsabilités

| Acteur | Description | Responsabilités dans l'application |
|---|---|---|
| **Administrateur** (responsable / service administratif) | Personne qui organise et pilote l'activité de l'organisme | Gère le catalogue, les formateurs, les apprenants, planifie les sessions, gère les inscriptions, gère les comptes utilisateurs, consulte le tableau de bord |
| **Formateur** | Intervenant qui anime les sessions | Consulte son planning et ses sessions, saisit les présences et les évaluations des apprenants |
| **Apprenant** | Particulier ou salarié d'une entreprise | Consulte le catalogue, ses sessions, son parcours et ses résultats |
| **Entreprise cliente** _(optionnel)_ | Entreprise qui envoie ses salariés en formation | Rattachée aux apprenants salariés, utile pour les statistiques et la facturation |

> **Choix de conception :** les rôles « administrateur » et « gestionnaire » ont été regroupés. Dans un organisme de formation de taille moyenne, c'est le même service qui organise l'activité et gère les comptes. Ce choix réduit le périmètre tout en conservant trois rôles distincts (administrateur, formateur, apprenant). Le système de rôles permettrait de les séparer plus tard si besoin.

---

## 3. Processus métier

### P1 — Gérer le catalogue de formations
1. L'administrateur crée une formation (titre, description, durée, prix, niveau, catégorie, prérequis).
2. Il peut la modifier, l'archiver ou la supprimer.
3. Le catalogue est consultable par tous les utilisateurs connectés.

### P2 — Gérer les formateurs
1. L'administrateur enregistre un formateur (coordonnées, spécialités).
2. Il indique les formations que le formateur est capable d'animer.

### P3 — Planifier une session
1. L'administrateur choisit une formation du catalogue.
2. Il définit les dates de début et de fin, le lieu (ou distanciel) et le nombre de places maximum.
3. Il affecte un formateur **compétent et disponible** sur ces dates.
4. La session passe au statut **« Planifiée »** puis **« Ouverte aux inscriptions »**.

### P4 — Inscrire un apprenant
1. L'administrateur (ou l'apprenant lui-même) choisit une session ouverte.
2. Le système vérifie qu'il reste des **places disponibles** et que l'apprenant n'est **pas déjà inscrit**.
3. L'inscription est enregistrée au statut **« Inscrit »**.
4. Une inscription peut être annulée.

### P5 — Déroulement et suivi pédagogique
1. Pendant la session, le formateur **saisit les présences** des apprenants.
2. À la fin, il saisit une **évaluation** (note et/ou appréciation, validé / non validé).
3. L'inscription passe au statut **« Terminée »** ou **« Abandon »**.

### P6 — Clôturer une session
1. Une fois la session terminée, l'administrateur la clôture.
2. Les apprenants ayant validé peuvent obtenir une **attestation de formation**.

### P7 — Piloter l'activité
1. L'administrateur consulte un **tableau de bord** : nombre de sessions, taux de remplissage, nombre d'apprenants, formations les plus demandées, taux de réussite, chiffre d'affaires estimé.

### Cycle de vie d'une session

```
Planifiée → Ouverte aux inscriptions → Complète → En cours → Terminée → Clôturée
                                   ↘ Annulée
```

### Cycle de vie d'une inscription

```
Inscrit → En cours → Terminée (validée / non validée)
       ↘ Annulée        ↘ Abandon
```

---

## 4. Besoins fonctionnels

### Administrateur
- **BF01** — En tant qu'administrateur, je veux créer, modifier, archiver et consulter les formations, afin de tenir le catalogue à jour.
- **BF02** — En tant qu'administrateur, je veux gérer les formateurs et leurs spécialités, afin de savoir qui peut animer quelle formation.
- **BF03** — En tant qu'administrateur, je veux gérer les apprenants (particuliers et salariés d'entreprise), afin de centraliser leurs informations.
- **BF04** — En tant qu'administrateur, je veux planifier une session en lui affectant une formation, un formateur, des dates et un nombre de places.
- **BF05** — En tant qu'administrateur, je veux inscrire un apprenant à une session, afin de constituer les groupes.
- **BF06** — En tant qu'administrateur, je veux voir la liste des inscrits et les places restantes d'une session.
- **BF07** — En tant qu'administrateur, je veux rechercher et filtrer les formations, sessions et apprenants.
- **BF14** — En tant qu'administrateur, je veux gérer les comptes utilisateurs et leurs rôles.
- **BF15** — En tant qu'administrateur, je veux consulter un tableau de bord de l'activité.

### Formateur
- **BF08** — En tant que formateur, je veux consulter mon planning de sessions.
- **BF09** — En tant que formateur, je veux saisir les présences des apprenants de ma session.
- **BF10** — En tant que formateur, je veux évaluer les apprenants à la fin de la session.

### Apprenant
- **BF11** — En tant qu'apprenant, je veux consulter le catalogue et les sessions à venir.
- **BF12** — En tant qu'apprenant, je veux consulter mes inscriptions et mon parcours de formation (historique, résultats).
- **BF13** — En tant qu'apprenant, je veux télécharger mon attestation de formation.

### Tous
- **BF16** — En tant qu'utilisateur, je veux me connecter avec un compte, afin d'accéder aux fonctionnalités liées à mon rôle.

---

## 5. Règles de gestion

| Code | Règle |
|---|---|
| RG01 | Une session concerne **une seule** formation ; une formation peut avoir **plusieurs** sessions. |
| RG02 | Une session est animée par **un** formateur. |
| RG03 | Un formateur ne peut pas animer deux sessions qui se **chevauchent** dans le temps. |
| RG04 | Un formateur ne peut animer que des formations correspondant à ses **spécialités**. |
| RG05 | Le nombre d'inscrits ne peut pas dépasser le **nombre de places** de la session. |
| RG06 | Un apprenant ne peut pas être inscrit **deux fois** à la même session. |
| RG07 | On ne peut s'inscrire qu'à une session au statut **« Ouverte aux inscriptions »**. |
| RG08 | La date de fin d'une session doit être **postérieure ou égale** à la date de début. |
| RG09 | Seuls les apprenants ayant **validé** la session peuvent obtenir une attestation. |
| RG10 | Une formation ayant des sessions ne peut pas être supprimée, seulement **archivée**. |
| RG11 | Chaque utilisateur a **un rôle** qui détermine ses droits (administrateur, formateur, apprenant). |

---

## 6. Besoins non fonctionnels

- **Architecture** : front Vue.js + back Node.js avec **micro-framework maison** (sans Express), communication via **API HTTP / JSON**.
- **Micro-framework** — mécanismes imposés par le sujet :
  - routage HTTP ;
  - gestion des différentes méthodes HTTP (GET, POST, PUT, DELETE) ;
  - paramètres dynamiques dans les URL (`/formations/:id`) ;
  - organisation en contrôleurs ;
  - séparation claire des responsabilités ;
  - rendu de vues à partir de templates ;
  - sécurisation des sorties HTML (échappement contre les failles XSS) ;
  - injection de dépendances.
- **Frontend** : Vue.js, en exploitant composants, événements, données réactives et formulaires (choix à justifier).
- **Persistance** : base de données relationnelle (MySQL envisagé, choix à justifier).
- **Données** : entièrement fictives (jeu de données de démonstration).
- **Sécurité** : authentification, mots de passe hachés, contrôle des droits par rôle côté serveur.
- **Ergonomie** : interface simple, responsive, messages d'erreur clairs.
- **Qualité** : code organisé (contrôleurs, modèles), versionné avec Git, testé et documenté.

---

## 7. Périmètre du projet

### Version 1 — MVP (objectif revue intermédiaire du 24/03/2027)
- [ ] Micro-framework : serveur, routeur, request/response, contrôleurs
- [ ] CRUD formations (BF01)
- [ ] CRUD formateurs (BF02)
- [ ] CRUD apprenants (BF03)
- [ ] Planification des sessions (BF04)
- [ ] Inscriptions avec contrôle des places (BF05, BF06)
- [ ] Authentification et rôles (BF16, BF14)

### Version 2 — Suivi pédagogique (avril–mai 2027)
- [ ] Planning formateur (BF08)
- [ ] Présences et évaluations (BF09, BF10)
- [ ] Parcours apprenant (BF12)
- [ ] Recherche et filtres (BF07)
- [ ] Vues / templates du framework : attestation HTML (BF13)

### Version 3 — Bonus (si le temps le permet)
- [ ] Tableau de bord avec graphiques (BF15)
- [ ] Gestion des entreprises clientes
- [ ] Export PDF des attestations
- [ ] Notifications (rappel avant une session)

### Hors périmètre
- Paiement en ligne
- Visioconférence intégrée
- Application mobile native

---

## 8. Entités identifiées (préparation de la conception)

| Entité | Informations principales |
|---|---|
| **Utilisateur** | email, mot de passe, rôle |
| **Formation** | titre, description, durée (h), prix, niveau, catégorie, prérequis, archivée |
| **Formateur** | nom, prénom, email, téléphone, spécialités |
| **Apprenant** | nom, prénom, email, téléphone, type (particulier / salarié), entreprise |
| **Entreprise** | raison sociale, SIRET, contact |
| **Session** | formation, formateur, date début, date fin, lieu, places max, statut |
| **Inscription** | apprenant, session, date d'inscription, statut, note, appréciation, validée |
| **Présence** | inscription, date, présent / absent |

> Ces entités serviront de base au **MCD** lors de la séance de conception (24/11/2026).

# SkillUp — Conception fonctionnelle et technique

> Séance 2 — 24/11/2026
> Suite de [01-analyse-du-besoin.md](01-analyse-du-besoin.md)

---

## 1. Modèle conceptuel de données (MCD)

> ⚠️ **Version de référence** : le dictionnaire de données, les dépendances fonctionnelles, le MCD, le MLD et l'UML détaillés sont dans [03-modelisation-donnees.md](03-modelisation-donnees.md). En cas de différence (nommage des rubriques, clé composée d'INSCRIPTION et de PRESENCE), c'est le document 03 qui fait foi. Les sections 1 et 2 ci-dessous en sont un résumé.

### 1.1 Entités

| Entité | Rôle |
|---|---|
| **Utilisateur** | Compte de connexion (email, mot de passe, rôle) |
| **Formateur** | Intervenant qui anime des sessions |
| **Apprenant** | Personne qui suit des formations |
| **Entreprise** | Entreprise cliente qui envoie des salariés _(optionnel)_ |
| **Catégorie** | Classement des formations (Informatique, Management, Langues…) |
| **Formation** | Élément du catalogue (modèle de formation) |
| **Session** | Occurrence datée d'une formation (dates, lieu, places) |
| **Inscription** | Participation d'un apprenant à une session + résultat |
| **Présence** | Présence d'un apprenant à une journée de session |

> **Formation ≠ Session** : la *formation* est la fiche du catalogue (« JavaScript débutant, 35 h »).
> La *session* est une édition datée de cette formation (« JavaScript débutant, du 12 au 16 janvier, salle B, 12 places »).

### 1.2 Associations et cardinalités (notation Merise)

| Association | Entité A | Card. A | Card. B | Entité B | Lecture |
|---|---|---|---|---|---|
| **appartient** | Formation | 1,1 | 0,n | Catégorie | Une formation appartient à une seule catégorie ; une catégorie contient 0 ou plusieurs formations |
| **concerne** | Session | 1,1 | 0,n | Formation | Une session concerne une seule formation ; une formation a 0 ou plusieurs sessions |
| **anime** | Session | 1,1 | 0,n | Formateur | Une session est animée par un formateur ; un formateur anime 0 ou plusieurs sessions |
| **peut animer** | Formateur | 0,n | 0,n | Formation | Un formateur est compétent sur plusieurs formations et inversement (RG04) |
| **s'inscrit** | Apprenant | 0,n | 0,n | Session | Un apprenant s'inscrit à plusieurs sessions ; une session a plusieurs apprenants → porte les données de l'**Inscription** |
| **est présent** | Inscription | 0,n | 1,1 | Présence | Une inscription a plusieurs lignes de présence (une par jour) |
| **travaille pour** | Apprenant | 0,1 | 0,n | Entreprise | Un apprenant salarié est rattaché à une entreprise ; un particulier à aucune |
| **possède (compte)** | Formateur / Apprenant | 0,1 | 0,1 | Utilisateur | Un formateur ou apprenant peut avoir un compte de connexion |

### 1.3 Diagramme

```mermaid
erDiagram
    CATEGORIE   ||--o{ FORMATION   : "contient"
    FORMATION   ||--o{ SESSION     : "a pour sessions"
    FORMATEUR   ||--o{ SESSION     : "anime"
    FORMATEUR   }o--o{ FORMATION   : "peut animer"
    APPRENANT   ||--o{ INSCRIPTION : "s'inscrit"
    SESSION     ||--o{ INSCRIPTION : "reçoit"
    INSCRIPTION ||--o{ PRESENCE    : "a"
    ENTREPRISE  |o--o{ APPRENANT   : "emploie"
    UTILISATEUR |o--o| FORMATEUR   : "compte de"
    UTILISATEUR |o--o| APPRENANT   : "compte de"

    UTILISATEUR {
        int id PK
        string email UK
        string mot_de_passe_hash
        enum role "admin | formateur | apprenant"
        datetime cree_le
    }
    CATEGORIE {
        int id PK
        string libelle UK
    }
    FORMATION {
        int id PK
        string titre
        text description
        int duree_heures
        decimal prix
        enum niveau "debutant | intermediaire | avance"
        text prerequis
        bool archivee
        int categorie_id FK
    }
    FORMATEUR {
        int id PK
        string nom
        string prenom
        string email UK
        string telephone
        int utilisateur_id FK "nullable, unique"
    }
    ENTREPRISE {
        int id PK
        string raison_sociale
        string siret UK
        string email_contact
    }
    APPRENANT {
        int id PK
        string nom
        string prenom
        string email UK
        string telephone
        enum type "particulier | salarie"
        int entreprise_id FK "nullable"
        int utilisateur_id FK "nullable, unique"
    }
    SESSION {
        int id PK
        int formation_id FK
        int formateur_id FK
        date date_debut
        date date_fin
        string lieu
        int places_max
        enum statut "planifiee | ouverte | en_cours | terminee | cloturee | annulee"
    }
    INSCRIPTION {
        int id PK
        int apprenant_id FK
        int session_id FK
        datetime date_inscription
        enum statut "inscrit | annulee | abandon | terminee"
        decimal note "nullable"
        text appreciation "nullable"
        bool validee "nullable"
    }
    PRESENCE {
        int id PK
        int inscription_id FK
        date jour
        bool present
    }
```

> Le statut **« Complète »** d'une session n'est pas stocké : il est **calculé** (nombre d'inscrits = places_max). Cela évite une donnée incohérente.

---

## 2. Modèle logique de données (MLD)

Notation : **clé primaire** soulignée en gras, `#` = clé étrangère.

- **utilisateur** (**id**, email, mot_de_passe_hash, role, cree_le)
- **categorie** (**id**, libelle)
- **formation** (**id**, titre, description, duree_heures, prix, niveau, prerequis, archivee, #categorie_id)
- **formateur** (**id**, nom, prenom, email, telephone, #utilisateur_id)
- **formateur_formation** (**#formateur_id, #formation_id**) ← table d'association « peut animer »
- **entreprise** (**id**, raison_sociale, siret, email_contact)
- **apprenant** (**id**, nom, prenom, email, telephone, type, #entreprise_id, #utilisateur_id)
- **session** (**id**, #formation_id, #formateur_id, date_debut, date_fin, lieu, places_max, statut)
- **inscription** (**id**, #apprenant_id, #session_id, date_inscription, statut, note, appreciation, validee)
- **presence** (**id**, #inscription_id, jour, present)

### Contraintes d'intégrité

| Contrainte | Implémentation | Règle |
|---|---|---|
| Un apprenant n'est inscrit qu'une fois à une session | `UNIQUE (apprenant_id, session_id)` sur `inscription` | RG06 |
| Une présence par jour et par inscription | `UNIQUE (inscription_id, jour)` sur `presence` | — |
| Dates cohérentes | `CHECK (date_fin >= date_debut)` sur `session` | RG08 |
| Places positives | `CHECK (places_max > 0)` sur `session` | — |
| Note entre 0 et 20 | `CHECK (note BETWEEN 0 AND 20)` sur `inscription` | — |
| Pas de suppression d'une formation qui a des sessions | `ON DELETE RESTRICT` sur `session.formation_id` | RG10 |
| Places disponibles | Vérifié **dans le code métier** avant insertion | RG05 |
| Formateur non disponible / non compétent | Vérifié **dans le code métier** à la planification | RG03, RG04 |

---

## 3. API HTTP (backend → frontend)

Toutes les routes de données sont préfixées par `/api`, échangent du **JSON** et nécessitent d'être connecté (sauf `/api/auth/login`).

### 3.1 Authentification

| Méthode | Route | Rôle | Description |
|---|---|---|---|
| POST | `/api/auth/login` | public | Connexion (email + mot de passe) → renvoie un jeton |
| POST | `/api/auth/logout` | connecté | Déconnexion |
| GET | `/api/auth/me` | connecté | Utilisateur courant et son rôle |

### 3.2 Catalogue

| Méthode | Route | Rôle | Description |
|---|---|---|---|
| GET | `/api/categories` | tous | Liste des catégories |
| POST | `/api/categories` | admin | Créer une catégorie |
| GET | `/api/formations` | tous | Liste (filtres : `?categorie=`, `?niveau=`, `?q=`) |
| GET | `/api/formations/:id` | tous | Détail d'une formation |
| POST | `/api/formations` | admin | Créer |
| PUT | `/api/formations/:id` | admin | Modifier |
| DELETE | `/api/formations/:id` | admin | Supprimer (refusé si sessions → archiver) |
| GET | `/api/formations/:id/sessions` | tous | Sessions d'une formation |

### 3.3 Formateurs

| Méthode | Route | Rôle | Description |
|---|---|---|---|
| GET | `/api/formateurs` | admin | Liste |
| GET | `/api/formateurs/:id` | admin | Détail + formations qu'il peut animer |
| POST | `/api/formateurs` | admin | Créer |
| PUT | `/api/formateurs/:id` | admin | Modifier (dont compétences) |
| DELETE | `/api/formateurs/:id` | admin | Supprimer |
| GET | `/api/formateurs/:id/sessions` | admin, formateur concerné | Planning du formateur |

### 3.4 Apprenants

| Méthode | Route | Rôle | Description |
|---|---|---|---|
| GET | `/api/apprenants` | admin | Liste (filtre `?q=`, `?entreprise=`) |
| GET | `/api/apprenants/:id` | admin, apprenant concerné | Détail |
| POST | `/api/apprenants` | admin | Créer |
| PUT | `/api/apprenants/:id` | admin | Modifier |
| DELETE | `/api/apprenants/:id` | admin | Supprimer |
| GET | `/api/apprenants/:id/parcours` | admin, apprenant concerné | Historique des inscriptions et résultats |

### 3.5 Sessions

| Méthode | Route | Rôle | Description |
|---|---|---|---|
| GET | `/api/sessions` | tous | Liste (filtres `?statut=`, `?formation=`, `?a_venir=1`) |
| GET | `/api/sessions/:id` | tous | Détail + places restantes |
| POST | `/api/sessions` | admin | Planifier (vérifie RG03, RG04, RG08) |
| PUT | `/api/sessions/:id` | admin | Modifier |
| PATCH | `/api/sessions/:id/statut` | admin | Changer le statut (ouvrir, clôturer, annuler) |
| DELETE | `/api/sessions/:id` | admin | Supprimer |
| GET | `/api/sessions/:id/inscriptions` | admin, formateur de la session | Liste des inscrits |

### 3.6 Inscriptions et suivi pédagogique

| Méthode | Route | Rôle | Description |
|---|---|---|---|
| POST | `/api/sessions/:id/inscriptions` | admin, apprenant | Inscrire (vérifie RG05, RG06, RG07) |
| DELETE | `/api/inscriptions/:id` | admin, apprenant concerné | Annuler une inscription |
| PUT | `/api/inscriptions/:id/evaluation` | formateur de la session | Saisir note, appréciation, validée |
| GET | `/api/sessions/:id/presences?jour=` | formateur de la session | Feuille de présence d'un jour |
| PUT | `/api/sessions/:id/presences` | formateur de la session | Enregistrer les présences d'un jour |

### 3.7 Administration

| Méthode | Route | Rôle | Description |
|---|---|---|---|
| GET | `/api/utilisateurs` | admin | Liste des comptes |
| POST | `/api/utilisateurs` | admin | Créer un compte |
| PUT | `/api/utilisateurs/:id` | admin | Modifier rôle / désactiver |
| GET | `/api/statistiques` | admin | Indicateurs du tableau de bord |

### 3.8 Vues HTML rendues par le serveur (templates)

Ces routes démontrent le **moteur de templates** et la **sécurisation des sorties HTML** du micro-framework.

| Méthode | Route | Rôle | Description |
|---|---|---|---|
| GET | `/attestations/:inscriptionId` | admin, apprenant concerné | Attestation de formation en HTML imprimable (RG09 : seulement si validée) |
| GET | `/sessions/:id/emargement` | admin, formateur | Feuille d'émargement imprimable |

### 3.9 Codes de réponse utilisés

| Code | Signification |
|---|---|
| 200 | OK |
| 201 | Ressource créée |
| 204 | Supprimé, pas de contenu |
| 400 | Données invalides (validation) |
| 401 | Non connecté |
| 403 | Connecté mais rôle insuffisant |
| 404 | Ressource ou route introuvable |
| 409 | Conflit métier (session complète, déjà inscrit, formateur indisponible…) |
| 500 | Erreur serveur |

Format d'erreur commun :

```json
{ "erreur": "Session complète", "code": "SESSION_COMPLETE" }
```

---

## 4. Écrans du frontend (Vue)

| Route Vue | Écran | Rôles |
|---|---|---|
| `/login` | Connexion | public |
| `/` | Tableau de bord (stats pour admin, prochaines sessions pour les autres) | tous |
| `/formations` | Catalogue + filtres | tous |
| `/formations/:id` | Fiche formation + ses sessions | tous |
| `/formations/nouvelle`, `/formations/:id/modifier` | Formulaire formation | admin |
| `/sessions` | Liste des sessions | tous |
| `/sessions/:id` | Détail session : inscrits, places, présences, évaluations | admin, formateur |
| `/formateurs`, `/formateurs/:id` | Gestion des formateurs | admin |
| `/apprenants`, `/apprenants/:id` | Gestion des apprenants + parcours | admin |
| `/mon-planning` | Planning du formateur connecté | formateur |
| `/mon-parcours` | Inscriptions et résultats de l'apprenant connecté | apprenant |
| `/utilisateurs` | Gestion des comptes | admin |

---

## 5. Choix techniques (à justifier)

| Choix | Justification |
|---|---|
| **Vue.js 3** (frontend) | Courbe d'apprentissage douce, composants monofichiers (`.vue`) lisibles, réactivité simple pour les formulaires, Vue Router pour les écrans, déjà maîtrisé par le groupe |
| **Node.js sans Express** (backend) | Contrainte du sujet : micro-framework maison sur le module `http` natif |
| **MySQL** (persistance) | Données très relationnelles (clés étrangères, contraintes d'unicité), SQL vu en cours, outils gratuits (phpMyAdmin, MySQL Workbench) |
| **API REST + JSON** | Standard simple, une URL par ressource, méthodes HTTP qui portent le sens (GET lire, POST créer…) |
| **Mots de passe hachés** (bcrypt / `crypto.scrypt`) | Ne jamais stocker un mot de passe en clair |
| **Jeton de session** (cookie ou en-tête) | Identifier l'utilisateur à chaque requête et vérifier son rôle côté serveur |

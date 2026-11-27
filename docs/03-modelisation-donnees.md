# SkillUp — Modélisation des données

> Dictionnaire de données · Dépendances fonctionnelles · MCD · MLD
> Établis à partir du **diagramme de classes UML du groupe**, après réduction du périmètre.

---

## 0. Périmètre retenu

### Éléments supprimés (décision du groupe)

| Élément supprimé | Raison | Conséquence |
|---|---|---|
| Classe **Attestation** | Redondante : toutes ses informations se déduisent de l'inscription | L'attestation est **générée à la volée** (page HTML par template) pour toute inscription `validee = vrai`. Son numéro est calculé. |
| Attribut **archivee** (Formation) | Simplification du MVP | Une formation qui a déjà des sessions **ne peut pas être supprimée** (RG10) |
| Attribut **telephone** (Apprenant) | Non indispensable : l'email suffit comme contact | — |
| Attribut **prix** (Formation) | Pas de gestion financière dans le périmètre | Plus de tarif affiché ni de calcul du chiffre d'affaires |
| Attribut **lieu** (Session) | Simplification du MVP | Le lieu n'est plus suivi dans l'application |

### Diagramme de classes mis à jour

```mermaid
classDiagram
    direction LR
    class Utilisateur {
        -id: int
        -nom: String
        -prenom: String
        -email: String
        -motDePasse: String
        -role: String
    }
    class Formateur {
        -specialite: String
    }
    class Apprenant {
        -typeApprenant: String
        -entreprise: String
    }
    class Categorie {
        -id: int
        -libelle: String
    }
    class Formation {
        -id: int
        -titre: String
        -description: String
        -duree: int
    }
    class Session {
        -id: int
        -dateDebut: Date
        -dateFin: Date
        -nbPlaces: int
        -statut: String
    }
    class Inscription {
        -id: int
        -dateInscription: Date
        -statut: String
        -present: boolean
        -note: float
        -validee: boolean
    }

    Utilisateur <|-- Formateur
    Utilisateur <|-- Apprenant
    Categorie "1" -- "0..*" Formation : regroupe
    Formation "1" -- "0..*" Session : planifiée en
    Formateur "1" -- "0..*" Session : anime
    Apprenant "1" -- "0..*" Inscription : effectue
    Session "1" -- "0..*" Inscription : compte
```

---

## 1. Dictionnaire de données

**Légende**

| Nature | Signification |
|---|---|
| **E** | Élémentaire : donnée saisie et stockée |
| **C** | Calculée : obtenue à partir d'autres rubriques (**non stockée**) |

| Type | Signification |
|---|---|
| **AN(n)** | Alphanumérique, longueur max *n* |
| **N(n)** | Numérique entier sur *n* chiffres |
| **N(n,d)** | Numérique décimal, *d* chiffres après la virgule |
| **D** | Date (JJ/MM/AAAA) |
| **B** | Booléen (vrai / faux) |
| **T** | Texte long |

### 1.1 Rubriques élémentaires

| Code rubrique | Libellé | Nature | Type | Exemple | Contrainte | Entité |
|---|---|---|---|---|---|---|
| id_utilisateur | Identifiant de l'utilisateur | E | N(6) | 7 | Identifiant, auto-incrémenté | UTILISATEUR |
| nom_utilisateur | Nom | E | AN(50) | Dupont | Obligatoire | UTILISATEUR |
| prenom_utilisateur | Prénom | E | AN(50) | Léa | Obligatoire | UTILISATEUR |
| email_utilisateur | Adresse email (identifiant de connexion) | E | AN(150) | lea.dupont@mail.fr | Obligatoire, unique, format email | UTILISATEUR |
| mot_de_passe | Mot de passe haché | E | AN(255) | $scrypt$a1f9… | Obligatoire, stocké haché (jamais en clair) | UTILISATEUR |
| role_utilisateur | Rôle dans l'application | E | AN(20) | apprenant | Obligatoire, ∈ {admin, formateur, apprenant} | UTILISATEUR |
| specialite | Domaine de compétence du formateur | E | AN(100) | Développement Web | Obligatoire | FORMATEUR |
| type_apprenant | Type d'apprenant | E | AN(15) | salarie | Obligatoire, ∈ {particulier, salarie} | APPRENANT |
| entreprise | Nom de l'entreprise de l'apprenant | E | AN(100) | Acme Industrie | Obligatoire si type_apprenant = salarie, vide sinon | APPRENANT |
| id_categorie | Identifiant de la catégorie | E | N(4) | 2 | Identifiant, auto-incrémenté | CATEGORIE |
| libelle_categorie | Nom de la catégorie | E | AN(50) | Bureautique | Obligatoire, unique | CATEGORIE |
| id_formation | Identifiant de la formation | E | N(6) | 12 | Identifiant, auto-incrémenté | FORMATION |
| titre_formation | Intitulé de la formation | E | AN(150) | Excel perfectionnement | Obligatoire | FORMATION |
| description_formation | Programme / description | E | T | Tableaux croisés, macros… | Facultatif | FORMATION |
| duree_formation | Durée en heures | E | N(4) | 21 | Obligatoire, > 0 | FORMATION |
| id_session | Identifiant de la session | E | N(6) | 101 | Identifiant, auto-incrémenté | SESSION |
| date_debut_session | Date de début | E | D | 12/01/2027 | Obligatoire | SESSION |
| date_fin_session | Date de fin | E | D | 14/01/2027 | Obligatoire, ≥ date_debut_session | SESSION |
| nb_places | Nombre de places maximum | E | N(3) | 12 | Obligatoire, > 0 | SESSION |
| statut_session | État de la session | E | AN(20) | ouverte | Obligatoire, ∈ {planifiee, ouverte, en_cours, terminee, annulee} | SESSION |
| id_inscription | Identifiant de l'inscription | E | N(8) | 5004 | Identifiant, auto-incrémenté | INSCRIPTION |
| date_inscription | Date de l'inscription | E | D | 02/12/2026 | Obligatoire, par défaut = date du jour | INSCRIPTION |
| statut_inscription | État de l'inscription | E | AN(20) | inscrit | Obligatoire, ∈ {inscrit, annulee, abandon, terminee} | INSCRIPTION |
| present | Apprenant présent à la session | E | B | vrai | Par défaut faux | INSCRIPTION |
| note | Note d'évaluation finale | E | N(4,2) | 15.50 | Facultatif, entre 0 et 20 | INSCRIPTION |
| validee | Formation validée par l'apprenant | E | B | vrai | Par défaut faux | INSCRIPTION |

### 1.2 Rubriques calculées (non stockées)

| Code rubrique | Libellé | Nature | Type | Exemple | Règle de calcul | Entité concernée |
|---|---|---|---|---|---|---|
| nb_inscrits | Nombre d'inscrits actifs | C | N(3) | 10 | Nombre d'INSCRIPTION de la session dont statut_inscription ≠ annulee | SESSION |
| places_restantes | Places disponibles | C | N(3) | 2 | nb_places − nb_inscrits | SESSION |
| session_complete | Session complète | C | B | faux | places_restantes = 0 | SESSION |
| duree_jours | Durée de la session en jours | C | N(3) | 3 | date_fin_session − date_debut_session + 1 | SESSION |
| taux_remplissage | Taux de remplissage (%) | C | N(5,2) | 83.33 | nb_inscrits ÷ nb_places × 100 | SESSION |
| taux_reussite | Taux de réussite (%) | C | N(5,2) | 90.00 | nb inscriptions validee = vrai ÷ nb_inscrits × 100 | SESSION |
| numero_attestation | Numéro de l'attestation | C | AN(20) | ATT-2027-5004 | « ATT- » + année de date_fin_session + « - » + id_inscription (seulement si validee = vrai) | INSCRIPTION |

> Les rubriques calculées n'apparaissent **ni dans le MCD ni dans la base** : elles sont obtenues par requête SQL (`COUNT`, `SUM`…) ou par le code métier.
> L'**attestation** n'est plus stockée : c'est une page HTML générée par le moteur de templates du micro-framework à partir de l'inscription, de la session, de la formation et de l'apprenant.

---

## 2. Dépendances fonctionnelles

### Règle n°1 — DF dues aux identifiants de référence (clé ──> propriété non clé)

```
id_utilisateur ──> nom_utilisateur, prenom_utilisateur, email_utilisateur,
                   mot_de_passe, role_utilisateur
id_utilisateur ──> specialite                  (si l'utilisateur est un formateur)
id_utilisateur ──> type_apprenant, entreprise  (si l'utilisateur est un apprenant)
id_categorie   ──> libelle_categorie
id_formation   ──> titre_formation, description_formation, duree_formation
id_session     ──> date_debut_session, date_fin_session, nb_places, statut_session
id_inscription ──> date_inscription, statut_inscription, present, note, validee
```

> Formateur et Apprenant **héritent** de l'identifiant de Utilisateur : un formateur est identifié par son `id_utilisateur`.

### Règle n°2 — DF dues aux relations père/fils, cardinalité maximale = 1 (identifiant1 ──> identifiant2)

```
id_formation   ──> id_categorie   (une formation est regroupée dans UNE catégorie)
id_session     ──> id_formation   (une session est la planification d'UNE formation)
id_session     ──> id_formateur   (une session est animée par UN formateur)
id_inscription ──> id_apprenant   (une inscription est effectuée par UN apprenant)
id_inscription ──> id_session     (une inscription concerne UNE session)
```

### Règle n°3 — DF liées aux associations porteuses de propriétés (clé1, clé2 ──> attribut non clé)

Dans l'UML, Inscription est une **classe à part entière** (elle a son propre `id`), elle devient donc une **entité** et non une association porteuse. Il reste une DF « à clé double » :

```
id_apprenant, id_session ──> id_inscription
```

→ Un apprenant ne peut avoir **qu'une seule** inscription par session (RG06). Ce couple est une **clé candidate** de INSCRIPTION : contrainte `UNIQUE (id_apprenant, id_session)` en base.

> 💡 Variante possible : supprimer `id_inscription` et modéliser S'INSCRIRE comme une **association porteuse** entre APPRENANT et SESSION. On aurait alors la règle 3 classique :
> `id_apprenant, id_session ──> date_inscription, statut_inscription, present, note, validee`

### Vérification de la normalisation

- **1FN** : toutes les rubriques sont atomiques.
- **2FN** : chaque propriété dépend de **toute** la clé.
- **3FN** : pas de dépendance transitive : `libelle_categorie` dépend de `id_categorie` et non directement de `id_formation`, d'où une entité CATEGORIE séparée.

→ Le modèle est en **3ᵉ forme normale**.

---

## 3. MCD (Merise)

### 3.1 Passage UML → Merise

| UML | Merise |
|---|---|
| Classe | Entité |
| Attribut | Propriété |
| `id` | Identifiant (souligné) |
| Héritage (Formateur, Apprenant ◁ Utilisateur) | **Spécialisation** : sous-types d'UTILISATEUR, qui partagent son identifiant |
| Association `1 — 0..*` | Association binaire **(1,1) — (0,n)** |

> ⚠️ Attention au **sens de lecture** : en UML la multiplicité est écrite du côté **opposé**, en Merise la cardinalité est écrite **du côté de l'entité concernée**.
> UML : `Categorie "1" — "0..*" Formation` → Merise : FORMATION **(1,1)** — REGROUPER — **(0,n)** CATEGORIE.

### 3.2 Entités

| Entité | Identifiant | Propriétés |
|---|---|---|
| UTILISATEUR | <u>id_utilisateur</u> | nom_utilisateur, prenom_utilisateur, email_utilisateur, mot_de_passe, role_utilisateur |
| FORMATEUR _(sous-type de UTILISATEUR)_ | <u>id_utilisateur</u> (hérité) | specialite |
| APPRENANT _(sous-type de UTILISATEUR)_ | <u>id_utilisateur</u> (hérité) | type_apprenant, entreprise |
| CATEGORIE | <u>id_categorie</u> | libelle_categorie |
| FORMATION | <u>id_formation</u> | titre_formation, description_formation, duree_formation |
| SESSION | <u>id_session</u> | date_debut_session, date_fin_session, nb_places, statut_session |
| INSCRIPTION | <u>id_inscription</u> | date_inscription, statut_inscription, present, note, validee |

**Contrainte de spécialisation : exclusion (X).** Un utilisateur est **soit** formateur, **soit** apprenant, jamais les deux. Elle n'est pas totale, car un administrateur n'est ni l'un ni l'autre.

### 3.3 Associations et cardinalités

| Association | Entité 1 (card.) | Entité 2 (card.) | Lecture |
|---|---|---|---|
| REGROUPER | FORMATION **(1,1)** | CATEGORIE **(0,n)** | Une formation appartient à une seule catégorie ; une catégorie regroupe 0 ou plusieurs formations |
| PLANIFIER | SESSION **(1,1)** | FORMATION **(0,n)** | Une session est la planification d'une seule formation ; une formation est planifiée en 0 ou plusieurs sessions |
| ANIMER | SESSION **(1,1)** | FORMATEUR **(0,n)** | Une session est animée par un seul formateur ; un formateur anime 0 ou plusieurs sessions |
| EFFECTUER | INSCRIPTION **(1,1)** | APPRENANT **(0,n)** | Une inscription est effectuée par un seul apprenant ; un apprenant effectue 0 ou plusieurs inscriptions |
| COMPTER | INSCRIPTION **(1,1)** | SESSION **(0,n)** | Une inscription concerne une seule session ; une session compte 0 ou plusieurs inscriptions |

> Aucune association ne porte de propriété : toutes les données sont dans les entités.

### 3.4 Schéma du MCD

```mermaid
flowchart TB
    UTI["<b>UTILISATEUR</b><hr/><u>id_utilisateur</u><br/>nom_utilisateur<br/>prenom_utilisateur<br/>email_utilisateur<br/>mot_de_passe<br/>role_utilisateur"]
    FMT["<b>FORMATEUR</b><hr/>specialite"]
    APP["<b>APPRENANT</b><hr/>type_apprenant<br/>entreprise"]
    SPE{"X"}

    CAT["<b>CATEGORIE</b><hr/><u>id_categorie</u><br/>libelle_categorie"]
    FOR["<b>FORMATION</b><hr/><u>id_formation</u><br/>titre_formation<br/>description_formation<br/>duree_formation"]
    SES["<b>SESSION</b><hr/><u>id_session</u><br/>date_debut_session<br/>date_fin_session<br/>nb_places<br/>statut_session"]
    INS["<b>INSCRIPTION</b><hr/><u>id_inscription</u><br/>date_inscription<br/>statut_inscription<br/>present<br/>note<br/>validee"]

    a1(["REGROUPER"])
    a2(["PLANIFIER"])
    a3(["ANIMER"])
    a4(["EFFECTUER"])
    a5(["COMPTER"])

    FMT --> SPE
    APP --> SPE
    SPE --> UTI

    FOR ---|"1,1"| a1 ---|"0,n"| CAT
    SES ---|"1,1"| a2 ---|"0,n"| FOR
    SES ---|"1,1"| a3 ---|"0,n"| FMT
    INS ---|"1,1"| a4 ---|"0,n"| APP
    INS ---|"1,1"| a5 ---|"0,n"| SES
```

> Pour le dossier final, redessinez ce MCD dans **Looping** (logiciel gratuit), qui gère la spécialisation et génère ensuite le MLD et le script SQL.

---

## 4. MLD (Modèle Logique de Données)

### 4.1 Règles de passage MCD → MLD appliquées

| Règle | Application dans SkillUp |
|---|---|
| **1. Chaque entité devient une table**, son identifiant devient la clé primaire | UTILISATEUR, CATEGORIE, FORMATION, SESSION, INSCRIPTION |
| **2. Association (1,1) — (0,n)** : la clé de l'entité côté (0,n) migre comme **clé étrangère** dans la table côté (1,1) | REGROUPER → `id_categorie` dans FORMATION ; PLANIFIER → `id_formation` dans SESSION ; ANIMER → `id_formateur` dans SESSION ; EFFECTUER → `id_apprenant` dans INSCRIPTION ; COMPTER → `id_session` dans INSCRIPTION |
| **3. Spécialisation** : chaque sous-type devient une table dont la clé primaire est **aussi** une clé étrangère vers le sur-type | FORMATEUR(`id_utilisateur`) et APPRENANT(`id_utilisateur`) → UTILISATEUR |

### 4.2 Schéma relationnel

Notation : <u>clé primaire</u> soulignée, **#** = clé étrangère.

- **UTILISATEUR** (<u>id_utilisateur</u>, nom_utilisateur, prenom_utilisateur, email_utilisateur, mot_de_passe, role_utilisateur)
- **FORMATEUR** (<u>#id_utilisateur</u>, specialite)
- **APPRENANT** (<u>#id_utilisateur</u>, type_apprenant, entreprise)
- **CATEGORIE** (<u>id_categorie</u>, libelle_categorie)
- **FORMATION** (<u>id_formation</u>, titre_formation, description_formation, duree_formation, #id_categorie)
- **SESSION** (<u>id_session</u>, date_debut_session, date_fin_session, nb_places, statut_session, #id_formation, #id_formateur)
- **INSCRIPTION** (<u>id_inscription</u>, date_inscription, statut_inscription, present, note, validee, #id_apprenant, #id_session)

### 4.3 Clés étrangères

| Table | Clé étrangère | Référence | En cas de suppression du parent |
|---|---|---|---|
| FORMATEUR | id_utilisateur | UTILISATEUR(id_utilisateur) | CASCADE : le compte supprimé emporte le profil formateur |
| APPRENANT | id_utilisateur | UTILISATEUR(id_utilisateur) | CASCADE |
| FORMATION | id_categorie | CATEGORIE(id_categorie) | RESTRICT : on ne supprime pas une catégorie utilisée |
| SESSION | id_formation | FORMATION(id_formation) | RESTRICT : RG10 |
| SESSION | id_formateur | FORMATEUR(id_utilisateur) | RESTRICT : on ne supprime pas un formateur qui a des sessions |
| INSCRIPTION | id_apprenant | APPRENANT(id_utilisateur) | RESTRICT : on garde le parcours |
| INSCRIPTION | id_session | SESSION(id_session) | CASCADE : une session supprimée emporte ses inscriptions |

### 4.4 Contraintes d'intégrité

| Contrainte | Table | Règle |
|---|---|---|
| `UNIQUE (email_utilisateur)` | UTILISATEUR | — |
| `CHECK (role_utilisateur IN ('admin','formateur','apprenant'))` | UTILISATEUR | RG11 |
| `CHECK (type_apprenant IN ('particulier','salarie'))` | APPRENANT | — |
| `CHECK` entreprise renseignée si et seulement si salarié | APPRENANT | — |
| `UNIQUE (libelle_categorie)` | CATEGORIE | — |
| `CHECK (duree_formation > 0)` | FORMATION | — |
| `CHECK (date_fin_session >= date_debut_session)` | SESSION | RG08 |
| `CHECK (nb_places > 0)` | SESSION | RG05 |
| `CHECK (statut_session IN (...))` | SESSION | — |
| `UNIQUE (id_apprenant, id_session)` | INSCRIPTION | RG06 |
| `CHECK (note IS NULL OR note BETWEEN 0 AND 20)` | INSCRIPTION | — |
| Un utilisateur n'est pas à la fois formateur et apprenant (exclusion X) | code métier | — |
| Places restantes > 0 avant l'inscription | code métier | RG05 |
| Inscription seulement si la session est « ouverte » | code métier | RG07 |

> Script SQL correspondant : [backend/database/schema.sql](../backend/database/schema.sql)
> Données fictives de démonstration : [backend/database/seed.sql](../backend/database/seed.sql)

---

## 5. Règles de gestion liées au modèle

| Code | Règle | Où elle est garantie |
|---|---|---|
| RG05 | Le nombre d'inscrits ne dépasse pas nb_places | Code métier, avant l'inscription |
| RG06 | Un apprenant ne s'inscrit qu'une fois à une même session | `UNIQUE (id_apprenant, id_session)` |
| RG07 | On ne s'inscrit qu'à une session au statut « ouverte » | Code métier |
| RG08 | date_fin_session ≥ date_debut_session | `CHECK` en base |
| RG09 | Une attestation n'est générée que si validee = vrai | Code métier (contrôleur de l'attestation) |
| RG10 | Une formation qui a des sessions ne peut pas être supprimée | `ON DELETE RESTRICT` sur la clé étrangère de SESSION |
| RG11 | Chaque utilisateur a un rôle ∈ {admin, formateur, apprenant} | `CHECK` en base |

---

## 6. Remarques sur le modèle (points à savoir justifier)

| Point | Constat | Justification / évolution |
|---|---|---|
| `present` dans Inscription | Une seule valeur pour toute la session | Suffisant pour le MVP. Évolution : une classe Presence (un enregistrement par jour) |
| `specialite` en texte | Ne permet pas de vérifier automatiquement la compétence du formateur | Acceptable. Évolution : relier Formateur à Categorie |
| `entreprise` en texte | Un même nom peut être saisi de plusieurs façons | Acceptable. Évolution : une classe Entreprise |
| `role` + héritage | Le rôle est en partie redondant avec le sous-type | Nécessaire pour l'**admin**, qui n'a pas de sous-type |
| `motDePasse` | — | Toujours stocké **haché** (`crypto.scrypt`) |
| Attestation non stockée | Pas d'historique des dates de délivrance | Évite la redondance. La date de délivrance = date de fin de session |

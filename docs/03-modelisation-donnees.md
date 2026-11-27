# SkillUp — Modélisation des données

> Dictionnaire de données · Dépendances fonctionnelles · MCD
> Établis à partir du **diagramme de classes UML du groupe** (9 classes : Utilisateur, Formateur, Apprenant, Categorie, Formation, Session, Inscription, Attestation).

---

## 0. Rappel du diagramme de classes (source)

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
        -telephone: String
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
        -prix: float
        -archivee: boolean
    }
    class Session {
        -id: int
        -dateDebut: Date
        -dateFin: Date
        -lieu: String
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
    class Attestation {
        -id: int
        -numero: String
        -dateDelivrance: Date
    }

    Utilisateur <|-- Formateur
    Utilisateur <|-- Apprenant
    Categorie "1" -- "0..*" Formation : regroupe
    Formation "1" -- "0..*" Session : planifiée en
    Formateur "1" -- "0..*" Session : anime
    Apprenant "1" -- "0..*" Inscription : effectue
    Session "1" -- "0..*" Inscription : compte
    Inscription "1" -- "0..1" Attestation : donne droit à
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
| telephone | Téléphone de l'apprenant | E | AN(15) | 0698765432 | Facultatif, 10 chiffres | APPRENANT |
| type_apprenant | Type d'apprenant | E | AN(15) | salarie | Obligatoire, ∈ {particulier, salarie} | APPRENANT |
| entreprise | Nom de l'entreprise de l'apprenant | E | AN(100) | Acme Industrie | Obligatoire si type_apprenant = salarie, vide sinon | APPRENANT |
| id_categorie | Identifiant de la catégorie | E | N(4) | 2 | Identifiant, auto-incrémenté | CATEGORIE |
| libelle_categorie | Nom de la catégorie | E | AN(50) | Bureautique | Obligatoire, unique | CATEGORIE |
| id_formation | Identifiant de la formation | E | N(6) | 12 | Identifiant, auto-incrémenté | FORMATION |
| titre_formation | Intitulé de la formation | E | AN(150) | Excel perfectionnement | Obligatoire | FORMATION |
| description_formation | Programme / description | E | T | Tableaux croisés, macros… | Facultatif | FORMATION |
| duree_formation | Durée en heures | E | N(4) | 21 | Obligatoire, > 0 | FORMATION |
| prix_formation | Prix HT par apprenant (€) | E | N(8,2) | 890.00 | Obligatoire, ≥ 0 | FORMATION |
| formation_archivee | Formation retirée du catalogue | E | B | faux | Par défaut faux | FORMATION |
| id_session | Identifiant de la session | E | N(6) | 101 | Identifiant, auto-incrémenté | SESSION |
| date_debut_session | Date de début | E | D | 12/01/2027 | Obligatoire | SESSION |
| date_fin_session | Date de fin | E | D | 14/01/2027 | Obligatoire, ≥ date_debut_session | SESSION |
| lieu_session | Lieu (salle ou « Distanciel ») | E | AN(100) | Salle B – Lille | Obligatoire | SESSION |
| nb_places | Nombre de places maximum | E | N(3) | 12 | Obligatoire, > 0 | SESSION |
| statut_session | État de la session | E | AN(20) | ouverte | Obligatoire, ∈ {planifiee, ouverte, en_cours, terminee, annulee} | SESSION |
| id_inscription | Identifiant de l'inscription | E | N(8) | 5004 | Identifiant, auto-incrémenté | INSCRIPTION |
| date_inscription | Date de l'inscription | E | D | 02/12/2026 | Obligatoire, par défaut = date du jour | INSCRIPTION |
| statut_inscription | État de l'inscription | E | AN(20) | inscrit | Obligatoire, ∈ {inscrit, annulee, abandon, terminee} | INSCRIPTION |
| present | Apprenant présent à la session | E | B | vrai | Par défaut faux | INSCRIPTION |
| note | Note d'évaluation finale | E | N(4,2) | 15.50 | Facultatif, entre 0 et 20 | INSCRIPTION |
| validee | Formation validée par l'apprenant | E | B | vrai | Par défaut faux | INSCRIPTION |
| id_attestation | Identifiant de l'attestation | E | N(8) | 300 | Identifiant, auto-incrémenté | ATTESTATION |
| numero_attestation | Numéro officiel de l'attestation | E | AN(20) | ATT-2027-0042 | Obligatoire, unique | ATTESTATION |
| date_delivrance | Date de délivrance | E | D | 15/01/2027 | Obligatoire, ≥ date_fin_session | ATTESTATION |

### 1.2 Rubriques calculées (non stockées)

| Code rubrique | Libellé | Nature | Type | Exemple | Règle de calcul | Entité concernée |
|---|---|---|---|---|---|---|
| nb_inscrits | Nombre d'inscrits actifs | C | N(3) | 10 | Nombre d'INSCRIPTION de la session dont statut_inscription ≠ annulee | SESSION |
| places_restantes | Places disponibles | C | N(3) | 2 | nb_places − nb_inscrits | SESSION |
| session_complete | Session complète | C | B | faux | places_restantes = 0 | SESSION |
| duree_jours | Durée de la session en jours | C | N(3) | 3 | date_fin_session − date_debut_session + 1 | SESSION |
| taux_remplissage | Taux de remplissage (%) | C | N(5,2) | 83.33 | nb_inscrits ÷ nb_places × 100 | SESSION |
| taux_reussite | Taux de réussite (%) | C | N(5,2) | 90.00 | nb inscriptions validee = vrai ÷ nb_inscrits × 100 | SESSION |
| ca_session | Chiffre d'affaires de la session (€) | C | N(10,2) | 8900.00 | nb_inscrits × prix_formation | SESSION |

> Les rubriques calculées n'apparaissent **ni dans le MCD ni dans la base** : elles sont obtenues par requête SQL (`COUNT`, `SUM`…) ou par le code métier.

---

## 2. Dépendances fonctionnelles

### Règle n°1 — DF dues aux identifiants de référence (clé ──> propriété non clé)

```
id_utilisateur ──> nom_utilisateur, prenom_utilisateur, email_utilisateur,
                   mot_de_passe, role_utilisateur
id_utilisateur ──> specialite                              (si l'utilisateur est un formateur)
id_utilisateur ──> telephone, type_apprenant, entreprise   (si l'utilisateur est un apprenant)
id_categorie   ──> libelle_categorie
id_formation   ──> titre_formation, description_formation, duree_formation,
                   prix_formation, formation_archivee
id_session     ──> date_debut_session, date_fin_session, lieu_session,
                   nb_places, statut_session
id_inscription ──> date_inscription, statut_inscription, present, note, validee
id_attestation ──> numero_attestation, date_delivrance
```

> Formateur et Apprenant **héritent** de l'identifiant de Utilisateur : un formateur est identifié par son `id_utilisateur`.

### Règle n°2 — DF dues aux relations père/fils, cardinalité maximale = 1 (identifiant1 ──> identifiant2)

```
id_formation   ──> id_categorie      (une formation est regroupée dans UNE catégorie)
id_session     ──> id_formation      (une session est la planification d'UNE formation)
id_session     ──> id_formateur      (une session est animée par UN formateur)
id_inscription ──> id_apprenant      (une inscription est effectuée par UN apprenant)
id_inscription ──> id_session        (une inscription concerne UNE session)
id_attestation ──> id_inscription    (une attestation correspond à UNE inscription)
```

### Règle n°3 — DF liées aux associations porteuses de propriétés (clé1, clé2 ──> attribut non clé)

Dans votre UML, Inscription est une **classe à part entière** (elle a son propre `id`), elle devient donc une **entité** et non une association porteuse. Il reste cependant une DF « à clé double » à garder :

```
id_apprenant, id_session ──> id_inscription
```

→ Un apprenant ne peut avoir **qu'une seule** inscription par session (RG06). Ce couple est une **clé candidate** de INSCRIPTION (contrainte `UNIQUE (id_apprenant, id_session)` en base).

> 💡 Variante possible (à présenter au prof si demandé) : supprimer `id_inscription` et modéliser S'INSCRIRE comme une **association porteuse** entre APPRENANT et SESSION. On aurait alors la règle 3 classique :
> `id_apprenant, id_session ──> date_inscription, statut_inscription, present, note, validee`

### Vérification de la normalisation

- **1FN** : toutes les rubriques sont atomiques (une seule valeur par case).
- **2FN** : chaque propriété dépend de **toute** la clé (les clés sont simples, sauf la clé candidate de la règle 3).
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
| Association avec multiplicités `1 — 0..*` | Association binaire **(1,1) — (0,n)** |
| Association `1 — 0..1` | Association **(1,1) — (0,1)** |

> ⚠️ Attention au **sens de lecture** : en UML la multiplicité est écrite du côté **opposé**, en Merise la cardinalité est écrite **du côté de l'entité concernée**.
> UML : `Categorie "1" — "0..*" Formation` → Merise : FORMATION **(1,1)** — REGROUPER — **(0,n)** CATEGORIE.

### 3.2 Entités

| Entité | Identifiant | Propriétés |
|---|---|---|
| UTILISATEUR | <u>id_utilisateur</u> | nom_utilisateur, prenom_utilisateur, email_utilisateur, mot_de_passe, role_utilisateur |
| FORMATEUR _(sous-type de UTILISATEUR)_ | <u>id_utilisateur</u> (hérité) | specialite |
| APPRENANT _(sous-type de UTILISATEUR)_ | <u>id_utilisateur</u> (hérité) | telephone, type_apprenant, entreprise |
| CATEGORIE | <u>id_categorie</u> | libelle_categorie |
| FORMATION | <u>id_formation</u> | titre_formation, description_formation, duree_formation, prix_formation, formation_archivee |
| SESSION | <u>id_session</u> | date_debut_session, date_fin_session, lieu_session, nb_places, statut_session |
| INSCRIPTION | <u>id_inscription</u> | date_inscription, statut_inscription, present, note, validee |
| ATTESTATION | <u>id_attestation</u> | numero_attestation, date_delivrance |

**Contrainte de spécialisation : exclusion (X).** Un utilisateur est **soit** formateur, **soit** apprenant, **jamais les deux**. Elle n'est pas totale, car un administrateur n'est ni l'un ni l'autre.

### 3.3 Associations et cardinalités

| Association | Entité 1 (card.) | Entité 2 (card.) | Lecture |
|---|---|---|---|
| REGROUPER | FORMATION **(1,1)** | CATEGORIE **(0,n)** | Une formation appartient à une seule catégorie ; une catégorie regroupe 0 ou plusieurs formations |
| PLANIFIER | SESSION **(1,1)** | FORMATION **(0,n)** | Une session est la planification d'une seule formation ; une formation est planifiée en 0 ou plusieurs sessions |
| ANIMER | SESSION **(1,1)** | FORMATEUR **(0,n)** | Une session est animée par un seul formateur ; un formateur anime 0 ou plusieurs sessions |
| EFFECTUER | INSCRIPTION **(1,1)** | APPRENANT **(0,n)** | Une inscription est effectuée par un seul apprenant ; un apprenant effectue 0 ou plusieurs inscriptions |
| COMPTER | INSCRIPTION **(1,1)** | SESSION **(0,n)** | Une inscription concerne une seule session ; une session compte 0 ou plusieurs inscriptions |
| DONNER_DROIT | ATTESTATION **(1,1)** | INSCRIPTION **(0,1)** | Une attestation correspond à une seule inscription ; une inscription donne droit à 0 ou 1 attestation |

> Aucune association ne porte de propriété : toutes les données sont dans les entités.

### 3.4 Schéma du MCD

```mermaid
flowchart TB
    UTI["<b>UTILISATEUR</b><hr/><u>id_utilisateur</u><br/>nom_utilisateur<br/>prenom_utilisateur<br/>email_utilisateur<br/>mot_de_passe<br/>role_utilisateur"]
    FMT["<b>FORMATEUR</b><hr/>specialite"]
    APP["<b>APPRENANT</b><hr/>telephone<br/>type_apprenant<br/>entreprise"]
    SPE{"X"}

    CAT["<b>CATEGORIE</b><hr/><u>id_categorie</u><br/>libelle_categorie"]
    FOR["<b>FORMATION</b><hr/><u>id_formation</u><br/>titre_formation<br/>description_formation<br/>duree_formation<br/>prix_formation<br/>formation_archivee"]
    SES["<b>SESSION</b><hr/><u>id_session</u><br/>date_debut_session<br/>date_fin_session<br/>lieu_session<br/>nb_places<br/>statut_session"]
    INS["<b>INSCRIPTION</b><hr/><u>id_inscription</u><br/>date_inscription<br/>statut_inscription<br/>present<br/>note<br/>validee"]
    ATT["<b>ATTESTATION</b><hr/><u>id_attestation</u><br/>numero_attestation<br/>date_delivrance"]

    a1(["REGROUPER"])
    a2(["PLANIFIER"])
    a3(["ANIMER"])
    a4(["EFFECTUER"])
    a5(["COMPTER"])
    a6(["DONNER_DROIT"])

    FMT --> SPE
    APP --> SPE
    SPE --> UTI

    FOR ---|"1,1"| a1 ---|"0,n"| CAT
    SES ---|"1,1"| a2 ---|"0,n"| FOR
    SES ---|"1,1"| a3 ---|"0,n"| FMT
    INS ---|"1,1"| a4 ---|"0,n"| APP
    INS ---|"1,1"| a5 ---|"0,n"| SES
    ATT ---|"1,1"| a6 ---|"0,1"| INS
```

> Pour le dossier final, redessinez ce MCD dans **Looping** (logiciel gratuit), qui gère la spécialisation et génère ensuite le MLD et le script SQL.

---

## 4. Remarques sur le diagramme UML (points à justifier ou à faire évoluer)

| Point | Constat | Proposition |
|---|---|---|
| `present` dans Inscription | Une seule valeur pour toute la session : on ne sait pas quels jours l'apprenant était absent | Acceptable pour le MVP. Évolution : une classe Presence (un enregistrement par jour) |
| `specialite` en String | Ne permet pas de vérifier automatiquement qu'un formateur sait animer une formation (RG04) | Acceptable. Évolution : relier Formateur à Categorie (`0..*`) |
| `entreprise` en String | Le même nom d'entreprise peut être saisi de plusieurs façons (« Acme » ≠ « ACME ») | Acceptable. Évolution : une classe Entreprise |
| `role` + héritage | Le rôle est en partie redondant avec le sous-type, mais il reste nécessaire pour l'**admin**, qui n'a pas de sous-type | À garder, et à justifier à l'oral |
| `motDePasse` | Le nom laisse penser qu'il est stocké en clair | Le stocker **haché** (`crypto.scrypt`) |

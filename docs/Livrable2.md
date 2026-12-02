# CAR-HMS — Livrable 2 — Domaine

Système de gestion des événements de randonnée du Cairn

| Information | Détail |
| --- | --- |
| Équipe | Groupe 11 |
| Cours | SEG 3502 — Architecture et conception de logiciels, automne 2026 |
| Professeur | Kalonji Kalala |
| Assistant d’enseignement | Mohamed Oussama El Malki |
| Date de remise | 4 décembre 2026 |

| Membre | Numéro étudiant | Identifiant GitHub |
| --- | --- | --- |
| Joseph Daher | 300361164 | Josephd069 |
| Eric Albert | 300353640 | EricAlbert87 |

[Dépôt GitHub de l’équipe](https://github.com/EricAlbert87/CAR-HMS-Livrable2)

## 2. Sommaire exécutif

Ce rapport présente la conception tactique et l'implémentation initiale de CAR-HMS à l'équipe de développement, aux responsables du Club de randonnée Cairn et à l'équipe enseignante. Il rassemble les décisions de conception, les diagrammes des sept sous-domaines et des neuf cas d'utilisation, ainsi que les résultats des contrats Cucumber.

## 3. Description de l'équipe et des rôles

| Membre | Responsabilités indiquées dans le brouillon |
| --- | --- |
| Eric Albert | Analyse des exigences, conception des sous-domaines des randonnées, des membres et des sentiers, réalisation d'une partie des diagrammes de séquence, implémentation et révision des tests |
| Joseph Daher | Conception des sous-domaines des inscriptions, de l'identité, des notifications et des rapports, réalisation des autres diagrammes de séquence, implémentation et révision des tests |

## 4. Hypothèses et décisions de conception

Les hypothèses du premier livrable ont été réexaminées afin de soutenir la conception tactique du système. Les décisions suivantes expliquent l'organisation du domaine, les règles métier et les choix techniques retenus.

### 4.1 Organisation du domaine

#### D01 — Séparation en sept sous-domaines

Le système CAR-HMS est divisé en sept sous-domaines : gestion des randonnées, gestion des inscriptions, gestion des membres, gestion des sentiers, notifications, identité et accès, et production des rapports.

Cette séparation permet d'isoler les responsabilités métier et de faciliter la maintenance du système. Chaque sous-domaine expose ses fonctionnalités à travers une façade ou un service d'accès.

#### D02 — Définition des agrégats principaux

Les entités Hike, Registration et Member constituent les racines de trois agrégats distincts.

Chaque agrégat possède sa propre identité et ses propres règles métier. Les références entre les agrégats utilisent des identifiants, comme hikeId, hikerId et organizerId, plutôt que des associations directes entre objets.

Cette approche réduit les dépendances entre les agrégats et facilite leur évolution indépendante.

#### D03 — Représentation des sentiers

Les sentiers sont représentés par l'entité Trail, identifiée par un identifiant de type String provenant des informations publiées par la CCN.

Le système ne permet pas au club de créer ou de modifier des sentiers. Les informations sont consultées au moyen de l'interface TrailRepository.

#### D04 — Gestion des certifications

La certification d'un organisateur est représentée par l'objet-valeur OrganizerCertificate, associé à l'entité Member.

Une certification contient son numéro, sa date de délivrance, sa date d'expiration et le niveau maximal de difficulté autorisé.

Un membre peut posséder zéro ou une certification dans le modèle actuel.

### 4.2 Règles métier

#### D05 — Représentation des niveaux et des statuts

Les niveaux d'habileté, les difficultés des sentiers, les statuts des randonnées et les statuts des inscriptions sont représentés par des énumérations Kotlin.

Les statuts des randonnées sont OPEN, FULL, CLOSED, CANCELLED et COMPLETED.

Les statuts des inscriptions sont CONFIRMED, WAITLISTED et CANCELLED.

Cette représentation limite les valeurs possibles et simplifie les règles de validation.

#### D06 — Vérification de la difficulté

Le système établit une correspondance entre les niveaux d'habileté et les difficultés des sentiers.

| Niveau du randonneur | Difficulté correspondante |
| --- | --- |
| Débutant | Facile |
| Intermédiaire | Modéré |
| Avancé | Difficile |
| Expert | Très difficile |

Un randonneur peut s'inscrire à une randonnée dont la difficulté est inférieure ou égale à son niveau, ou supérieure d'au maximum un niveau.

La règle est représentée dans le code par une comparaison entre les niveaux des énumérations SkillLevel et TrailDifficulty.

#### D07 — Gestion des inscriptions et des listes d'attente

Chaque inscription possède un identifiant, un randonneur, une randonnée, un horodatage et un statut.

Lorsqu'une randonnée atteint sa capacité maximale, les inscriptions suivantes sont placées en liste d'attente.

Les inscriptions en attente sont classées selon leur heure d'enregistrement. En cas d'égalité, leur identifiant permet d'établir un ordre déterministe.

Lorsqu'une place se libère, le premier randonneur en attente est automatiquement promu.

#### D08 — Consultation des randonnées complètes

Les randonnées complètes restent visibles avant leur date limite d'inscription afin de permettre aux randonneurs de rejoindre la liste d'attente.

La requête de consultation possède un paramètre includeFull qui contrôle l'affichage de ces randonnées.

#### D09 — Cycle de vie des randonnées

Les randonnées possèdent cinq statuts :

OPEN : randonnée ouverte aux inscriptions.

FULL : capacité maximale atteinte.

CLOSED : date limite d'inscription atteinte.

CANCELLED : randonnée annulée avant son départ.

COMPLETED : randonnée considérée comme terminée.

Les changements de statut sont contrôlés par la façade HikeFacade.

#### D10 — Identification des transitions automatiques

Les opérations déclenchées automatiquement sont attribuées à un acteur technique nommé SYSTEM.

Chaque événement de changement d'état contient l'identifiant de l'agrégat concerné, l'identifiant de l'auteur et la date de l'événement.

#### D11 — Conditions de création d'une randonnée

Un organisateur peut créer une randonnée seulement s'il possède les autorisations nécessaires, une adhésion active et une certification valable à la date prévue.

Le sentier doit être autorisé à la randonnée, ouvert durant la saison sélectionnée et compatible avec le niveau de certification de l'organisateur.

La durée et la capacité doivent être positives. La date limite d'inscription doit se situer dans les quatorze jours précédant le départ.

### 4.3 Décisions techniques

#### D12 — Utilisation des fabriques et des dépôts

Les fabriques et les dépôts sont déclarés sous forme d'interfaces.

Les fabriques définissent la création des entités métier, tandis que les dépôts permettent leur récupération et leur stockage.

Pour ce livrable, leurs implémentations concrètes sont remplacées par des doubles de test en mémoire.

#### D13 — Centralisation des autorisations

La façade IdentityFacade vérifie les permissions des utilisateurs en fonction de leurs rôles.

Elle est utilisée avant les opérations nécessitant des droits particuliers, notamment la création des randonnées et la modification des adhésions.

#### D14 — Publication des événements de domaine

Les changements d'état significatifs produisent des événements de domaine.

Les principaux événements sont HikeChanged, RegistrationChanged, MemberChanged et NotificationRequested.

Ils sont publiés au moyen de l'interface DomainEventPublisher.

#### D15 — Isolation des services externes

Les services de messagerie, de météo et de gestion des identifiants sont déclarés comme interfaces dans application.services.

Les interfaces EmailService, WeatherService et CredentialService permettent d'isoler les services externes de la logique métier.

L'indisponibilité du service météorologique ne doit pas empêcher l'envoi des rappels.

#### D16 — Calcul des statistiques

Le nombre de participants utilisé dans les rapports représente le nombre d'inscriptions confirmées.

Cette interprétation est nécessaire puisque la participation physique réelle aux randonnées n'est pas enregistrée par le système.

#### D17 — Gestion des dates et des heures

Le système utilise OffsetDateTime pour représenter les dates et heures des événements et LocalDate pour les dates de naissance, de certification et les saisons.

Cette approche permet de distinguer les instants précis des dates civiles.

#### D18 — Gestion des saisons des sentiers

Le prototype représente les saisons par les valeurs YEAR_ROUND, SUMMER et WINTER.

Une règle simplifiée considère les mois de mai à octobre comme période estivale et les mois de décembre à mars comme période hivernale.

Cette règle devra être remplacée par les périodes officielles publiées par la CCN avant une utilisation réelle.

#### D19 — Validation des nouveaux membres

Lors de l'enregistrement, le système vérifie l'unicité du courriel, la validité du code d'invitation et l'acceptation de la décharge de responsabilité.

Pour les membres mineurs, il vérifie également le consentement du tuteur légal.

Le traitement des identifiants est délégué à CredentialService.

#### D20 — Utilisation du patron façade

Chaque sous-domaine expose ses opérations par l'intermédiaire d'une façade.

Les implémentations des cas d'utilisation coordonnent ces façades et les services externes sans manipuler directement les dépôts.

Cette organisation favorise la séparation entre les responsabilités de la couche application et celles du domaine.

### 4.4 Limites connues du prototype

L'implémentation initiale n'inclut pas de base de données persistante, d'intégration réelle avec le catalogue de la CCN ou d'ordonnanceur permettant de déclencher automatiquement les rappels.

La gestion des transactions entre plusieurs agrégats et la livraison fiable des notifications devront être améliorées lors des prochaines étapes.

L'état COMPLETED possède une opération métier, mais son déclenchement automatique n'est pas encore implémenté.

## 5. Modèle du domaine

Cette section présente les diagrammes de classes UML des sept sous-domaines du CAR-HMS.

Les diagrammes ont été réalisés avec PlantUML et sont présentés ci-dessous sous forme d’images.

Les stéréotypes suivants sont utilisés pour distinguer les concepts :

- `<<entite_racine>>` : entité principale d'un agrégat.

- `<<entite_reference>>` : entité provenant d'un référentiel externe.

- `<<objet_valeur>>` : objet sans identité métier indépendante.

- `<<evenement>>` : événement de domaine.

- `<<facade>>` : façade exposant les opérations du sous-domaine.

- `<<port_depot>>` et `<<port_fabrique>>` : interfaces de dépôt et de fabrique.

Les références entre agrégats sont représentées par des identifiants. Les associations internes aux agrégats utilisent les relations UML appropriées.

### 5.1 Sous-domaine « Gestion des randonnées » — Domaine cœur

L'agrégat principal est Hike. Il représente une randonnée planifiée et contient ses renseignements, son statut, sa capacité et les informations de planification.

Chaque randonnée possède un seul organisateur et un seul sentier. Elle les référence respectivement par organizerId et trailId, sans les inclure directement dans son agrégat.

![Diagramme de classes — Sous-domaine « Gestion des randonnées » — Domaine cœur](diagrammes/modele-randonnees.png)

Agrégat identifié : Hike.

Les inscriptions appartiennent à un agrégat distinct et ne sont donc pas contenues directement dans Hike.

Une randonnée référence exactement un organisateur et un sentier. Un organisateur peut diriger plusieurs randonnées et un sentier peut être utilisé pour plusieurs événements.

### 5.2 Sous-domaine « Gestion des inscriptions et des listes d'attente » — Domaine cœur

L'entité Registration représente l'inscription d'un membre à une randonnée.

Elle possède un identifiant unique, des références vers un membre et une randonnée, un horodatage et un statut.

![Diagramme de classes — Sous-domaine « Gestion des inscriptions et des listes d'attente » — Domaine cœur](diagrammes/modele-inscriptions.png)

Agrégat identifié : Registration.

Chaque inscription référence exactement un membre et une randonnée par leurs identifiants. Un membre peut avoir plusieurs inscriptions historiques et une randonnée peut recevoir plusieurs inscriptions.

La liste d'attente n'est pas représentée comme une entité autonome : elle est calculée à partir des inscriptions possédant le statut WAITLISTED, classées par ordre chronologique.

### 5.3 Sous-domaine « Gestion des membres et des certifications » — Domaine de support

Le sous-domaine des membres gère les renseignements personnels, les niveaux d'habileté, les statuts d'adhésion et les certifications des organisateurs.

L'entité Member constitue la racine de l'agrégat. Elle peut posséder un objet-valeur OrganizerCertificate.

![Diagramme de classes — Sous-domaine « Gestion des membres et des certifications » — Domaine de support](diagrammes/modele-membres.png)

Agrégat identifié : Member.

La certification est représentée comme un objet-valeur facultatif agrégé au membre. Le statut d'adhésion et le niveau d'habileté sont également des valeurs appartenant à cet agrégat.

Le rôle d'organisateur est attribué par le sous-domaine de gestion de l'identité et des accès.

### 5.4 Sous-domaine « Gestion des sentiers de la CCN » — Domaine de support

Le sous-domaine des sentiers fournit les informations nécessaires à la validation et à la présentation des randonnées.

Les sentiers proviennent des données publiées par la Commission de la capitale nationale (CCN). Chaque sentier possède un identifiant, un nom, une difficulté, une saison d'ouverture et un point de rassemblement.

![Diagramme de classes — Sous-domaine « Gestion des sentiers de la CCN » — Domaine de support](diagrammes/modele-sentiers.png)

Agrégat identifié : Trail, représentant une entité de référence provenant de la CCN.

Les randonnées utilisent l'identifiant du sentier plutôt qu'une référence directe à l'objet Trail. Cette approche permet au système de consulter les renseignements officiels sans devenir propriétaire de leur gestion.

### 5.5 Sous-domaine « Gestion des notifications et de la météo » — Domaine de support

Ce sous-domaine prend en charge les demandes de notifications et les informations météorologiques utilisées dans les rappels.

Les courriels et les prévisions sont représentés par des objets-valeurs. Les demandes de notification génèrent un événement de domaine.

![Diagramme de classes — Sous-domaine « Gestion des notifications et de la météo » — Domaine de support](diagrammes/modele-notifications.png)

Ce sous-domaine ne contient actuellement aucune entité persistante ni racine d'agrégat. Il repose sur des objets-valeurs, des événements et des services.

Une file de notifications persistante pourrait être ajoutée dans une version ultérieure pour assurer la livraison fiable des messages.

### 5.6 Sous-domaine « Gestion de l'identité et des accès » — Domaine générique

Ce sous-domaine est responsable du contrôle des autorisations des utilisateurs.

Les permissions sont représentées par un objet-valeur UserPermissions, qui contient les rôles attribués à un utilisateur et son état d'authentification.

![Diagramme de classes — Sous-domaine « Gestion de l'identité et des accès » — Domaine générique](diagrammes/modele-identite.png)

Dans cette implémentation, UserPermissions est un objet-valeur représentant les permissions, et non une entité racine distincte.

Le mécanisme complet de connexion et de déconnexion n'est pas encore implémenté dans les commandes de ce livrable.

### 5.7 Sous-domaine « Production des rapports » — Domaine de support

Le sous-domaine des rapports permet de calculer les statistiques d'utilisation des sentiers.

Les statistiques sont calculées à partir des randonnées et des inscriptions enregistrées. Le résultat est représenté par l'objet-valeur TrailUsage.

![Diagramme de classes — Sous-domaine « Production des rapports » — Domaine de support](diagrammes/modele-rapports.png)

Ce sous-domaine ne possède pas d'agrégat propre. Il représente un modèle de lecture et de calcul.

L'objet-valeur TrailUsage contient les statistiques calculées, sans modifier les agrégats des randonnées et des inscriptions.

## 6. Réalisations des cas d'utilisation

Cette section présente la réalisation des neuf cas d'utilisation concernés par le deuxième livrable.

Pour chacun d'eux, deux diagrammes de séquence PlantUML sont fournis :

Niveau 1 : présentation des interactions principales entre l'acteur, la commande d'application et les façades.

Niveau 2 : présentation détaillée des validations, des fabriques, des dépôts, des services et des événements de domaine.

Les cas d'utilisation « Se connecter », « Se déconnecter » et « Générer un rapport d'utilisation des sentiers » sont exclus des réalisations demandées dans ce livrable.

### 6.1 CU-01 — Parcourir les randonnées

Objectif : permettre à un visiteur ou à un membre enregistré de consulter les randonnées disponibles et d'effectuer une recherche selon différents critères.

**Niveau 1 — Collaboration des façades**

![Niveau 1 — Collaboration des façades (6.1)](diagrammes/cu-01-parcourir-niveau-1.png)

**Niveau 2 — Consultation des dépôts et filtrage**

![Niveau 2 — Consultation des dépôts et filtrage (6.1)](diagrammes/cu-01-parcourir-niveau-2.png)

Postconditions : les randonnées correspondant aux critères sont affichées par ordre de date. Pour chaque résultat, les informations du sentier, de l'organisateur et des places disponibles sont présentées.

Aucune donnée métier n'est modifiée et aucun événement de changement d'état n'est émis.

### 6.2 CU-02 — Enregistrer un randonneur

Objectif : permettre à un membre du club disposant d'un code d'invitation valide de créer son compte.

**Niveau 1 — Enregistrement**

![Niveau 1 — Enregistrement (6.2)](diagrammes/cu-02-enregistrer-niveau-1.png)

**Niveau 2 — Validation, création et publication de l'événement**

![Niveau 2 — Validation, création et publication de l'événement (6.2)](diagrammes/cu-02-enregistrer-niveau-2.png)

Postconditions : un compte de randonneur est créé avec une adhésion active, le rôle HIKER est attribué et un événement MemberChanged(REGISTERED) est publié.

Si les informations sont invalides, l'enregistrement est refusé.

### 6.3 CU-03 — S'inscrire à une randonnée

Objectif : permettre à un randonneur admissible d'obtenir une inscription confirmée ou une place sur la liste d'attente.

**Niveau 1 — Inscription à une randonnée**

![Niveau 1 — Inscription à une randonnée (6.3)](diagrammes/cu-03-inscrire-niveau-1.png)

**Niveau 2 — Validation, gestion de capacité et événements**

![Niveau 2 — Validation, gestion de capacité et événements (6.3)](diagrammes/cu-03-inscrire-niveau-2.png)

Postconditions : une inscription est créée avec le statut CONFIRMED ou WAITLISTED.

Si la dernière place est prise, la randonnée devient FULL. Les événements correspondants sont publiés et une demande de notification est produite.

### 6.4 CU-04 — Annuler une inscription

Objectif : permettre à un randonneur d'annuler une inscription avant la date limite et de libérer éventuellement une place.

**Niveau 1 — Annulation et notification**

![Niveau 1 — Annulation et notification (6.4)](diagrammes/cu-04-annuler-inscription-niveau-1.png)

**Niveau 2 — Annulation, liste d'attente et changements d'état**

![Niveau 2 — Annulation, liste d'attente et changements d'état (6.4)](diagrammes/cu-04-annuler-inscription-niveau-2.png)

Postconditions : l'inscription annulée prend le statut CANCELLED.

Si un randonneur attend une place, il peut être automatiquement promu. Dans le cas contraire, la randonnée peut redevenir OPEN.

Les changements d'état génèrent les événements de domaine correspondant.

### 6.5 CU-05 — Mettre à jour un randonneur

Objectif : permettre à un randonneur de mettre à jour ses informations personnelles et à un administrateur de modifier les statuts d'adhésion et les certifications.

Ce cas d'utilisation comporte trois commandes : updateProfile, updateMembershipStatus et approveOrganizer.

**Niveau 1 — Les trois commandes**

![Niveau 1 — Les trois commandes (6.5)](diagrammes/cu-05-mettre-a-jour-niveau-1.png)

**Niveau 2 — Vérification des droits et enregistrement**

![Niveau 2 — Vérification des droits et enregistrement (6.5)](diagrammes/cu-05-mettre-a-jour-niveau-2.png)

Postconditions : les informations autorisées sont mises à jour et enregistrées.

Chaque modification produit un événement MemberChanged indiquant la nature du changement. Les demandes non autorisées sont refusées.

### 6.6 CU-06 — Fermer une randonnée

Objectif : empêcher les nouvelles inscriptions et annulations lorsqu'une randonnée atteint sa date limite d'inscription.

**Niveau 1 — Fermeture automatique**

![Niveau 1 — Fermeture automatique (6.6)](diagrammes/cu-06-fermer-niveau-1.png)

**Niveau 2 — Vérification du délai et changement de statut**

![Niveau 2 — Vérification du délai et changement de statut (6.6)](diagrammes/cu-06-fermer-niveau-2.png)

Postconditions : la randonnée prend le statut CLOSED lorsque la date limite est atteinte et que son état le permet.

L'événement HikeChanged(CLOSED) est publié avec l'acteur SYSTEM.

Les nouvelles inscriptions et annulations sont ensuite bloquées par les validations du système.

### 6.7 CU-07 — Envoyer un rappel de randonnée

Objectif : envoyer aux participants confirmés un rappel de leur randonnée prévue le lendemain.

Le rappel contient la date, l'heure, le sentier et le point de départ. Un avertissement est ajouté si de la pluie ou de la neige est prévue.

**Niveau 1 — Rappel et consultation météo**

![Niveau 1 — Rappel et consultation météo (6.7)](diagrammes/cu-07-rappel-niveau-1.png)

**Niveau 2 — Préparation et transmission des rappels**

![Niveau 2 — Préparation et transmission des rappels (6.7)](diagrammes/cu-07-rappel-niveau-2.png)

Postconditions : un événement NotificationRequested est produit pour chaque rappel préparé.

Les états des randonnées, des inscriptions et des membres demeurent inchangés.

Si le service météorologique est indisponible, les rappels sont préparés sans avertissement météorologique.

### 6.8 CU-08 — Créer une randonnée

Objectif : permettre à un organisateur certifié de créer une randonnée sur un sentier admissible de la CCN.

**Niveau 1 — Création**

![Niveau 1 — Création (6.8)](diagrammes/cu-08-creer-niveau-1.png)

**Niveau 2 — Vérification des conditions et enregistrement**

![Niveau 2 — Vérification des conditions et enregistrement (6.8)](diagrammes/cu-08-creer-niveau-2.png)

Postconditions : une randonnée valide est créée avec un identifiant unique et le statut OPEN.

Un événement HikeChanged(OPEN) est publié.

Si une validation échoue, la création est refusée et aucune randonnée n'est enregistrée.

### 6.9 CU-09 — Annuler une randonnée

Objectif : permettre à l'organisateur responsable ou à un administrateur d'annuler une randonnée avant son départ, en précisant un motif.

**Niveau 1 — Annulation et notifications**

![Niveau 1 — Annulation et notifications (6.9)](diagrammes/cu-09-annuler-randonnee-niveau-1.png)

**Niveau 2 — Vérification des droits et mise à jour des inscriptions**

![Niveau 2 — Vérification des droits et mise à jour des inscriptions (6.9)](diagrammes/cu-09-annuler-randonnee-niveau-2.png)

Postconditions : la randonnée prend le statut CANCELLED.

Toutes les inscriptions encore actives deviennent annulées. Les événements de changement d'état sont émis et une notification contenant le motif est préparée pour chaque participant concerné.

La gestion transactionnelle de cette opération devra être renforcée lors de l'intégration d'une véritable base de données.

## 7. Implémentation du domaine et validation

### 7.1 Organisation de l'implémentation

Le code conserve les interfaces des commandes du premier livrable. Le DTO `BrowseHikesQuery` accepte aussi un identifiant de randonneur facultatif.

Les nouvelles classes Kotlin sont organisées selon les sous-domaines du système et la couche application.

L'architecture distingue les responsabilités suivantes :

Les entités représentent les concepts métier possédant une identité.

Les objets-valeurs encapsulent les informations utilisées par le domaine.

Les fabriques définissent les opérations de création des entités.

Les dépôts définissent les opérations de récupération et d'enregistrement.

Les façades exposent les opérations du domaine.

Les événements signalent les changements d'état significatifs.

Les commandes d'application coordonnent les opérations nécessaires pour réaliser les cas d'utilisation.

Les interfaces de services externes isolent les dépendances d'infrastructure.

#### 7.1.1 Organisation des fichiers

| Composant | Fichier principal |
| --- | --- |
| Gestion des randonnées | domain/hikes/Hikes.kt |
| Gestion des inscriptions | domain/registrations/Registrations.kt |
| Gestion des membres | domain/members/Members.kt |
| Gestion des sentiers | domain/trails/Trails.kt |
| Gestion des notifications | domain/notifications/Notifications.kt |
| Gestion de l'identité | domain/identity/Identity.kt |
| Production des rapports | domain/reporting/Reporting.kt |
| Événements et composants communs | domain/common/Domain.kt |
| Services externes | application/services/Services.kt |
| Réalisations des commandes | application/usecases/implementation/UseCasesImpl.kt |

Les interfaces du premier livrable demeurent présentes dans application/usecases/UseCases.kt.

Les fabriques et les dépôts sont déclarés sous forme d'interfaces dans le domaine. Leurs implémentations concrètes pour les tests sont placées dans les sources de test.

### 7.2 Contrats Cucumber

Les onze fonctionnalités Cucumber du premier livrable ont été reprises. Deux scénarios vérifient aussi le retrait des randonnées complètes à leur date limite et l'enregistrement du nom du tuteur d'un membre mineur.

Ils couvrent notamment la consultation des randonnées, l'enregistrement des membres, les inscriptions, les listes d'attente, les annulations, les modifications des profils, la fermeture des randonnées et les rappels.

| Fonctionnalité | Scénarios |
| --- | --- |
| Parcourir les randonnées | 4 |
| Enregistrer un randonneur | 4 |
| S'inscrire à une randonnée | 4 |
| Annuler une inscription | 3 |
| Mettre à jour le profil | 2 |
| Modifier le statut d'adhésion | 2 |
| Approuver un organisateur | 2 |
| Fermer une randonnée | 2 |
| Envoyer un rappel | 2 |
| Créer une randonnée | 4 |
| Annuler une randonnée | 3 |
| Total | 32 |

Les scénarios permettent de vérifier les préconditions, les résultats des commandes, les changements de statut, les autorisations, la promotion des membres en liste d'attente et la publication des événements de domaine.

### 7.3 Définitions d'étapes et doubles de test

Les définitions d'étapes associent les instructions Gherkin aux méthodes Kotlin chargées d'exécuter les commandes et de vérifier leurs résultats.

Les principaux fichiers utilisés sont :

| Fichier | Responsabilité |
| --- | --- |
| RunContractsTest.kt | Configuration de l'exécution des contrats avec JUnit |
| StepBindings.kt | Correspondance entre les étapes Gherkin et Kotlin |
| Steps.kt | Exécution des commandes et vérification des assertions |
| World.kt | Doubles de test et données nécessaires aux scénarios |

Les doubles de test permettent de simuler les fabriques, les dépôts et les services externes sans dépendre d'une véritable base de données.

Une horloge contrôlée permet également de reproduire les scénarios dépendant des dates.

Cette approche favorise la vérification de la logique métier indépendamment de l'infrastructure.

### 7.4 Validation des contrats

La compilation et les contrats sont vérifiés avec Java 21, le wrapper Gradle et le moteur Cucumber. Les commandes, le résultat et les chemins des rapports figurent dans [la vérification locale](verification-locale.md).

### 7.5 Limites techniques

L'implémentation constitue une version initiale du domaine.

Les dépôts et fabriques réels ne sont pas encore connectés à une base de données persistante. L'intégration avec les données officielles de la CCN et les services de courriel et de météo devra être réalisée ultérieurement.

Le système devra également intégrer des mécanismes de transaction pour les opérations qui modifient plusieurs agrégats, ainsi qu'un système de livraison fiable des notifications.

Enfin, les règles simplifiées de saisonnalité des sentiers devront être remplacées par les périodes officielles publiées par la CCN.

### 7.6 Intégration continue

Le [workflow GitHub Actions](../.github/workflows/contracts-manuel.yml) se déclenche manuellement, exécute les contrats et dispose d’un délai maximal de dix minutes. Le premier commit du dépôt contient à la fois le workflow et les implémentations. Les exécutions requises pour justifier le bonus restent à établir.

## 8. Déclaration d'utilisation de l'intelligence artificielle générative

Dans le cadre de la réalisation du deuxième livrable du projet CAR-HMS, nous avons utilisé ChatGPT, développé par OpenAI, modèle GPT-6, comme outil d'assistance à l'analyse et à la programmation.

L'outil a été utilisé pour analyser les exigences initiales et les contrats Cucumber établis lors du premier livrable, puis pour proposer et organiser le code Kotlin du domaine.

ChatGPT a également contribué à la préparation des définitions d'étapes Cucumber, des doubles de test, de la configuration Gradle et d'un exemple de workflow GitHub Actions.

## 9. Références

- [1] Kalala, K. (2026). Système de gestion des événements de randonnée du Cairn (CAR-HMS) — Document des exigences initiales. CAR-Req-01, Université d'Ottawa, 8 pages.

- [2] Chen, B. (2026). SEG 3102 — Projet — Livrable 1 : domaine initial. Université d'Ottawa, 3 pages.

- [3] SEG 3502 — Projet de l'automne 2026 — Livrable 2 : Domaine. Document de cours fourni par l'enseignant, 4 pages.

- [4] CAR-HMS-Livrable1. Fichiers de projet de l'équipe comprenant les interfaces Kotlin, les DTO et les contrats Cucumber initiaux.

- [5] CAR-HMS-Livrable2. Code Kotlin, contrats, tests et documentation du deuxième livrable, préparés à partir des fichiers du premier livrable.

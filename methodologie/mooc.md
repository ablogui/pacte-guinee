# Méthodologie — la plateforme MOOC

Plateforme : https://www.formation.ablogui.org

Cours du projet PACTE : [« Élections et Engagement citoyen »](https://formation.ablogui.org/course/info.php?id=6). Il
explique le système électoral guinéen, les types de scrutins et les institutions électorales, à partir du Code électoral
2025. Il comprend des vidéos, des fiches de synthèse, un quiz par chapitre, un quiz final, des études de cas et un
glossaire, et il délivre une attestation vérifiable par QR code.

Ce document explique comment ABLOGUI a mis en place sa plateforme de formation en ligne : les choix techniques, le
paramétrage, le modèle de cours et l'exploitation. Il est écrit pour qu'une autre organisation puisse monter la même
plateforme. Les contenus des cours eux-mêmes ne sont pas couverts ici.

## 1. Le besoin

Former des jeunes guinéens, gratuitement et à distance, sur des sujets de citoyenneté (désinformation, propos haineux,
violences en ligne, santé). Les contraintes de départ :

- **un public mobile** : la plupart des apprenants n'ont qu'un smartphone et une connexion lente ou chère ;
- **pas de budget de licence** : il faut un logiciel libre, hébergé par l'association ;
- **une preuve de formation** : les apprenants veulent une attestation qu'ils peuvent montrer, et qu'un tiers peut
  vérifier ;
- **une petite équipe** : l'équipe pédagogique doit pouvoir créer des cours sans développeur.

## 2. Les choix techniques

| Besoin | Choix | Pourquoi |
| --- | --- | --- |
| Logiciel de formation | **Moodle 5.0** (version stable) | Libre (GPL), très répandu dans l'enseignement, application mobile officielle gratuite, suivi d'achèvement et quiz intégrés |
| Hébergement | Serveur Linux de l'association, avec Nginx, PHP et MariaDB | Pas de licence ni d'abonnement : seul le serveur est à payer |
| Accès mobile | Application **Moodle** (Android et iOS) via le service web mobile de Moodle | Lecture des cours sur téléphone, avec téléchargement pour lecture hors connexion |
| Attestations | Extension **Custom certificate** (`mod_customcert`) | Attestation PDF générée automatiquement, avec code unique et QR code de vérification |
| Motivation | Extension **Level Up! XP** (`block_xp`) | Points et niveaux qui récompensent la progression |
| Apparence | Thème commercial **New Learning** (`theme_mb2nl`) et ses extensions (constructeur de pages, méga-menu, avis) | Page d'accueil vitrine et catalogue sans développement. Un thème libre (Boost, fourni avec Moodle) suffit pour reproduire le reste |

## 3. Installation

1. **Récupérer Moodle depuis son dépôt Git officiel**, sur la branche stable `MOODLE_500_STABLE`. Les mises à jour se
   font ensuite par `git pull`, puis `php admin/cli/upgrade.php`.
2. **Séparer le code et les données** : les fichiers déposés par les utilisateurs dans un dossier hors de la partie
   publique du site, la base dans MariaDB (jeu de caractères `utf8mb4`).
3. **Isoler le site** : s'il partage un serveur avec d'autres sites, le faire tourner sous son propre compte système,
   pour qu'une faille dans l'un ne donne pas accès aux autres.
4. **Configurer le serveur web** : HTTPS (certificat Let's Encrypt gratuit) et blocage des dossiers internes de Moodle,
   comme l'indique la documentation officielle.
5. **Lancer le cron Moodle toutes les minutes** : envoi des courriels, calcul des achèvements, génération des
   attestations, nettoyage.
6. **Installer les extensions** du tableau ci-dessus depuis le répertoire officiel des plugins Moodle, puis lancer la
   mise à jour de la base.

## 4. Paramétrage

| Réglage | Valeur | Raison |
| --- | --- | --- |
| Langue | Français, sans détection automatique | Tout le public est francophone ; évite une interface en anglais selon le téléphone |
| Fuseau horaire | Africa/Conakry | Dates des quiz et des attestations à l'heure locale |
| Inscription | Libre, avec confirmation par courriel | Pas de création de compte manuelle par l'équipe |
| Inscription aux cours | Auto-inscription | L'apprenant entre dans un cours en un clic |
| Accès visiteur | Catalogue visible sans compte | On découvre les cours avant de s'inscrire |
| Achèvement d'activité | Activé | Condition de délivrance de l'attestation |
| Service web mobile | Activé | Nécessaire à l'application Moodle |
| Courriel | Serveur SMTP de l'association, adresse « ne pas répondre » dédiée | Les courriels de confirmation ne doivent pas tomber en spam |
| Mot de passe | Politique de mot de passe activée | Sécurité minimale des comptes |

### Un formulaire d'inscription simplifié

Le formulaire standard de Moodle demande un nom d'utilisateur, deux fois le courriel, la ville et le pays. Pour qu'il
soit rapide à remplir sur un téléphone, et qu'on n'ait pas d'identifiant à retenir, ABLOGUI l'a réduit à quatre champs :
**prénom, nom, courriel, mot de passe**.

- Le **courriel sert de nom d'utilisateur** : il est recopié automatiquement à l'envoi du formulaire.
- La page « mot de passe oublié » ne demande plus que le courriel.

Voir la section 8 pour la manière de faire ces changements sans compliquer les mises à jour de Moodle.

## 5. Le modèle de cours

Tous les cours suivent le même gabarit, pour que l'apprenant retrouve ses repères d'un cours à l'autre :

```
Section 0   Forum d'annonces et d'échanges
Section 1   Accueil & présentation        (pages : objectifs, déroulé, mode d'emploi)
Section 2…n Un module par notion           (pages courtes, documents PDF, puis un quiz de module)
Dernière    Évaluation finale & certification (examen final, puis attestation)
```

Règles de construction :

- **Des pages courtes** plutôt que des vidéos ou de gros fichiers : elles se chargent vite sur une connexion lente et
  se lisent hors connexion dans l'application.
- **Chaque page est marquée « terminée »** quand l'apprenant l'a consultée (achèvement automatique).
- **Un quiz par module** (note sur 10, seuil de réussite à 6) pour valider les acquis, avec tentatives illimitées.
- **Un examen final** (seuil de réussite à 7 sur 10, deux tentatives).
- **L'attestation n'est disponible qu'une fois toutes les activités terminées** (restriction d'accès sur l'achèvement
  de chaque page et de chaque quiz). Elle porte le nom de l'apprenant, l'intitulé du cours, la date, un code unique et
  un QR code qui permet à un employeur ou à un partenaire de vérifier qu'elle est authentique.

Les seuils et le nombre de quiz se règlent cours par cours. Un cours peut ne comporter que des pages et des documents,
l'attestation étant alors délivrée sur la seule consultation de tout le contenu.

## 6. La conception pédagogique : le cours PACTE

Le cours [« Élections et Engagement citoyen »](https://formation.ablogui.org/course/info.php?id=6) applique ce modèle
à l'éducation électorale. Ses choix pédagogiques :

- **Un public large, sans prérequis** : jeunes, citoyens, membres d'organisations de la société civile, blogueurs et
  journalistes, futurs observateurs électoraux. Le cours part des bases et ne suppose aucune connaissance juridique.
- **Une seule source de référence** : tout le contenu est tiré du Code électoral de 2025, avec un expert juriste
  référent. Le cours rappelle qu'en cas de doute, le texte du Code fait foi.
- **Un chapitre = une vidéo, une fiche, un quiz** : chaque chapitre commence par une vidéo, suivie d'une fiche
  « L'essentiel à retenir » (tableaux comparatifs, délais, institutions) et d'un quiz de 5 questions.
- **S'évaluer avant d'être noté** : une auto-évaluation non notée, où l'apprenant formule ses propres réponses avant de
  les comparer à la réponse attendue, précède le quiz final de 15 questions.
- **Appliquer à des situations concrètes** : 9 études de cas, avec un corrigé à déplier (contester un résultat,
  calculer une répartition de sièges, une jeune électrice qui aura 18 ans juste après la clôture des listes…).
- **Un glossaire** des termes et des sigles électoraux, consultable à tout moment.
- **Un support à télécharger** en PDF, qui reprend les fiches, l'auto-évaluation, les études de cas et le glossaire,
  pour réviser hors connexion.
- **Une attestation méritée** : elle n'est délivrée qu'une fois toutes les activités terminées et tous les quiz
  réussis (6/10 au moins).

**Leçon** : séparez le document de travail de l'équipe pédagogique et celui des apprenants. Notre premier support
téléchargeable contenait les corrigés des quiz ; la version apprenant n'en contient plus.

## 7. La gamification

Chaque cours affiche le bloc **Level Up!**, intitulé « Ma Progression » : l'apprenant gagne des points en avançant,
monte de niveau et peut se situer dans un classement. Chaque cours a ses propres points. Le bloc s'ajoute cours par
cours, et la collecte des points doit être activée dans les réglages Level Up! du cours : un bloc affiché sans collecte
activée ne rapporte rien.

Nous utilisons les règles intégrées à l'extension :

| Action | Points |
| --- | --- |
| Consulter un contenu (page, document, quiz, forum…) | 9 |
| Produire un contenu (message de forum, devoir…) | 45 |

Les points sont cinq fois plus élevés pour **produire** que pour **consulter**, afin de récompenser la participation
plutôt que les clics. Un garde-fou limite les abus : au plus 10 actions comptées par minute, et la même action n'est pas
recomptée avant 3 minutes.

La progression suit les 10 niveaux par défaut de l'extension :

| Niveau | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Points requis | 0 | 120 | 276 | 479 | 742 | 1 085 | 1 531 | 2 110 | 2 863 | 3 842 |

**Leçon** : nous avions d'abord préparé un barème détaillé et des niveaux nommés, posés par un script directement dans
la configuration. La version actuelle de l'extension ne lit plus ces réglages. Pour personnaliser les points ou les
niveaux, passez par l'interface de Level Up!, puis vérifiez dans son journal les points réellement attribués.

## 8. Ce que nous referions autrement

- **Personnaliser par des extensions, pas en modifiant Moodle.** Les changements du formulaire d'inscription sont
  mieux placés dans une petite extension d'authentification ou dans le thème : ils survivent aux mises à jour.
- **Mettre en place les sauvegardes dès le premier jour** : base de données, dossier `moodledata` et sauvegardes de
  cours automatiques de Moodle, copiées hors du serveur.
- **Préparer le modèle de cours avant les contenus** : un cours vide au bon gabarit, dupliqué pour chaque nouvelle
  formation, évite de refaire à la main les restrictions d'accès de l'attestation.

## 9. Reproduire

Pour une organisation qui part de zéro :

1. Un serveur Linux modeste suffit pour quelques centaines d'apprenants (voir la documentation de Moodle pour le
   dimensionnement).
2. Installer Moodle, puis `mod_customcert` et `block_xp` (section 3). Le thème Boost fourni avec Moodle peut
   remplacer le thème commercial.
3. Appliquer le paramétrage de la section 4.
4. Construire un premier cours sur le gabarit de la section 5 et les principes de la section 6, le faire tester par
   un petit groupe, puis le dupliquer.
5. Faire connaître l'adresse de la plateforme et le nom de l'application mobile (Moodle) avec l'adresse du site à
   saisir au premier lancement.

## Licence

Ce texte est sous licence [CC BY 4.0](../LICENSE). Citer : « ABLOGUI — projet PACTE ». Les contenus des cours
hébergés sur la plateforme de formation ne sont pas couverts par cette licence, sauf mention contraire.

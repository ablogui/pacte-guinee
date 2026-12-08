# Méthodologie — la plateforme MOOC

Plateforme : https://www.formation.ablogui.org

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
| Logiciel de formation | **Moodle 5.0** (branche LTS) | Libre (GPL), le plus répandu des LMS, application mobile officielle gratuite, suivi d'achèvement et quiz intégrés |
| Hébergement | Serveur Linux (Ubuntu) de l'association, Nginx, PHP-FPM 8.3, MariaDB 10.11 | Même serveur que les autres sites d'ABLOGUI : pas de coût supplémentaire |
| Accès mobile | Application **Moodle** (Android et iOS) via le service web mobile de Moodle | Lecture des cours sur téléphone, avec téléchargement pour lecture hors connexion |
| Attestations | Extension **Custom certificate** (`mod_customcert`) | Attestation PDF générée automatiquement, avec code unique et QR code de vérification |
| Motivation | Extension **Level Up! XP** (`block_xp`) | Points et niveaux qui récompensent la progression |
| Apparence | Thème commercial **New Learning** (`theme_mb2nl`) et ses extensions (constructeur de pages, méga-menu, avis) | Page d'accueil vitrine et catalogue sans développement. Un thème libre (Boost, fourni avec Moodle) suffit pour reproduire le reste |

## 3. Installation

1. **Récupérer Moodle depuis son dépôt Git officiel**, sur la branche stable `MOODLE_500_STABLE`. Les mises à jour se
   font ensuite par `git pull`, puis `php admin/cli/upgrade.php`.
2. **Séparer le code et les données** : le code dans `/var/www/…`, les fichiers déposés (`moodledata`) dans un dossier
   hors de la racine web, la base dans MariaDB (jeu de caractères `utf8mb4`).
3. **Isoler le site** : un pool PHP-FPM dédié qui tourne sous un utilisateur système propre à Moodle, pour qu'une faille
   dans un autre site du serveur ne donne pas accès à la plateforme (et inversement).
4. **Configurer Nginx** : HTTPS (certificat Let's Encrypt), redirection du `www`, et blocage des dossiers internes
   (`cache`, `temp`, `lang`, sources SASS du thème).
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

Le formulaire standard de Moodle demande un nom d'utilisateur, deux fois le courriel, la ville et le pays. Beaucoup de
jeunes abandonnaient à cette étape, ou oubliaient ensuite leur nom d'utilisateur. ABLOGUI l'a réduit à quatre champs :
**prénom, nom, courriel, mot de passe**.

- Le **courriel sert de nom d'utilisateur** : il est recopié automatiquement à l'envoi du formulaire.
- La page « mot de passe oublié » ne demande plus que le courriel.

Ces changements ont été faits directement dans trois fichiers de Moodle (`login/signup.php`, `login/signup_form.php`,
`login/forgot_password_form.php`). C'est simple, mais il faut les réappliquer à chaque mise à jour de Moodle. Voir la
section 8 pour une manière plus propre.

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

## 6. La gamification

Chaque cours affiche le bloc **Level Up!** : l'apprenant gagne des points en avançant et monte de niveau. Les niveaux
et les règles par défaut sont posés une fois pour toute la plateforme par un script en ligne de commande, puis
appliqués à chaque cours qui contient le bloc.

| Niveau | Points requis | Nom |
| --- | --- | --- |
| 1 | 0 | Débutant |
| 2 | 200 | Novice |
| 3 | 500 | Apprenti |
| 4 | 1 000 | Intermédiaire |
| 5 | 1 800 | Confirmé |
| 6 | 2 800 | Avancé |
| 7 | 4 200 | Expert |
| 8 | 6 000 | Maître |
| 9 | 8 500 | Grand Maître |
| 10 | 12 000 | Légende ABLOGUI |

| Action | Points |
| --- | --- |
| Consulter un cours, une page ou un document PDF | 5 |
| Consulter un lien | 3 |
| Lancer une activité H5P ou vidéo | 10 |
| Terminer une activité H5P | 15 |
| Lire une discussion du forum | 5 |
| Publier dans le forum | 20 |
| Modifier son message | 10 |
| Commencer un quiz | 10 |
| Soumettre un quiz | 25 |
| Soumettre un devoir | 30 |
| Recevoir une note de devoir | 10 |
| Ajouter une entrée au glossaire | 15 |
| Rejoindre une classe virtuelle | 15 |
| Terminer une activité | 20 |
| Terminer un cours | 100 |
| Obtenir un badge | 50 |

Les points sont volontairement plus élevés pour **participer** (forum, quiz, devoir) que pour **consulter**, afin de
récompenser l'effort plutôt que les clics.

## 7. État de la plateforme

Au 8 décembre 2026 :

- **636 comptes** créés depuis l'ouverture, le 21 avril 2026 ;
- **2 cours ouverts** : « Comprendre les violences basées sur le genre facilitées par la technologie » (76 inscrits)
  et « Contraception chez les adolescent·es et jeunes » (17 inscrits) ;
- **1 cours en préparation**, encore masqué : « Lutte contre la désinformation et les propos haineux » (4 modules :
  le désordre informationnel, le cadre juridique, désinformation et introduction au fact-checking, lutter contre les
  propos haineux) ;
- **55 attestations** délivrées.

À renseigner : la part de ces chiffres qui relève du projet PACTE.

## 8. Ce que nous referions autrement

- **Ne pas modifier le cœur de Moodle.** Les changements du formulaire d'inscription seraient mieux placés dans une
  petite extension d'authentification ou dans le thème : ils survivraient aux mises à jour sans rien réappliquer.
- **Mettre en place les sauvegardes dès le premier jour** : base de données, dossier `moodledata` et sauvegardes de
  cours automatiques de Moodle, copiées hors du serveur.
- **Préparer le modèle de cours avant les contenus** : un cours vide au bon gabarit, dupliqué pour chaque nouvelle
  formation, évite de refaire à la main les restrictions d'accès de l'attestation.

## 9. Reproduire

Pour une organisation qui part de zéro :

1. Un serveur Linux modeste (2 cœurs, 4 Go de mémoire) suffit pour quelques centaines d'apprenants.
2. Installer Moodle, puis `mod_customcert` et `block_xp` (section 3). Le thème Boost fourni avec Moodle peut
   remplacer le thème commercial.
3. Appliquer le paramétrage de la section 4.
4. Construire un premier cours sur le gabarit de la section 5, le faire tester par un petit groupe, puis le dupliquer.
5. Faire connaître l'adresse de la plateforme et le nom de l'application mobile (Moodle) avec l'adresse du site à
   saisir au premier lancement.

Le volet pédagogique reste à documenter par l'équipe d'ABLOGUI : analyse du besoin, rédaction et relecture des
contenus, recrutement des apprenants. À renseigner.

## Licence

Ce texte est sous licence [CC BY 4.0](../LICENSE). Citer : « ABLOGUI — projet PACTE ». Les contenus des cours
hébergés sur la plateforme de formation ne sont pas couverts par cette licence, sauf mention contraire.

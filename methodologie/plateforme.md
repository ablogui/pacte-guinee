# La plateforme web GuinéeVote

GuinéeVote (https://guineevote.ablogui.org) est la plateforme citoyenne d'information et d'observation électorale du
projet PACTE pour la présidentielle guinéenne du 28 décembre 2025. Elle sert aussi de base de connaissances au
[chatbot](chatbot.md).

## 1. Ce que trouve le citoyen

| Rubrique | Contenu |
| --- | --- |
| **Candidats** | Fiche de chaque candidat, parti, parcours, propositions classées par thème (éducation, santé, emploi…) pour comparer les programmes |
| **Désinfox** | Fact-checks publiés, chacun avec un verdict (vrai, faux, trompeur…), l'explication et les sources |
| **FAQ du vote** | Inscription, pièces exigées, déroulement du scrutin, rôle de l'organe électoral |
| **Textes et documents** | Constitution, code électoral, documents officiels, articles, vidéos |
| **Suivi électoral** | Fil d'actualité par phase du processus électoral, carte des incidents vérifiés, indicateurs |
| **Chatbot** | Questions-réponses sourcées, sur le site et sur WhatsApp |

## 2. Le circuit éditorial

Tout ce qui est publié passe par un **back-office** réservé à l'équipe. Rien n'est
visible du public avant validation humaine :

- les **rumeurs** remontées par les citoyens (site, WhatsApp) arrivent dans une file de demandes de fact-check,
  triées par priorité ; une fois la vérification publiée, l'auteur de la demande est prévenu sur WhatsApp ;
- les **questions** sans réponse servent à enrichir la FAQ ;
- les **incidents** signalés suivent un circuit en attente → vérifié → en investigation → résolu ou rejeté ; seuls
  les incidents vérifiés apparaissent sur la carte et dans le fil d'actualité, avec une description publique
  distincte de la description interne ;
- les **communiqués d'observation** peuvent être pré-rédigés à partir des statistiques consolidées, puis relus et
  validés par l'équipe avant diffusion.

## 3. L'observation électorale

Les e-observateurs de terrain remplissent des **formulaires KoboToolbox** (outil libre, utilisable hors connexion sur
téléphone) : rapports de bureau de vote (ouverture, déroulement, clôture, conformité) et incidents. Chaque formulaire
envoyé est transmis automatiquement à la plateforme par webhook, rattaché à la bonne catégorie et à la bonne gravité,
puis placé dans la file de modération. Une fois validées, les données alimentent les indicateurs, la carte et le fil
d'actualité.

**Pourquoi KoboToolbox** : les observateurs n'ont pas toujours de réseau dans les bureaux de vote ; Kobo garde les
formulaires sur le téléphone et les envoie dès que la connexion revient.

## 4. Les choix techniques

- **Laravel** (PHP) pour le site et l'API, **Filament** pour le back-office, **PostgreSQL** pour les données (avec
  l'extension `pgvector` pour la recherche du chatbot).
- **WhatsApp Business Cloud API** (Meta) pour les échanges WhatsApp, reçus par webhook.
- **KoboToolbox** pour la collecte terrain.
- Un **service Python séparé** pour le chatbot, publié sous licence libre.

## 5. Reproduire

1. Commencer par l'équipe éditoriale et ses règles de validation, pas par la technique.
2. Préparer les contenus de référence avant l'ouverture de la campagne : fiches candidats, FAQ, textes juridiques.
3. Construire les formulaires d'observation avec les organisations d'observateurs et les tester en conditions réelles
   (bureau de vote sans réseau).
4. Prévoir la charge du jour du scrutin : file de modération, quota du modèle de langage, permanence de l'équipe.

## Licence

Ce texte est sous licence [CC BY 4.0](../LICENSE). Citer : « ABLOGUI — projet PACTE ».

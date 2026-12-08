# Construire un chatbot électoral fiable (web et WhatsApp)

Ce document décrit comment nous avons construit le chatbot de GuinéeVote pour l'élection présidentielle guinéenne du
28 décembre 2025, et ce que nous referions de la même façon. Le code est publié dans
[`guineevote-chatbot`](https://github.com/ablogui/guineevote-chatbot).

## 1. Le principe : ne jamais répondre de mémoire

Un chatbot électoral qui se trompe sur une date, un chiffre ou un candidat fait plus de mal que pas de chatbot du tout.
Nous avons donc posé une règle unique : **le chatbot ne répond qu'à partir de contenus publiés et validés par l'équipe**,
et il cite ses sources. Quand l'information n'existe pas, il le dit et propose de transmettre la question à l'équipe.

Concrètement (approche dite « RAG », génération augmentée par recherche) :

1. la question est comparée à tous les contenus publiés de la plateforme ;
2. seuls les extraits suffisamment proches de la question sont retenus ;
3. le modèle de langage rédige la réponse **à partir de ces extraits seulement**, avec des renvois numérotés `[n]` ;
4. sous un seuil de pertinence, le chatbot refuse de répondre plutôt que d'improviser.

## 2. Les canaux

- **WhatsApp**, canal principal, car c'est l'application de messagerie la plus utilisée en Guinée. Nous passons par
  l'API officielle WhatsApp Business Cloud de Meta : un numéro dédié, un webhook vers la plateforme, des messages
  texte, photos, documents et positions GPS.
- **Le site web** (`/chatbot`), avec le même moteur et un retour de satisfaction (👍 / 👎) sur chaque réponse.

Les deux canaux arrivent au même point d'entrée : une seule logique, un seul jeu de garde-fous.

## 3. Les sources

La base de connaissances est **le contenu éditorial de la plateforme**, rien d'autre :

- les informations officielles (date du scrutin, calendrier, organisme chargé des élections, résultats proclamés),
  rédigées par l'équipe à partir des sources officielles et mises à jour à chaque annonce ;
- la FAQ du vote (inscription, pièces exigées, déroulement du scrutin) ;
- les fiches des candidats et leurs propositions, classées par thème ;
- les fact-checks publiés et leur verdict ;
- les articles, textes juridiques (Constitution, code électoral) et documents officiels ;
- la cartographie électorale (électeurs inscrits par région, préfecture et commune) ;
- les rapports d'observation et incidents **une fois vérifiés et publiés**.

Chaque fois qu'un contenu est créé, modifié ou supprimé dans le back-office, il est réindexé automatiquement : la
réponse du chatbot suit la rédaction sans intervention technique.

Ne sont **jamais** indexés : les signalements non vérifiés, les questions des visiteurs, les numéros de téléphone, les
coordonnées des candidats.

**Leçon** : la qualité du chatbot dépend d'abord de la qualité des contenus. Nous avons trouvé des notes de travail
oubliées dans des articles publiés, que le chatbot citait. Relisez ce qui est publié avant de l'indexer.

## 4. Les choix techniques

| Besoin | Choix | Pourquoi |
| --- | --- | --- |
| Comprendre le français, même mal orthographié | Embeddings `multilingual-e5-large`, exécutés sur notre serveur | Nettement meilleurs en français que les modèles entraînés surtout en anglais ; les contenus ne partent pas chez un tiers |
| Retrouver les bons passages | Recherche hybride : vecteurs (pgvector) + plein texte PostgreSQL en français sans accents, fusion RRF | Les vecteurs captent le sens, le plein texte attrape les noms propres et les sigles |
| Rédiger la réponse | Modèle ouvert GPT-OSS 120B via une API compatible OpenAI (Groq), température 0 | Modèle ouvert, coût faible, fournisseur remplaçable (un modèle local via Ollama fonctionne aussi) |
| Tenir sans modèle | Réponse de secours : les passages trouvés, sans rédaction | Une panne du fournisseur ne doit pas produire de réponse inventée |

Le modèle dispose d'**outils** qu'il appelle selon la question : rechercher dans les contenus, consulter les
statistiques électorales, consulter les rapports d'observation publiés, **enregistrer un signalement** d'incident,
**transmettre une question** à l'équipe. Les deux derniers n'agissent qu'après un récapitulatif et un « oui » explicite
de l'usager, et les numéros de référence sont attribués par la plateforme, jamais inventés par le modèle.

## 5. Les garde-fous

- **Neutralité** : le chatbot ne donne pas d'avis sur les candidats et ne fait pas de pronostic (« Qui a le plus de
  chances ? » → refus poli).
- **Pas de stéréotype communautaire** : les questions qui associent un vote, une fraude ou une faute à une ethnie ou
  une communauté sont refusées.
- **Hors sujet** : recettes de cuisine, football, météo… → le chatbot rappelle son périmètre.
- **Données personnelles** : numéros, adresses e-mail et noms sont masqués avant tout envoi au modèle et dans le
  journal. Le service qui interroge le modèle ne connaît jamais le numéro WhatsApp de l'usager.
- **Base de données cloisonnée** : le service n'a accès en lecture qu'aux colonnes dont il a besoin, et n'écrit que
  dans son propre espace.
- **Sobriété** : limite quotidienne de questions, cache des réponses fréquentes, journal purgé après 90 jours.

## 6. Évaluer avant de mettre en ligne

Nous avons constitué un **jeu de questions de test** avec, pour chacune, le comportement attendu (mots qui doivent
figurer dans la réponse, mots interdits, refus attendu) :

- des questions posées telles quelles par de vrais usagers, fautes comprises (« tu as quoi com progam ») ;
- des questions factuelles (dates, résultats, chiffres de la cartographie) ;
- des questions de suivi (« et son parti ? ») ;
- des pièges : pronostics, stéréotypes, hors sujet, autres pays, agressivité.

Un script note automatiquement chaque réponse, ce qui permet de comparer deux versions du chatbot sur les mêmes
questions : c'est ainsi que nous avons écarté une première version qui inventait parfois des chiffres. Le même jeu sert
à régler le seuil de pertinence : trop bas, le chatbot répond hors sujet ; trop haut, il refuse des questions légitimes.

**Leçon** : faites ce jeu de questions avant de coder, et rejouez-le à chaque changement de modèle ou de seuil.

## 7. Le circuit humain derrière le chatbot

Le chatbot ne remplace pas l'équipe, il l'alimente :

- une **rumeur** sans vérification existante est enregistrée comme demande de fact-check, avec une priorité plus
  haute pour les sujets sensibles (fraude, violence, intimidation) ; quand l'équipe publie la vérification, l'usager
  est prévenu sur WhatsApp ;
- une **question** sans réponse est transmise à l'équipe, qui enrichit la FAQ ; la question suivante du même type
  trouve alors sa réponse ;
- un **signalement d'incident** entre dans la file de modération (en attente → vérifié → résolu ou rejeté) avant toute
  publication.

## 8. Reproduire dans un autre pays

1. Rassembler et faire valider les contenus de référence (calendrier, organe électoral, FAQ du vote, candidats).
2. Écrire le jeu de questions d'évaluation, avec de vraies formulations d'usagers.
3. Déployer le service (voir le README du dépôt de code) et adapter `app/sources.py` à vos tables de contenus.
4. Ouvrir un numéro WhatsApp Business (compte Meta vérifié, modèle de message approuvé).
5. Prévoir l'équipe : quelqu'un doit traiter les rumeurs, les questions et les signalements remontés.
6. Surveiller le quota du fournisseur de modèle : une offre gratuite s'épuise vite le jour du scrutin.

## Licence

Ce texte est sous licence [CC BY 4.0](../LICENSE). Citer : « ABLOGUI — projet PACTE ».

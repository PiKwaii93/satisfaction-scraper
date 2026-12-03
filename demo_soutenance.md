# Scénario de soutenance — Satisfaction Client

Ce document prépare une présentation **indicative de 30 minutes**, suivie des questions du jury. La convocation et les consignes de dépôt feront foi. Le produit reste figé : aucune nouvelle fonctionnalité, aucun réentraînement et aucun déploiement ne sont nécessaires pour ce scénario.

## Message central et références

Satisfaction Client transforme des avis autorisés en analyses utiles pour prioriser les irritants, avec une chaîne vérifiable de l'import au rapport. Les résultats restent conditionnés par la provenance et la représentativité des avis.

- **Freeze fonctionnel vérifié au lot 10D :** `5a4dfd7f780710d49ca892c455b4b3bd060e6646`.
- **Application validée et réellement déployée :** `f99789099fc3fa16a0c6cc2e0537e00eafc56776`.

Le commit entre ces deux SHA est exclusivement documentaire. Des documents de
préparation peuvent être publiés au-dessus du freeze sans redéployer
l'application ; ne jamais annoncer qu'un SHA documentaire a été déployé.

## Déroulé de 30 minutes

| Temps indicatif | Sujet | Preuve à montrer | Message essentiel |
| --- | --- | --- | --- |
| 0–3 min | Besoin et utilisateur | [Cadrage](cadrage_projet.md), [Discovery](deliverables/01_Discovery_Donnees_KPI.pdf) | Lire les avis un par un ne permet pas de prioriser rapidement les problèmes. |
| 3–6 min | Périmètre et KPI | Quatre KPI du [dossier Discovery](docs/DISCOVERY_DONNEES_KPI.md), [roadmap](deliverables/04_MVP_Roadmap_Academique.docx) | Les indicateurs ont une source, une formule et une limite de représentativité. |
| 6–10 min | Chaîne technique | [Schéma données/ETL](deliverables/07_Schema_Donnees_ETL.pdf), [rapport](deliverables/06_Rapport_Technique.pdf) | CSV ou collecte → API → Celery/Redis → PostgreSQL → modèle → restitution. |
| 10–18 min | Démonstration du produit | Parcours CSV synthétique ci-dessous | Montrer l'usage métier sans dépendre d'une source externe. |
| 18–21 min | Modèle et qualité | [Preuve MLflow v53](deliverables/08_Preuve_MLflow_v53.pdf), [comparaison contrôlée](docs/ML_OPTIMIZATION_EVIDENCE.md) | Protocole traçable, classe Neutre limitée, pas de gain robuste justifiant une v54. |
| 21–25 min | Reproductibilité et exploitation | [Preuves DevOps](docs/DEVOPS_EVIDENCE.md), runs sélectionnés ci-dessous | CI, smoke, déploiement et supervision ont des résultats réels, chacun avec sa portée. |
| 25–28 min | Limites et décisions | [Traçabilité](docs/TRACEABILITY.md), [rapport](rapport_technique.md) | MVP mono-instance ; collecte privée distincte du produit ; pas de garantie de zéro interruption. |
| 28–30 min | Conclusion | Synthèse | L'application aide à décider tout en laissant visibles ses limites. |

Pour une soutenance individuelle RNCP, conserver la même logique et pouvoir justifier aussi les parties réalisées par d'autres membres. Les études de cas des blocs 2 et 3 sont des épreuves séparées ; cette présentation ne les remplace pas.

## Démonstration applicative — huit minutes

### Préparer le direct

- Utiliser une **stack de démonstration déjà saine** et un compte de démo prévu par le projet. Ne montrer ni mot de passe, ni fichier `.env`, ni données privées à l'écran.
- Vérifier avant l'oral que l'application et `/health` répondent, qu'une analyse synthétique terminée est consultable et que les pages utiles chargent.
- Garder prêt le [CSV synthétique versionné](data/test_import_reviews.csv), celui du smoke de 15 avis. Une importation en direct, si elle est choisie, reste limitée à l'environnement de démonstration.
- Préparer un **enregistrement local de secours** du même parcours, ainsi que les PDF et les liens de preuve. Cet enregistrement reste à réaliser lors d'une répétition sur une stack saine ; il n'est pas présenté comme déjà disponible.

### Parcours à montrer

1. **Accueil (1 min).** Montrer les priorités opérationnelles et le parcours de configuration compact lorsqu'il est terminé.
2. **Sources (1 min).** Montrer la connexion CSV, son mapping et le contrôle avant import. Présenter Trustpilot sans lancer de collecte externe en direct.
3. **Analyses (3 min).** Ouvrir une analyse CSV terminée. Parcourir **Vue d'ensemble**, **Insights**, **Avis** et **Exécution** : KPI, irritants, avis et journal. Dans Avis, ouvrir un verbatim et montrer les contrôles de correction humaine. Une correction réelle n'est pas nécessaire pendant l'oral.
4. **Benchmark (1 min).** Si plusieurs analyses de démonstration comparables existent déjà, montrer la sélection et le rapport. Sinon, utiliser une capture préparée sans inventer de résultat.
5. **Qualité IA (1 min).** Montrer les corrections et l'état du modèle. « Corrections ayant changé le sentiment » porte sur les corrections humaines, pas sur le taux d'erreur global du modèle. Ne pas déclencher de réentraînement.
6. **Administration ou conclusion produit (1 min).** Montrer membres, plan et activité si cela apporte quelque chose au récit ; sinon résumer la valeur métier.

Le [smoke CSV](scripts/verify_e2e.py) a réussi sur la VM de test avec **une analyse terminée, 15 avis et un résumé**. Ce test prouve le parcours API/worker ; il ne remplace pas la démonstration visuelle de l'interface et n'établit pas l'import du corpus Trustpilot privé.

## Preuves à ouvrir, dans cet ordre

Ces liens sont des preuves historiques, pas des actions à relancer pendant l'oral.

1. **Reproductibilité du candidat.** [Audit 10A](docs/DEVOPS_EVIDENCE.md#candidat-de-release-vérifié-depuis-git-lot-10a) : archive Git propre, build sans cache, base et MLflow vierges, migrations, E2E de 15 avis, redémarrage avec volumes conservés ; 246 tests backend réussis et 1 ignoré, 50 tests frontend réussis.
2. **CI du candidat.** [Run 41608401904](https://github.com/PiKwaii93/satisfaction-scraper/actions/runs/41608401904) : quatre jobs réussis, dont le smoke E2E automatique sur `main`.
3. **Déploiement réel.** [Run 41639303247](https://github.com/PiKwaii93/satisfaction-scraper/actions/runs/41639303247) : application au SHA `f997890...`, `current.sha` vérifié et healthchecks réussis.
4. **Smoke et snapshot sur VM.** [Compte rendu 10B](docs/DEVOPS_EVIDENCE.md#déploiement-et-supervision-réels-du-candidat-lot-10b) : une analyse CSV terminée, 15 avis ; snapshot avec 1 `completed`, 0 `failed`, taux terminal 1,0 et 15 avis traités.
5. **Supervision réelle.** [Alerte 41646917782](https://github.com/PiKwaii93/satisfaction-scraper/actions/runs/41646917782) : application saine, `result=alert` à cause de moins de 5 GiB libres ; [contrôle 41662964180](https://github.com/PiKwaii93/satisfaction-scraper/actions/runs/41662964180) : `healthy` après maintenance non destructive. Le premier workflow est en `failure` parce qu'il signale volontairement l'alerte.
6. **CI du freeze 10D.** [Run 41665629278](https://github.com/PiKwaii93/satisfaction-scraper/actions/runs/41665629278) : quatre jobs réussis au SHA `5a4dfd7...` ; ce run ne démontre aucun redéploiement.

En complément, la [mesure historique de déploiement](docs/DEPLOYMENT_DOWNTIME_EVIDENCE.md) concerne le [run 36788014928](https://github.com/PiKwaii93/satisfaction-scraper/actions/runs/36788014928), à un **autre SHA** : interruption API observée de **21,177 s**, frontend **320/320 sondes saines** à une cadence d'environ une seconde. Cette mesure ne démontre ni blue/green, ni zéro interruption garanti.

## Modèle MLflow : ce qu'il faut dire exactement

Le [PDF de preuves v53](deliverables/08_Preuve_MLflow_v53.pdf) décrit le registre conservé **consulté le 24 septembre 2026** : v53, run associé, métriques et alias `production` vers v53 à cette date. Le hash logique du snapshot privé a été recalculé à l'identique **le 30 septembre** dans la [comparaison contrôlée](docs/ML_OPTIMIZATION_EVIDENCE.md). Le snapshot brut n'est pas publié. La recherche de cinq variantes n'a pas montré de gain final robuste justifiant de remplacer v53.

Sur un **MLflow vierge**, le pickle bootstrap versionné est enregistré comme une nouvelle **v1**. Ce cold start reproductible ne reconstruit pas le registre historique privé v52/v53. Ne pas présenter ces deux environnements comme un seul registre ni annoncer l'état courant de l'alias sans nouvelle vérification.

## Repli et enregistrement de secours

Lors de la répétition finale, enregistrer une séquence de **6 à 8 minutes** à partir du compte et des données synthétiques : connexion, Sources CSV, analyse terminée, les quatre vues Analyses, Avis, Qualité IA et, si préparé, Benchmark. Vérifier que la vidéo s'ouvre **hors réseau**, que le texte reste lisible et qu'aucun secret ou avis privé n'apparaît. Conserver quelques captures fixes des résultats et les PDF 06/08 accessibles hors ligne. La vidéo ne doit pas être présentée comme preuve d'un état VM actuel ; les runs et rapports datés portent cette preuve.

Si l'application ou la VM ne répond pas le jour J :

1. basculer sur la vidéo de secours sans débogage long devant le jury ;
2. montrer les PDF et les preuves CI/VM déjà archivées ;
3. distinguer ce qui a été observé en direct de ce qui repose sur une preuve antérieure.

Ne pas lancer de déploiement, de réentraînement, de purge Docker ou de collecte externe pour sauver la démonstration.

## Questions techniques à préparer

- **Pourquoi FastAPI, Celery et Redis ?** API typée, traitement asynchrone et file de tâches ; distinguer la réponse du worker de la réussite métier.
- **Pourquoi ce modèle ?** TF-IDF, note pondérée et régression logistique sont évaluables et traçables ; la classe Neutre reste la plus difficile.
- **Comment éviter la fuite entre train et test ?** Déduplication avant split stratifié et séparation vérifiée par tests ; préciser la portée du snapshot privé.
- **Que prouve la collecte ?** 11 281 identifiants uniques sur 16 vues accessibles de Vapoter, réconciliés hors ligne ; ni instantané simultané, ni import en base produit, ni droit de republier les verbatims.
- **Quelle robustesse ?** Tests isolés PostgreSQL/Redis/Celery, reprise d'une analyse `failed`, healthchecks et monitor ; pas de haute disponibilité.
- **Pourquoi la CI finale et la VM n'ont-elles pas le même SHA ?** Le commit supérieur est documentaire ; les sources exécutables contrôlées sont identiques entre les deux SHA.
- **Que signifie l'alerte disque ?** Le monitor a détecté un risque d'exploitation alors que l'application et le snapshot étaient sains ; le retour à `healthy` a été vérifié après maintenance manuelle.
- **Que manque-t-il pour une production ?** Gestion des secrets et des accès, sauvegarde/restauration, disponibilité multi-instance, gouvernance des données et supervision planifiée active à qualifier.

## Conclusion orale proposée

> Le projet transforme des avis clients en priorités exploitables et garde une trace des données, du modèle et des traitements. Le parcours CSV de 15 avis, la reproductibilité, le déploiement et la supervision ont été vérifiés sur leurs périmètres respectifs. La solution reste un MVP mono-instance : ses résultats et sa disponibilité doivent être présentés avec leurs limites.

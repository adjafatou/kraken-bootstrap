

# Lab 3b — Déploiement GitOps des DAG Airflow



## 1. Objectif du laboratoire



L'objectif de ce laboratoire est de mettre en place une chaîne de déploiement automatisée selon une approche GitOps.



Lorsqu'un développeur modifie le manifeste `kraken.yml` dans le dépôt `kraken-bootstrap`, une chaîne CI/CD :



1. Vérifie la qualité du code et exécute les tests.

2. Construit une image Docker et la publie dans GitHub Container Registry (GHCR).

3. Génère le fichier Python du DAG Airflow.

4. Publie automatiquement ce DAG dans le dépôt `deployments`.



Airflow récupère ensuite le DAG grâce à Git Sync et peut l'exécuter.



L'objectif est donc de ne plus devoir copier manuellement les fichiers DAG dans Airflow.



## 2. Architecture générale



Le laboratoire utilise trois dépôts GitHub.



| Dépôt | Rôle |

|---|---|

| `kraken-bootstrap` | Contient le manifeste `kraken.yml` et le workflow CI appelant le workflow réutilisable |

| `kraken` | Contient le workflow CI/CD réutilisable, le générateur `render\_dag.py` et la configuration Airflow |

| `deployments` | Contient les DAG Python générés et destinés à être lus par Airflow |



### Flux de déploiement



```text

Développeur

&#x20;   |

&#x20;   v

kraken-bootstrap

&#x20;   |

&#x20;   | Pull Request / Merge sur main

&#x20;   v

GitHub Actions

&#x20;   |

&#x20;   +--> lint-test

&#x20;   |

&#x20;   +--> build-push

&#x20;   |       |

&#x20;   |       v

&#x20;   |      GHCR

&#x20;   |

&#x20;   +--> deploy

&#x20;           |

&#x20;           v

&#x20;      render\_dag.py

&#x20;           |

&#x20;           v

&#x20;      Dépôt deployments

&#x20;           |

&#x20;           v

&#x20;         Git Sync

&#x20;           |

&#x20;           v

&#x20;         Airflow

&#x20;           |

&#x20;           v

&#x20;      Exécution du DAG

```



## 3. Le manifeste kraken.yml



Le fichier `kraken.yml` décrit les paramètres du DAG sans avoir à écrire directement son code Python.



Exemple :



```yaml

schedule: "0 6 \* \* \*"

retries: 2

retry\_delay\_minutes: 5

timeout\_minutes: 30

```



Signification des paramètres :



\- `schedule` : définit la fréquence d'exécution du DAG avec une expression cron.

\- `retries` : nombre de nouvelles tentatives en cas d'échec.

\- `retry\_delay\_minutes` : délai entre deux tentatives.

\- `timeout\_minutes` : durée maximale autorisée pour l'exécution de la tâche.



L'expression cron `0 6 \* \* \*` signifie une exécution quotidienne à 6 h UTC.



## 4. La chaîne CI/CD avec GitHub Actions



Le dépôt `kraken-bootstrap` utilise un workflow appelant le workflow réutilisable du dépôt `kraken`.



Le workflow réutilisable est organisé en trois jobs.



### 4.1 lint-test



Ce job vérifie la qualité du projet.



Il réalise notamment :



\- Le téléchargement du code avec `actions/checkout`.

\- L'installation de Python 3.12.

\- L'installation des dépendances de développement.

\- L'analyse statique avec Ruff.

\- L'exécution des tests avec Pytest.

\- La publication du rapport de tests au format JUnit.



Ce job permet de détecter les erreurs avant de construire et déployer l'application.



### 4.2 build-push



Ce job construit l'image Docker à partir du Dockerfile du projet.



L'image est publiée dans GitHub Container Registry (GHCR).



Son nom suit le format :



```text

ghcr.io/adjafatou/kraken-bootstrap:<commit\_sha>

```



L'utilisation du SHA du commit permet d'identifier précisément la version de l'application utilisée.



Le job publie l'image uniquement lors d'une exécution sur la branche `main`.



### 4.3 deploy



Ce job réalise le déploiement du DAG.



Il effectue les opérations suivantes :



1. Récupère le dépôt `kraken-bootstrap`.

2. Récupère le dépôt `kraken`, qui contient `render\_dag.py`.

3. Récupère le dépôt `deployments` à l'aide d'une clé SSH.

4. Lit le manifeste `kraken.yml`.

5. Génère le fichier Python du DAG.

6. Ajoute le fichier dans `deployments/dags/`.

7. Crée un commit et pousse les modifications sur `main`.



Le job utilise une clé SSH enregistrée dans le secret GitHub Actions `KRAKEN\_DEPLOY\_KEY`.



Le déploiement est réservé aux exécutions sur `main`. Il est donc normal que le job `deploy` soit ignoré lors des Pull Requests.



## 5. Génération du DAG



Le script `render\_dag.py` transforme les paramètres du manifeste YAML en un fichier Python compatible avec Airflow.



Le fichier généré est :



```text

deployments/dags/kraken-bootstrap.py

```



Il définit notamment :



\- L'identifiant du DAG.

\- Son planning.

\- Sa date de démarrage.

\- Les paramètres de nouvelles tentatives.

\- Le délai maximal d'exécution.

\- L'image Docker à utiliser.



Le DAG utilise `DockerOperator` pour exécuter le traitement dans un conteneur Docker.



L'image utilisée est identifiée par le SHA du commit, ce qui assure la traçabilité de la version exécutée.



## 6. Synchronisation avec Git Sync



Airflow ne récupère pas directement les modifications depuis `kraken-bootstrap`.



Le composant Git Sync surveille le dépôt `deployments`.



Sa configuration utilise notamment :



\- Le dépôt : `https://github.com/adjafatou/deployments`

\- La branche : `main`

\- La période de synchronisation : 30 secondes.

\- Le répertoire de synchronisation : `/git`.

\- Le lien symbolique : `current`.



Git Sync récupère les nouveaux commits et met à jour le lien `current`.



Airflow lit ensuite les fichiers présents dans :



```text

/opt/airflow/dags/current

```



Cette organisation permet de séparer le stockage des DAG de leur synchronisation Git.



## 7. Configuration et lancement d'Airflow



Airflow est lancé avec Docker Compose.



Le service Airflow utilise une image construite à partir de la version Apache Airflow 3.3.2 avec Python 3.12 et le fournisseur Docker.



Le service Git Sync partage un volume Docker avec Airflow.



Les deux services ont donc accès aux DAG synchronisés.



La configuration permet à Airflow de détecter les nouveaux fichiers et de les analyser automatiquement.



## 8. Tests réalisés



### 8.1 Validation de la CI



Lors de la Pull Request, les deux vérifications obligatoires ont réussi :



\- `lint-test` : succès.

\- `build-push` : succès.



Le job `deploy` a été ignoré sur la Pull Request conformément à sa condition d'exécution sur `main`.



Après fusion, la chaîne complète s'est exécutée, y compris le déploiement.



### 8.2 Vérification du déploiement



Le fichier `kraken-bootstrap.py` a été généré dans le dépôt `deployments`.



Le fichier contient notamment :



\- Le DAG `kraken-bootstrap`.

\- Le planning configuré.

\- L'image GHCR correspondant au commit.

\- Les paramètres de retries et de timeout.



### 8.3 Vérification de Git Sync



Les journaux du conteneur Git Sync ont confirmé la récupération des nouveaux commits.



Exemple de message :



```text

"msg":"updated successfully"

```



Les synchronisations ont été confirmées avec les commits suivants :



\- Déploiement initial : `cd0b485f5772a0f30ceb3383fc325c3d19cd4476`

\- Modification du planning : `e172ca3edbc17131825794e6acc49860fc49cbd2`

\- Rollback : `f3adef1111e78682520b81e735933d76c5508bf6`



### 8.4 Vérification dans Airflow



Le DAG `kraken-bootstrap` a été détecté dans l'interface Airflow.



Il a été activé puis déclenché manuellement.



La tâche `run\_job` s'est terminée avec succès.



Identifiant de l'exécution :



```text

manual\_\_2026-12-02T08:34:23.641089+00:00

```



Ce test confirme que le DAG peut être chargé et exécuté par Airflow.



## 9. Test de modification du planning



Un test a été réalisé pour vérifier que la modification du manifeste est automatiquement propagée jusqu'à Airflow.



Planning initial :



```yaml

schedule: "0 6 \* \* \*"

```



Planning de test :



```yaml

schedule: "0 7 \* \* \*"

```



La modification a été réalisée dans une branche dédiée :



```text

test/change-schedule

```



Commit de modification :



```text

b942086

```



Une Pull Request a été créée vers `main`.



Après validation des contrôles et fusion, la CI a généré et déployé le nouveau DAG.



Le fichier Python récupéré dans Airflow contenait :



```python

schedule='0 7 \* \* \*'

```



Le changement a donc été propagé automatiquement jusqu'à Airflow.



## 10. Test de rollback



Un deuxième test a été effectué pour vérifier la possibilité de revenir à une version précédente de la configuration.



Le planning a été restauré à sa valeur initiale :



```yaml

schedule: "0 6 \* \* \*"

```



Une branche dédiée a été créée :



```text

rollback/restore-schedule-6am

```



Commit de rollback :



```text

d2fd62b

```



Une Pull Request a été créée puis fusionnée dans `main`.



La CI a de nouveau généré et déployé le DAG.



Git Sync a récupéré la nouvelle version du dépôt `deployments`.



La dernière vérification du fichier généré dans Airflow a confirmé :



```python

schedule='0 6 \* \* \*'

```



Le rollback a donc été effectué avec succès.



## 11. Résultats obtenus



| Vérification | Résultat |

|---|---|

| Exécution de Ruff | Réussie |

| Exécution de Pytest | Réussie |

| Construction de l'image Docker | Réussie |

| Publication de l'image dans GHCR | Réussie |

| Génération du DAG Python | Réussie |

| Déploiement dans `deployments` | Réussi |

| Synchronisation Git Sync | Réussie |

| Détection du DAG dans Airflow | Réussie |

| Exécution manuelle du DAG | Réussie |

| Modification du planning | Réussie |

| Rollback du planning | Réussi |



## 12. Conclusion



Ce laboratoire a permis de mettre en place une chaîne de déploiement GitOps complète pour Airflow.



Les modifications sont réalisées dans Git, validées par Pull Request, contrôlées par GitHub Actions, puis déployées automatiquement.



Le dépôt `deployments` joue le rôle de source des DAG pour Airflow, tandis que Git Sync assure la synchronisation entre GitHub et l'environnement d'exécution.



Les tests de modification et de rollback démontrent que les changements de configuration peuvent être propagés et restaurés sans intervention manuelle sur les fichiers DAG dans Airflow.



Cette architecture améliore la traçabilité, la reproductibilité et la fiabilité des déploiements.





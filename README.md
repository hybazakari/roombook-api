# RoomBook API · Maven et Azure Pipelines

Le projet Java 17 vérifie la capacité des salles et les conflits de créneaux. Les intervalles sont ouverts à droite. Une réservation de 9 h à 11 h peut précéder une réservation de 11 h à 12 h.

## 1–6 · Construction locale

    java -version
    mvn -v
    mvn compile
    mvn test
    mvn package
    java -jar target/roombook-api-1.0.0-SNAPSHOT.jar
    mvn clean
    mvn dependency:tree
    mvn clean verify

compile produit les classes, test lance Surefire, package crée le JAR exécutable, clean supprime target et verify génère la couverture. Le manifeste fournit la version à App. Les rapports lisibles et XML se trouvent dans target/surefire-reports. Ouvrir target/site/jacoco/index.html pour explorer les lignes et jacoco.xml pour la CI.

JUnit Jupiter 5.10.2 amène sept dépendances transitives distinctes (API, Params, Engine, Platform Commons, Platform Engine, OpenTest4J et API Guardian), soit huit éléments avec l’agrégateur. AssertJ 3.26.0 reste en portée test. Le test de filtrage vérifie que seule la demande du groupe A est renvoyée. La fin antérieure au début couvre la levée de IllegalArgumentException.

### Expérience sur le chevauchement

Dans une copie temporaire de Reservation.java, remplacer `debut.isBefore(autre.fin)` par `!debut.isAfter(autre.fin)`. Le service appelle existante.chevauche(demande). Si la réservation de 11 h est enregistrée en premier, sa borne de début égale la fin de la demande de 9 h. Le prédicat modifié rejette alors les deux créneaux adjacents. Le test chronologique seul ne détecte pas cette mutation.

| Version vérifiée hors ligne | Réussites | Échecs |
|---|---:|---:|
| Code livré | 10 | 0 |
| Copie avec le défaut | 9 | 1 |

Le seul échec est accepteDeuxCreneauxDansOrdreInverse. Les sept tests d’origine sont complétés par le filtrage, la fin invalide et l’ordre inverse. Vérification directe avec javac --release 17, JUnit 5.12.2 et AssertJ 3.27.4 en cache. Maven 3.9.9 et Java 23 étaient installés. L’accès au dépôt Maven Central a échoué. Le taux JaCoCo reste à mesurer avec les versions du POM.

### Wrapper à générer avec accès à Maven Central

    mvn wrapper:wrapper "-Dmaven=3.9.9"
    chmod +x mvnw
    git add .mvn mvnw mvnw.cmd
    git update-index --chmod=+x mvnw
    ./mvnw clean verify

Sous Windows utiliser mvnw.cmd clean verify. Les scripts officiels nécessitent le téléchargement du plugin wrapper.

## 7–10 · Dépôt et validation des changements

Créer un dépôt Azure Repos vide roombook-api. Utiliser ce dossier comme racine. Les exemples du dossier voisin etapes illustrent le pipeline minimal puis Maven@4.

    read -p 'URL Azure Repos : ' AZURE
    git remote add azure "$AZURE"
    git push -u azure main
    git switch -c fix/chevauchement

Dans Pipelines → New pipeline, choisir Azure Repos Git et le fichier azure-pipelines.yml existant. Créer l’environnement recette avant la première exécution. Sous Repos → Branches → main → Branch policies, exiger un relecteur et une Build Validation obligatoire liée au pipeline. Pour un exercice individuel, permettre l’auto-approbation si autorisée. Azure Repos déclenche la validation de PR par cette politique.

Sur la branche de test, introduire la mutation décrite plus haut, valider puis pousser. Ouvrir une PR vers main et consulter Tests. La validation doit bloquer la fusion. Restaurer le prédicat strict et pousser la correction.

    git add src/main/java/ma/insea/roombook/Reservation.java
    git commit -m "Tester la détection du défaut de borne"
    git push -u azure fix/chevauchement
    # Après observation de l’échec, annuler le commit de démonstration
    git revert --no-edit HEAD
    git push

Maven@4 publie les résultats Surefire. Une étape shell mvn -B -ntp clean verify seule fournit le statut et les journaux mais nécessite une tâche supplémentaire pour alimenter Tests.

## 11–13 · Cache, recette et image

Comparer deux builds avec le même POM, le second après un changement du README. Relever le cache hit et les durées. Consulter Code Coverage et télécharger app pour lancer le JAR. Le cache contient les dépendances, alors que l’artefact contient le livrable.

Dans Environments → recette → Approvals and checks, ajouter une approbation manuelle. Le stage DeployRecette utilise le JAR du build réussi sur main. Une PR exécute seulement Build. La recette lance une démonstration sur l’agent. L’historique de l’environnement associe chaque exécution à son commit.

Le bonus Docker est désactivé par défaut. Créer la connexion Docker Registry dockerhub-connexion avec un jeton Docker Hub puis renseigner dockerHubUser au lancement sur main. Le stage Image publie les tags BuildId et latest. Le Dockerfile sépare le JDK de construction du JRE final.

Le workflow .github/workflows/ci.yml propose le même build sur GitHub Actions. Créer d’abord le dépôt vide correspondant à origin et utiliser git push -u origin main pour l’activer.


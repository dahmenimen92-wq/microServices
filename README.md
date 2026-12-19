# Architecture Microservices & Pipeline DevOps
## 1. Architecture du projet
Ce projet met en œuvre une architecture microservices basée sur Spring Boot et Spring Cloud, dans laquelle chaque fonctionnalité est découpée en un service indépendant. 

Au cœur du système, le serveur Eureka (port 8761) joue le rôle d’annuaire central : chaque microservice s’y enregistre automatiquement au démarrage, ce qui leur permet de se localiser dynamiquement par leur nom sans utiliser d’adresses IP fixes. 

La passerelle Spring Cloud Gateway (port 8181) constitue quant à elle le point d’entrée unique pour l’utilisateur ; elle reçoit toutes les requêtes externes et les redirige vers le microservice concerné en interrogeant Eureka.

Concernant la logique métier, le service Calculatrice (port 8084) réalise les opérations mathématiques de base, comme la somme, et assure le stockage des données dans la base MySQL (port 3306). 

Le service CalculStatistique (port 8083) calcule des indicateurs statistiques, comme la moyenne, en appelant à distance le service Calculatrice grâce à OpenFeign, un client HTTP déclaratif qui s’appuie sur Eureka pour retrouver automatiquement l’instance du service Calculatrice disponible.

L’utilisateur envoie sa requête à la Gateway
la Gateway demande à Eureka où se trouve le service demandé
CalculStatistique utilise OpenFeign pour demander le calcul à Calculatrice
Calculatrice enregistre les données dans MySQL (3306).

## 2. Build Maven et Tests locaux (Sans conteneur)
### Exécution et validation locale avec MySQL (XAMPP)
Avant de passer aux conteneurs, l’architecture complète a été testée localement dans IntelliJ. Après avoir démarré MySQL via XAMPP et créé la base de données `calculdb1`, les quatre microservices ont été lancés dans l’ordre à partir d’Eureka.

<img width="940" height="175" alt="image" src="https://github.com/user-attachments/assets/20204c32-6df8-4631-a4a3-3f8b4d6eedb7" />
### Compilation Maven, génération des JARs et correction d’encodage
Comme chaque microservice est indépendant, ils ont tous été compilés séparément à l’aide de Maven. Pour chacun d’eux, la construction commence par nettoyer les anciens fichiers générés, compiler le code Java, exécuter les tests unitaires puis rassembler l’application et son serveur intégré dans un seul fichier exécutable JAR prêt à être lancé.

Lors de la compilation du service Calculatrice, Maven a bloqué sur la lecture de son fichier de configuration. En effet, Maven attend par défaut des fichiers enregistrés au format universel UTF-8, alors que ce fichier était sauvegardé dans un ancien encodage (ISO) qui ne gérait pas correctement les accents français présents dans ses commentaires. En convertissant ce fichier en UTF-8, Maven a pu lire les configurations sans erreur et générer avec succès les quatre fichiers exécutables.

<img width="940" height="168" alt="image" src="https://github.com/user-attachments/assets/371822ba-c7f7-4111-935e-62b87eb9aeef" />

# 3. Mise en place de l’intégration continue (CI Maven)
Afin de détecter automatiquement toute erreur à chaque envoi de code sur GitHub, un premier workflow GitHub Actions a été créé. Comme les serveurs GitHub ne disposent pas de XAMPP et que les tests du service Calculatrice nécessitent une base MySQL active au démarrage, un conteneur MySQL temporaire a été intégré directement dans le job de compilation. Ce workflow permet ainsi à Maven de compiler et de tester les quatre microservices en parallèle dans un environnement propre et fidèle à la configuration d'origine.

<img width="940" height="134" alt="image" src="https://github.com/user-attachments/assets/bea63dc0-5113-4c46-9009-a503a0a747e2" />
<img width="940" height="337" alt="image" src="https://github.com/user-attachments/assets/14b63655-63fb-4d47-83c4-2ef9ea5b0c9d" />

# 4. Conteneurisation et Orchestration (Docker & Docker Compose)
## Création des Dockerfiles et construction des images
Un fichier Dockerfile a été ajouté dans chacun des quatre microservices afin d’empaqueter son fichier .jar dans un environnement isolé et portable. La construction des images avec Docker permet ainsi de garantir que chaque service s’exécutera exactement de la même manière sur n’importe quelle machine, indépendamment des logiciels installés localement.

<img width="789" height="232" alt="image" src="https://github.com/user-attachments/assets/29e4b9e3-97bb-4852-9aa8-486cc35032cb" />
<img width="940" height="53" alt="image" src="https://github.com/user-attachments/assets/56e0312e-6aea-44f9-8043-a712efef6dfb" />
<img width="940" height="184" alt="image" src="https://github.com/user-attachments/assets/b86aea0f-c8f8-4b4d-b9d0-4432a3b3f745" />

## Orchestration et ajustements réseau dans Docker Compose
Pour éviter de lancer et de relier manuellement cinq conteneurs séparés, un fichier unique docker-compose.yml a été créé à la racine afin de démarrer MySQL et les quatre microservices sur un même réseau privé.

Lors de cette mise en place, deux ajustements ont été apportés à la configuration des conteneurs. D'une part, comme la configuration initiale de la passerelle Gateway ne définissait pas explicitement l'adresse du serveur Eureka, elle cherchait encore à se connecter sur son adresse locale à l'intérieur du conteneur ; l'adresse du conteneur Eureka lui a donc été transmise via une option Java au démarrage. D'autre part, une politique de redémarrage automatique en cas d'échec a été ajoutée au service Calculatrice, car Docker lance les conteneurs en parallèle et MySQL a besoin de quelques secondes supplémentaires pour initialiser la base calculdb1 au premier démarrage. Une fois ces deux ajustements appliqués, tous les services se sont enregistrés comme actifs et les requêtes ont répondu normalement.

<img width="940" height="35" alt="image" src="https://github.com/user-attachments/assets/508c0efc-288e-435f-a196-4b4db853cb55" />
<img width="940" height="200" alt="image" src="https://github.com/user-attachments/assets/4762c199-28fe-44f7-80b6-a4e895dcabc1" />
<img width="717" height="770" alt="image" src="https://github.com/user-attachments/assets/0d5dcf3c-4959-4dde-9ef7-bda544afb986" />

# 5. Extension du Pipeline CI/CD avec Docker Compose
Après avoir validé l’orchestration en local, le workflow GitHub Actions a été enrichi par une seconde étape dédiée au test complet de l’environnement conteneurisé. Comme les fichiers .jar générés localement sont ignorés par Git, ce nouveau job s’exécute uniquement lorsque la compilation Maven réussit : il reconstruit les fichiers exécutables, crée les images Docker, démarre l’ensemble des cinq conteneurs avec Docker Compose, attend leur initialisation pour inspecter leur état et leurs journaux d’exécution, puis arrête proprement l’environnement.

<img width="940" height="184" alt="image" src="https://github.com/user-attachments/assets/13cbe98c-6ffa-44ee-8703-2990a38343fe" />
<img width="882" height="114" alt="image" src="https://github.com/user-attachments/assets/68e782ea-cf8d-4faa-bd83-946c819dcc00" />
<img width="940" height="259" alt="image" src="https://github.com/user-attachments/assets/b23779c3-5184-47b4-b184-02f11d19ddc2" />

# 6. Monitoring avec Actuator, Prometheus et Grafana
## Ajout des dépendances et exposition des métriques
En environnement DevOps, il est essentiel de pouvoir surveiller les applications après leur déploiement. Pour cela, les dépendances Actuator et Prometheus ont été ajoutées aux services Calculatrice et CalculStatistique, puis leurs points d’accès de santé et de métriques ont été activés dans les fichiers de propriétés afin de rendre disponibles en temps réel les données techniques sur l’état des services et l’utilisation de la machine virtuelle Java.
<img width="940" height="84" alt="image" src="https://github.com/user-attachments/assets/7c168c4b-9698-4427-be09-ce5b90887e30" />
<img width="940" height="57" alt="image" src="https://github.com/user-attachments/assets/16e38206-4b69-4b90-914d-ba63084e9a42" />

## Collecte des métriques avec Prometheus
Les deux microservices modifiés ont été reconstruits et redémarrés avec Docker Compose afin de prendre en compte ces nouveaux endpoints.
<img width="940" height="77" alt="image" src="https://github.com/user-attachments/assets/b368b13d-4c8e-434d-8642-74c007f28559" />
 Un fichier de configuration prometheus.yml a ensuite été créé pour demander à Prometheus de collecter les métriques toutes les 15 secondes via l’adresse de la machine hôte, puis un conteneur Prometheus a été lancé sur le port 9091, confirmant que toutes les cibles surveillées étaient bien actives.
 <img width="940" height="37" alt="image" src="https://github.com/user-attachments/assets/09e4a0cc-c2e2-44af-bdec-8052fe97c33e" />
 <img width="940" height="447" alt="image" src="https://github.com/user-attachments/assets/d8b2e291-0706-4c98-a5f1-4af3e34d685f" />

## Visualisation en temps réel avec Grafana
Pour transformer les données collectées par Prometheus en graphiques facilement interprétables, un conteneur Grafana a été lancé sur le port 3000 et relié à Prometheus en tant que source de données.
<img width="940" height="33" alt="image" src="https://github.com/user-attachments/assets/58999fa8-00cf-4a9b-a3dd-4c010d470ab7" />
<img width="940" height="492" alt="image" src="https://github.com/user-attachments/assets/683ee764-77aa-4c19-8b63-8fa05c3b01d7" />
<img width="940" height="354" alt="image" src="https://github.com/user-attachments/assets/57410340-0c31-4244-9c16-40610678076c" />
Un tableau de bord personnalisé a ensuite été créé avec trois panneaux permettant de suivre en direct la disponibilité des microservices, la consommation mémoire de la JVM et le nombre de threads actifs.
<img width="853" height="320" alt="image" src="https://github.com/user-attachments/assets/6b0cd98a-3c1e-486c-819e-af55e515e4b6" />
<img width="940" height="467" alt="image" src="https://github.com/user-attachments/assets/47b64f79-ef9b-4835-bfc4-abe9c8ec931e" />
<img width="940" height="472" alt="image" src="https://github.com/user-attachments/assets/7bf15bdc-0827-42ca-9efb-b4607c3cca12" />

## Validation du monitoring dans le pipeline CI/CD
Une fois les métriques validées dans Prometheus et Grafana, les fichiers modifiés pour la supervision (`pom.xml`, `application.properties` et `prometheus.yml`) ont été enregistrés et envoyés sur GitHub. Ce nouvel envoi a automatiquement déclenché une troisième exécution complète du pipeline CI/CD sur GitHub Actions, confirmant que l’ensemble des microservices continue de compiler, passer les tests et démarrer correctement dans Docker avec la supervision activée.
<img width="940" height="126" alt="image" src="https://github.com/user-attachments/assets/d4089224-f731-4074-9bfe-e2f47034ebbf" />
<img width="940" height="314" alt="image" src="https://github.com/user-attachments/assets/a64b2ed2-b1b7-4630-b1bc-b3e01450eeb0" />

# 7. Publication finale sur Docker Hub
Jusqu’à cette étape, les quatre images Docker n’existaient que localement sur notre ordinateur, ce qui empêchait de les lancer depuis une autre machine. Pour les rendre accessibles en ligne, nous avons utilisé Docker Hub, qui fonctionne comme GitHub mais pour stocker et partager des images Docker prêtes à être exécutées.

Après s’être connecté au compte Docker Hub, chaque image locale a été renommée avec `docker tag` afin d’y ajouter le nom du compte devant le nom de l’image, ce qui permet à Docker de savoir sur quel compte l’envoyer.
<img width="940" height="169" alt="image" src="https://github.com/user-attachments/assets/db9ba224-29c3-4f0e-8a5e-1a64cc974aaf" />
<img width="940" height="25" alt="image" src="https://github.com/user-attachments/assets/68cb6733-87fe-4ff2-8272-bc87808f93dc" />
Enfin, la commande `docker push` a permis d’envoyer les quatre images sur Docker Hub. Grâce à cette dernière étape, n’importe quel autre ordinateur ou serveur peut désormais télécharger et démarrer directement les microservices depuis Internet sans avoir besoin d’installer Maven ni de recompiler le code Java.
<img width="940" height="36" alt="image" src="https://github.com/user-attachments/assets/40241240-ae1a-4dd9-b494-143f4c2ebb6b" />
<img width="940" height="428" alt="image" src="https://github.com/user-attachments/assets/02ece066-0e84-409a-bb9a-5d9445104f38" />
















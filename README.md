# L’Houcine El Assri

**Cloud & DevOps junior · Élève ingénieur à l’INSEA · Stage PFE de 6 mois dès février 2027**

En dernière année de Data and Software Engineering à Rabat, je travaille sur la fiabilité des déploiements et les contrôles de sécurité dans les pipelines CI/CD. Je recherche un stage au Maroc, en priorité à Rabat et ses environs ou à Casablanca et ses environs.

## [Golden Pipeline · Projet de fin d’année chez OCP](projects/pfa-pipeline.md)

- Une CI GitHub Actions commune à **deux applications Java** pour exécuter les tests Maven, rechercher des secrets et analyser les images Docker avec Trivy.
- Pendant le stage, une même image contrôlée puis publiée sur GHCR et Amazon ECR. Les quatre jobs d’une exécution de référence ont réussi jusqu’au déploiement de Tasks API sur EC2 via AWS Systems Manager.
- Huit scénarios simulés pour vérifier la mise à jour et le retour arrière, notamment en cas d’échec du téléchargement, de contrôle de santé négatif ou d’interruption.

[Architecture et vérifications](projects/pfa-pipeline.md)

## [Skill Exchange · Contribution backend et DevOps](projects/skill-exchange-devops.md)

Projet réalisé avec EL KIHEL Mehdi et CHARAF Said. La CI réutilise le workflow Java du Golden Pipeline pour le backend. Un test isolé sous Docker Compose provoque une panne du backend et vérifie le retour à la version précédente. Le déploiement automatique sur la machine locale fait l’objet d’une validation distincte.

**Extensions personnelles prévues** — mesure du temps de restauration, tests d’isolation réseau, gestion des accès PostgreSQL avec HashiCorp Vault et suivi des incidents avec Prometheus et Grafana. [Plan de validation et contrôles DevSecOps](projects/pfa-pipeline.md#extensions-personnelles-prévues)

## Projets publics à explorer

| Projet | Ce qu’il montre | Pour commencer |
| --- | --- | --- |
| **[Cabinet médical](https://github.com/elassri538/cabinet-medical-docker)** | Contribution DevOps à une application en équipe : Docker multistage, Compose, MySQL persistant, configuration et tests locaux | [Guide et vérifications](https://github.com/elassri538/cabinet-medical-docker#readme) |
| **[Efficacité énergétique](https://github.com/elassri538/insea-ml-energy-efficiency)** | Comparaison de cinq modèles de régression sur 768 observations UCI ; pipelines de prétraitement et validation croisée | [Notebook exécuté](https://github.com/elassri538/insea-ml-energy-efficiency/blob/main/Projet_03_Efficacite_Energetique.ipynb) |
| **[Mini Shell en C](https://github.com/elassri538/mini_shell)** | Commandes internes, entrées standard, exécution de commandes via le shell système, compilation et tests de régression | [Compiler et essayer](https://github.com/elassri538/mini_shell#compiler-et-lancer) |

## Compétences mobilisées

| Domaine | Pratique dans les projets |
| --- | --- |
| CI/CD | Git, GitHub Actions, tests, publication d’images et restauration |
| Conteneurs | Docker, Docker Compose, Nginx |
| Sécurité | Trivy, gestion des secrets, OIDC et contrôle des permissions |
| Cloud | AWS EC2, ECR, IAM, Systems Manager |
| Infrastructure as Code | Terraform |
| Systèmes et scripts | Linux, Bash |

**En cours d’apprentissage :** Kubernetes et approfondissement de l’observabilité.

Les projets en équipe précisent le périmètre de contribution. Les README donnent les étapes de lancement, les vérifications disponibles et les limites techniques.


# Golden Pipeline · CI/CD Java et déploiement AWS

Projet de fin d’année chez OCP Group, puis extensions personnelles. La CI commune a été utilisée sur **deux applications Java**, Tasks API et le backend de Skill Exchange. Le déploiement sur EC2 concerne Tasks API.

## Ce que vérifie la chaîne

| Étape | Contrôle |
| --- | --- |
| Tests de déploiement | Les scripts Bash exécutent huit scénarios de transaction ou d’interruption avec des commandes Docker, AWS et HTTP simulées. |
| Construction | Maven compile et teste le code. Trivy recherche des secrets et analyse les vulnérabilités de l’image Docker. |
| Publication | Le job récupère l’image contrôlée, la publie sur GHCR et Amazon ECR et transmet son identifiant de contenu (digest). |
| Déploiement | AWS Systems Manager lance la mise à jour sur EC2. Le script contrôle les conteneurs, le statut de santé UP et la réponse de l’API via Nginx. |

Les **quatre jobs** de l’exécution GitHub Actions `42402504315` ont réussi. Ce résultat historique porte sur un déploiement précis. Les journaux et le code d’infrastructure sont privés.

## Que se passe-t-il en cas de panne ?

Si le téléchargement échoue avant la modification des fichiers, la configuration active reste en place. Après modification, un échec déclenche une tentative de restauration de la configuration précédente et un nouveau contrôle du service. Le retour arrière couvre l’application et sa configuration. Les migrations PostgreSQL nécessitent une stratégie distincte.

Le test de santé simule notamment une réponse HTTP 200 dont le contenu indique `DOWN`. Le script doit détecter cet échec et restaurer les fichiers précédents.

## Réutilisation

Le workflow partagé reçoit le chemin de l’application et la version de Java. Chaque projet conserve ses tests métier et ses règles de déploiement. [Voir l’intégration dans Skill Exchange](skill-exchange-devops.md).

## Extensions prévues

- **Fiabilité du déploiement** — diagnostiquer et corriger le CD local de Skill Exchange, reproduire une panne avec de vrais conteneurs et vérifier la version restaurée et la persistance des données. Mesurer les durées de déploiement, de détection et de retour arrière sur plusieurs essais.
- **DevSecOps** — renforcer les contrôles Trivy, intégrer Gitleaks pour les secrets, Semgrep pour le code et Checkov pour Terraform. Produire un inventaire des composants logiciels (SBOM) et vérifier les conditions de blocage du pipeline.

[Démo du projet (accès selon visibilité du dépôt)](https://github.com/elassri538/pfa-ci-cd-cloud-devops) · [Profil GitHub](../README.md)

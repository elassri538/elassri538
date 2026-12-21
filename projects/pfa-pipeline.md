# Golden Pipeline · CI/CD Java et déploiement AWS

**Stage PFA chez OCP Group · juillet–août 2026.** Le périmètre du stage comprenait les contrôles Trivy, la publication de l’image, le déploiement sur EC2, le contrôle de santé et les huit scénarios simulés de retour arrière ou de mise à jour.

La CI commune a été utilisée sur **deux applications Java**, Tasks API et le backend de Skill Exchange. Le déploiement sur EC2 concerne Tasks API.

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

## Réseau du PFA

Nginx reçoit les requêtes et transmet le trafic à Tasks API sur le réseau Docker `web`. L’API rejoint aussi le réseau interne `data` pour accéder à PostgreSQL. Nginx ne rejoint pas ce réseau et le port de PostgreSQL n’est pas publié sur l’hôte.

## Extensions personnelles prévues

- **Fiabilité du déploiement** — diagnostiquer et corriger le CD local de Skill Exchange, reproduire une panne avec de vrais conteneurs et vérifier la version restaurée et la persistance des données. Mesurer les durées de déploiement, de détection et de retour arrière sur plusieurs essais.
- **DevSecOps** — renforcer les contrôles Trivy, intégrer Gitleaks pour les secrets, Semgrep pour le code et Checkov pour Terraform. Produire un inventaire des composants logiciels (SBOM) et vérifier les conditions de blocage du pipeline.

### Comment valider les prochaines étapes

| Domaine | Expérience prévue en laboratoire | Preuve attendue |
| --- | --- | --- |
| Fiabilité | Créer une donnée témoin, déployer une version défaillante puis contrôler le service après restauration. | Version initiale retrouvée, donnée lisible et durée médiane sur cinq essais, avec le nombre d’échecs. |
| Réseau | Tester la résolution DNS et la connexion TCP depuis chaque réseau Compose. Vérifier le certificat TLS du proxy local. | Connexion à PostgreSQL depuis l’API, absence d’accès direct depuis le réseau web seul et certificat accepté pour le nom prévu. |
| HashiCorp Vault | Délivrer des identifiants PostgreSQL temporaires à droits limités. Renouveler les accès de l’application puis révoquer les anciens. | Nouvelle connexion refusée avec les anciens identifiants et requête métier réussie avec les nouveaux. |
| Observabilité | Suivre les erreurs HTTP et la latence avec Prometheus et Grafana lors d’une panne contrôlée. | Alerte déclenchée puis résolue, chronologie de l’incident et procédure de reprise. |
| Kubernetes et GitOps | Reproduire le déploiement sur un cluster local et gérer la version déclarée avec Argo CD. | Retour à la version saine par annulation du changement Git et vérification de l’API. |

[Profil GitHub](../README.md)

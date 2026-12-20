# Skill Exchange — contribution DevOps

Skill Exchange est une plateforme académique d’échange de compétences entre étudiants, réalisée en équipe avec EL KIHEL Mehdi et CHARAF Said. Le dépôt source est privé.

## Ma contribution

- Sécurisation des accès et prise en compte des secrets dans la configuration.
- Ajout et exécution de tests automatisés.
- Conteneurisation de l’application et préparation d’un environnement de démonstration local.
- Intégration de la CI Java réutilisable issue du PFA.
- Vérification d’un scénario de restauration lors d’une démonstration de déploiement.

## Résultats de validation

L’exécution GitHub Actions `42782913024` a validé trois jobs. Le backend utilise le workflow Java partagé du [Golden Pipeline](pfa-pipeline.md). Le frontend React dispose de sa propre construction et d’une analyse d’image. Le troisième job charge les images contrôlées, provoque une panne du backend dans un environnement Docker Compose isolé et vérifie le retour arrière.

Le déploiement automatique local est une opération distincte. Lors de l’exécution `42783562345`, l’étape de déploiement et de vérification de santé a échoué.

## Extensions prévues

- **Fiabilité du déploiement** — diagnostiquer et corriger le CD local de Skill Exchange, reproduire une panne avec de vrais conteneurs et vérifier la version restaurée et la persistance des données. Mesurer les durées de déploiement, de détection et de retour arrière sur plusieurs essais.

[Retour au profil](../README.md)

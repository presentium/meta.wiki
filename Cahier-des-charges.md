# Cahier des charges pour le projet Presentium

## Introduction
Le présent document établit les spécifications et les exigences pour le développement d'un système de contrôle des présences

## Contexte
La HEIG-VD manque d'un moyen fiable et efficace afin de vérifier la présence des élèves à un cours.

Les solutions utilisées actuellement sont les suivantes :

- Passage d'une liste de présence papier auprès des élèves
- Utilisation du système de contrôle de présence de Cyberlearn

Aucune de ces deux solutions permet à la fois de vérifier les présences efficacement et en étant sûr que les élèves sont bien présents physiquement.

## Description
Pour répondre au besoin de la HEIG-VD en matière de vérification efficace et fiable de la présence des élèves à un cours, nous proposons la création d'une plateforme web dotée de fonctionnalités spécifiques pour les professeurs, les administrateurs et les élèves. En outre, nous introduisons un système de boîtiers de présence pour garantir une vérification physique de la présence des étudiants.

La plateforme permettra aux professeurs de se connecter et d'y gérer leurs cours.

Les élèves auront la possibilité de lier leur carte étudiante à leur compte HEIG-VD et d'accéder à la liste des cours auxquels ils sont inscrits, avec la capacité de consulter leur taux de présence pour chaque cours suivi.

Le système de boîtiers de présence opérera en deux modes principaux : le mode "enregistrement" et le mode "présence". Dans le mode "enregistrement", les professeurs auront la possibilité de sélectionner un étudiant parmi la liste des étudiants du cours et de lier sa carte étudiante avec cet étudiant, enregistrant ainsi sa présence. Dans le mode "présence", les étudiants devront passer leur carte étudiante sur le boîtier afin d'enregistrer leur présence au cours.

L'ensemble de ces fonctionnalités offrira à la HEIG-VD un moyen fiable et efficace de gérer la présence des élèves à ses cours, en combinant des méthodes manuelles et technologiques pour garantir une vérification précise de la présence physique des étudiants.

## Plateforme web centralisée
### Besoins fonctionnels
- La plateforme doit être accessible depuis n'importe quel navigateur web, sans nécessiter l'installation de logiciels supplémentaires.
- Import Classes
- Connexion enseignant
- Les dispositifs sont identifiés auprès de la plateforme web par un certificat valide
- Activer une classe pour un dispositif
- Consulter l'historique des présences pour chaque classe
- Supprimer un dispositif

### Exigences non-fonctionnelles
-

## Dispositif
### Besoins fonctionnels
- Update OTA
- Register sécurisé via YubiKey
- Lire les cartes étudiants
- Enregistrer les étudiants
- Toutes les communications avec la plateforme web doivent être sécurisées et les identitées vérifiées (certs)

### Exigences non-fonctionnelles
- Possible d'installer, configurer et enregistrer un nouveau dispositif en moins de 30 minutes par un technicien

## CI/CD / Infrastructure
### Besoins fonctionnels
- L'infrastructure doit être gérée via iac et des pipelines automatisées
- Tous les composants des logiciels seront automatiquement packagé et publiés à chaque release
- Une plateforme de monitoring doit être mise en place afin de permettre une surveillance complète du système

### Exigences non-fonctionnelles
- Il doit être possible de déployer une nouvelle infrastructure en moins de 2 heures par un technicien qualifié

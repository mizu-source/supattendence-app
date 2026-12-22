# supattendence-app
Northbridge QR : application Android de gestion des présences universitaires. Le professeur lance un cours et affiche un code QR qui change toutes les 15 secondes ; les étudiants le scannent pour valider leur présence. Kotlin, Jetpack Compose, CameraX. Nécessite un serveur Northbridge QR.

# Northbridge QR

**Northbridge QR** est une application mobile de gestion des présences pour l'université. Le professeur lance un cours et affiche un code QR qui change toutes les 15 secondes. Les étudiants le scannent avec leur téléphone pour enregistrer leur présence.

## Fonctionnalités

**Professeur**
- Consulter son emploi du temps
- Démarrer un cours et afficher le code QR en direct
- Suivre la liste des présents en temps réel
- Clôturer la séance : les étudiants qui n'ont pas scanné sont marqués absents
- Corriger une présence après la clôture

**Étudiant**
- Scanner le code QR du cours avec la caméra
- Consulter son historique de présences

## Sécurité

- Le code QR est signé (HMAC-SHA256) et expire rapidement.
- Un étudiant ne peut valider sa présence que pour son propre groupe.
- Chaque compte étudiant est lié à un seul téléphone. L'administrateur peut le délier.
- Le jeton de connexion est stocké de façon chiffrée sur le téléphone (Android Keystore).

## Technologies

- **Application :** Kotlin, Jetpack Compose, CameraX, ML Kit
- **Serveur :** Java 21, Spring Boot, PostgreSQL, Docker

## Installation

1. Téléchargez le fichier `.apk` dans la section **Releases** de ce dépôt.
2. Sur votre téléphone Android, ouvrez le fichier et autorisez l'installation depuis cette source si Android le demande.
3. Ouvrez l'application, touchez **Server address** et saisissez l'adresse du serveur.
4. Connectez-vous avec votre adresse e-mail universitaire.

> **Important :** l'application nécessite un serveur Northbridge QR en fonctionnement. Sans serveur accessible, la connexion échouera.

## Version

Version de démonstration (v1.0), pour Android 8.0 et plus.

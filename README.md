
<div align="center">

# ☕ Machine à café automatique

![TIA Portal](https://img.shields.io/badge/Siemens-TIA_Portal-009999?style=for-the-badge&logo=siemens&logoColor=white)
![PLC](https://img.shields.io/badge/API-Programme-2E8B57?style=for-the-badge)
![HMI](https://img.shields.io/badge/IHM-Écrans-E67E22?style=for-the-badge)
![3D](https://img.shields.io/badge/Modèle-3D-8E44AD?style=for-the-badge)

<div align="center">

**Automatisation industrielle avec Siemens TIA Portal**


</div>

---


## Aperçu du projet

- Programmation de l'automate programmable industriel
- Interface homme-machine pour la supervision et les commandes
- Architecture adaptée aux séquences de préparation automatique
- Base disponible pour la simulation et les essais hors ligne
## Description du cahier des charges
<img width="1211" height="832" alt="cahier_de_charge" src="https://github.com/user-attachments/assets/45920ec6-570e-4b97-93ad-5c32ea03e666" />
Il s'agit d'automatiser par un automate (PLC) une machine à café à pièces.

## Fonctionnement :

1. Le détecteur reconnaît l'insertion d'une pièce.
2. Un gobelet est distribué (Q0.1).
3. Le café (Q0.2) et l'eau chaude (Q0.3) sont versés dans le bac de mélange.
4. Le mélangeur (Q0.4) prépare la boisson.
5. La vanne de sortie (Q0.5) remplit le gobelet, puis le système revient à l'état initial.
   
| Élément |	Adresse |
|---|---|
| Distributeur de gobelets	| Q0.1 |
| Vanne café |	Q0.2 |
| Vanne eau chaude |	Q0.3 |
| Mélangeur	| Q0.4 |
| Vanne de sortie |	Q0.5 |

## Structure du dépôt

| Élément | Rôle |
|---|---|
| [`Automatic Coffee Machine.ap17`](Automatic%20Coffee%20Machine.ap17) | Fichier principal du projet TIA Portal |
| [`AdditionalFiles/`](AdditionalFiles/) | Ressources complémentaires du projet |
| [`System/`](System/) | Informations internes utilisées par TIA Portal |
| [`IM/`](IM/) | Données d'interface et d'indexation |
| [`Vci/`](Vci/) | Fichiers techniques du projet |
| [`XRef/`](XRef/) | Références croisées du projet |

## Prérequis

- **Siemens TIA Portal** avec une version compatible avec `.ap17`
- **Système d'exploitation Windows**
- Automate Siemens pour le déploiement sur matériel, ou un environnement de simulation

> [!IMPORTANT]
> Vérifiez la version TIA Portal requise avant d'ouvrir le projet. Une version incompatible peut empêcher l'ouverture ou nécessiter une migration.

## Installation

1. Clonez le dépôt :

   ```bash
   git clone https://github.com/AyoubNouayti/coffee-machine-tia-portal.git
   cd coffee-machine-tia-portal
   ```

2. Lancez TIA Portal.
3. Sélectionnez **Ouvrir un projet existant**.
4. Ouvrez le fichier `Automatic Coffee Machine.ap17`.
5. Attendez la fin de l'analyse et de l'ouverture du projet.

## Utilisation

1. Examinez les blocs API, les écrans IHM et les paramètres de communication.
2. Compilez le projet avant tout déploiement.
3. Effectuez les essais en simulation si disponible.
4. Transférez le programme vers l'automate après vérification.

## Bonnes pratiques

- Sauvegardez une copie avant toute modification
- Documentez chaque changement dans le code et l'IHM
- Testez les transitions, les arrêts d'urgence et les conditions d'erreur
- N'utilisez pas le programme sur du matériel réel sans validation complète

## Dépannage

| Problème | Solution |
|---|---|
| Le projet ne s'ouvre pas | Utilisez une version TIA Portal compatible avec le format `.ap17` |
| Des erreurs de compilation apparaissent | Vérifiez les composants matériels, pilotes et paramètres de communication |
| Aucun transfert possible | Contrôlez le type d'automate, l'adresse réseau et la connexion |

## Auteur

Créé par **Ayoub Nouayti**

## Licence

Projet personnel — tous droits réservés.

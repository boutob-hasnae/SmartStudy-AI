# 📚 SmartStudy AI

### Assistant de révision et d'organisation du travail étudiant

## 1. Présentation du projet

SmartStudy AI est une application mobile développée avec Flutter et Dart. Elle aide les étudiants à organiser leurs révisions, suivre leur progression et identifier les modules à réviser en priorité.

L'application utilise un système de recommandation basé sur des règles pédagogiques locales pour proposer un classement personnalisé des modules.

## 2. Objectifs du projet

- Centraliser les modules de l'étudiant.
- Organiser les séances de révision.
- Suivre le niveau de maîtrise de chaque module.
- Calculer automatiquement les priorités de révision.
- Afficher des recommandations accompagnées de justifications.

## 3. Fonctionnalités principales

### Gestion des modules

- Ajouter un module.
- Modifier un module.
- Supprimer un module.
- Consulter les informations des modules.
- Filtrer les modules selon la proximité des contrôles.

### Gestion des séances

- Ajouter une séance de révision.
- Définir sa date et sa durée.
- Marquer une séance comme terminée.
- Consulter l'historique des séances.
- Calculer le temps total de révision effectué.

### Système de recommandation

- Calculer un score de priorité pour chaque module.
- Classer les modules par ordre décroissant de priorité.
- Afficher les trois modules prioritaires.
- Expliquer chaque recommandation.

### Tableau de bord

- Afficher les contrôles proches.
- Afficher le temps de révision effectué.
- Présenter la recommandation du jour.

## 4. Simulation de l'intelligence artificielle

Le MVP utilise un système de recommandation local basé sur une formule pédagogique :

**Score = 3 × (5 - maîtrise) + 2 × coefficient + bonus de proximité du contrôle.**

Les modules ayant les scores les plus élevés sont considérés comme prioritaires.

**Important :** il s'agit d'une simulation locale basée sur des règles explicites et non d'un modèle d'intelligence artificielle entraîné.

## 5. Technologies utilisées

- Flutter : développement de l'application mobile.
- Dart : langage de programmation.
- Provider : gestion de l'état et partage des données entre les écrans.
- Git et GitHub : gestion des versions et collaboration.

## 6. Organisation du projet

```text
lib/
├── main.dart
├── models/
│   ├── priority_result.dart
│   ├── study_module.dart
│   └── study_session.dart
│
├── screens/
│   ├── home_screen.dart
│   ├── modules_screen.dart
│   ├── add_module_screen.dart
│   ├── planning_screen.dart
│   ├── add_session_screen.dart
│   └── recommendations_screen.dart
├── widgets/
│   ├── module_card.dart
│   ├── module_priority_card.dart
│   └── session_card.dart
├── providers/
│   └── study_provider.dart
└── data/
    ├── sample_data.dart
    └── priority_calculator.dart
```

## 7. Installation et lancement

### Prérequis

- Flutter installé.
- Dart installé.
- Android Studio ou VS Code.
- Un émulateur Android ou un téléphone Android.

### Installation

```bash
git clone https://github.com/boutob-hasnae/SmartStudy-AI.git
cd SmartStudy-AI
flutter pub get
```

### Lancement

```bash
flutter run
```

## 8. Collaboration et organisation du travail

Chaque membre de l'équipe est responsable des tâches qui lui sont attribuées.

### Règles de collaboration

- Chaque membre travaille sur sa propre branche Git.
- Les modifications sont envoyées avec des commits explicites.
- Les fonctionnalités sont intégrées à la branche principale après vérification.
- Éviter de modifier simultanément les mêmes fichiers sans coordination.
- Tester les fonctionnalités avant de proposer une fusion (Pull Request).

## 9. Équipe du projet

| Membre | Responsabilité |
|---|---|
| Akachar Ghizlan | Développement de l'écran Accueil |
| Abdelkhalqui Soukayna | Développement de l'écran Mes modules |
| Bounail Lamiaa | Développement de l'écran Ajouter / Modifier un module |
| Lachaal Amal | Développement de l'écran Planning et gestion des séances |
| Boutob Hasnae | Développement de l'écran Recommandations et calcul des priorités |

## 10. Établissement

**ENIAD Berkane**

**Filière :** Intelligence Artificielle

**Module :** Développement mobile multiplateforme

**Année universitaire :** 2026–2027

**Encadrant :** Pr. Mohamed Boudchiche

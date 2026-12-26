# ADR-0001 : Architecture hexagonale légère

- Statut : accepté
- Date : 2026-12-26
- Portée : version 1 (spec #13), prépare la version 2 (#12)

## Contexte

L'application est personnelle, Android uniquement et hors ligne. La spec #13 prévoit un cœur de calcul pur (objectif calorique, macros, entrées, recettes, journée, tendance de poids) testé sans Android.

Il faut fixer la séparation entre le métier (calculs de calories et de composition des repas) et le reste : écrans, stockage, caméra, photo.

## Décision

Une architecture hexagonale légère, sans couche de cas d'usage.

### Modules

- `:domain` : module Gradle Kotlin pur, sans Android et sans Koin. Il contient :
  - les types du métier : Profil, Aliment, Entrée, Combinaison, Recette, Pesée, Journée, Portion ;
  - les calculs (objectif calorique, macros, entrée, recette, journée, tendance de poids) ;
  - les validations, avec un résultat explicite : succès ou erreur typée ;
  - la normalisation et le tri de la recherche, et la table des portions par défaut ;
  - les interfaces (ports).
- `:app` : application Android Kotlin + Jetpack Compose. Organisée par fonctionnalité (jour, ajout, repas sauvegardés, recettes, profil et poids), plus un paquet technique commun pour les deux bases, les adaptateurs partagés et le démarrage Koin.

### Ports (dans `:domain`)

- Dépôts : Aliments (aliments et portions personnelles), Journal (entrées, combinaisons, recettes), Profil (profil et écart courant), Poids (pesées).
- ScannerCodeBarres et ReconnaissancePhoto (version 2).
- Pas de port Horloge : la date et l'heure passent en paramètre. Le domaine ne lit jamais l'horloge.

### Deux bases

- Base d'aliments livrée (Ciqual 2025 + extrait Open Food Facts France) : SQLite en lecture seule, copiée sur le téléphone au premier lancement derrière un écran de préparation.
- Base utilisateur en Room : profil, entrées, combinaisons, recettes, portions personnelles, pesées.
- Seuls les dépôts parlent aux bases. Les types du domaine sont séparés des entités Room ; la conversion se fait dans les dépôts.

### Assemblage et appels

- Koin vit uniquement dans `:app`, avec un module par fonctionnalité. Aucune annotation Koin dans `:domain`.
- Pas de couche de cas d'usage : les ViewModels appellent directement les fonctions du domaine et les dépôts. Les erreurs typées du domaine sont traduites en messages français dans `:app`.
- Le scanner de code-barres et la photo sont des adaptateurs dans `:app`, derrière leur interface de `:domain`. En version 2, le choix API cloud ou modèle sur le téléphone ne change qu'un adaptateur.

### Décisions liées

- `minSdk 26` (Android 8.0), à cause de `java.time` (`LocalDate`, `LocalTime`) utilisé par le domaine pur.
- Script d'extraction de la base d'aliments en Python, hors application. La règle de normalisation de la recherche est copiée dans le script et dans le domaine ; un même fichier de référence vérifie que les deux copies donnent le même résultat.

## Conséquences

- Le domaine se teste sans Android, et les tests des ViewModels se font avec de faux dépôts.
- Le choix de la version 2 (API cloud ou modèle sur le téléphone) ne touche qu'un adaptateur.
- La règle de normalisation existe à deux endroits. Le fichier de référence partagé est la garde contre la divergence.
- Les conversions entre types du domaine et entités Room ajoutent du code dans les dépôts.
- Deux bases à gérer au lieu d'une.
- Koin ajoute une dépendance dans `:app`.

## Vérification

- Tests unitaires JUnit sur `:domain` : objectif calorique, macros, entrées, recettes, combinaisons, journée, tendance du poids, recherche.
- Faux dépôts, faux scanner et fausse proposition pour les tests des ViewModels.
- Un test de câblage vérifie que les modules Koin se chargent.

## Références

- Spec : #13
- Issues : #1 à #11
- Interview d'architecture du 2026-12-26

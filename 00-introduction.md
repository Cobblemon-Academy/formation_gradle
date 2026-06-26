# Module 00 — Introduction & Installation

## 🤔 Qu'est-ce que Gradle ?

**Gradle** est un *outil d'automatisation de build*. Il sert à :

- **Compiler** ton code source
- **Gérer les dépendances** (télécharger les bibliothèques dont ton projet a besoin)
- **Exécuter les tests**
- **Packager** ton application (JAR, WAR, etc.)
- **Automatiser** toute tâche répétitive (déploiement, génération de docs...)

Gradle est l'outil de build officiel d'**Android** et un standard pour les projets **Java** et **Kotlin**.

## ⚔️ Gradle vs Maven vs Ant

| | Ant | Maven | **Gradle** |
|--|-----|-------|------------|
| Config | XML impératif | XML déclaratif (`pom.xml`) | Script Groovy/Kotlin |
| Flexibilité | Élevée | Faible | **Élevée** |
| Performance | — | — | **Cache + builds incrémentaux** |
| Verbosité | Élevée | Élevée | **Faible** |
| Convention | Aucune | Forte | **Forte mais configurable** |

Gradle combine la **flexibilité** d'Ant avec les **conventions** de Maven, le tout dans un langage de script puissant et performant.

## 🧠 Le modèle mental : tâches & graphe de dépendances

Le concept central de Gradle est la **tâche** (*task*). Un build = un ensemble de tâches reliées par leurs dépendances, formant un **graphe acyclique dirigé** (DAG).

```
   compileJava  ──►  classes  ──►  jar  ──►  assemble
        │                            ▲
        └──►  processResources ──────┘

   compileTestJava ──► testClasses ──► test ──► check ──► build
```

Quand tu lances `gradle build`, Gradle :
1. Calcule **quelles tâches** doivent s'exécuter et dans quel ordre.
2. Saute celles qui sont **à jour** (rien n'a changé) — c'est l'*incremental build*.
3. Exécute le reste.

## 💾 Installation

### Option A — Le Wrapper (recommandé, voir module 01)
La plupart du temps, **tu n'as PAS besoin d'installer Gradle** ! Les projets incluent un *Gradle Wrapper* (`gradlew`) qui télécharge la bonne version automatiquement. On y revient au module 01.

### Option B — Installation globale

**Windows (avec winget) :**
```powershell
winget install --id Gradle.Gradle -e
```

**Windows (avec Scoop) :**
```powershell
scoop install gradle
```

**macOS :**
```bash
brew install gradle
```

**Linux (SDKMAN, recommandé) :**
```bash
curl -s "https://get.sdkman.io" | bash
sdk install gradle
```

### Vérifier l'installation
```bash
gradle -v
```
Tu verras la version de Gradle, de la JVM, de Groovy/Kotlin, etc.

```
------------------------------------------------------------
Gradle 8.7
------------------------------------------------------------
Build time:   ...
JVM:          17.0.10 (...)
OS:           Windows 11 ...
```

## 🚀 Ton premier projet en 30 secondes

```bash
mkdir mon-projet && cd mon-projet
gradle init
```

Gradle te pose quelques questions (type de projet, langage, DSL...). On détaillera tout ça au module 01. Pour l'instant, choisis :
- Type : **application**
- Langage : **Java**
- DSL : **Kotlin** (ou Groovy)

Puis lance :
```bash
./gradlew run        # Linux/macOS/Git Bash
.\gradlew.bat run    # PowerShell/CMD
```

Tu verras s'afficher `Hello World!`. 🎉

## 📖 Vocabulaire de base

| Terme | Définition |
|-------|------------|
| **Task (tâche)** | Une unité de travail (compiler, tester...) |
| **Build script** | `build.gradle(.kts)` : le fichier de config |
| **Plugin** | Ajoute des tâches et conventions (ex: `java`) |
| **Dependency** | Une bibliothèque externe utilisée par le projet |
| **Repository** | Un dépôt d'où télécharger les dépendances |
| **Wrapper** | `gradlew` : lance la bonne version de Gradle |
| **Project** | Une unité buildable (un projet ou sous-projet) |

## ✅ Récapitulatif

- Gradle automatise la compilation, les dépendances, les tests et le packaging.
- Le concept central est la **tâche** et son graphe de dépendances.
- Tu n'as souvent pas besoin d'installer Gradle grâce au **Wrapper**.
- `gradle init` crée un projet de départ.

➡️ **Module suivant : [01 — Anatomie d'un projet Gradle](01-anatomie-projet.md)**

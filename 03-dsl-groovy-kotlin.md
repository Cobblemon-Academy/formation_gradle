# Module 03 — Le build script : Groovy vs Kotlin DSL

> 🎯 **Objectif** : comprendre le langage des scripts de build et choisir son DSL.

## 1. Deux langages possibles

Gradle propose deux syntaxes (DSL = *Domain Specific Language*) pour écrire les scripts de build :

| | Groovy DSL | Kotlin DSL |
|--|-----------|------------|
| Fichier | `build.gradle` | `build.gradle.kts` |
| Langage | Groovy (dynamique) | Kotlin (typé) |
| Autocomplétion IDE | Limitée | **Excellente** |
| Détection d'erreurs | À l'exécution | **À l'écriture** |
| Verbosité | Légèrement plus courte | Un peu plus stricte |
| Recommandation | Legacy / Android ancien | **Nouveaux projets** ✅ |

> 💡 **Recommandation actuelle** : utilise le **Kotlin DSL** (`.kts`) pour les nouveaux projets — l'autocomplétion et la vérification de types dans l'IDE changent la vie.

## 2. Comparaison côte à côte

### Groovy DSL (`build.gradle`)
```groovy
plugins {
    id 'java'
    id 'application'
}

repositories {
    mavenCentral()
}

dependencies {
    implementation 'com.google.guava:guava:33.0.0-jre'
    testImplementation 'org.junit.jupiter:junit-jupiter:5.10.0'
}

application {
    mainClass = 'demo.App'
}

tasks.named('test') {
    useJUnitPlatform()
}
```

### Kotlin DSL (`build.gradle.kts`)
```kotlin
plugins {
    java
    application
}

repositories {
    mavenCentral()
}

dependencies {
    implementation("com.google.guava:guava:33.0.0-jre")
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.0")
}

application {
    mainClass.set("demo.App")
}

tasks.named<Test>("test") {
    useJUnitPlatform()
}
```

### Les différences de syntaxe à retenir

| Concept | Groovy | Kotlin |
|---------|--------|--------|
| Chaînes | `'simple'` ou `"double"` | `"double"` uniquement |
| Appels de méthode | parenthèses optionnelles | **parenthèses obligatoires** |
| Affectation de propriété | `mainClass = 'x'` | `mainClass.set("x")` ou `mainClass = "x"` |
| Plugins core | `id 'java'` | `java` (accesseur direct) |

## 3. Les blocs fondamentaux d'un build script

Un script de build configure un objet **Project**. Les principaux blocs :

```kotlin
plugins { }       // QUELS plugins appliquer (toujours en premier)
repositories { }  // OÙ chercher les dépendances
dependencies { }  // QUELLES bibliothèques utiliser
tasks { }         // configurer/créer des tâches

// Propriétés du projet
group = "com.exemple"
version = "1.0.0"
description = "Mon application"
```

> ⚠️ Le bloc `plugins { }` doit être **tout en haut** du fichier (juste après d'éventuels `buildscript`).

## 4. Les 3 phases d'un build Gradle

Comprendre ces phases évite beaucoup d'erreurs :

```
1. INITIALISATION  → lit settings.gradle, détermine les projets
2. CONFIGURATION   → exécute TOUS les build scripts, construit le graphe de tâches
3. EXÉCUTION       → exécute les tâches demandées (et leurs dépendances)
```

> 💡 **Point crucial** : le corps d'un bloc de tâche s'exécute en phase de **configuration** (à chaque build !), alors que `doLast {}` / `doFirst {}` s'exécutent en phase d'**exécution** (seulement si la tâche tourne). Mets ta logique coûteuse dans `doLast`.

```kotlin
tasks.register("demo") {
    println("CONFIG : s'affiche à CHAQUE build")    // ⚠️
    doLast {
        println("EXÉCUTION : seulement si on lance 'demo'")  // ✅
    }
}
```

## 5. Variables et logique

Le build script est un vrai programme — tu peux utiliser des variables, conditions, boucles.

```kotlin
val javaVersion = 17
val isCI = System.getenv("CI") != null

dependencies {
    if (isCI) {
        testImplementation("org.mockito:mockito-core:5.10.0")
    }
}

// Propriété personnalisée (extra)
extra["monNumero"] = 42
```

## 6. `settings.gradle.kts` plus en détail

```kotlin
rootProject.name = "mon-super-projet"

// Sous-projets (module 08)
include("app", "core", "api")

// Gestion centralisée des dépôts de plugins
pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenCentral()
    }
}
```

## 🧪 Exercice pratique

```bash
mkdir tp-dsl && cd tp-dsl
gradle init --type java-application --dsl kotlin
```

Dans `app/build.gradle.kts`, ajoute :

```kotlin
group = "com.formation"
version = "0.1.0"

// Démontre les 3 phases
tasks.register("phases") {
    println(">> CONFIGURATION de la tâche phases")
    doFirst { println(">> doFirst (exécution)") }
    doLast { println(">> doLast (exécution)") }
}
```

Teste et observe attentivement quand chaque ligne s'affiche :
```bash
./gradlew phases          # tu vois CONFIG, doFirst, doLast
./gradlew help            # tu vois CONFIG seul (la tâche n'est pas exécutée !)
```

**Questions :**
1. Pourquoi le message "CONFIGURATION" apparaît-il même avec `./gradlew help` ?
2. Quel DSL choisirais-tu pour un nouveau projet, et pourquoi ?

## ✅ Récapitulatif

- **Kotlin DSL** (`.kts`) recommandé pour les nouveaux projets (autocomplétion, typage).
- Blocs clés : `plugins`, `repositories`, `dependencies`, `tasks`.
- 3 phases : **initialisation → configuration → exécution**.
- Logique coûteuse → dans `doLast {}`, pas dans le corps du bloc.

➡️ **Module suivant : [04 — Dépendances & dépôts](04-dependances.md)**

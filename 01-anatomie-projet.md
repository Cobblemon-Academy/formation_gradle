# Module 01 — Anatomie d'un projet Gradle

> 🎯 **Objectif** : comprendre les fichiers et dossiers d'un projet Gradle.

## 1. Générer un projet avec `gradle init`

```bash
mkdir demo-app && cd demo-app
gradle init --type java-application --dsl kotlin --test-framework junit-jupiter
```

Ou en mode interactif (`gradle init`), Gradle te demande :
- **Type** : application / library / basique
- **Langage** : Java, Kotlin, Groovy, Scala, C++...
- **DSL** : Kotlin (`.kts`) ou Groovy (`.gradle`)
- **Framework de test** : JUnit 4/5, TestNG, Spock...

## 2. La structure générée

```
demo-app/
├── gradle/
│   ├── wrapper/
│   │   ├── gradle-wrapper.jar          ← le code du wrapper
│   │   └── gradle-wrapper.properties   ← VERSION de Gradle utilisée
│   └── libs.versions.toml              ← catalogue de versions (moderne)
├── gradlew                             ← script wrapper (Linux/macOS)
├── gradlew.bat                         ← script wrapper (Windows)
├── settings.gradle.kts                 ← nom du projet & sous-projets
├── build.gradle.kts                    ← LE script de build principal
├── gradle.properties                   ← propriétés du build (optionnel)
└── app/                                ← un sous-projet
    ├── build.gradle.kts                ← config de ce sous-projet
    └── src/
        ├── main/
        │   ├── java/                   ← code source
        │   └── resources/              ← fichiers non-code (config, images)
        └── test/
            ├── java/                   ← tests
            └── resources/
```

## 3. Les fichiers clés expliqués

### `settings.gradle.kts` — l'identité du build
Définit le **nom** du projet et la liste des **sous-projets**.

```kotlin
rootProject.name = "demo-app"
include("app")
```
> C'est le **premier fichier lu** par Gradle. Sans lui, pas de build multi-projets.

### `build.gradle.kts` — la configuration du build
Le cœur : plugins, dépendances, tâches. (Détaillé aux modules 03-06.)

```kotlin
plugins {
    application
}

repositories {
    mavenCentral()
}

dependencies {
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.0")
}

application {
    mainClass.set("demo.App")
}
```

### `gradle.properties` — les réglages
Propriétés qui configurent Gradle lui-même ou ton build.

```properties
org.gradle.caching=true
org.gradle.parallel=true
org.gradle.jvmargs=-Xmx2g
monApp.version=1.0.0
```

### `gradle/libs.versions.toml` — le catalogue de versions
Centralise les versions de dépendances (approche moderne, voir module 04).

```toml
[versions]
junit = "5.10.0"

[libraries]
junit-jupiter = { module = "org.junit.jupiter:junit-jupiter", version.ref = "junit" }
```

## 4. Le Gradle Wrapper — TOUJOURS l'utiliser ✅

Le **wrapper** garantit que tout le monde utilise **exactement la même version** de Gradle, sans installation manuelle.

```bash
./gradlew build      # Linux/macOS/Git Bash
.\gradlew.bat build  # PowerShell/CMD
gradlew build        # Windows (raccourci)
```

> 💡 **Règle d'or** : dans un projet, utilise toujours `./gradlew` (le wrapper) et **jamais** `gradle` directement. Cela évite les "ça marche chez moi".

La version utilisée est fixée dans `gradle/wrapper/gradle-wrapper.properties` :
```properties
distributionUrl=https\://services.gradle.org/distributions/gradle-8.7-bin.zip
```

Mettre à jour le wrapper :
```bash
./gradlew wrapper --gradle-version 8.8
```

### Que faut-il committer dans Git ?

✅ **À committer** : `gradlew`, `gradlew.bat`, `gradle/wrapper/*` (jar + properties), tous les `*.gradle(.kts)`.
❌ **À ignorer** (`.gitignore`) : `.gradle/`, `build/`.

```gitignore
.gradle/
build/
!gradle/wrapper/gradle-wrapper.jar
```

## 5. Convention "Convention over Configuration"

Gradle (via le plugin `java`) s'attend à trouver tes fichiers à des emplacements **standards**. Si tu respectes ces conventions, **tu n'as presque rien à configurer**.

| Quoi | Où |
|------|-----|
| Code Java principal | `src/main/java` |
| Ressources principales | `src/main/resources` |
| Code de test | `src/test/java` |
| Ressources de test | `src/test/resources` |
| Sorties du build | `build/` |

## 🧪 Exercice pratique

```bash
mkdir tp-anatomie && cd tp-anatomie
gradle init --type java-application --dsl kotlin --test-framework junit-jupiter

# 1. Explore la structure
ls -R        # ou: tree (si installé)

# 2. Ouvre et lis ces 3 fichiers
cat settings.gradle.kts
cat app/build.gradle.kts
cat gradle/wrapper/gradle-wrapper.properties

# 3. Quelle version de Gradle ce projet utilise-t-il ?

# 4. Lance le build avec le WRAPPER
./gradlew build

# 5. Observe le dossier "build/" créé
ls app/build
```

**Questions :**
1. Quel fichier liste les sous-projets ?
2. Pourquoi vaut-il mieux lancer `./gradlew build` que `gradle build` ?
3. Où se trouve le JAR généré ?

## ✅ Récapitulatif

| Fichier | Rôle |
|---------|------|
| `settings.gradle.kts` | Nom + sous-projets |
| `build.gradle.kts` | Plugins, dépendances, tâches |
| `gradle.properties` | Réglages du build |
| `gradlew` / `gradlew.bat` | Le wrapper (à utiliser toujours) |
| `src/main/java` | Convention pour le code |

➡️ **Module suivant : [02 — Les tâches](02-taches.md)**

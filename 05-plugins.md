# Module 05 — Les plugins

> 🎯 **Objectif** : utiliser des plugins pour ajouter des capacités à ton build.

## 1. C'est quoi un plugin ?

Un **plugin** étend Gradle en ajoutant :
- des **tâches** prêtes à l'emploi (`compileJava`, `test`...)
- des **conventions** (emplacements de fichiers standards)
- des **configurations** de dépendances (`implementation`, `testImplementation`...)
- des **blocs de configuration** (`application { }`, `java { }`...)

Sans le plugin `java`, Gradle ne sait même pas compiler du Java ! Les plugins font tout le travail.

## 2. Appliquer un plugin

Toujours dans le bloc `plugins { }`, **en haut** du script :

```kotlin
plugins {
    java                    // plugin "core" (livré avec Gradle)
    application             // core
    id("org.springframework.boot") version "3.2.0"   // plugin externe
}
```

> ⚠️ Les plugins **core** (java, application...) s'écrivent sans `id` ni version. Les plugins **externes** nécessitent un `id` et souvent une `version`.

## 3. Les plugins core essentiels

| Plugin | Apporte |
|--------|---------|
| `java` | Compilation Java, tests, jar, conventions `src/main/java` |
| `java-library` | `java` + distinction `api`/`implementation` |
| `application` | Tâche `run` + génération de scripts de lancement |
| `groovy` / `scala` / `kotlin` | Support d'autres langages JVM |
| `base` | Tâches `clean`, `assemble`, `check` de base |
| `maven-publish` | Publier des artefacts vers un dépôt Maven |
| `jacoco` | Couverture de code |

### Le plugin `java`
```kotlin
plugins { java }

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(17))
    }
}
```
> 💡 Une **toolchain** dit à Gradle quelle version de Java utiliser pour compiler — il la télécharge même si elle n'est pas installée !

### Le plugin `application`
```kotlin
plugins { application }

application {
    mainClass.set("com.exemple.App")
    applicationDefaultJvmArgs = listOf("-Xmx512m")
}
```
Ajoute la tâche `run` :
```bash
./gradlew run
./gradlew installDist     # crée une distribution exécutable
```

### Le plugin `java-library`
Pour les bibliothèques : active la distinction `api` (exposée) vs `implementation` (interne). Voir module 04.

## 4. Les plugins externes populaires

```kotlin
plugins {
    id("org.springframework.boot") version "3.2.0"      // Spring Boot
    id("com.github.johnrengelman.shadow") version "8.1.1" // fat JAR
    id("com.diffplug.spotless") version "6.25.0"          // formatage
    id("org.jetbrains.kotlin.jvm") version "1.9.22"       // Kotlin
}
```

| Plugin | Utilité |
|--------|---------|
| **Spring Boot** | Build d'applis Spring, JAR exécutable |
| **Shadow** | Crée un "fat JAR" (toutes les deps incluses) |
| **Spotless** | Formate et vérifie le style de code |
| **JaCoCo** | Rapports de couverture de tests |
| **Kotlin JVM** | Compiler du Kotlin |

## 5. Trouver des plugins

Le portail officiel : **https://plugins.gradle.org**
Tu y trouves l'`id`, la dernière version, et le bloc à copier.

## 6. Exemple complet : application Java packagée en fat JAR

```kotlin
plugins {
    java
    application
    id("com.github.johnrengelman.shadow") version "8.1.1"
}

repositories { mavenCentral() }

dependencies {
    implementation("com.google.guava:guava:33.0.0-jre")
}

application {
    mainClass.set("demo.App")
}

java {
    toolchain { languageVersion.set(JavaLanguageVersion.of(17)) }
}
```

```bash
./gradlew shadowJar      # crée build/libs/demo-all.jar (autonome)
java -jar build/libs/*-all.jar
```

## 7. Où appliquer les versions de plugins ?

Bonne pratique : centraliser via `libs.versions.toml` (module 04) :

```toml
[plugins]
spring-boot = { id = "org.springframework.boot", version = "3.2.0" }
shadow = { id = "com.github.johnrengelman.shadow", version = "8.1.1" }
```
```kotlin
plugins {
    alias(libs.plugins.spring.boot)
    alias(libs.plugins.shadow)
}
```

## 🧪 Exercice pratique

```bash
mkdir tp-plugins && cd tp-plugins
gradle init --type java-application --dsl kotlin
```

1. Ouvre `app/build.gradle.kts` et observe quels plugins sont déjà appliqués.
2. Ajoute une **toolchain** Java 17 :
```kotlin
java {
    toolchain { languageVersion.set(JavaLanguageVersion.of(17)) }
}
```
3. Liste les tâches apportées par le plugin `application` :
```bash
./gradlew tasks --group application
```
4. Lance l'application puis crée une distribution :
```bash
./gradlew run
./gradlew installDist
ls app/build/install/app/bin     # scripts de lancement générés
```

**Questions :**
1. Quelle tâche le plugin `application` ajoute-t-il ?
2. Quelle est la différence entre `java` et `java-library` ?
3. À quoi sert une toolchain ?

## ✅ Récapitulatif

| Concept | Clé |
|---------|-----|
| Appliquer un plugin | bloc `plugins { }` en haut |
| Plugin core | `java`, `application` (sans version) |
| Plugin externe | `id("...") version "..."` |
| Compiler Java | plugin `java` |
| Tâche `run` | plugin `application` |
| Bibliothèque | plugin `java-library` |
| Trouver des plugins | plugins.gradle.org |

➡️ **Module suivant : [06 — Construire une application Java](06-projet-java.md)**

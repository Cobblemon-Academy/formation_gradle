# Module 08 — Projets multi-modules

> 🎯 **Objectif** : organiser un gros projet en plusieurs sous-modules.

## 1. Pourquoi découper en modules ?

Quand un projet grossit, on le découpe en **sous-projets** (modules) :
- **Séparation des responsabilités** (api / core / web)
- **Builds plus rapides** (seuls les modules modifiés sont reconstruits)
- **Réutilisation** (un module `core` partagé)
- **Travail en équipe** plus clair

## 2. Structure d'un projet multi-modules

```
mon-app/
├── settings.gradle.kts          ← déclare TOUS les modules
├── build.gradle.kts             ← config commune (racine)
├── gradle/
│   └── libs.versions.toml
├── core/                        ← module "core"
│   ├── build.gradle.kts
│   └── src/main/java/...
├── api/                         ← module "api"
│   ├── build.gradle.kts
│   └── src/main/java/...
└── app/                         ← module "app" (point d'entrée)
    ├── build.gradle.kts
    └── src/main/java/...
```

## 3. Déclarer les modules : `settings.gradle.kts`

C'est **ici** qu'on liste les sous-projets :

```kotlin
rootProject.name = "mon-app"

include("core")
include("api")
include("app")

// Module dans un sous-dossier :
// include("modules:paiement")
```

## 4. Les dépendances entre modules

Un module peut dépendre d'un autre avec `project(":nom")` :

`app/build.gradle.kts` :
```kotlin
plugins {
    application
}

dependencies {
    implementation(project(":core"))   // app utilise core
    implementation(project(":api"))     // app utilise api
}

application {
    mainClass.set("app.Main")
}
```

`api/build.gradle.kts` :
```kotlin
plugins { `java-library` }

dependencies {
    api(project(":core"))   // api expose core à ses consommateurs
}
```

```
   app  ──►  api  ──►  core
    └──────────────────►┘
```

## 5. Factoriser la configuration commune

### Approche simple : `subprojects` / `allprojects`
Dans le `build.gradle.kts` **racine** :

```kotlin
subprojects {
    apply(plugin = "java")

    repositories {
        mavenCentral()
    }

    dependencies {
        "testImplementation"("org.junit.jupiter:junit-jupiter:5.10.0")
    }

    tasks.withType<Test> {
        useJUnitPlatform()
    }
}
```

> ⚠️ `subprojects {}` est pratique mais déconseillé pour les gros projets (couplage). L'approche moderne recommandée : les **convention plugins**.

### Approche moderne : convention plugins (`buildSrc`)

Crée un dossier `buildSrc/` à la racine avec un plugin de convention réutilisable :

```
buildSrc/
├── build.gradle.kts
└── src/main/kotlin/
    └── monprojet.java-conventions.gradle.kts
```

`buildSrc/src/main/kotlin/monprojet.java-conventions.gradle.kts` :
```kotlin
plugins {
    java
}

repositories {
    mavenCentral()
}

dependencies {
    "testImplementation"("org.junit.jupiter:junit-jupiter:5.10.0")
}

tasks.withType<Test> {
    useJUnitPlatform()
}
```

Puis dans chaque module :
```kotlin
plugins {
    id("monprojet.java-conventions")
}
```
> 💡 C'est l'approche recommandée : chaque module choisit explicitement ses conventions, pas de magie globale.

## 6. Lancer des tâches sur les modules

```bash
./gradlew build                    # construit TOUS les modules
./gradlew :core:build              # seulement le module core
./gradlew :app:run                 # lance l'app du module app
./gradlew test                     # teste tous les modules
./gradlew :api:test                # teste seulement api

# Voir tous les projets
./gradlew projects
```

Sortie de `./gradlew projects` :
```
Root project 'mon-app'
+--- Project ':api'
+--- Project ':app'
\--- Project ':core'
```

## 7. Builds incrémentaux entre modules

Gradle est malin : si tu modifies seulement `app`, il **ne recompile pas** `core` et `api` (ils sont `UP-TO-DATE`). C'est l'un des grands avantages du multi-modules.

```bash
# Modifie un fichier dans app/, puis :
./gradlew build
# > Task :core:compileJava UP-TO-DATE
# > Task :api:compileJava UP-TO-DATE
# > Task :app:compileJava        (seul lui recompile)
```

## 🧪 Exercice pratique

```bash
mkdir tp-multi && cd tp-multi
gradle init --type basic --dsl kotlin   # projet vide
```

1. Édite `settings.gradle.kts` :
```kotlin
rootProject.name = "tp-multi"
include("core", "app")
```

2. Crée le module **core** : `core/build.gradle.kts`
```kotlin
plugins { `java-library` }
repositories { mavenCentral() }
```
Et `core/src/main/java/core/Greeter.java` :
```java
package core;
public class Greeter {
    public String hello(String name) { return "Bonjour " + name; }
}
```

3. Crée le module **app** : `app/build.gradle.kts`
```kotlin
plugins { application }
repositories { mavenCentral() }
dependencies { implementation(project(":core")) }
application { mainClass.set("app.Main") }
```
Et `app/src/main/java/app/Main.java` :
```java
package app;
import core.Greeter;
public class Main {
    public static void main(String[] args) {
        System.out.println(new Greeter().hello("Gradle"));
    }
}
```

4. Teste :
```bash
./gradlew projects        # vois les 2 modules
./gradlew :app:run        # doit afficher "Bonjour Gradle"
./gradlew build           # construit tout
```

**Questions :**
1. Dans quel fichier déclare-t-on les modules ?
2. Comment `app` dépend-il de `core` ?
3. Pourquoi `core` n'est-il pas recompilé si tu ne modifies que `app` ?

## ✅ Récapitulatif

| Concept | Clé |
|---------|-----|
| Déclarer les modules | `include(...)` dans `settings.gradle.kts` |
| Dépendance entre modules | `implementation(project(":core"))` |
| Config commune | convention plugins (`buildSrc`) > `subprojects` |
| Lancer sur un module | `./gradlew :module:tache` |
| Lister les modules | `./gradlew projects` |

➡️ **Module suivant : [09 — Performance & tâches personnalisées](09-avance.md)**

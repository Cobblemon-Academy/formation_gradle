# Module 04 — Dépendances & dépôts

> 🎯 **Objectif** : gérer les bibliothèques externes dont dépend ton projet.

## 1. Qu'est-ce qu'une dépendance ?

Ton code utilise souvent des bibliothèques tierces (logging, JSON, tests...). Une **dépendance** indique à Gradle de **télécharger** et **mettre à disposition** cette bibliothèque.

Une dépendance s'identifie par 3 coordonnées :
```
groupe : nom-artefact : version
com.google.guava : guava : 33.0.0-jre
```

## 2. Les dépôts (repositories) — où chercher

Gradle télécharge les dépendances depuis des **dépôts**. Le plus courant est **Maven Central**.

```kotlin
repositories {
    mavenCentral()              // le dépôt public n°1
    google()                    // pour Android
    gradlePluginPortal()        // pour les plugins
    maven { url = uri("https://repo.exemple.com/maven") }  // dépôt privé
    mavenLocal()                // ton dépôt local ~/.m2
}
```

> ⚠️ Sans dépôt déclaré, Gradle ne sait pas où télécharger → erreur "Could not resolve".

## 3. Déclarer des dépendances

```kotlin
dependencies {
    implementation("com.google.guava:guava:33.0.0-jre")
    implementation("org.apache.commons:commons-lang3:3.14.0")
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.0")
}
```

## 4. Les configurations (scopes) — LE point clé 🔑

La **configuration** détermine *quand* et *où* une dépendance est disponible. Choisir la bonne est essentiel.

| Configuration | Disponible à... | Exposée aux consommateurs ? | Usage |
|---------------|-----------------|------------------------------|-------|
| `implementation` | compilation + exécution | ❌ non | **Défaut**, la plupart des cas |
| `api` | compilation + exécution | ✅ oui | Bibliothèques (expose la dépendance) |
| `compileOnly` | compilation seule | ❌ | Annotations, Lombok, API providées |
| `runtimeOnly` | exécution seule | ❌ | Drivers JDBC, implémentations de log |
| `testImplementation` | tests (compil + exéc) | ❌ | JUnit, Mockito... |
| `testRuntimeOnly` | exécution des tests | ❌ | Moteurs de test |
| `annotationProcessor` | compilation (processeurs) | ❌ | Lombok, MapStruct |

### `implementation` vs `api` — la différence cruciale

```
Si A → utilise → B (implementation) → utilise → C
   Alors A NE voit PAS C. (encapsulation, builds plus rapides)

Si B utilise C en "api"
   Alors A voit aussi C. (fuite transitive)
```

> 💡 **Préfère `implementation` par défaut.** N'utilise `api` que si ton code expose publiquement des types de la dépendance dans son API. Cela accélère les builds (moins de recompilations en cascade).

### Exemples concrets

```kotlin
dependencies {
    // Bibliothèque utilisée en interne uniquement
    implementation("com.fasterxml.jackson.core:jackson-databind:2.16.0")

    // Lombok : génère du code à la compilation, pas besoin à l'exécution
    compileOnly("org.projectlombok:lombok:1.18.30")
    annotationProcessor("org.projectlombok:lombok:1.18.30")

    // Driver de BDD : nécessaire seulement à l'exécution
    runtimeOnly("org.postgresql:postgresql:42.7.1")

    // Tests
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.0")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}
```

## 5. Dépendances transitives

Si tu dépends de A, et que A dépend de B, alors B est téléchargée **automatiquement** (dépendance *transitive*). Tu n'as pas à la déclarer.

Voir l'arbre complet :
```bash
./gradlew dependencies
./gradlew app:dependencies --configuration runtimeClasspath
```
```
runtimeClasspath
+--- com.google.guava:guava:33.0.0-jre
|    +--- com.google.guava:failureaccess:1.0.2
|    \--- org.checkerframework:checker-qual:3.41.0
\--- org.apache.commons:commons-lang3:3.14.0
```

### Exclure une transitive
```kotlin
implementation("com.exemple:lib:1.0") {
    exclude(group = "org.indesirable", module = "truc")
}
```

### Forcer une version (résolution de conflit)
```kotlin
configurations.all {
    resolutionStrategy {
        force("com.google.guava:guava:33.0.0-jre")
    }
}
```

## 6. Le catalogue de versions (`libs.versions.toml`) — moderne ✅

Centralise toutes tes versions au même endroit. Fichier `gradle/libs.versions.toml` :

```toml
[versions]
junit = "5.10.0"
guava = "33.0.0-jre"

[libraries]
guava = { module = "com.google.guava:guava", version.ref = "guava" }
junit-jupiter = { module = "org.junit.jupiter:junit-jupiter", version.ref = "junit" }

[bundles]
testing = ["junit-jupiter"]

[plugins]
shadow = { id = "com.github.johnrengelman.shadow", version = "8.1.1" }
```

Utilisation dans `build.gradle.kts` :
```kotlin
dependencies {
    implementation(libs.guava)
    testImplementation(libs.bundles.testing)
}
```

> 💡 Avantages : versions centralisées, autocomplétion (`libs.`), cohérence entre sous-projets. C'est l'approche recommandée aujourd'hui.

## 7. BOM — gérer des familles de versions

Un *Bill Of Materials* aligne les versions d'un ensemble de bibliothèques :

```kotlin
dependencies {
    implementation(platform("org.springframework.boot:spring-boot-dependencies:3.2.0"))
    implementation("org.springframework.boot:spring-boot-starter-web")  // version gérée par le BOM
}
```

## 🧪 Exercice pratique

```bash
mkdir tp-deps && cd tp-deps
gradle init --type java-application --dsl kotlin
```

Édite `app/build.gradle.kts` :
```kotlin
dependencies {
    implementation("org.apache.commons:commons-lang3:3.14.0")
    runtimeOnly("ch.qos.logback:logback-classic:1.4.14")
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.0")
}
```

Dans `App.java`, utilise commons-lang3 :
```java
import org.apache.commons.lang3.StringUtils;
// ...
System.out.println(StringUtils.capitalize("bonjour gradle"));
```

Puis :
```bash
./gradlew run                       # doit afficher "Bonjour gradle"
./gradlew dependencies --configuration runtimeClasspath   # vois l'arbre
```

**Questions :**
1. Pourquoi `commons-lang3` est en `implementation` mais le driver de log en `runtimeOnly` ?
2. Quelle est la différence entre `implementation` et `api` ?
3. Que t'apporte le catalogue `libs.versions.toml` ?

## ✅ Récapitulatif

| Concept | Clé |
|---------|-----|
| Coordonnées | `groupe:nom:version` |
| Dépôt par défaut | `mavenCentral()` |
| Scope par défaut | `implementation` |
| Compile only | `compileOnly` (Lombok) |
| Runtime only | `runtimeOnly` (drivers) |
| Tests | `testImplementation` |
| Versions centralisées | `libs.versions.toml` |
| Voir l'arbre | `./gradlew dependencies` |

➡️ **Module suivant : [05 — Les plugins](05-plugins.md)**

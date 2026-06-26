# Module 09 — Performance & tâches personnalisées

> 🎯 **Objectif** : accélérer les builds et écrire des tâches avancées.

## 1. Pourquoi Gradle est rapide

Gradle évite de refaire le travail inutile grâce à plusieurs mécanismes :

```
   Incremental build   →  saute les tâches UP-TO-DATE
   Build cache         →  réutilise des résultats déjà calculés (FROM-CACHE)
   Configuration cache →  saute la phase de configuration
   Daemon              →  garde une JVM chaude entre les builds
   Parallel execution  →  exécute les modules en parallèle
```

## 2. Le Gradle Daemon

Un processus en arrière-plan qui reste chaud entre les builds (JVM déjà démarrée, scripts en cache). Activé par défaut.

```bash
./gradlew --status         # voir les daemons actifs
./gradlew --stop           # arrêter les daemons
./gradlew build --no-daemon  # build sans daemon (CI ponctuelle)
```

## 3. Activer les optimisations

Dans `gradle.properties` (à la racine) :

```properties
# Garde la JVM chaude (défaut: true)
org.gradle.daemon=true

# Exécute les modules indépendants en parallèle
org.gradle.parallel=true

# Réutilise les sorties de tâches déjà calculées
org.gradle.caching=true

# Saute la phase de configuration quand rien n'a changé
org.gradle.configuration-cache=true

# Mémoire allouée
org.gradle.jvmargs=-Xmx2g -XX:MaxMetaspaceSize=512m

# Ne configure que les tâches nécessaires
org.gradle.configureondemand=true
```

> 💡 `parallel` + `caching` + `configuration-cache` peuvent diviser les temps de build par 2 à 10 sur de gros projets.

## 4. Le build cache en détail

Le cache stocke les **sorties** d'une tâche, indexées par ses **entrées**. Si les mêmes entrées reviennent (même sur une autre machine !), Gradle récupère le résultat sans réexécuter.

```
   Tâche compileJava
   Entrées : fichiers .java + version Java + options
       │ (hash)
       ▼
   Cache : .class déjà compilés  →  FROM-CACHE
```

Cache local (par défaut) + cache distant partagé en équipe (configurable dans `settings.gradle.kts`).

## 5. Diagnostiquer la performance

```bash
./gradlew build --scan          # rapport web complet (le plus utile)
./gradlew build --profile        # rapport HTML local de profiling
./gradlew build --dry-run        # voir les tâches sans les lancer
./gradlew help --task <tache>    # détails d'une tâche
```

Le **build scan** (`--scan`) génère un lien web avec timeline, dépendances, tâches lentes, etc.

## 6. Inputs/Outputs : la clé de l'incrémental

Pour qu'une tâche soit "incrémentale" (sautée si rien ne change), déclare ses **entrées** et **sorties** :

```kotlin
tasks.register("genererFichier") {
    val source = file("data/template.txt")
    val sortie = layout.buildDirectory.file("genere/resultat.txt")

    inputs.file(source)              // si source ne change pas...
    outputs.file(sortie)             // ...et que la sortie existe → UP-TO-DATE

    doLast {
        sortie.get().asFile.writeText(source.readText().uppercase())
    }
}
```

Lance-la deux fois : la 2ᵉ sera `UP-TO-DATE`. ✅

## 7. Tâches personnalisées avancées

### Tâche avec propriétés configurables

```kotlin
abstract class SalutationTask : DefaultTask() {
    @get:Input
    abstract val nom: Property<String>

    @get:OutputFile
    abstract val sortie: RegularFileProperty

    @TaskAction
    fun executer() {
        val message = "Bonjour ${nom.get()} !"
        sortie.get().asFile.writeText(message)
        println(message)
    }
}

tasks.register<SalutationTask>("saluer") {
    nom.set("Gradle")
    sortie.set(layout.buildDirectory.file("salut.txt"))
}
```

### Tâches de type intégré

```kotlin
// Copier des fichiers
tasks.register<Copy>("copierConfig") {
    from("config")
    into(layout.buildDirectory.dir("config-copie"))
    include("*.properties")
}

// Supprimer
tasks.register<Delete>("nettoyerTemp") {
    delete("tmp", "cache")
}

// Zipper
tasks.register<Zip>("archiver") {
    from("src")
    archiveFileName.set("source.zip")
    destinationDirectory.set(layout.buildDirectory)
}
```

## 8. Propriétés et environnement

```kotlin
// Lire une propriété (-Pcle=valeur en ligne de commande)
val env = providers.gradleProperty("env").getOrElse("dev")

// Variable d'environnement
val apiKey = providers.environmentVariable("API_KEY").orNull

tasks.register("infoEnv") {
    doLast { println("Environnement : $env") }
}
```
```bash
./gradlew infoEnv -Penv=production
```

## 9. Versions Java avec toolchains

Gradle peut télécharger et utiliser une version de Java différente de celle qui le lance :

```kotlin
java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21))
        vendor.set(JvmVendorSpec.ADOPTIUM)
    }
}
```
> 💡 Utile pour compiler en Java 21 même si ta machine n'a que Java 17 — Gradle télécharge le JDK requis.

## 10. CI/CD avec Gradle

Exemple GitHub Actions (`.github/workflows/build.yml`) :
```yaml
name: Build
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v3
      - run: ./gradlew build
```

## 🧪 Exercice pratique

```bash
mkdir tp-perf && cd tp-perf
gradle init --type java-application --dsl kotlin
```

1. Crée `gradle.properties` avec les optimisations (parallel, caching, daemon).
2. Crée une tâche incrémentale avec inputs/outputs :
```kotlin
tasks.register("majuscule") {
    val src = file("entree.txt")
    val out = layout.buildDirectory.file("sortie.txt")
    inputs.file(src)
    outputs.file(out)
    doLast {
        out.get().asFile.writeText(src.readText().uppercase())
    }
}
```
3. Crée `entree.txt`, puis :
```bash
echo "bonjour gradle" > entree.txt
./gradlew majuscule        # EXECUTED
./gradlew majuscule        # UP-TO-DATE (rien n'a changé !)
echo "nouveau texte" > entree.txt
./gradlew majuscule        # EXECUTED à nouveau
```
4. Génère un rapport : `./gradlew build --profile`.

**Questions :**
1. Pourquoi le 2ᵉ `./gradlew majuscule` est-il `UP-TO-DATE` ?
2. Que fait `org.gradle.parallel=true` ?
3. À quoi sert le daemon ?

## ✅ Récapitulatif

| Optimisation | Effet |
|--------------|-------|
| Daemon | JVM chaude entre builds |
| `org.gradle.parallel` | Modules en parallèle |
| `org.gradle.caching` | Réutilise les résultats |
| `org.gradle.configuration-cache` | Saute la configuration |
| inputs/outputs | Tâches incrémentales |
| `--scan` / `--profile` | Diagnostiquer la perf |

➡️ **Module suivant : [10 — Bonnes pratiques & antisèche](10-bonnes-pratiques.md)**

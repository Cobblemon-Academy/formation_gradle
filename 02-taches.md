# Module 02 — Les tâches (tasks)

> 🎯 **Objectif** : comprendre, lancer et créer des tâches Gradle.

## 1. Qu'est-ce qu'une tâche ?

Une **tâche** (*task*) est une unité de travail : compiler, tester, créer un JAR, nettoyer... Tout ce que fait Gradle passe par des tâches.

```bash
./gradlew <nom-de-la-tache>
./gradlew build          # lance la tâche "build"
./gradlew test           # lance la tâche "test"
./gradlew clean          # supprime le dossier build/
```

Tu peux enchaîner plusieurs tâches :
```bash
./gradlew clean build    # nettoie PUIS construit
```

## 2. Lister les tâches disponibles

```bash
./gradlew tasks              # tâches principales
./gradlew tasks --all        # toutes les tâches, y compris internes
```

Sortie typique (regroupée par catégorie) :
```
Build tasks
-----------
assemble - Assembles the outputs of this project.
build - Assembles and tests this project.
clean - Deletes the build directory.

Verification tasks
------------------
check - Runs all checks.
test - Runs the test suite.
```

## 3. Les tâches du cycle de vie Java

Quand tu appliques le plugin `java`, tu obtiens un graphe de tâches standard :

```
   compileJava ──► classes ──► jar ──► assemble ──┐
                                                   ├──► build
   compileTestJava ──► testClasses ──► test ──► check ┘
```

| Tâche | Rôle |
|-------|------|
| `compileJava` | Compile `src/main/java` |
| `processResources` | Copie `src/main/resources` |
| `classes` | = compileJava + processResources |
| `test` | Compile et lance les tests |
| `jar` | Crée le fichier `.jar` |
| `assemble` | Produit les artefacts (jar...) sans tester |
| `check` | Lance toutes les vérifications (tests, lint) |
| `build` | = assemble + check (tout) |
| `clean` | Supprime `build/` |

## 4. Comprendre la sortie d'une tâche

```bash
./gradlew build
```
```
> Task :compileJava
> Task :processResources NO-SOURCE
> Task :classes
> Task :jar
> Task :test UP-TO-DATE
> Task :build

BUILD SUCCESSFUL in 1s
5 actionable tasks: 2 executed, 3 up-to-date
```

Les **statuts** importants :
- `(rien)` ou `EXECUTED` → la tâche a tourné.
- `UP-TO-DATE` → rien n'a changé, Gradle l'a **sautée** (gain de temps !).
- `NO-SOURCE` → pas de fichiers à traiter.
- `FROM-CACHE` → résultat récupéré du cache de build.
- `SKIPPED` → tâche désactivée.

> 💡 C'est l'*incremental build* : Gradle ne refait que le strict nécessaire.

## 5. Inspecter une tâche

```bash
./gradlew help --task build     # description et options d'une tâche
./gradlew build --dry-run       # montre CE QUI serait exécuté, sans le faire
./gradlew build --info          # sortie détaillée
./gradlew build --scan          # rapport web détaillé (build scan)
```

## 6. Créer ta propre tâche

Dans `build.gradle.kts` (Kotlin DSL) :

```kotlin
tasks.register("bonjour") {
    group = "Custom"
    description = "Affiche un message de bienvenue"
    doLast {
        println("Bonjour depuis Gradle ! 🐘")
    }
}
```

Puis :
```bash
./gradlew bonjour
```
```
> Task :bonjour
Bonjour depuis Gradle ! 🐘
```

> ⚠️ Mets ta logique dans `doLast { }` (phase d'**exécution**), pas directement dans le bloc (phase de **configuration**, qui s'exécute à chaque build).

## 7. Dépendances entre tâches

```kotlin
tasks.register("etape1") {
    doLast { println("Étape 1") }
}

tasks.register("etape2") {
    dependsOn("etape1")        // etape1 s'exécute AVANT
    doLast { println("Étape 2") }
}
```

```bash
./gradlew etape2
# > Task :etape1  →  Étape 1
# > Task :etape2  →  Étape 2
```

Autres relations :
```kotlin
tasks.named("build") {
    finalizedBy("bonjour")     // bonjour s'exécute APRÈS build
}
```

## 8. Tâches typées (plus puissantes)

On peut créer des tâches d'un *type* existant (ex: copier des fichiers) :

```kotlin
tasks.register<Copy>("copierDocs") {
    from("documentation")
    into("build/docs-copie")
}
```

## 🧪 Exercice pratique

Dans un projet Gradle (réutilise `tp-anatomie`), édite `app/build.gradle.kts` :

```kotlin
// 1. Une tâche simple
tasks.register("info") {
    group = "Custom"
    description = "Affiche des infos sur le projet"
    doLast {
        println("Projet : ${project.name}")
        println("Version : ${project.version}")
    }
}

// 2. Une chaîne de tâches
tasks.register("preparer") {
    doLast { println("Préparation...") }
}
tasks.register("deployer") {
    dependsOn("preparer")
    doLast { println("Déploiement !") }
}
```

Puis teste :
```bash
./gradlew tasks --group Custom    # vois tes tâches
./gradlew info
./gradlew deployer                # observe l'ordre
./gradlew deployer --dry-run      # sans rien exécuter
```

**Questions :**
1. Que signifie `UP-TO-DATE` ?
2. Quelle est la différence entre `doLast {}` et le corps du bloc de la tâche ?
3. Que fait `dependsOn` ?

## ✅ Récapitulatif

| Commande | Rôle |
|----------|------|
| `./gradlew tasks` | Lister les tâches |
| `./gradlew build` | Tout construire |
| `./gradlew clean` | Nettoyer |
| `--dry-run` | Simuler sans exécuter |
| `tasks.register("x")` | Créer une tâche |
| `dependsOn` / `finalizedBy` | Ordonner les tâches |

➡️ **Module suivant : [03 — Groovy vs Kotlin DSL](03-dsl-groovy-kotlin.md)**

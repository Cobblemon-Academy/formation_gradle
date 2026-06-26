# Module 10 — Bonnes pratiques & antisèche

> 🎯 **Objectif** : consolider de bons réflexes et avoir une référence rapide.

## ✅ Les 12 bonnes pratiques essentielles

1. **Utilise toujours le wrapper** (`./gradlew`), jamais `gradle` directement. Garantit la même version pour tout le monde.

2. **Committe le wrapper** dans Git (`gradlew`, `gradlew.bat`, `gradle/wrapper/*`), mais ignore `.gradle/` et `build/`.

3. **Préfère le Kotlin DSL** (`.kts`) pour les nouveaux projets — autocomplétion et typage.

4. **`implementation` par défaut**, `api` seulement si tu exposes la dépendance. Builds plus rapides.

5. **Centralise les versions** avec `libs.versions.toml`. Fini les versions éparpillées.

6. **Active les optimisations** dans `gradle.properties` (parallel, caching, daemon).

7. **Mets la logique dans `doLast {}`**, pas dans le corps des blocs de tâche (phase de configuration).

8. **Déclare inputs/outputs** sur tes tâches custom pour qu'elles soient incrémentales.

9. **Fixe une toolchain Java** pour des builds reproductibles, indépendants de la machine.

10. **Convention plugins (`buildSrc`)** plutôt que `subprojects {}` pour la config partagée.

11. **Ne mets jamais de secrets** dans les build scripts. Utilise variables d'env ou `gradle.properties` local (ignoré par Git).

12. **En cas de doute** : `./gradlew tasks`, `./gradlew dependencies`, `--scan`.

## ⛔ Les pièges à éviter

| Piège | Conséquence | Solution |
|-------|-------------|----------|
| `gradle` au lieu de `./gradlew` | Versions incohérentes | Toujours le wrapper |
| Committer `build/` | Dépôt pollué | `.gitignore` |
| Logique dans le corps du bloc | S'exécute à chaque build | `doLast {}` |
| Tout en `api` | Recompilations en cascade | `implementation` par défaut |
| Versions en dur partout | Maj pénible | `libs.versions.toml` |
| `subprojects {}` géant | Couplage, lenteur | Convention plugins |
| Secrets dans build.gradle | Fuite de sécurité | Variables d'environnement |
| Ignorer les warnings de dépréciation | Casse au prochain Gradle | `--warning-mode all` |

## 🆘 "Au secours, ça ne marche pas"

```bash
# Le build échoue sans message clair
./gradlew build --stacktrace        # trace complète
./gradlew build --info              # plus de détails
./gradlew build --debug             # TOUT (verbeux)

# Comprendre pourquoi une tâche s'exécute / est sautée
./gradlew build --info | grep -i "task"

# Problème de dépendance / conflit de version
./gradlew dependencies
./gradlew :app:dependencyInsight --dependency guava

# "Ça marchait avant" → cache corrompu
./gradlew clean build --rerun-tasks   # ignore le cache, tout refaire
./gradlew --stop                      # tuer les daemons
rm -rf .gradle                        # purge le cache local du projet

# Warnings de dépréciation avant une montée de version
./gradlew build --warning-mode all

# Le wrapper télécharge la mauvaise version
cat gradle/wrapper/gradle-wrapper.properties   # vérifier distributionUrl
./gradlew wrapper --gradle-version 8.7         # corriger

# Voir un rapport complet du build
./gradlew build --scan
```

---

# 📋 ANTISÈCHE GRADLE — Référence rapide

## Commandes essentielles
```bash
./gradlew tasks              # lister les tâches
./gradlew build              # compiler + tester + packager
./gradlew clean              # supprimer build/
./gradlew clean build        # repartir de zéro
./gradlew run                # exécuter l'appli (plugin application)
./gradlew test               # lancer les tests
./gradlew assemble           # packager sans tester
./gradlew check              # vérifications (tests, lint)
```

## Cibler & filtrer
```bash
./gradlew :module:tache              # tâche d'un module précis
./gradlew test --tests "MaClasse"    # un test précis
./gradlew run --args="a b c"         # arguments au programme
./gradlew build -x test              # build EN EXCLUANT les tests (-x)
```

## Diagnostiquer
```bash
./gradlew tasks --all                # toutes les tâches
./gradlew projects                   # lister les modules
./gradlew dependencies               # arbre des dépendances
./gradlew dependencyInsight --dependency guava
./gradlew build --dry-run            # simuler
./gradlew build --scan               # rapport web
./gradlew build --profile            # rapport de perf
./gradlew help --task build          # aide sur une tâche
```

## Options utiles
```bash
--stacktrace        # trace en cas d'erreur
--info / -i         # sortie détaillée
--debug             # tout
--warning-mode all  # tous les warnings
--rerun-tasks       # ignore UP-TO-DATE
--offline           # sans réseau
--no-daemon         # sans daemon
--continue          # continue malgré les échecs
-Pcle=valeur        # passer une propriété
```

## Wrapper
```bash
./gradlew wrapper --gradle-version 8.7   # définir/maj la version
./gradlew --version                      # versions
./gradlew --stop                         # arrêter les daemons
./gradlew --status                       # daemons actifs
```

## Squelette de `build.gradle.kts`
```kotlin
plugins {
    application
}

group = "com.exemple"
version = "1.0.0"

repositories {
    mavenCentral()
}

dependencies {
    implementation("com.google.guava:guava:33.0.0-jre")
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.0")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

java {
    toolchain { languageVersion.set(JavaLanguageVersion.of(17)) }
}

application {
    mainClass.set("com.exemple.App")
}

tasks.named<Test>("test") {
    useJUnitPlatform()
}
```

## Configurations de dépendances (mémo)
```kotlin
implementation("...")        // usage interne (défaut)
api("...")                   // exposée aux consommateurs (lib)
compileOnly("...")           // compilation seule (Lombok)
runtimeOnly("...")           // exécution seule (drivers)
testImplementation("...")    // tests
annotationProcessor("...")   // processeurs (Lombok, MapStruct)
```

## 🔗 Ressources pour aller plus loin

- **Documentation officielle** : https://docs.gradle.org
- **Guides par sujet** : https://docs.gradle.org/current/userguide/userguide.html
- **Portail des plugins** : https://plugins.gradle.org
- **Gradle Free Training (officiel)** : https://gradle.org/courses/
- **Maven Central (chercher des deps)** : https://central.sonatype.com

## 🎓 Félicitations !

Tu as terminé la formation Gradle complète. Tu maîtrises maintenant :
- ✅ Le modèle de tâches et le graphe de dépendances
- ✅ La structure d'un projet et le wrapper
- ✅ Les DSL Groovy/Kotlin et les 3 phases du build
- ✅ La gestion des dépendances et des dépôts
- ✅ Les plugins (java, application, externes)
- ✅ Le build et le packaging d'applications Java
- ✅ Les tests avec JUnit 5 et JaCoCo
- ✅ Les projets multi-modules
- ✅ L'optimisation des performances et les tâches custom

**Le secret restant : la pratique.** Crée tes propres projets, lis les build scripts open source, et n'hésite pas à utiliser `--scan` pour comprendre ce que fait Gradle.

⬅️ **Retour au [sommaire](README.md)**

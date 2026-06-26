# 🧵 Projet fil rouge — Mets tout en pratique

Un exercice complet qui mobilise toute la formation. Tu vas construire **"TaskManager"**, une petite application Java multi-modules, de zéro jusqu'au JAR packagé et testé.

## Objectif final

Une application en 2 modules :
- `core` : la logique métier (gestion de tâches)
- `app` : le point d'entrée exécutable

Avec : dépendances externes, tests JUnit, couverture JaCoCo, fat JAR, et optimisations de build.

---

## Étape 1 — Initialisation (Modules 00-01)

```bash
mkdir taskmanager && cd taskmanager
gradle init --type basic --dsl kotlin
```

Crée un `.gitignore` :
```gitignore
.gradle/
build/
```

✔️ **Vérification** : `./gradlew --version` fonctionne avec le wrapper.

---

## Étape 2 — Déclarer les modules (Module 08)

`settings.gradle.kts` :
```kotlin
rootProject.name = "taskmanager"
include("core", "app")
```

```bash
./gradlew projects     # doit lister core et app
```

---

## Étape 3 — Le module core (Modules 05-06)

`core/build.gradle.kts` :
```kotlin
plugins {
    `java-library`
}

repositories { mavenCentral() }

dependencies {
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.0")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

java {
    toolchain { languageVersion.set(JavaLanguageVersion.of(17)) }
}

tasks.named<Test>("test") { useJUnitPlatform() }
```

`core/src/main/java/core/Tache.java` :
```java
package core;

public class Tache {
    private final String titre;
    private boolean terminee;

    public Tache(String titre) { this.titre = titre; }

    public String getTitre() { return titre; }
    public boolean estTerminee() { return terminee; }
    public void terminer() { this.terminee = true; }
}
```

`core/src/main/java/core/GestionnaireTaches.java` :
```java
package core;

import java.util.ArrayList;
import java.util.List;

public class GestionnaireTaches {
    private final List<Tache> taches = new ArrayList<>();

    public void ajouter(String titre) { taches.add(new Tache(titre)); }
    public List<Tache> getTaches() { return taches; }
    public long nombreTerminees() {
        return taches.stream().filter(Tache::estTerminee).count();
    }
}
```

---

## Étape 4 — Tests du module core (Module 07)

`core/src/test/java/core/GestionnaireTachesTest.java` :
```java
package core;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class GestionnaireTachesTest {

    @Test
    void ajouterUneTache() {
        GestionnaireTaches g = new GestionnaireTaches();
        g.ajouter("Apprendre Gradle");
        assertEquals(1, g.getTaches().size());
    }

    @Test
    void compterTachesTerminees() {
        GestionnaireTaches g = new GestionnaireTaches();
        g.ajouter("A");
        g.ajouter("B");
        g.getTaches().get(0).terminer();
        assertEquals(1, g.nombreTerminees());
    }
}
```

```bash
./gradlew :core:test
# Ouvre core/build/reports/tests/test/index.html
```

✔️ **Vérification** : les 2 tests passent.

---

## Étape 5 — Le module app (Modules 05-06)

`app/build.gradle.kts` :
```kotlin
plugins {
    application
    id("com.github.johnrengelman.shadow") version "8.1.1"
}

repositories { mavenCentral() }

dependencies {
    implementation(project(":core"))
    implementation("org.apache.commons:commons-lang3:3.14.0")
}

java {
    toolchain { languageVersion.set(JavaLanguageVersion.of(17)) }
}

application {
    mainClass.set("app.Main")
}
```

`app/src/main/java/app/Main.java` :
```java
package app;

import core.GestionnaireTaches;
import org.apache.commons.lang3.StringUtils;

public class Main {
    public static void main(String[] args) {
        GestionnaireTaches g = new GestionnaireTaches();
        g.ajouter("Lire le module 1");
        g.ajouter("Faire les exercices");
        g.getTaches().get(0).terminer();

        System.out.println(StringUtils.repeat("=", 30));
        System.out.println("Tâches : " + g.getTaches().size());
        System.out.println("Terminées : " + g.nombreTerminees());
        g.getTaches().forEach(t ->
            System.out.println((t.estTerminee() ? "[x] " : "[ ] ") + t.getTitre()));
    }
}
```

```bash
./gradlew :app:run
```

✔️ **Vérification** : affiche la liste des tâches avec leur statut.

---

## Étape 6 — Build complet & packaging (Modules 02, 06)

```bash
./gradlew build                  # compile + teste TOUS les modules
./gradlew :app:shadowJar         # fat JAR autonome
java -jar app/build/libs/app-all.jar    # marche sans Gradle !
```

✔️ **Vérification** : le JAR s'exécute en standalone.

---

## Étape 7 — Couverture de code (Module 07)

Ajoute le plugin `jacoco` dans `core/build.gradle.kts` :
```kotlin
plugins {
    `java-library`
    jacoco
}
tasks.named("test") { finalizedBy("jacocoTestReport") }
```

```bash
./gradlew :core:test :core:jacocoTestReport
# Ouvre core/build/reports/jacoco/test/html/index.html
```

---

## Étape 8 — Optimisations (Module 09)

Crée `gradle.properties` à la racine :
```properties
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.daemon=true
```

```bash
./gradlew clean build           # observe les temps
./gradlew build                 # 2e fois : beaucoup de UP-TO-DATE / FROM-CACHE
./gradlew build --scan          # rapport détaillé (optionnel)
```

---

## 🏆 Bilan

Si tu as réussi toutes les étapes, tu maîtrises :
- ✅ Wrapper, structure, settings multi-modules
- ✅ Plugins `java-library`, `application`, `shadow`, `jacoco`
- ✅ Dépendances internes (`project(":core")`) et externes
- ✅ Tests JUnit 5 + rapports + couverture
- ✅ Build, fat JAR, exécution standalone
- ✅ Optimisations de performance

**Bonus challenge :**
1. Extrais la config commune des deux modules dans un **convention plugin** (`buildSrc`).
2. Migre les versions de dépendances vers un **catalogue** `gradle/libs.versions.toml`.
3. Ajoute une **tâche personnalisée** qui génère un fichier `RAPPORT.txt` listant le nombre de classes Java du projet (avec inputs/outputs pour qu'elle soit incrémentale).

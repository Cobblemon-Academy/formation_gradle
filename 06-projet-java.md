# Module 06 — Construire une application Java

> 🎯 **Objectif** : créer, compiler, exécuter et packager une vraie application Java de A à Z.

## 1. Le projet de départ

Crée un projet application :
```bash
mkdir calculatrice && cd calculatrice
gradle init --type java-application --dsl kotlin --test-framework junit-jupiter
```

## 2. Le `build.gradle.kts` complet et commenté

`app/build.gradle.kts` :
```kotlin
plugins {
    application                          // appli exécutable
}

repositories {
    mavenCentral()
}

dependencies {
    implementation("com.google.guava:guava:33.0.0-jre")
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.0")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

// Version de Java à utiliser
java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(17))
    }
}

application {
    mainClass.set("calculatrice.App")    // point d'entrée
}

tasks.named<Test>("test") {
    useJUnitPlatform()                   // utiliser JUnit 5
}
```

## 3. Le code source

`app/src/main/java/calculatrice/Calculateur.java` :
```java
package calculatrice;

public class Calculateur {
    public int additionner(int a, int b) {
        return a + b;
    }

    public int diviser(int a, int b) {
        if (b == 0) {
            throw new IllegalArgumentException("Division par zéro");
        }
        return a / b;
    }
}
```

`app/src/main/java/calculatrice/App.java` :
```java
package calculatrice;

public class App {
    public static void main(String[] args) {
        Calculateur calc = new Calculateur();
        System.out.println("2 + 3 = " + calc.additionner(2, 3));
        System.out.println("10 / 2 = " + calc.diviser(10, 2));
    }
}
```

## 4. Le cycle de développement

```bash
# Compiler
./gradlew compileJava

# Exécuter l'application
./gradlew run

# Passer des arguments au programme
./gradlew run --args="arg1 arg2"

# Tout construire (compile + test + jar)
./gradlew build
```

## 5. Comprendre le dossier `build/`

Après un `./gradlew build`, Gradle génère :

```
app/build/
├── classes/java/main/        ← .class compilés
├── libs/
│   └── app.jar               ← le JAR de ton application
├── reports/
│   └── tests/                ← rapports de tests HTML
├── test-results/             ← résultats XML des tests
└── distributions/
    ├── app.tar
    └── app.zip               ← distribution packagée
```

## 6. Créer un JAR exécutable

Le JAR standard n'inclut **pas** les dépendances. Pour un JAR autonome, deux options :

### Option A — Plugin Shadow (fat JAR)
```kotlin
plugins {
    application
    id("com.github.johnrengelman.shadow") version "8.1.1"
}
```
```bash
./gradlew shadowJar
java -jar app/build/libs/app-all.jar    # fonctionne partout, deps incluses
```

### Option B — Distribution (`application` plugin)
```bash
./gradlew installDist
./app/build/install/app/bin/app         # script de lancement (Linux/macOS)
.\app\build\install\app\bin\app.bat     # Windows
```
Ou un zip distribuable :
```bash
./gradlew distZip       # crée app/build/distributions/app.zip
```

## 7. Configurer le manifeste du JAR

```kotlin
tasks.named<Jar>("jar") {
    manifest {
        attributes(
            "Main-Class" to "calculatrice.App",
            "Implementation-Version" to project.version
        )
    }
}
```

## 8. Personnaliser la compilation

```kotlin
tasks.withType<JavaCompile> {
    options.encoding = "UTF-8"
    options.compilerArgs.add("-Xlint:all")    // tous les warnings
}

// Variables de version du projet
group = "com.formation"
version = "1.0.0"
```

## 🧪 Exercice pratique

Complète le projet `calculatrice` ci-dessus, puis :

```bash
# 1. Compile et exécute
./gradlew run

# 2. Ajoute une méthode "multiplier" dans Calculateur.java
#    et appelle-la dans App.java

# 3. Build complet
./gradlew build

# 4. Trouve et exécute le JAR
ls app/build/libs/
java -cp app/build/libs/app.jar calculatrice.App

# 5. Crée une distribution et lance le script généré
./gradlew installDist
# Windows :
.\app\build\install\app\bin\app.bat
```

**Questions :**
1. Pourquoi `java -jar app.jar` échoue-t-il si tu utilises Guava (sans Shadow) ?
2. Où se trouve le rapport de tests HTML ?
3. Quelle tâche produit le `.jar` ?

## ✅ Récapitulatif

| Commande / config | Rôle |
|-------------------|------|
| `./gradlew run` | Exécuter l'appli |
| `./gradlew run --args="..."` | Passer des arguments |
| `./gradlew build` | Compiler + tester + packager |
| `mainClass.set(...)` | Définir le point d'entrée |
| `toolchain` | Choisir la version de Java |
| `shadowJar` | Fat JAR autonome |
| `installDist` / `distZip` | Distribution packagée |

➡️ **Module suivant : [07 — Tests automatisés](07-tests.md)**

# Module 07 — Tests automatisés (JUnit)

> 🎯 **Objectif** : écrire, lancer et analyser des tests avec Gradle et JUnit 5.

## 1. Configurer les tests

Avec JUnit 5 (JUnit Jupiter) dans `build.gradle.kts` :

```kotlin
dependencies {
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.0")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.named<Test>("test") {
    useJUnitPlatform()           // ⚠️ indispensable pour JUnit 5
}
```

## 2. Où placer les tests ?

Convention Gradle : `src/test/java`, en miroir du code principal.

```
src/
├── main/java/calculatrice/Calculateur.java
└── test/java/calculatrice/CalculateurTest.java
```

## 3. Écrire un test JUnit 5

`src/test/java/calculatrice/CalculateurTest.java` :
```java
package calculatrice;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.DisplayName;
import static org.junit.jupiter.api.Assertions.*;

class CalculateurTest {

    private final Calculateur calc = new Calculateur();

    @Test
    @DisplayName("2 + 3 doit faire 5")
    void testAddition() {
        assertEquals(5, calc.additionner(2, 3));
    }

    @Test
    void testDivision() {
        assertEquals(5, calc.diviser(10, 2));
    }

    @Test
    @DisplayName("La division par zéro lève une exception")
    void testDivisionParZero() {
        assertThrows(IllegalArgumentException.class,
            () -> calc.diviser(10, 0));
    }
}
```

## 4. Lancer les tests

```bash
./gradlew test                       # tous les tests
./gradlew test --tests "CalculateurTest"          # une classe
./gradlew test --tests "*.testAddition"           # une méthode
./gradlew test --tests "calculatrice.*"           # un package
./gradlew build                      # build inclut les tests (via check)
```

Sortie :
```
> Task :test

CalculateurTest > 2 + 3 doit faire 5 PASSED
CalculateurTest > testDivision() PASSED
CalculateurTest > La division par zéro lève une exception PASSED

BUILD SUCCESSFUL in 2s
```

## 5. Lire les rapports

Gradle génère un **rapport HTML** lisible :
```
app/build/reports/tests/test/index.html
```
Ouvre-le dans un navigateur pour voir les tests passés/échoués, les durées et les stack traces.

Résultats XML (pour la CI) : `app/build/test-results/test/`.

## 6. Voir plus de détails

```kotlin
tasks.named<Test>("test") {
    useJUnitPlatform()
    testLogging {
        events("passed", "skipped", "failed")
        showStandardStreams = true      // affiche les println des tests
    }
}
```

En ligne de commande :
```bash
./gradlew test --info        # détails
./gradlew test -i            # idem (raccourci)
```

## 7. Assertions JUnit 5 utiles

```java
assertEquals(attendu, reel);
assertTrue(condition);
assertFalse(condition);
assertNull(objet);
assertNotNull(objet);
assertThrows(Exception.class, () -> code());
assertAll(                              // groupe d'assertions
    () -> assertEquals(1, a),
    () -> assertEquals(2, b)
);
assertTimeout(Duration.ofSeconds(1), () -> tache());
```

## 8. Tests paramétrés

Tester plusieurs valeurs sans dupliquer :

```java
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

@ParameterizedTest
@CsvSource({
    "1, 1, 2",
    "2, 3, 5",
    "10, -5, 5"
})
void testAdditions(int a, int b, int attendu) {
    assertEquals(attendu, calc.additionner(a, b));
}
```
Nécessite :
```kotlin
testImplementation("org.junit.jupiter:junit-jupiter-params:5.10.0")
```

## 9. Annotations du cycle de vie

```java
@BeforeEach  void avantChaqueTest() { }   // avant chaque @Test
@AfterEach   void apresChaqueTest() { }
@BeforeAll   static void avantTout() { }   // une fois avant tous
@AfterAll    static void apresTout() { }
@Disabled    // désactive un test
@Tag("lent") // catégorise un test
```

## 10. Couverture de code avec JaCoCo

```kotlin
plugins {
    java
    jacoco
}

tasks.named("test") {
    finalizedBy("jacocoTestReport")    // génère le rapport après les tests
}
```

```bash
./gradlew test jacocoTestReport
# Rapport : app/build/reports/jacoco/test/html/index.html
```

## 11. Exécuter les tests en parallèle

```kotlin
tasks.named<Test>("test") {
    maxParallelForks = Runtime.getRuntime().availableProcessors()
}
```

## 🧪 Exercice pratique

Reprends le projet `calculatrice` (module 06) et :

1. Crée `CalculateurTest.java` avec les 3 tests ci-dessus.
2. Lance :
```bash
./gradlew test
```
3. Ouvre le rapport HTML : `app/build/reports/tests/test/index.html`.
4. Ajoute volontairement un test qui **échoue** :
```java
@Test
void testQuiEchoue() {
    assertEquals(99, calc.additionner(2, 2));   // faux !
}
```
5. Relance `./gradlew test` et observe le message d'échec.
6. Corrige-le, ajoute un **test paramétré**.
7. Active **JaCoCo** et génère un rapport de couverture.

**Questions :**
1. Que fait `useJUnitPlatform()` ?
2. Pourquoi un test échoué fait-il échouer `./gradlew build` ?
3. Où trouves-tu le rapport de couverture ?

## ✅ Récapitulatif

| Commande / config | Rôle |
|-------------------|------|
| `useJUnitPlatform()` | Activer JUnit 5 |
| `./gradlew test` | Lancer les tests |
| `--tests "..."` | Filtrer les tests |
| `build/reports/tests/` | Rapport HTML |
| `@Test`, `@ParameterizedTest` | Définir des tests |
| plugin `jacoco` | Couverture de code |

➡️ **Module suivant : [08 — Projets multi-modules](08-multi-projets.md)**

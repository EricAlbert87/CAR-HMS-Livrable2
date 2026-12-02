# CAR-HMS — Livrable 2 — SEG 3502

Le [rapport du livrable 2](docs/Livrable2.md) présente le domaine, les diagrammes UML et la validation des contrats Cucumber.

## Exécuter les contrats

Installer un JDK 21, puis exécuter les commandes à la racine du dépôt. Le wrapper fourni télécharge Gradle 8.14.3 à la première exécution.

Sous Windows (PowerShell) :

```powershell
.\gradlew.bat clean compileKotlin test
```

Sous macOS ou Linux :

```bash
./gradlew clean compileKotlin test
```

Le rapport HTML est généré dans `build/reports/tests/test/index.html`. Les résultats de la dernière vérification locale figurent dans [les notes de vérification](docs/verification-locale.md).

## Démarrer l'application

Sous PowerShell, lancer `.\gradlew.bat bootRun`. Sous macOS ou Linux, lancer `./gradlew bootRun`.

Le message `Started CarHmsApplicationKt` confirme le démarrage de Spring Boot. Le processus se termine ensuite, car ce livrable contient le domaine et les commandes sans serveur HTTP. Les scénarios Cucumber exécutent les cas d'utilisation avec des doubles en mémoire.

## Sources

- `src/main/kotlin/` contient les sous-domaines, les façades, les interfaces de services et les implémentations des commandes.
- `src/test/resources/contracts/` contient les onze fonctionnalités Cucumber.
- `src/test/kotlin/` contient la suite Cucumber, les étapes et les doubles de test.

Après une modification des fichiers `.feature`, lancer `python3 scripts/generate_step_bindings.py` avec Python 3, puis mettre à jour les assertions dans `src/test/kotlin/ca/uottawa/seg3102/carhms/contracts/Steps.kt`.

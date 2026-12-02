# Vérification locale des contrats Cucumber

Vérification du 2 décembre 2026 sous Windows, avec le JDK 21 et le wrapper Gradle 8.14.3.

```powershell
.\gradlew.bat clean compileKotlin test --offline --no-daemon
```

Le mode `--offline` réutilise les dépendances déjà téléchargées. Au premier lancement sur une autre machine, utiliser `.\gradlew.bat clean compileKotlin test` pour permettre leur téléchargement.

| Vérification | Résultat |
| --- | --- |
| Compilation Kotlin à partir d'un répertoire de travail nettoyé | Réussie |
| Fonctionnalités Cucumber | 11 |
| Scénarios exécutés | 32 |
| Scénarios réussis | 32 |
| Échecs, erreurs ou scénarios ignorés | 0 |

Le moteur Cucumber a exécuté la suite `RunContractsTest`. Le rapport HTML est généré dans `build/reports/tests/test/index.html` et le rapport XML dans `build/test-results/test/TEST-ca.uottawa.seg3102.carhms.contracts.RunContractsTest.xml`.

Les 30 scénarios initiaux ont d'abord réussi. Le scénario ajouté pour masquer une randonnée complète à sa date limite a ensuite reproduit le défaut avant sa correction. La dernière exécution inclut aussi le scénario qui vérifie l'enregistrement du nom du tuteur d'un mineur et les assertions qui vérifient la date de la demande météo.

## Démarrage de Spring Boot

L'exécution de `.\gradlew.bat clean test bootRun --offline --no-daemon --console=plain` a compilé le projet, relancé les 32 scénarios et affiché `Started CarHmsApplicationKt`. Le processus Spring Boot s'est terminé normalement et Gradle a affiché `BUILD SUCCESSFUL`.

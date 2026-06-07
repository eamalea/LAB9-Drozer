# Analyse des Risques - Services Exposés

## 1. DataSyncService (Service exporté sans validation)
- **État d'exportation** : `android:exported="true"`
- **Protections** : Aucune
- **Risques identifiés** : Exécution de fonctionnalités de synchronisation non autorisées.
- **Scénario d'abus** : Un attaquant pourrait démarrer directement le service ou lui envoyer des intents malveillants pour forcer la synchronisation avec des serveurs malveillants ou modifier l'état de l'application.
- **Commande de test Drozer / ADB** :
  ```bash
  adb shell am startservice -n com.example.vulnerableapp/.DataSyncService
  ```
- **Référence au code source** : `AndroidManifest.xml` (section `<service android:name=".DataSyncService">`)

# Analyse des Risques - Broadcast Receivers Exposés

## 1. BootReceiver (Receiver exporté sans validation)
- **État d'exportation** : `android:exported="true"`
- **Protections** : Aucune (ou sans permission restreinte)
- **Risques identifiés** : Déclenchement d'actions système non autorisées (ex : démarrage au boot de l'appareil).
- **Scénario d'abus** : Un attaquant pourrait diffuser un faux intent de démarrage de système (`android.intent.action.BOOT_COMPLETED`) pour déclencher prématurément ou à répétition les processus d'initialisation de l'application.
- **Commande de test Drozer / ADB** :
  ```bash
  adb shell am broadcast -a android.intent.action.BOOT_COMPLETED -n com.example.vulnerableapp/.BootReceiver
  ```
- **Référence au code source** : `AndroidManifest.xml` (section `<receiver android:name=".BootReceiver">`)

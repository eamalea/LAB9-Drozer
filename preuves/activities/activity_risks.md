# Analyse des Risques - Activités Exposées

## 1. LoginActivity (Exportée sans protection)
- **État d'exportation** : `android:exported="true"`
- **Protections** : Aucune
- **Risques identifiés** : Contournement de l'authentification. L'activité principale doit rester exportée pour servir de lanceur (LAUNCHER), mais elle ne doit pas exposer d'informations sensibles sans contrôle.
- **Scénario d'abus** : Un attaquant disposant d'une autre application malveillante installée sur l'appareil peut lancer l'activité de login et tenter d'automatiser des attaques par brute force ou de détourner le flux utilisateur.
- **Référence au code source** : `AndroidManifest.xml` (section `<activity android:name=".LoginActivity">`)

## 2. UserProfileActivity (Exportée sans protection / faible permission)
- **État d'exportation** : `android:exported="true"`
- **Protections** : Protégée par une permission faible ou manquante dans le code.
- **Risques identifiés** : Accès non autorisé à des données utilisateur sensibles.
- **Scénario d'abus** : Un attaquant pourrait démarrer directement `UserProfileActivity` en contournant l'écran de Login de l'application via la commande ADB :
  ```bash
  adb shell am start -n com.example.vulnerableapp/.UserProfileActivity
  ```
- **Référence au code source** : `AndroidManifest.xml` (section `<activity android:name=".UserProfileActivity">`)

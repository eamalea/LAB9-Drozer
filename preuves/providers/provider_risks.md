# Analyse des Risques - Content Providers Exposés

## 1. UserDataProvider (URI accessibles sans permission)
- **État d'exportation** : `android:exported="true"`
- **Protections** : Aucune (lecture/écriture libre ou permissions absentes)
- **Risques identifiés** : Fuite de données et modification non autorisée de la base de données utilisateur.
- **Scénario d'abus** : N'importe quelle application installée sur l'appareil peut interroger le provider pour extraire en clair des données sensibles (ex: mots de passe, tokens, profils) via des requêtes sur les URIs exposées.
- **Commande de test Drozer / ADB** :
  ```bash
  # Scanner les URIs avec Drozer
  run scanner.provider.finduris -a com.example.vulnerableapp
  
  # Requête de lecture via ADB
  adb shell content query --uri content://com.example.vulnerableapp.provider.userdata/users
  ```
- **Référence au code source** : `AndroidManifest.xml` (section `<provider android:name=".UserDataProvider">`)

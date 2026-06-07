# Analyse du Manifeste Android - com.example.vulnerableapp

## 1. Commande Drozer de Récupération
```bash
dz> run app.package.manifest com.example.vulnerableapp
```

## 2. Analyse des Permissions Définies
*Listez ici les permissions demandées par l'application dans le manifeste et évaluez si elles sont excessives (ex: CAMERA, ACCESS_FINE_LOCATION, READ_CONTACTS).*
*Vérifiez si des permissions personnalisées sont déclarées et quel est leur `protectionLevel` (ex: normal, dangerous, signature).*

## 3. Analyse des Flags de Sécurité critiques
* **android:debuggable** : [true / false] -> *Si true, cela permet d'attacher un débogueur Java.*
* **android:allowBackup** : [true / false] -> *Si true, un attaquant peut extraire les données locales via adb backup.*
* **android:usesCleartextTraffic** : [true / false] -> *Si true, l'application autorise des communications HTTP en clair.*

# Lab 9 : Audit de Sécurité Android avec Drozer

Ce dépôt contient la documentation et les fichiers de templates pour réaliser le **Lab 9 - Audit de Sécurité Android avec Drozer**.

> [!NOTE]
> **Cadre d'Audit Défensif**
> Ce laboratoire s'inscrit dans un cadre d'audit de sécurité autorisé. L'objectif est d'identifier les composants exposés et les vulnérabilités de configuration à l'aide de Drozer, puis de proposer des remédiations adaptées sans exploiter les failles de manière offensive.

---

## 🎯 Objectifs Pédagogiques

* **Organiser** un audit défensif d'une application mobile.
* **Configurer** l'environnement avec un émulateur Android, l'agent Drozer et port forwarding (`forward tcp:31415`).
* **Cartographier** les composants Android exposés (Activities, Services, Broadcast Receivers, Content Providers).
* **Évaluer** l'impact des vulnérabilités de configuration et analyser les risques associés.
* **Corréler** les faiblesses identifiées avec le standard **OWASP MASVS**.
* **Implémenter** des remédiations sécurisées dans le manifeste Android (`AndroidManifest.xml`) et dans le code applicatif Java/Kotlin.

---

## 📂 Structure du Workspace & Preuves

Pour valider l'audit, vous devez documenter vos résultats dans l'arborescence suivante :
```text
lab9-drozer/
├── preuves/
│   ├── activities/
│   │   ├── exported_activities.txt    # Sortie console Drozer
│   │   └── activity_risks.md          # Analyse des risques associés
│   ├── services/
│   │   ├── exported_services.txt
│   │   └── service_risks.md
│   ├── receivers/
│   │   ├── exported_receivers.txt
│   │   └── receiver_risks.md
│   ├── providers/
│   │   ├── exported_providers.txt     # Sortie console Drozer & scanner finduris
│   │   └── provider_risks.md
│   └── manifest/
│       └── manifest_analysis.md       # Analyse des flags critiques (allowBackup, debuggable...)
├── .gitignore
├── checklist_fin.md                   # Checklist d'auto-évaluation (Template à remplir)
├── rapport_final.md                   # Rapport final d'audit de sécurité (Template)
├── triage.csv                         # Fichier de triage normalisé (Template)
└── README.md                          # Ce guide
```

---

## 🚀 Guide Étape par Étape

### Étape 1 : Configuration de l'environnement
1. Lancez l'émulateur Android depuis Android Studio (Tools > Device Manager).
2. Installez l'agent Drozer et l'application de test :
   ```bash
   adb install drozer-agent.apk
   adb install VulnerableApp.apk
   ```
3. Ouvrez l'application **Drozer Agent** sur l'émulateur et activez l'option **Embedded Server**.
4. Configurez le port forwarding pour rediriger le trafic vers la console Drozer hôte :
   ```bash
   adb forward tcp:31415 tcp:31415
   ```

### Étape 2 : Connexion et Validation Drozer
1. Lancez la console Drozer sur votre machine hôte :
   ```bash
   drozer console connect
   ```
2. Vérifiez la connexion et affichez les informations système :
   ```text
   dz> device
   dz> list
   dz> run information.device
   ```

### Étape 3 : Cartographie des composants exposés
Identifiez le nom du package de l'application vulnérable puis listez ses composants exportés :
```text
dz> run app.package.list -f vulnerable
dz> run app.package.info -a com.example.vulnerableapp
dz> run app.activity.info -a com.example.vulnerableapp
dz> run app.service.info -a com.example.vulnerableapp
dz> run app.broadcast.info -a com.example.vulnerableapp
dz> run app.provider.info -a com.example.vulnerableapp
```

Complétez le tableau récapitulatif des composants dans votre rapport et sauvegardez les sorties console brutes dans le dossier `/preuves/`.

### Étape 4 : Vérification des Protections
Examinez les permissions, les filtres d'intents et testez l'accessibilité des URIs des providers :
```text
dz> run app.package.manifest com.example.vulnerableapp
dz> run app.activity.info -a com.example.vulnerableapp -i
dz> run app.provider.info -a com.example.vulnerableapp -p
dz> run scanner.provider.finduris -a com.example.vulnerableapp
dz> run app.provider.finduri com.example.vulnerableapp
```

---

## 📊 Triage & Mapping OWASP

Le fichier [`triage.csv`](./triage.csv) est pré-rempli avec les constats types du lab :
* **V1 (LoginActivity)** : Activité exportée sans protection (`MSTG-PLATFORM-1`).
* **V2 (UserDataProvider)** : Content Provider avec URIs accessibles sans permission (`MSTG-STORAGE-2`).
* **V3 (DataSyncService)** : Service exporté sans validation d'intent (`MSTG-PLATFORM-2`).
* **V4 (BootReceiver)** : Broadcast Receiver sans validation d'intent (`MSTG-PLATFORM-3`).
* **V5 (UserProfileActivity)** : Activité protégée par une permission trop faible (`MSTG-AUTH-1`).

---

## 🛠️ Remédiations Détaillées

### 1. Correction des Activities exportées (`AndroidManifest.xml`)
L'activité principale de démarrage doit rester exportée, mais les autres doivent être désactivées ou protégées :
```xml
<!-- Activité principale (OK) -->
<activity android:name=".LoginActivity" android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>

<!-- Activité interne (Sécurisée) -->
<activity android:name=".UserProfileActivity" android:exported="false" />
```

### 2. Sécurisation des Content Providers
Limitez l'exposition en déclarant `android:exported="false"` ou en forçant des permissions restrictives :
```xml
<provider
    android:name=".UserDataProvider"
    android:authorities="com.example.vulnerableapp.provider.userdata"
    android:exported="true"
    android:permission="com.example.vulnerableapp.permission.READ_USER_DATA" />
```
Et vérifiez la permission au niveau du code Java :
```java
if (getContext().checkCallingPermission("com.example.vulnerableapp.permission.READ_USER_DATA") 
        != PackageManager.PERMISSION_GRANTED) {
    throw new SecurityException("Permission denied");
}
```

### 3. Protection des Services
```xml
<service 
    android:name=".DataSyncService" 
    android:exported="false" />
```

### 4. Sécurisation des Broadcast Receivers
Exigez la permission système de boot :
```xml
<receiver 
    android:name=".BootReceiver" 
    android:exported="true"
    android:permission="android.permission.RECEIVE_BOOT_COMPLETED">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
    </intent-filter>
</receiver>
```

### 5. Renforcement général des permissions
Déclarez des permissions personnalisées sécurisées avec un niveau de protection `signature` :
```xml
<permission
    android:name="com.example.vulnerableapp.permission.READ_USER_DATA"
    android:protectionLevel="signature" />
```

---

## 📝 Livrables à rendre
1. **[`rapport_final.md`](./rapport_final.md)** : Rapport d'audit complété.
2. **[`triage.csv`](./triage.csv)** : Fichier csv de triage à jour.
3. **[`checklist_fin.md`](./checklist_fin.md)** : Checklist d'auto-évaluation cochée.
4. **Dossier `/preuves/`** rempli avec vos fichiers logs et analyses de risques.

---

## 🏆 Barème sur 20

* **Traçabilité (4 pts)** : Documentation méthodique des étapes Drozer.
* **Cartographie (4 pts)** : Identification exhaustive de tous les composants.
* **Triage (3 pts)** : Priorisation pertinente.
* **Mapping OWASP (3 pts)** : Correspondance correcte avec MASVS.
* **Remédiations (4 pts)** : Qualité et applicabilité du code corrigé.
* **Qualité du rapport (2 pts)** : Structure, clarté et professionnalisme.

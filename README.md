# Rapport de Sécurité Mobile — Lab Rooting Android 

**Auteur :** Hiba Sidinou  
**Date :** 02/05/2025  
**Support :** AVD Android Studio — Pixel 4a (API 33 — AOSP, sans Google Play)  
**Application testée :** app-debug.apk (environnement de test)  
**Réseau :** Isolé — test uniquement  
**Données :** Fictives uniquement  

---

## 1. Définition du Rooting 

Le rooting consiste à obtenir les privilèges super-utilisateur (`uid=0 root`) sur un appareil Android, équivalent à un accès administrateur complet sur un système Linux.

Cela modifie les protections fondamentales du système (sandbox applicatif, intégrité des partitions, modèle de permissions) et réduit la confiance accordée aux mécanismes de sécurité natifs d'Android.

En contexte de laboratoire autorisé, un environnement rooté permet d'observer des artefacts système normalement inaccessibles et d'analyser la robustesse d'une application face à un attaquant privilégié.

Le rooting est risqué et nécessite impérativement un isolement strict, une traçabilité complète et une remise à zéro certifiée en fin de session.

---

## 2. Schéma — Verified Boot / AVB (Chaîne de confiance)

```
┌─────────────────────────────────────────────────────────┐
│              CHAÎNE DE CONFIANCE AU DÉMARRAGE           │
│                  (Verified Boot / AVB 2.0)              │
└─────────────────────────────────────────────────────────┘

  [ROM de démarrage]         ← Ancre de confiance matérielle
        │  vérifie
        ▼
  [Bootloader]               ← Vérifie sa propre signature
        │  vérifie
        ▼
  [Kernel Android]           ← Vérifie dm-verity (partitions)
        │  vérifie
        ▼
  [Partition système]        ← Vérifiée bloc par bloc (AVB 2.0)
        │  vérifie
        ▼
  [Android OS]               ← Exécution sécurisée
        │
        ▼
  [Applications (sandbox)]   ← Isolation par UID

─────────────────────────────────────────────────────────
État Verified Boot — résultat obtenu sur Pixel 4a AOSP :
  🟠 orange = bootloader déverrouillé, système modifié (labo)
  🟢 green  = système intègre signé par le fabricant
  🔴 red    = intégrité compromise
─────────────────────────────────────────────────────────

AVB 2.0 ajoute :
  → Vérification de chaque partition (boot, system, vendor)
  → Protection anti-rollback (interdit les anciennes versions vulnérables)
  → Métadonnées cryptographiques vbmeta
  → Sur cet AVD : androidboot.vbmeta.digest confirmé dans les logs emulator
```

---

## 3. Matrice Risques / Mesures Défensives

| # | Risque | Impact | Mesure Défensive |
|---|--------|--------|-----------------|
| 1 | Intégrité système non garantie | Conclusions biaisées sur la sécurité réelle | Utiliser un AVD dédié, jamais un device personnel |
| 2 | Surface d'attaque accrue | Exposition si l'appareil sort du labo | Réseau isolé, AVD non partagé |
| 3 | Données sensibles exposées | Violation de confidentialité | Données fictives uniquement |
| 4 | Instabilité système | Tests non reproductibles | Snapshot AVD avant les tests |
| 5 | Mélange comptes perso/test | Fuite d'informations personnelles | Aucun compte personnel sur l'AVD |
| 6 | Mauvais nettoyage fin de séance | Persistance de données sensibles | Wipe AVD obligatoire + preuve |
| 7 | Réseau non isolé | Effets involontaires sur systèmes externes | Réseau de test uniquement |
| 8 | Traçabilité insuffisante | Impossible de reproduire ou d'auditer | Journal + captures horodatées |

---

## 4. OWASP MASVS — 2 Exigences

### STORAGE-1 — Stockage sécurisé des données sensibles
Les données sensibles (tokens, mots de passe, clés API) doivent être stockées de façon chiffrée via les mécanismes officiels Android (Android Keystore, `EncryptedSharedPreferences`). Le stockage en clair dans `SharedPreferences` est interdit.

**Vérification avec root :**
```bash
adb shell "su -c cat /data/data/[package]/shared_prefs/*.xml"
```

### NETWORK-1 — Communications réseau sécurisées
Toutes les communications réseau doivent utiliser TLS avec une configuration correcte et vérifier les certificats serveur. Aucune donnée sensible ne doit transiter en HTTP non chiffré.

**Vérification :**
```bash
adb logcat | grep -i "http://"
```

---

## 5. OWASP MASTG — 2 Idées de Tests

### Test 1 — Analyse du stockage local (SharedPreferences)
**Objectif :** Vérifier si l'application stocke des données sensibles en clair.  
**Prérequis :** Root actif (`uid=0`).

```bash
adb shell "su -c ls /data/data/[package.name]/shared_prefs/"
adb shell "su -c cat /data/data/[package.name]/shared_prefs/[fichier].xml"
```

**Résultat attendu (sécurisé) :** Données chiffrées ou absentes.  
**Résultat à risque :** Tokens ou identifiants visibles en clair.

### Test 2 — Analyse des logs runtime (fuite d'information)
**Objectif :** Détecter des fuites d'informations sensibles dans les logs de débogage.

```bash
adb logcat | grep -iE "password|token|secret|key|auth|credential"
adb logcat -d > logcat_analyse.txt
```

**Résultat attendu (sécurisé) :** Aucun résultat sensible dans les logs.  
**Résultat à risque :** Tokens ou mots de passe visibles dans les logs.

---

## 6. Fiche Environnement

| Champ | Valeur |
|-------|--------|
| Date | 02/05/2025 |
| Auteur | Hiba Sidinou |
| Support | AVD Android Studio — Pixel 4a |
| Image système | Android 13 — API 33 — AOSP (sans Google Play) |
| Version ADB | 1.0.41 — build 37.0.0-14910828 |
| OS hôte | Windows 10.0.19045 |
| GPU hôte | Intel Iris Xe Graphics |
| Réseau | Isolé — test uniquement |
| Données | Fictives uniquement |
| Comptes personnels | Aucun |

### Scénarios de test

| # | Scénario | Étapes | Reproductible |
|---|----------|--------|---------------|
| S1 | Ouvrir l'écran d'accueil | Lancer l'app → vérifier affichage écran principal | ✅ Oui |
| S2 | Rechercher un item | Taper "test" dans la barre de recherche → vérifier résultats | ✅ Oui |
| S3 | Ouvrir un détail | Cliquer sur premier élément → vérifier fiche détail | ✅ Oui |

---

## 7. Preuves des Commandes Exécutées

### 7.1 — Lancement de l'émulateur avec système modifiable

**Commande :**
```
PS C:\Users\user> emulator -avd "Pixel_4a" -writable-system
```
**Résultat :**
```
INFO | Android emulator version 36.5.11.0 (build_id 15261927)
INFO | Found systemPath ...system-images\android-33\default\x86_64\
WARNING | System image is writable
INFO | androidboot.verifiedbootstate=orange
INFO | androidboot.veritymode=enforcing
INFO | Boot completed in 53660 ms
```

**Émulateur Pixel 4a démarré :**

<img width="472" height="1012" alt="image" src="https://github.com/user-attachments/assets/aed529c5-f556-4157-94c5-4ca25fa62ca3" />

### 7.2 — Détection de l'émulateur via ADB

**Commande :**
```
PS C:\Users\user> adb devices
```
**Résultat :**
```
List of devices attached
emulator-5554   device
```
✅ L'émulateur Pixel 4a est détecté et connecté.

<img width="306" height="79" alt="image" src="https://github.com/user-attachments/assets/f6344d01-dfbf-45f6-9e7c-db7e3ed1bbb8" />

---

### 7.3 — Activation du mode root

**Commande :**
```
PS C:\Users\user> adb root
```
**Résultat :**
```
restarting adbd as root
```
✅ Le daemon ADB redémarre avec les privilèges root.

<img width="511" height="67" alt="image" src="https://github.com/user-attachments/assets/c31e81b1-0850-415d-84fc-601eac95b35c" />

---

### 7.4 — Désactivation de verity + remontage du système

**Commandes :**
```
PS C:\Users\user> adb remount
```
**Résultat :**
```
Disabling verity for /system
Using overlayfs for /system
Using overlayfs for /vendor
Using overlayfs for /product
Using overlayfs for /system_ext
Now reboot your device for settings to take effect
```
```
PS C:\Users\user> adb reboot
PS C:\Users\user> adb root
restarting adbd as root
PS C:\Users\user> adb remount
remount succeeded
```
✅ Le système a été remonté en lecture/écriture après redémarrage. Verity désactivée avec succès.


<img width="650" height="198" alt="image" src="https://github.com/user-attachments/assets/6e1d8c4d-163d-4013-ac95-489836afd7a9" />


<img width="554" height="117" alt="image" src="https://github.com/user-attachments/assets/4cdf7d20-091e-4e22-8ef4-57a2c565a59b" />

---

### 7.5 — Vérification de l'identité root ⭐

**Commande :**
```
PS C:\Users\user> adb shell id
```
**Résultat :**
```
uid=0(root) gid=0(root) groups=0(root),1004(input),1007(log),1011(adb),
1015(sdcard_rw),1028(sdcard_r),1078(ext_data_rw),1079(ext_obb_rw),
3001(net_bt_admin),3002(net_bt),3003(inet),3006(net_bw_stats),
3009(readproc),3011(uhid),3012(readtracefs) context=u:r:su:s0
```
✅ **ROOT CONFIRMÉ** — `uid=0(root)` prouve que les privilèges super-utilisateur sont actifs.

<img width="1896" height="77" alt="image" src="https://github.com/user-attachments/assets/d715d622-ba9c-456c-a9a9-fec6a064a3cd" />

---

### 7.6 — État Verified Boot ⭐

**Commande :**
```
PS C:\Users\user> adb shell getprop ro.boot.verifiedbootstate
```
**Résultat :**
```
orange
```
🟠 **ORANGE** = bootloader déverrouillé. Le système a été modifié, il n'est plus dans son état d'origine signé par le fabricant. État attendu en environnement de labo rooté.

<img width="722" height="57" alt="image" src="https://github.com/user-attachments/assets/46a10817-a770-4694-8f4f-7bb83a5f4f1c" />

---

### 7.7 — État dm-verity

**Commande :**
```
PS C:\Users\user> adb shell getprop ro.boot.veritymode
```
**Résultat :**
```
enforcing
```
ℹ️ dm-verity reste en mode `enforcing` au niveau de la propriété système, mais overlayfs a permis le remontage en R/W via `adb remount`.

<img width="712" height="53" alt="image" src="https://github.com/user-attachments/assets/db37b39e-6f55-412d-8a56-a92384eb36d5" />

---

### 7.8 — Confirmation verity déjà désactivée

**Commande :**
```
PS C:\Users\user> adb disable-verity
```
**Résultat :**
```
verity is already disabled
```
✅ Confirme que la désactivation de verity est bien effective depuis l'étape 7.4.

<img width="532" height="53" alt="image" src="https://github.com/user-attachments/assets/77d41cb8-4b2d-4bde-b637-3a5fbdc9dd57" />

---

### 7.9 — Capture des logs système

**Commande :**
```
PS C:\Users\user> adb logcat -d | Select-Object -Last 200 | Out-File logcat_root_check.txt
```
**Résultat :**
```
(fichier logcat_root_check.txt créé avec succès)
```
✅ Les logs système ont été sauvegardés dans `logcat_root_check.txt`.


<img width="1018" height="32" alt="image" src="https://github.com/user-attachments/assets/c07a91c6-8e1c-49d9-824d-51da0cb40d8a" />


<img width="1726" height="908" alt="image" src="https://github.com/user-attachments/assets/4cd1a6cf-4917-4a99-b869-bbb6d3ef69b0" />

---

## 8. Limites Rencontrées

| Commande | Résultat | Explication |
|----------|----------|-------------|
| `adb shell "su -c id"` | `su: invalid uid/gid '-c'` | Syntaxe `su -c` non supportée sur cette image AOSP |
| `ro.boot.vbmeta.device_state` | (vide) | Propriété non exposée dans le shell, mais digest vbmeta confirmé dans les logs emulator |
| Premier `adb remount` | Demande un reboot | Normal — verity doit être désactivée avant remontage |

---

## 9. Checklist Reset — Fin de Session

### Début de session
- [x] Périmètre écrit et validé
- [x] AVD Pixel 4a AOSP créé (sans Google Play)
- [x] Émulateur lancé avec `-writable-system`
- [x] 3 scénarios définis et documentés
- [x] Versions notées (Android 13, API 33, ADB 1.0.41)
- [x] Réseau isolé
- [x] Aucun compte personnel connecté

### Fin de session
- [ ] Reset AVD effectué → `Android Studio → Device Manager → ⋮ → Wipe Data`
- [ ] Preuve du reset ci-dessous

<img width="942" height="500" alt="wipe data" src="https://github.com/user-attachments/assets/68441861-e5f5-4434-94ea-40231a7f4634" />


<img width="508" height="275" alt="conf_wipe_data" src="https://github.com/user-attachments/assets/545dbd4b-3bc1-4ce8-974a-168e9a7ffd8d" />


**L'écran de preuve de reset**  

<img width="473" height="1000" alt="dem" src="https://github.com/user-attachments/assets/8b03e3f5-e8c9-4f73-9bcc-6bafb6454ce0" />




### Commandes de reset
```bash
# Android Studio → Device Manager → ⋮ → Wipe Data
# Ou via PowerShell :
adb emu avd wipe-data
```

---

## Ressources

- Android Security : https://source.android.com/docs/security
- Verified Boot : https://source.android.com/docs/security/features/verifiedboot
- AVB : https://source.android.com/docs/security/features/verifiedboot/avb
- OWASP MASVS : https://mas.owasp.org/MASVS/
- OWASP MASTG : https://mas.owasp.org/MASTG/

---

*Labo autorisé uniquement — données fictives — environnement isolé*

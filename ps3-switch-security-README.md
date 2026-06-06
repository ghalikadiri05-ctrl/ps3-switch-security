# 🎮 Console Security Research — PS3 & Nintendo Switch

Documentations techniques de mes recherches sur la sécurité des consoles de jeu :
analyse des modèles de sécurité, exploitation de failles bas niveau, et installation
de Custom Firmware sur PS3 Superslim et Nintendo Switch non-patchée.

---

## 📋 Sommaire

1. [PS3 Superslim — HFW + PS3HEN (exploit USB)](#1-ps3-superslim--hfw--ps3hen)
2. [Nintendo Switch — Fusée Gelée + Atmosphère](#2-nintendo-switch--fusée-gelée--atmosphère)
3. [Comparaison des modèles de sécurité](#3-comparaison-des-modèles-de-sécurité)
4. [Concepts clés appris](#4-concepts-clés-appris)

---

## 1. PS3 Superslim — HFW + PS3HEN

### Contexte
La PS3 Superslim est la version la plus verrouillée de la PS3. Contrairement aux modèles anciens (Fat/Slim), elle ne peut pas recevoir de vrai CFW (Custom Firmware) permanent car Sony a renforcé le processus de vérification des signatures système. La méthode utilisée repose sur **PS3HEN** (PS3 Homebrew ENabler) — un hyperviseur chargé en mémoire qui désactive temporairement les vérifications de sécurité, sans modifier le firmware stocké.

### Pourquoi la Superslim est plus difficile à exploiter

| Modèle | Type d'exploit | Niveau de restriction |
|--------|---------------|----------------------|
| PS3 Fat (3.55-) | CFW permanent (Rebug, etc.) | Faible |
| PS3 Slim | CFW permanent possible | Moyen |
| **PS3 Superslim** | **HEN semi-permanent uniquement** | **Élevé** |

Sony a progressivement renforcé la vérification cryptographique des firmwares à chaque révision matérielle. Sur Superslim, le **metldr2** (chargeur cryptographique de bas niveau) est suffisamment récent pour bloquer les CFW classiques.

### L'exploit PS3HEN — Mécanisme technique

PS3HEN exploite un **buffer overflow via le port USB gauche**, combiné à une élévation de privilèges pour atteindre l'hyperviseur Sony (LV1).

**Étape 1 — Installation de HFW (Hybrid Firmware)**

HFW est un firmware "hybride" : il conserve les composants système officiels Sony mais réintègre certains modules issus du firmware 3.55 (vulnérable), permettant l'exécution d'exploits qui seraient autrement bloqués.

```
Processus :
1. Télécharger HFW (Habib Firmware) correspondant à sa version PS3
2. Copier sur clé USB → dossier /PS3/UPDATE/PS3UPDAT.PUP
3. Installation via Mise à jour système PS3
→ Firmware hybride installé, aspect identique au firmware officiel
```

**Étape 2 — Déclenchement de PS3HEN via USB**

```
Séquence d'exploitation :
1. Préparer la clé USB avec le payload PS3HEN
2. Brancher sur le port USB GAUCHE de la PS3
   (contrôleur USB plus permissif dans la gestion des erreurs)
3. Lancer l'exploit via le navigateur PS3
4. Flux de données malformé → saturation du buffer USB
   → Débordement vers zone mémoire exécutable
   → Injection du payload HEN en mémoire
5. PS3HEN actif — logo HEN remplace le logo PS3 standard au démarrage
```

**Étape 3 — Ce que PS3HEN permet**
- Exécution de homebrew (applications non signées par Sony)
- Accès au filesystem normalement protégé
- Analyse des syscalls de l'hyperviseur Sony (LV1/LV2)
- Étude du système Cell OS / GameOS de la PS3

### Architecture de sécurité PS3

```
Couche matérielle
    ├── Cell Broadband Engine (CPU)
    ├── RSX (GPU)
    └── SPE (Synergistic Processing Elements) × 8

Couche hyperviseur
    ├── LV1 (Hyperviseur Sony) ← PS3HEN opère ici
    └── LV2 (Kernel GameOS)

Couche applicative
    ├── XMB (interface graphique)
    ├── Applications signées (jeux)
    └── Homebrew (non signé — bloqué sans HEN)
```

### Ce que ça m'a appris
- Fonctionnement des **hyperviseurs** et leur rôle dans l'isolation des couches système
- Concept de **buffer overflow** et son exploitation pour l'injection de code
- Différence entre **CFW permanent** et **HEN semi-permanent** (injection en mémoire volatile)
- Mécanismes de **signature cryptographique** des firmwares et comment HFW les contourne

---

## 2. Nintendo Switch — Fusée Gelée + Atmosphère

### Contexte
La Nintendo Switch non-patchée embarque un processeur **Nvidia Tegra X1** vulnérable à **Fusée Gelée** — une faille critique dans sa bootROM, gravée physiquement dans la puce à la fabrication et **impossible à patcher par mise à jour logicielle**.

### La faille Fusée Gelée

```
Détails :
- Composant vulnérable : bootROM du Tegra X1
- Type : Stack smashing (dépassement de pile)
- Vecteur d'attaque : USB en mode RCM (Recovery Mode)
- Impact : exécution de code arbitraire avant le démarrage Nintendo OS
- Patchabilité : IMPOSSIBLE par software (gravé en hardware)
```

Nintendo a résolu le problème avec une révision matérielle (puce "Mariko") sur les modèles patchés en usine.

### Déroulement

**Étape 1 — Entrer en mode RCM avec jig**

```
Jig RCM : connecteur qui court-circuite le pin 10 du rail Joy-Con droit
→ Force l'entrée en mode Recovery (RCM) au démarrage

Séquence :
1. Insérer le jig RCM dans le rail Joy-Con droit
2. Maintenir Vol+ + Power
→ Écran noir = RCM actif
```

**Étape 2 — Injection du payload via USB**

```
Depuis PC avec TegraRcmGUI :
1. Connecter la Switch en RCM via USB-C
2. Charger le payload Hekate
3. TegraRcmGUI injecte via USB → exploit Fusée Gelée
   → Payload déborde du buffer RCM
   → Exécution de code arbitraire au niveau bootROM
4. Hekate se lance → menu de démarrage alternatif
```

**Étape 3 — Atmosphère (CFW)**

```
Composants d'Atmosphère :
├── Fusée      : bootloader alternatif
├── Exosphère  : hyperviseur de remplacement (remplace TrustZone Nintendo)
├── Stratosphère : patchs système en espace utilisateur
└── Sigpatches : contourne la vérification des signatures
```

### Chaîne de démarrage — normale vs exploitée

```
NORMALE :
BootROM Tegra X1 → Package1 (signé Nintendo) → TrustZone → Horizon OS

AVEC FUSÉE GELÉE + ATMOSPHÈRE :
BootROM Tegra X1 (exploité via buffer overflow RCM)
    → Hekate → Exosphère → Atmosphère
```

### eFuses — Protection anti-retour de Nintendo

```
eFuses : composants électroniques grillés de façon irréversible à chaque
mise à jour officielle. Si le nombre d'eFuses brûlés ne correspond pas
à la version firmware → la console refuse de démarrer (brick).
Atmosphère gère ce mécanisme via AutoRCM pour éviter leur déclenchement.
```

### Ce que ça m'a appris
- Concept de **faille bootROM permanente** (non-patchable, affecte toute la ligne)
- Fonctionnement d'**ARM TrustZone** dans la sécurité des SoC modernes
- Mécanisme des **eFuses** comme protection anti-rollback
- Architecture de la **chaîne de confiance (Secure Boot)** sur système embarqué

---

## 3. Comparaison des modèles de sécurité

| Critère | PS3 Superslim (HEN) | Switch non-patchée (Fusée Gelée) |
|---------|--------------------|---------------------------------|
| **Type de faille** | Buffer overflow USB + WebKit | Buffer overflow bootROM USB (RCM) |
| **Niveau** | Hyperviseur (LV1) | BootROM (niveau le plus bas) |
| **Permanence** | Semi-permanent (RAM volatile) | Permanent (hardware) |
| **Patchable ?** | Oui (firmware Sony) | Non (gravé en hardware) |
| **CFW** | PS3HEN | Atmosphère |
| **Anti-rollback** | Signature firmware | eFuses irréversibles |

---

## 4. Concepts clés appris

**Buffer Overflow** — Vulnérabilité où un programme écrit plus de données que prévu dans un buffer. L'excédent déborde vers des zones adjacentes, permettant de rediriger l'exécution vers un payload.

**Faille bootROM vs faille logicielle** — Une faille logicielle est patchable par mise à jour. Une faille bootROM (Fusée Gelée, checkm8 iOS) est gravée physiquement : impossible à corriger sans changer le hardware.

**Hyperviseur de sécurité** — Couche bas niveau qui contrôle l'accès au matériel. PS3HEN et Exosphère (Switch) remplacent les hyperviseurs constructeurs pour lever les restrictions sur l'exécution de code non signé.

**Secure Boot Chain** — Chaque étape du démarrage vérifie cryptographiquement la suivante. Les exploits comme Fusée Gelée et checkm8 cassent cette chaîne au niveau le plus bas.

---

## ⚠️ Avertissement

Recherches conduites sur mes propres appareils, à des fins d'apprentissage
et de compréhension de la sécurité des systèmes embarqués.
Toute exploitation sur des appareils appartenant à autrui sans autorisation est illégale.

---

*Ghali Kadiri — Ingénieur Cybersécurité (EFREI Paris) — [LinkedIn](https://linkedin.com/in/ghalikadiri) — [GitHub](https://github.com/GhaliKadiri)*

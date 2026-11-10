# ⚡ LILYGO T-Dongle-S3 (ESP32-S3 Hardware SDK)

> **Environnement de développement, firmware et ressources matérielles pour la clé USB de développement LILYGO T-Dongle-S3** (microcontrôleur ESP32-S3 avec écran couleur IPS 0.96", lecteur de carte microSD, LED RGB et connecteur USB-A).

---

## 🎯 Spécifications Matérielles

- **SoC** : Espressif ESP32-S3 (Dual-Core 32-bit Xtensa LX7 jusqu'à 240 MHz, support vectoriel IA).
- **Connectivité Sans-Fil** : Wi-Fi 802.11 b/g/n (2.4 GHz) + Bluetooth 5.0 (LE / Mesh).
- **Écran Intégré** : Écran couleur IPS TFT 0.96 pouce (Résolution 80x160 pixels, contrôleur ST7735S).
- **Stockage Externe** : Slot carte MicroSD / TF (interface SPI native).
- **Affichage LED** : LED RGB adressable intégrée (GPIO 40).
- **Interface USB** : Connecteur USB-A mâle direct avec support USB OTG natif (clavier/souris HID, CDC série, stockage de masse).
- **Bouton physique** : Bouton poussoir BOOT (GPIO 0).

---

## 📌 Brochage & Assignation des GPIOs

| Périphérique | Fonction | GPIO ESP32-S3 | Notes |
|---|---|---|---|
| **Écran TFT** | MOSI / SDA | GPIO 11 | Ligne de données SPI |
| **Écran TFT** | SCLK / SCK | GPIO 12 | Horloge SPI |
| **Écran TFT** | CS | GPIO 4 | Chip Select Écran |
| **Écran TFT** | DC | GPIO 3 | Data / Command |
| **Écran TFT** | RST | GPIO 1 | Reset matériel |
| **Écran TFT** | BL (Backlight) | GPIO 38 | Rétroéclairage PWM |
| **Carte SD** | CS | GPIO 13 | Chip Select MicroSD |
| **Carte SD** | MOSI / MISO / SCK | GPIO 11 / 14 / 12 | Bus SPI partagé avec l'écran |
| **LED RGB** | Data | GPIO 40 | Signal LED adressable |
| **Bouton** | BOOT | GPIO 0 | Actif à l'état bas |

---

## 🏗️ Structure du Répertoire

```
LilyGo/
├── T-Dongle-S3-main.zip_extrait/
│   └── T-Dongle-S3-main/
│       ├── 3D_Files/                  # Fichiers STL pour impression 3D de boîtiers
│       ├── doc/                       # Diagrammes de broches et documentation
│       ├── example/                   # Projets exemples (Arduino & PlatformIO)
│       │   ├── factory/               # Programme d'usine de démonstration
│       │   ├── display/               # Exemples d'affichage graphique ST7735S
│       │   ├── sd/                    # Lecture / écriture sur carte MicroSD
│       │   ├── usb_hid/               # Émulation clavier / souris USB (BadUSB)
│       │   └── wifi_ble/              # Scan Wi-Fi et balises BLE
│       ├── firmware/                  # Images binaires précompilées (.bin) pour restauration
│       ├── lib/                       # Bibliothèques personnalisées (notamment TFT_eSPI adapté)
│       ├── schematic/                 # Schéma électronique officiel (PDF)
│       └── README.md                  # Documentation officielle du constructeur
└── README.md                          # Ce guide technique consolidé
```

---

## 🚀 Guide de Développement & Flash

### 1. Avec PlatformIO (Recommandé)
1. Ouvrir le dossier d'un exemple (ex: `example/factory`) dans Visual Studio Code avec l'extension PlatformIO.
2. Le fichier `platformio.ini` est déjà configuré avec les drapeaux de compilation requis (`-DARDUINO_USB_CDC_ON_BOOT=1`, `-DARDUINO_USB_MODE=1`).
3. Compiler et téléverser directement (`Upload`).

### 2. Avec Arduino IDE
- **Paquet de cartes** : installer le package `esp32` par Espressif.  
  *Attention* : La version **2.0.14** est vivement recommandée. Les versions 3.x d'Arduino-ESP32 ont introduit des ruptures de compatibilité avec la bibliothèque `TFT_eSPI` pour ce contrôleur d'écran.
- **Bibliothèque d'affichage** : Copier le dossier `lib/TFT_eSPI` fourni dans ce dépôt vers votre dossier `Documents/Arduino/libraries/` (ne pas utiliser la version générique du gestionnaire de bibliothèques qui n'intègre pas le câblage spécifique du T-Dongle-S3).
- **Options de la carte dans le menu Outils** :
  - Board : `ESP32S3 Dev Module`
  - USB CDC On Boot : `Enabled`
  - USB DFU On Boot : `Disabled`
  - Flash Size : `16MB (128Mb)`
  - Partition Scheme : `16M Flash (3MB APP/9.9MB FATFS)`

### 3. Procédure de Flash en Mode Secours (Bootloader Manuel)
Si le port COM n'apparaît plus (ex: sketch USB personnalisé) :
1. Débrancher le dongle USB.
2. **Maintenir le bouton BOOT enfoncé**.
3. Tout en maintenant le bouton, brancher le dongle dans le port USB de l'ordinateur.
4. Relâcher le bouton BOOT après 2 secondes. Le port de téléchargement série apparaît.

---

## 🛡️ Cas d'Usage Majeurs

1. **Outil d'Audit & Pentest USB (BadUSB / Rubber Ducky)** :
   - Émulation de clavier USB HID pour automatisation de frappe ou injection de scripts d'administration.
2. **Moniteur de Réseau Wi-Fi & Sécurité** :
   - Détection de rogue AP, balayage de canaux, renifleur de paquets 802.11 avec retour visuel direct sur l'écran couleur.
3. **Clé d'Authentification / Afficheur TOTP** :
   - Afficheur 2FA hors-ligne autonome alimenté en USB.

---

## 🤖 Guide de Reprise pour une IA

Si vous devez développer un nouveau firmware pour ce dongle :
1. **Compilation CLI via `platformio`** :
   - Utiliser la commande `pio run -e t-dongle-s3 -t upload`.
2. **Gestion Concurrente de l'Écran et de la MicroSD** :
   - L'écran et la carte SD partagent le bus SPI matériel (MOSI 11, SCK 12).
   - Veiller à basculer rigoureusement les broches CS (`TFT_CS` = GPIO 4, `SD_CS` = GPIO 13) pour éviter les collisions de bus SPI.
3. **Contrôle de la LED RGB (`GPIO 40`)** :
   - Utiliser `FastLED` ou `Adafruit_NeoPixel` avec un seul pixel adressable pour indiquer les statuts d'activité.

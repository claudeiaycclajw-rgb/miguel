# Guide : compiler Use That Screen (version modifiée) pour Windows et Android

## Ce qui a été modifié
| # | Demande | Fichiers |
|---|---------|----------|
| 1 | 60 FPS stables et forcés | `windows/src/win/platform.rs` (cadence précise + envoi d'images même si l'écran est fixe ; désactivable avec `USETHATSCREEN_FORCE_FPS=0`), `StreamActivity.kt` (verrouille l'écran Android sur la fréquence choisie) |
| 2 | Moins de buffers / retard | `windows/src/session.rs` (`MAX_UNACKED` 3 → 2), `encoder.rs` (petit buffer VBV, mode temps réel) |
| 3 | Décodage matériel MediaCodec | Déjà présent dans `VideoDecoder.kt` (non modifié) |
| 4 | Encodage matériel AMD | `encoder.rs` : les encodeurs matériels sont déjà utilisés ; le MFT « AMD » est maintenant essayé en premier, avec repli automatique sur un autre encodeur puis logiciel |
| 5 | Plus de bandes noires / recadrage | `VideoLayout.kt` + réglage « Image scaling » (Stretch / Fit / Fill) |
| 6 | Débit et qualité manuels | Curseur « Video bitrate (Mbps) » 0–150 (0 = auto) + curseur qualité existant |
| 7 | Affichage auto dès le branchement USB | Windows : « Connect USB devices automatically » existe déjà + démarrage avec Windows (option de l'installeur). Android : option « Start listening when the device boots » (`BootReceiver.kt`) |

Limite importante (point 7) : au BIOS ou pendant une mise à jour du BIOS, aucun système n'est lancé sur le PC, donc ni adb ni cette application ne peuvent tourner. Ça ne peut pas se faire avec un logiciel. Il faut un écran réellement vu comme un moniteur matériel (USB-C DisplayPort/HDMI).

## A. Application Windows (Rust)
1. Installer Rust : https://rustup.rs (choisir la toolchain `stable-x86_64-pc-windows-msvc`).
2. Installer « Visual Studio Build Tools » avec la charge de travail « Développement Desktop en C++ ».
3. Installer Android Platform-Tools (adb) et l'ajouter au PATH :
   `winget install Google.PlatformTools`
4. Dans un terminal : 
   ```
   cd usethatscreen-0.2.9\windows
   cargo build --release
   ```
5. Résultat : `windows\target\release\usethatscreen-gui.exe` (interface) et `usethatscreen-win.exe` (ligne de commande).
6. (Optionnel) Installeur : installer Inno Setup, ouvrir `windows\installer\usethatscreen.iss`, Build > Compile. Cocher la tâche « autostart » pour démarrer avec Windows.
7. Pour un écran étendu (pas un miroir), installer un pilote d'écran virtuel (voir `windows\README.md` et `windows\installer\add-vdd-resolutions.ps1`).

## B. Application Android (Kotlin)
1. Installer Android Studio (dernière version stable) et le JDK 17+ fourni avec.
2. Ouvrir le dossier `usethatscreen-0.2.9\android`, laisser Gradle se synchroniser (SDK 36 à installer si demandé).
3. Sur le téléphone : Options pour les développeurs > activer « Débogage USB ».
4. Brancher le téléphone, choisir `app`, cliquer Run pour installer. 
   Ou en ligne de commande : 
   ```
   cd android
   gradlew assembleDebug
   ```
   APK : `android\app\build\outputs\apk\debug\app-debug.apk`
   Installation : `adb install -r app-debug.apk`
5. Pour un APK de release signé : Build > Generate Signed Bundle / APK.

## C. Utilisation
1. Lancer l'app Android, puis `usethatscreen-gui.exe` sur le PC avec le téléphone branché en USB.
2. Réglages conseillés (Android > Réglages) : Refresh rate 60 Hz, Lock display = activé, Image scaling = Stretch, Video bitrate = 20–40 Mbps en USB, Codec = H.264 pour le moins de latence.
3. Superposition de stats activable pour vérifier les FPS.

## D. Notes honnêtes
- Je n'ai pas pu compiler ni tester ces changements ici (pas de Rust Windows ni d'Android SDK dans mon environnement). Si une erreur de compilation apparaît, copiez-la-moi.
- Le patch complet est dans `mes-modifications.patch` (`patch -p1` ou `git apply` depuis l'ancien dossier).

# Guide d'installation Bazzite

Synthèse de mon installation de Bazzite Gnome Nvidia 
<br>
[Documentation Bazzite](https://docs.bazzite.gg)  
[Bazzite releases](https://github.com/ublue-os/bazzite/releases)  
[Blog généraliste sur Linux avec astuces](https://www.linuxtricks.fr/pages/bienvenue-sur-linuxtricks)  
<br><br><br>




## Pré installation

### Type et taille des partitions à créer

|  Partiton          |    Taille          | Type de partition  |
|--------------------|--------------------|--------------------|
|  /boot/efi         |         100 Mo     |        EFI         |
|  /boot             |           1 Go     |        EXT4        |
|  /systemfile       |        > 40 Go     |       BTRFS        |

Détail pour un partitionnement manuel [Fedora Manual Partitioning](https://docs.fedoraproject.org/en-US/fedora-silverblue/installation/).  
Commande pour lister les partitions: `lsblk`  
Article pour retrouver les commandes de changement de droits sur les répertoires: [linux file permissions](https://www.pluralsight.com/resources/blog/tech-operations/linux-file-permissions)  
<br><br><br>




## Commandes utiles sur une uBlue

### Spécifique à uBlue
Update manuel `ujust update`.  
Affiche le contenu du script ujust `ujust --show <script>`.  
<br>

### Commandes rpm-ostree d'une Fedora Atomic
Liste des environnements `rpm-ostree status -v`.  
Conservation de l'environnement actuel (<n>=0) `sudo ostree admin pin <n>`.  
Dé-conservation d'un environnement `sudo ostree admin pin --unpin <n>`.  
<br>
Rollback vers le précédent environnement `rpm-ostree rollback`.  
<br>
Rechercher un package dans le dépôt ostree `rpm-ostree search <package>`.  
Installation d'un package sur la couche de base `rpm-ostree install <package>`.  
Désinstallation d'un package sur la couche de base `rpm-ostree uninstall <package>`.  
<br>
Suppression d'un package livré par défaut dans la couche de base `rpm-ostree override remove <package>`.  
<br>

### Commandes linux
- `rpm -qi <nom du package/programme>` : description de diverses informations sur le package (version, release, date d'installation...)
- `passwd username` : forçage du mot de passe sans tenir compte des restriction de format  
<br><br><br>




## Setup du système

### Secure Boot
Suivre ce guide pour réinstaller le Secure Boot
[Documentation Bazzite - Secure Boot Instructions](https://docs.bazzite.gg/General/Installation_Guide/secure_boot/#method-b-after-installation-method).  
<br>


### Configuration système
Passer le clavier en `Français` et non en `Français (alternative)`  
Changement du nom du PC  
```
hostnamectl set-hostname <hostname>
```
<br>


### Contournement du problème de micro saccade après une mise en veille
Lié à mon CPU ancien (Intel(R) Core(TM) i7-3770 (8) @ 3.90 GHz)  
Raison probable : après la reprise S3, les compteurs TSC de vos cœurs se désynchronisent (bug connu sur certaines vieilles plateformes/BIOS, souvent lié à des SMI firmware ou à un souci de resynchronisation lors des transitions vers des C-states profonds). Le noyau détecte l'incohérence et marque le TSC "unstable", ce qui dérègle le scheduling / le calcul du frame pacing dans les jeux — d'où les micro-saccades, uniquement après veille, jamais après un boot à froid.  
```
=> Passer le mode d'économie d'énergie en S1
```
Bug visible avec la commande `sudo dmesg | grep -iE "nvidia|vram|alloc|failed"` qui remonte l'entrée `tsc: Marking TSC unstable due to check_tsc_sync_source failed` après une mise en veille en mode S3. Le paramétrage `sudo rpm-ostree kargs --append="intel_idle.max_cstate=1"` n'est pas suffisant, en mode S3, pour régler le problème.  
<br>


### Configuration KDE Plasma
Installer sous forme de layer Kvantum `rpm-ostree install kvantum`  
<br>

#### Thèmes et apparences depuis le menu `Couleurs & Thèmes de KDE`  
- Thème global -> Fedora Light (Ne pas installer le thème global WhiteSur, il ne fonctionne pas)  
- Couleurs -> Installer WhiteSur et sélectionner WhiteSurAlt  
- Style d'applications -> kvantum,  -> Configurer un style pour application GNOME / GTK -> Breeze  
- Style Plasma -> Breeze  
- Décoration des fenêtres -> Installer Utterly-Round-Light et le sélectionnner  
- Icônes -> Installer WhiteSur et sélectionner WhiteSur-light  
- Pointeurs -> Bibata Modern Classic  ou  WhiteSur Cursors  
- Ecran de démarrage -> Aucun  
<br>

Depuis le menu `Applications & Fenêtres / Gestion des fenêtres / Effets de bureau`, il est possible de gérer les effets de fenêtre et leur transparence  
<br>

#### Configuration de Kvantum  
Ressources: [WhiteSur KDE](https://github.com/vinceliuice/WhiteSur-kde)    
- Depuis la page du thème WhiteSur, télécharger les deux fichiers de configuration Kvantum  
- Les charger depuis Kvantum Manager, et sélectionner le thème WhiteSur  
<br>

#### Ecran de connexion et de verrouillage  
- Il est possible de modifier les fonds d'écran à utiliser pour les deux processus.  
- Pour garder le thème, le fond d'écran WhiteSur peut être utilisé.  
<br>

#### Configuration des barres et panneaux  
 - A faire à la main, vidéo youtube explicative: [Personnalisation de KDE Plasma pour débutants](https://www.youtube.com/watch?v=u9Otce910qM)  
 - Installer le widget `Panel Colorizer` et le paramétrer sur chacune des barres (panneaux) pour les rendre transparente  
 - Pour la météo `Weather Widget Plus` est bien  
<br>

#### Configuration des fenêtres  
 - Il est possible de régler les effets de transparences des fenêtres depuis l'option `Translucidité` qui est accessible depuis **Configuration du système** -> **Gestion des fenêtres** -> **Effets de bureau**
<br>


### Configuration de NANO
Modification du fichier de configuration `/etc/nanorc` :  
- Auto indentation: `set autoindent`
- Affichage du numéro de la ligne: `set linenumbers`  
- Gestion de la souris: `set mouse`  
- Thèmes: `include /usr/share/nano/*.nanorc` et `include /usr/share/nano/extra/*.nanorc`
- Key bindings: décommenter les raccourcis nécessaires : `Crl+X, C, V, Q, S, F, G, Z, Y`
<br>



<br><br><br>
## Setup des applications

### Flatpak
#### Quelques commandes:  
- Liste les sessions `flatpak remotes`  
- Liste les flatpack d'une session `flatpack remote-ls <remote>`  
- Installation et désinstallation sur la session utilisateur `flatpak install <remote> <package>` / `flatpak uninstall <remote> <package>`  
- Rechercher un package `flatpak search <package>`  
- Lancer un package `flatpak run <package>`  
- Permissions d'un package `flatpak info --show-permissions <package>`
- Supprime les 'pins' des packahes `flatpak pin | xargs -n 1 -t sudo flatpak pin --remove`
- Suppression des packages inutilisés et des données cache d'applications supprimées `flatpak remove --delete-data --unused`
<br>

#### FLATSEAL
Ajouter pour toutes les applications les permissions suivantes:  
```
Accélaration GPU : enable
```
<br>

#### Applications utilisées  
A installer sur la session System pour éviter les doublons des packages de base et gagner de la place:  
```
flatpak install system simplescan pylux solaar onlyoffice Betterbird
```
pylux = permet de jouer à la PS5 à distance, flatpak plus léger que chiaki-ng.  
digiKam = gestionnaire de photos.  
solaar = gestionnaire de périphériques Logitech.  
<br>
Brave-browser : nécessité de modifier les variables d'environnement pour permettre le décodage matériel sur GPU des video et permettre un affichage plus petit de  l'interface  
```
flatpak override --system \
  --env=LIBVA_DRIVER_NAME=nvidia \
  --env=NVD_BACKEND=direct \
  com.brave.Browser

mkdir -p ~/.var/app/com.brave.Browser/config

cat > ~/.var/app/com.brave.Browser/config/brave-flags.conf <<'EOF'
--ozone-platform=wayland 
--force-device-scale-factor=0.85 
--enable-features=AcceleratedVideoDecodeLinuxGL,AcceleratedVideoDecodeLinuxZeroCopyGL,VaapiOnNvidiaGPUs
EOF
```

<br><br>


### AppImage
Autre service d'applications notamment pour celles achetées.  
Gestion à partir de l'application `Levier de vitesse / Gear Level`.  
Créer un répertoire `~/.AppImages` pour les stocker.  

#### Applications utilisées  
- Cider (acheté via [itch.io](https://itch.io))  
- Chiaki-ng: [releases](https://github.com/streetpea/chiaki-ng/releases) (le flatpak génère trop d'entrées obsolètes ou en doublon, mais l'appImage bugue...)  
<br><br>


### Brew
Applications et services sans GUI. Permet l'installation d'applications utilisées dans les lignes de commande.   

#### Applications utilisées
- exiftool : manipulation de fichiers images et vidéo par ligne de commande
```
Utiliser les paramètres   DateTimeOriginal   ou  CreateDate   pour ces commandes

// Renomme les fichiers par leur date de prise de vue (format YYY-MM-DD_HH:MM_id)
exiftool '-FileName<DateTimeOriginal' -d '%Y-%m-%d_%H:%M_%%-c.%%e' -r ~/Images/Google Photos/

// Crée des répertoires de type YYYY/MM et y déplace les fichiers selon leur date de prise de vue
exiftool -r -d %Y/%m "-directory<createdate" ~/Images

// Remplace les dates de dernière modification des fichiers par leur date de prise de vue
exiftool -overwrite_original '-FileModifyDate<DateTimeOriginal' -r ~/Images/
```
- rclone : montage des disques Webdav  
```
// Créer le fichier de configuration comme indiqué dans la documentation
  rclone config
  -> n) New remote
  -> name> kdrive
  -> type of storage> 63 / WebDAV
  -> url> https://123456.connect.kdrive.infomaniak.com     avec 123456 à remplacer par son id
  -> vendor> 8/ Other site
  -> User name> mail de connexion à kdrive
  -> Password> y) Yes    puis saisir son mot de passe
  -> bearer_token>   Enter to leave empty
  -> edit advanced config> n) No
  -> keep this remote ?> y) Yes

// Montage sous forme de service systemd
Créer un fichier pour le service:  sudo nano /etc/systemd/system/rclone-kdrive.service
Contenu:
  [Unit]
  Description=Rclone mount Kdrive
  Wants=network-online.target
  After=network-online.target

  [Service]
  Type=simple
  User=xxx
  Group=xxx
  ExecStartPre=/usr/bin/mkdir -p /home/xxx/Kdrive
  ExecStart=/home/linuxbrew/.linuxbrew/bin/rclone mount kdrive: /home/xxx/Kdrive --config=/home/xxx/.config/rclone/rclone.conf --vfs-cache-mode full --allow-other
  ExecStop=/usr/bin/fusermount3 -uz /home/xxx/Kdrive

  [Install]
  WantedBy=multi-user.target

Le rendre exécutable: sudo chmod +x  /etc/systemd/system/rclone-kdrive.service
Essayer de le lancer:
  sudo systemctl daemon-reload
  sudo systemctl start rclone-kdrive.service

Vérification par:
  sudo systemctl status rclone-kdrive.service
  ou
  sudo journalctl -u rclone-kdrive.service -b

En cas d'erreur, essayer de lancer la ligne saisie pour vérifier s'il ne s'agit pas d'une typo:
  sudo -u xxx /home/linuxbrew/.linuxbrew/bin/rclone mount kdrive: /home/xxx/Kdrive --config=/home/xxx/.config/rclone/rclone.conf --vfs-cache-mode full --allow-other
Si cela ne fonctionne pas, pb SELinux. Vérification:
  getenforce  -> Si Enforcing, teste temporairement :
  sudo setenforce 0
Si le service se lance, c'est bien un pb SELinux. Solution:
  sudo setenforce 1                                           # Remettre le service
  sudo systemctl start rclone-kdrive.service                  # Reproduire le problème
  sudo ausearch -m avc -ts recent                             # Récupère les logs SELinux
  sudo ausearch -m avc -ts recent | audit2allow -M rclone_local   # Génère une règle autorisant ce comportement
  sudo semodule -i rclone_local.pp                            # Installe la règle
  
Retester le fonctionnement

Programmer le service au démarrage:
  sudo systemctl enable rclone-kdrive.service

Pour supprimer un service:
  systemctl stop <nom service>
  systemctl disable <nom service>
  rm /etc/systemd/system/<nom service>
  rm /usr/lib/systemd/system/<nom service>
  systemctl daemon-reload
  systemctl reset-failed  
``` 
<br><br>


### Dans une distrobox (cf. infra pour l'installation)
- Brave Browser : en remplacement de Firefox pour son meilleur filtrage de publicité. Installation dans une distrobox pour garantir le fonctionnement natif du sandboxing interne (pour davantage de sécurité)

#### Configuration dans la distrobox  
  Installation de Brave-browser avec ses dépendances:  
```
sudo dnf install brave-browser gstreamer1-plugins-bad-free-libs
```
  La distrobox, même avec le paramètre --nvidia ne vient pas avec la capacité à utiliser la carte graphique, et donc l'accélération matérielle ne sera pas active -> utiliser le fichier de log produit par `brave://gpu/` dans Claude IA pour déterminer ce qu'il manque.  
  A la fin du processus, dans la distrobox, créer un launcher avec ce code & paramètres:  
```
sudo tee ~/.local/bin/brave-nvidia >/dev/null <<'EOF'
#!/bin/sh
export LIBVA_DRIVER_NAME=nvidia
export DBUS_SYSTEM_BUS_ADDRESS=unix:path=/run/host/run/dbus/system_bus_socket
exec /usr/bin/brave-browser-stable \
  --enable-features=AcceleratedVideoDecodeLinuxGL,VaapiOnNvidiaGPUs \
  --force-device-scale-factor=0.85 \
  --ignore-gpu-blocklist --use-gl=angle --use-angle=gl "$@"
EOF
```
puis  
```
sudo chmod +x ~/.local/bin/brave-nvidia
distrobox-export --app brave
```

#### Configuration sur l'hôte  
  Modifier le fichier de lancement dans le système hôte `$HOME/.local/share/applications/*brave*.desktop` pour remplacer la chaine de lancement par (peut s'effectuer par le gestionnaire du menu de KDE):  
```
-n brave-box-FedoraOS -- $HOME/.containers-home/brave-box-FedoraOS/.local/bin/brave-nvidia %U
```

  Créer un daemon pour mettre à jour à chaque ouverture de session la distrobox. Créer le fichier `installer-maj-brave-box.sh` avec ce code:  
```
#!/usr/bin/env bash
# Met à jour la distrobox à chaque ouverture de session (systemd utilisateur).
# À lancer une seule fois, SANS sudo.
set -euo pipefail

BOX="brave-box-FedoraOS"
NOM="maj-brave-box"
DIR="${XDG_CONFIG_HOME:-$HOME/.config}/systemd/user"

mkdir -p "$DIR"

cat > "$DIR/$NOM.service" <<EOF
[Unit]
Description=Mise à jour de la distrobox $BOX

[Service]
Type=oneshot
# Attend le réseau (10 s maximum)
ExecStartPre=-/usr/bin/nm-online -q -t 10
ExecStart=/usr/bin/distrobox upgrade $BOX
TimeoutStartSec=10min
EOF

cat > "$DIR/$NOM.timer" <<EOF
[Unit]
Description=Mise à jour de $BOX après l'ouverture de session

[Timer]
OnStartupSec=1min

[Install]
WantedBy=timers.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now "$NOM.timer"

echo "Installé. Suivi : journalctl --user -u $NOM.service -f"
```
puis l'exécuter avec  
```
bash installer-maj-brave-box.sh
```
pour vérifier qu'il est bien pris en compte:  
```
systemctl --user list-timers maj-brave-box.timer
journalctl --user -u maj-brave-box.service
```


<br><br><br>
## Paramétrage de Steam pour le partage des jeux entre comptes
Solution dérivée de [configuration du répertoire steam](https://steamcommunity.com/discussions/forum/1/4543572701313233470/) et de [source pour la commande setfacl](https://www.baeldung.com/linux/new-files-dirs-default-permission).  

### Configuration de la bibliothèque
Répertoire utilisé comme bibliothèque: /var/steam-library/.  
Création du nouveau groupe `gamers`  
```
sudo groupadd gamers
```
Ajout des utilisateurs au nouveau groupe  
```
sudo usermod -a -G gamers user1
sudo usermod -a -G gamers user2
sudo mkdir /var/steam-library
```
Attribue le propriétaire puis fait en sorte de le conserver sur les nouveaux éléments  
```
sudo chgrp -R gamers /var/steam-library/

/////sudo chmod -R 2775 /var/steam-library
sudo find /var/steam-library -type d -exec chmod 2775 {} \;
sudo find /var/steam-library -type f -exec chmod 664 {} \;
sudo find /var/steam-library -type f -executable -exec chmod 775 {} \;

///sudo setfacl -RP -m u::rwX,g:gamers:rwX,o::r /var/steam-library
///sudo setfacl -RP -m d:g:gamers:rwX /var/steam-library
sudo setfacl -RP -m g:gamers:rwX /var/steam-library
sudo setfacl -RP -d -m g:gamers:rwX /var/steam-library
```
Quelques commmandes pour références:  
- Pour vérifier les ACL : `getfacl /var/steam-library`  
- Pour supprimer une autorisation (différent d'un ACL, -R = récursif) : `chmod -R o-x`  
- Pour ajouter une autorisation (différent d'un ACL, -R = récursif) : `chmod -R o+x`  
<br>

### Configuration de Steam
Modifier dans steam, pour tous les utilisateurs, le répertoire de stockage des jeux.  
<br>

### Dota 2
Gestion de l'erreur `only one instance of the game can be running at one time`  
```
sudo -u <monuser> chown root:root /tmp/source_engine_*.lock 
```



<br><br><br>
## Installation de git
L'installation de git sur le poste principal est très simple grace à l'utilisation de GitHub CLI.  
Le choix du protocole HTTPS permet un clonage effectif des répertoires avec un `git clone <lien https>`  
```
git config --global user.name  "Imasu"
git config --global user.email "user@mail"
brew install gh
gh auth login
```
<br>

Guides synthétiques d'utilisation de git:  
- [Git Push Local Branch to Remote – How to Publish a New Branch in Git](https://www.freecodecamp.org/news/git-push-local-branch-to-remote-how-to-publish-a-new-branch-in-git/).
- [Commandes GIT de base](https://www.hostinger.fr/tutoriels/commandes-git)
<br>

Quelques commandes utiles:  
-`git init` pour initialiser un dépôt local  
-`git add .` pour ajouter tous les fichiers du répertoire au dépôt local  
-`git commit -m "commit message"` pour sauvegarder les changements fait aux fichiers locaux  
<br>
-`git remote add origin <url.git>` pour attacher le dépôt à un serveur distant Git  
-`git remote -v` pour vérifier l'attachement au serveur distant  
<br>
-`git pull` pour synchroniser depuis le serveur distant  
-`git push -u origin main` pour envoyer les modifications sur le serveur distant (il est possible de changer la branche avec la commande `git branch -M main`)  





<br><br><br>
## Installation d'un environnement de développement conteneurisé

### Container Distrobox  
Installation d'une distrobox selon cette commande. Il ne faut pas utiliser la version GUI BOXES qui ne propose pas toutes les options.  
**Il est important de spécifier un chemin HOME dédié pour éviter que les fichiers de l'hôte soient modifiés par ceux du conteneur.**  

Liste de containers [distrobox containers distros](https://github.com/89luca89/distrobox/blob/main/docs/compatibility.md#containers-distros)  

Distributions testées et fonctionnelles (wayland):  
- Fedora : --image quay.io/fedora/fedora-toolbox:latest,  
- Archlinux : --image quay.io/toolbx/arch-toolbox:latest,  
<br>

Exemples avec implémentation du driver nvidia. Attention au répertoire pour le dossier $HOME du conteneur  
```
distrobox create --image quay.io/fedora/fedora-toolbox:latest --name <Name>-FedoraOS --nvidia --home /home/$USER/.containers-home/<Name>-FedoraOS
```

### Paramétrage du container

#### Fonctionnement de vulkan (22/04/2026)
Avec Distrobox + --nvidia, le GPU est bien exposé, mais l’accès au display (X11/Wayland) n’est pas automatique.
KDE Plasma 6 tourne souvent en Wayland, ce qui complique encore plus XCB

Autoriser l’accès X11, sur l’hôte, lancer la commande:  
```
xhost +si:localuser:$(whoami)
```
<br>

### Fonctionnement général
La distrobox créée avec l'option --nvidia a bien accès aux pilotes et à la carte mais ne l'exploite pas forcément. Il est nécessaire de vérifier les sorties de log des applications utilisées pour vérifier avec une IA si des packages supplémentaires sont nécessaires.  
<br>

#### Paquets à installer pour un environnement de développement
Installation des paquets essentiels : nano, git...  
Sous FEDORA:  
```
  sudo dnf update
  sudo dnf install gcc nano git chromium
```  
- `gcc` : outil de compilation  
- `git` : configuration comme guide supra  
   Rappel, dans les projets, pour éviter la synchronisation de certains fichiers ou répertoires, créer un fichier `.gitignore` avec les paramètrages nécessaires.  
- `chromium` : requis pour disposer des librairies graphiques et pour qu'un navigateur soit actif sur le conteneur (nécessaire par exemple pour la documentation des programmes Rust); se référer à l'installation de Brave pour l'accélération matérielle dans la distrobox.  

Optionnel:
- Configuration de `nano` en suivant le guide supra.
<br>

#### Installation des languages
Languages testés:  
- Rust : [Install Rust in Fedora](https://developer.fedoraproject.org/tech/languages/rust/rust-installation.html). Installer via Rustup.  
  * Debugger : `lldb ou mold` à installer séparément.  Il faudra configurer le fichier `~/.cargo/config.toml` en conséquence. Exemple:
    ```
    # This file is .cargo/config.toml

    # 1. Use the "lld" oe "mold" linker for faster linking.
    # On Windows, this is "rust-lld.exe",
    # On MacOS, this is "lld",
    # On Linux, you can use "lld" or, even better, "mold".
    [target.x86_64-pc-windows-msvc]
    linker = "rust-lld.exe"
    rustflags = ["-Zshare-generics=y"]
    
    [target.x86_64-apple-darwin]
    rustflags = ["-C", "link-arg=-fuse-ld=lld"]
    
    [target.x86_64-unknown-linux-gnu]
    rustflags = ["-C", "link-arg=-fuse-ld=mold"]
    
    
    # 2. Configure our development buid profile for speed.
    [profile.dev]
    #  This is our code. We want to compile it as fast as possible.
    #  'opt-level = 1' provides a good balance of speed and 
    #  fast compilation
    opt-level = 1
    
    
    # 3. Configure dependencies (like Bevy) differently.
    # We don't change Bevy's code, so we can afford to
    # spend more time optimizing it one.
    [profile.dev.package."*"]
    #  'opt-level = 3' is a high optimization level.
    #  This makes our dependencies run fast, but we only
    #  pay the compile-time cost for them once.
    opt-level = 3
    ```
  * (Optionnel) Créer un fichier `rustfmt.toml` dans un répertoire `~/.config/rustfmt/` avec les valeurs de formatage à appliquer à tous les programmes Rust [source](https://rust-lang.github.io/rustfmt/?version=v1.8.0&search=).  
  * Rust / Bevy : suivre le [guide d'installation](https://github.com/bevyengine/bevy/blob/latest/docs/linux_dependencies.md). Dépendances Bevy à installer:  
    ```
    sudo dnf install gcc-c++ alsa-lib-devel systemd-devel libX11-devel wayland-devel libxkbcommon-devel
    ```
   * Installation de RustRover (JetBrains):  
       * Depuis la racine du $HOME du container (cd ~/), [suivre la procédure de JetBrains](https://www.jetbrains.com/help/rust/installation-guide.html#standalone)  
       * Il est possible après de créer un symlink vers ~/.local/bin pour pouvoir lancer RustRover directement sans aller dans son répertoire d'installation (/opt/RustRover...)
         ```
         ln -s /opt/RustRover-YYYY.V/bin/rustrover ~/.local/bin/rustrover
         ln -s ~/.local/bin/rustrover ~/.local/bin/RR
         ```
       * Lors de la première connexion, l'enregistrement de la license est nécessaire. Sélectionner la méthode par token.
       * Configurer les Rust External Linters `Settings > Rust > External Linters` avec `Clippy` en remplacement de `Cargo Check`, passer sur la channel `Stable` et renseigner la ligne d'arguments avec  
          ```
          -- -Dclippy::pedantic -Aclippy::needless_pass_by_value -Aclippy::too_many_lines
          ```
          Ce qui rend Clippy pedantic mais avec quelques exceptions pour Bevy. Explication: [Simple case of pedantic clippy](https://rust.code-maven.com/simple-case-of-pedantic-lints]  
        * Configurer Rustfmt `Settings > Rust > Rustfmt` en passant sur la channel `nightly` ce qui débloque les options instables.  
          Le fichier de configuration `rustfmt.toml` est à placer dans le dossier du projet  
     <br>
     
- Odin : Installer les packages `odin lldb`. Le dernier correspond au debugger. 
- Go : [install go in arch using Pacman](https://www.bomberbot.com/golang/how-to-install-go-in-arch-linux-using-pacman/). Installation sans difficulté. Pas besoin de mettre à jour le GOPATH. Un répertoire go sera créé avec les packages et binaires associés nécessaires.
- Julia : [install Julia in Arch (wiki Arch)](https://wiki.archlinux.org/title/Julia).  Installation sans difficulté. Il convient de paramétrer le chemin de l'exécutable dans l'extension VSCode [source](https://blog.glcs.io/install-julia-and-vscode#heading-installing-julia-2).
- C++ : [Installation & fonctionnement avec make](https://www.youtube.com/watch?v=VXvPpPCF7E0) ; [fonctionnement avec cmake](https://www.youtube.com/watch?v=DMSROwPyhAE)



<br><br><br>
fin  

# API-314

Un automate programmable industriel (API) fait maison, sur base de Raspberry Pi.

Premier sujet : un carrefour à feux tricolores.

Projet personnel. Rien n'est encore codé : ce document décrit pour l'instant la préparation du Raspberry Pi.

## Matériel retenu

| Élément | Choix | Raison |
|---|---|---|
| Automate | Raspberry Pi 4 seul | Suffisant, GPIO simples, consomme peu |
| Stockage | Carte SD dédiée | Ne touche à aucune autre installation |
| Sécurité | Arduino en réserve | Candidat pour un chien de garde matériel indépendant |

## Système

| Point | Valeur |
|---|---|
| Système | Raspberry Pi OS Lite 64 bits |
| Image | 18 décembre 2026 |
| Base | Debian 13 (trixie) |
| Noyau | 6.18 |
| Nom de machine | `api-314` |
| Utilisateur | `admin`, clé SSH seule, pas de mot de passe |
| Réseau | Wi-Fi dès le premier démarrage |

## Organisation du dépôt

| Chemin | Rôle | Versionné |
|---|---|---|
| `cloud-init/user-data` | Nom de machine, utilisateur, clé publique, SSH | Oui |
| `cloud-init/network-config.example` | Modèle Wi-Fi avec valeurs fictives | Oui |
| `cloud-init/network-config` | Wi-Fi réel | Non |
| `image/` | Image du système téléchargée | Non |

Les deux chemins non versionnés sont dans `.gitignore`.

## Installer le Pi depuis zéro

Toutes les commandes se lancent sur le poste de travail, sauf mention contraire.

### 1. Télécharger l'image

```bash
wget -P ~/workspace/api-314/image https://downloads.raspberrypi.com/raspios_lite_arm64/images/raspios_lite_arm64-2026-12-18/2026-12-18-raspios-trixie-arm64-lite.img.xz
```

### 2. Contrôler la somme SHA256

```bash
echo "f825dceb1d0e3429b920a51cd21fb41a20d806e1f4c13290830c320729cc9ccf  $HOME/workspace/api-314/image/2026-12-18-raspios-trixie-arm64-lite.img.xz" | sha256sum -c
```

Résultat attendu : `Réussi`. En cas d'échec, ne pas aller plus loin.

La somme et l'adresse valent pour l'image du 18 décembre 2026. Pour une image plus récente, les reprendre sur la page officielle de Raspberry Pi.

### 3. Repérer la carte SD

```bash
lsblk -o NAME,SIZE,TYPE,TRAN,RM,MODEL,MOUNTPOINTS
```

Sur ce poste, la carte apparaît sous `mmcblk0`. Le disque système est `nvme0n1` : ne jamais le viser.

Vérifier à chaque fois : le nom peut changer selon le lecteur utilisé.

### 4. Écrire l'image

Démonter les partitions montées automatiquement :

```bash
sudo umount /dev/mmcblk0p1 /dev/mmcblk0p2
```

Écrire l'image. Cette commande efface toute la carte :

```bash
xz -dc ~/workspace/api-314/image/2026-12-18-raspios-trixie-arm64-lite.img.xz | sudo dd of=/dev/mmcblk0 bs=4M conv=fsync status=progress
```

La cible est le disque entier (`mmcblk0`), pas une partition (`mmcblk0p1`).

### 5. Préparer le Wi-Fi

Créer le fichier réel à partir du modèle :

```bash
cp ~/workspace/api-314/cloud-init/network-config.example ~/workspace/api-314/cloud-init/network-config
```

Puis remplacer `NOM_DU_RESEAU` et `MOT_DE_PASSE` dans `cloud-init/network-config`.

### 6. Copier la configuration sur la carte

Contrôler que la partition `bootfs` est montée :

```bash
lsblk -o NAME,SIZE,LABEL,MOUNTPOINTS /dev/mmcblk0
```

Copier les deux fichiers :

```bash
cp ~/workspace/api-314/cloud-init/user-data ~/workspace/api-314/cloud-init/network-config /media/developer-user/bootfs/
```

Le fichier `meta-data` déjà présent sur la carte reste tel quel.

Démonter avant de retirer la carte :

```bash
sudo umount /dev/mmcblk0p1 /dev/mmcblk0p2
```

### 7. Premier démarrage

Carte dans le Pi, alimentation branchée, ni écran ni câble réseau. Attendre 3 à 5 minutes.

```bash
ping -c 3 api-314.local
```

### 8. Connexion SSH

Bloc à ajouter dans `~/.ssh/config` :

```
Host api-314
    HostName api-314.local
    User admin
    IdentityFile ~/.ssh/developer-user_id_ed25519
    IdentitiesOnly yes
```

Puis :

```bash
ssh api-314
```

À la première connexion, `ssh` demande de confirmer l'empreinte du Pi : répondre `yes`.

### 9. Ajouter le français

Sur le Pi. Sans cette étape, chaque connexion affiche des avertissements `setlocale`.

```bash
sudo sed -i 's/^# *fr_FR.UTF-8 UTF-8/fr_FR.UTF-8 UTF-8/' /etc/locale.gen
```

```bash
sudo locale-gen
```

Se déconnecter puis se reconnecter pour vérifier.

## Trucs et astuces

### cloud-init

- Les fichiers `user-data`, `network-config` et `meta-data` vont à la racine de la partition `bootfs` (FAT32).
- La première ligne de `user-data` doit être exactement `#cloud-config`.
- Le Wi-Fi va dans `network-config`, au format Netplan. Le mot de passe y est en clair.
- `user-data` ne contient aucun secret : il peut être versionné. `network-config` non.
- Le code pays (`regulatory-domain: "FR"`) est nécessaire pour que la radio Wi-Fi s'active.
- En YAML, l'alignement compte : ne pas toucher aux espaces de début de ligne.

### Utilisateur sans mot de passe

- `lock_passwd: true` : le compte n'a pas de mot de passe.
- `sudo` doit donc être en `NOPASSWD`, sinon il est inutilisable.
- Aucune connexion possible avec un écran et un clavier. Si le Wi-Fi ne monte pas, remettre la carte dans le poste de travail et corriger `network-config` sur `bootfs`.

### Retrouver les identifiants Wi-Fi sur le poste de travail

Savoir quel service gère le réseau :

```bash
systemctl is-active NetworkManager iwd wpa_supplicant connman systemd-networkd networking
```

Avec NetworkManager :

```bash
nmcli device wifi show-password
```

Avec `wpa_supplicant` et `networking` (cas de `alcatraz`), trouver le fichier qui contient la configuration :

```bash
sudo grep -rlE "wpa-ssid|ssid=" /etc/network /etc/wpa_supplicant
```

Puis lire les lignes `wpa-ssid` et `wpa-psk` :

```bash
sudo less /etc/network/interfaces
```

Le fichier `functions.sh` qui ressort dans la recherche est un script du système, à ignorer.

### Langue

- L'avertissement `setlocale: LC_CTYPE: cannot change locale` vient du poste de travail : `ssh` transmet son réglage de langue, et l'image du Pi ne contient que l'anglais.
- `locale-gen` ajoute le français sans changer la langue par défaut du système.

### Git

- GitHub refuse les fichiers de plus de 100 Mo : l'image (532 Mo) reste hors du dépôt.
- Contrôler ce que git voit, sans afficher de contenu :

```bash
git -C ~/workspace/api-314 status --short --untracked-files=all
```

`cloud-init/network-config` et `image/` ne doivent jamais apparaître dans cette liste.

### Carte SD

- Après `dd`, la partition `rootfs` ne fait que 2,4 Go. Elle s'étend à toute la carte au premier démarrage.
- Une carte déjà utilisée par un Pi porte les étiquettes `bootfs` et `rootfs`. Pour savoir à quelle machine elle appartenait avant de l'effacer :

```bash
cat /media/developer-user/rootfs/etc/hostname
```

## Ce qui reste à faire

- Inscrire le français dans `user-data` pour qu'une réinstallation l'applique toute seule (syntaxe à vérifier).
- Ajouter l'Ethernet en complément du Wi-Fi.
- Rédiger la spécification des modes du carrefour.

## Licence

MIT. Voir `LICENSE`.

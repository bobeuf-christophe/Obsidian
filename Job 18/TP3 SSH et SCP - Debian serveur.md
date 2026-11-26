# TP SSH et SCP
## Serveur Debian, client Ubuntu

Connexion à distance sécurisée et transfert de fichiers
VMware Workstation Pro

---

## Objectifs

- Installer et configurer **OpenSSH Server** sur Debian
- Se connecter en **SSH** depuis le client (terminal Ubuntu)
- Transférer un fichier texte avec **SCP**
- Expliquer le protocole **SSH** et ses avantages en sécurité

> [!note] Client utilisé
> Le client est l'**hôte Ubuntu** (et non Windows). Les commandes `ssh` et `scp` sont identiques dans PowerShell sous Windows 10/11.

---

## Architecture du TP

```mermaid
flowchart LR
    C["Client<br/>Hôte Ubuntu<br/>vmnet1 : 172.16.134.1<br/>openssh-client"]
    S["Serveur<br/>VM Debian 13<br/>ens256 : 172.16.134.134<br/>openssh-server"]
    C -- "SSH / SCP<br/>TCP port 22<br/>flux chiffré" --> S
```

La connexion passe par le réseau **host-only (VMnet1)** : c'est le rôle d'administration de l'interface `ens256` vu au TP précédent.

---

## Étape 1 – Installer OpenSSH Server

Sur **Debian** (en root avec `su -`, ou avec `sudo`) :

```bash
apt update
apt install openssh-server
```

> [!info] Capture 1 – Installation d'openssh-server
> ![[tp3-capture-01.png]]
> ![[tp3-capture-01-1.png]]

---

## Étape 2 – Vérifier le service

```bash
systemctl enable --now ssh
systemctl status ssh
```

Attendu : `active (running)` en vert

```bash
ss -tlnp | grep :22
```

Attendu : le serveur **écoute sur le port 22**

> [!info] Capture 2 – `systemctl status ssh` et `ss -tlnp`
> ![[tp3-capture-02.png]]
> ![[tp3-capture-02-1.png]]

---

## Étape 3 – Configurer le serveur

Créer un fichier de configuration dédié :

```bash
nano /etc/ssh/sshd_config.d/tp.conf
```

```
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication yes
```

Tester puis appliquer :

```bash
sshd -t
systemctl restart ssh
```

> [!info] Capture 3 – Fichier tp.conf + `sshd -t` sans erreur
> ![[tp3-capture-03.png]]

---

## Rôle des options

| Option | Effet |
| --- | --- |
| `PermitRootLogin no` | Interdit la connexion directe en **root** : on se connecte en utilisateur, puis `su -` |
| `PubkeyAuthentication yes` | Autorise l'authentification par **clé** |
| `PasswordAuthentication yes` | Autorise le mot de passe (désactivé plus tard, une fois la clé en place) |
| `sshd -t` | Vérifie la syntaxe **avant** de redémarrer : évite de perdre l'accès |

---

## Étape 4 – Première connexion SSH

Sur **Ubuntu** :

```bash
ssh chris@172.16.134.134
```

À la première connexion, SSH affiche l'**empreinte** du serveur → répondre `yes`.
L'empreinte est enregistrée dans `~/.ssh/known_hosts`.

> [!info] Capture 4 – Message d'empreinte et saisie du mot de passe
> ![[tp3-capture-04.png]]

---

## Étape 4 (suite) – Vérifier la session

Une fois connecté, les commandes s'exécutent **sur Debian** :

```bash
hostname
whoami
ip -br a
```

Attendu : `debian`, `chris`, et les adresses de la VM

Quitter avec `exit`

> [!success] Capture 5 – Session SSH ouverte sur Debian
> ![[tp3-capture-05.png]]

---

## Étape 5 – SCP : Ubuntu → Debian

Sur **Ubuntu**, créer puis envoyer un fichier :

```bash
echo "Bonjour depuis Ubuntu" > test-scp.txt
scp test-scp.txt chris@172.16.134.134:/home/chris/
```

Vérifier sur **Debian** :

```bash
cat /home/chris/test-scp.txt
```

> [!success] Capture 6 – Envoi par SCP + contenu lu sur Debian
> ![[tp3-capture-06.png]]

---

## Étape 6 – SCP : Debian → Ubuntu

Sur **Debian** :

```bash
echo "Réponse du serveur Debian" > retour.txt
```

Sur **Ubuntu**, récupérer le fichier :

```bash
scp chris@172.16.134.134:/home/chris/retour.txt .
cat retour.txt
```

> [!success] Capture 7 – Fichier récupéré depuis Debian
> ![[tp3-capture-07.png]]

---

## Bonus – Authentification par clé

Sur **Ubuntu** :

```bash
ssh-keygen -t ed25519
ssh-copy-id chris@172.16.134.134
ssh chris@172.16.134.134
```

La connexion se fait **sans mot de passe** : la clé privée reste sur Ubuntu, la clé publique est copiée dans `~/.ssh/authorized_keys` sur Debian.

> [!success] Capture 8 – Connexion par clé, sans mot de passe
> ![[tp3-capture-08.png]]

Ensuite, on peut passer `PasswordAuthentication no` dans `tp.conf`.

---

## Le protocole SSH

- **SSH** = *Secure Shell*, protocole **client / serveur**
- Port **TCP 22** par défaut
- Remplace des protocoles **en clair** : Telnet, rlogin, FTP
- Sert aussi au transfert de fichiers : **SCP** et **SFTP**

---

## Déroulement d'une connexion SSH

```mermaid
sequenceDiagram
    participant C as Client Ubuntu
    participant S as Serveur Debian
    C->>S: 1. Connexion TCP port 22
    S-->>C: 2. Échange des versions
    C->>S: 3. Échange de clés (Diffie-Hellman)
    S-->>C: 4. Clé d'hôte : le client vérifie l'empreinte
    Note over C,S: Clé de session commune, tout est chiffré
    C->>S: 5. Authentification : mot de passe ou clé
    S-->>C: 6. Session ouverte : shell, SCP, SFTP
```

---

## Avantages en matière de sécurité

| Avantage | Ce que ça apporte |
| --- | --- |
| **Confidentialité** | Tout est chiffré (AES, ChaCha20) : mots de passe et données illisibles sur le réseau |
| **Intégrité** | Chaque paquet est contrôlé (MAC) : une modification en route est détectée |
| **Authentification du serveur** | Empreinte vérifiée via `known_hosts` : protège contre l'attaque de l'homme du milieu |
| **Authentification du client** | Par clé publique : plus solide qu'un mot de passe, rien de secret ne circule |
| **Contrôle d'accès** | Options serveur : root interdit, mots de passe désactivables |

---

## SSH face à Telnet

| | Telnet | SSH |
| --- | --- | --- |
| Port | 23 | 22 |
| Chiffrement | Aucun | Oui |
| Mot de passe sur le réseau | En clair | Chiffré |
| Vérification du serveur | Non | Oui (empreinte) |
| Transfert de fichiers | Non (FTP en clair à part) | Oui (SCP, SFTP) |

---

## Bilan

| Test | Résultat |
| --- | --- |
| Service `ssh` actif sur Debian, port 22 | Réussi |
| Connexion SSH Ubuntu → Debian | Réussi |
| SCP Ubuntu → Debian | Réussi |
| SCP Debian → Ubuntu | Réussi |
| Connexion par clé (bonus) | Réussi |

SSH permet d'administrer le serveur à distance et d'échanger des fichiers **sans jamais rien faire circuler en clair**.

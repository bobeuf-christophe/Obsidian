# TP Pare-feu – UFW sous Debian et Windows Defender

## Ce qu'on va faire

1. Sur **Debian** : activer le pare-feu **UFW** et **tout bloquer**, sauf **SSH (port 22)** et **HTTP (port 80)**.
2. Sur **Windows 11** : **vérifier** les règles du pare-feu **Windows Defender**.
3. Rédiger un **rapport** : ports ouverts, menaces possibles, protections mises en place.

---

## Les machines du TP

| Machine | Adresse IP | Rôle |
| --- | --- | --- |
| VM Debian 13 | 172.16.134.134 (NAT) · 172.16.249.128 (host-only) | Serveur : SSH + site web Apache |
| VM Windows 11 | 172.16.134.136 (NAT) | Client |
| Hôte Ubuntu | 172.16.249.1 (host-only) | Poste d'administration (SSH) |

---

# Partie 1 – Les notions de base

## C'est quoi, un port ?

Imagine que la machine est un **immeuble** :

- l'**adresse IP**, c'est l'**adresse de l'immeuble** (par exemple `172.16.134.134`) ;
- les **ports**, ce sont les **portes** de l'immeuble, numérotées de 1 à 65 535 ;
- derrière chaque porte, il y a un **service** qui attend les visiteurs.

| Port | Service | À quoi il sert |
| --- | --- | --- |
| **22** | SSH | Se connecter à distance au terminal, de façon chiffrée |
| **80** | HTTP | Afficher un site web (non chiffré) |
| 443 | HTTPS | Afficher un site web chiffré |
| 21 | FTP | Transférer des fichiers (non chiffré) |
| 3389 | RDP | Bureau à distance de Windows |

---

## C'est quoi, un pare-feu ?

Un **pare-feu** (en anglais *firewall*), c'est le **vigile à l'entrée de l'immeuble**.
Il a une **liste de règles** et, pour chaque visiteur, il décide : **tu entres** ou **tu n'entres pas**.

La règle de base d'un bon pare-feu :

> [!tip] Le principe de sécurité
> **Tout est interdit, sauf ce qui est autorisé.**
> On ferme toutes les portes, puis on ouvre **uniquement** celles dont on a besoin.

```mermaid
flowchart LR
    V["Visiteurs<br/>Windows, Ubuntu,<br/>pirates..."] --> F{"Pare-feu UFW<br/>sur Debian"}
    F -- "Port 22 SSH : autorisé" --> S1["Service SSH"]
    F -- "Port 80 HTTP : autorisé" --> S2["Site web Apache"]
    F -. "Tous les autres ports : bloqués" .-> X["Refusé"]
```

---

## Entrant ou sortant ?

| Sens | Ce que ça veut dire | Exemple |
| --- | --- | --- |
| **Entrant** (*incoming*) | Quelqu'un **de l'extérieur** veut entrer dans la machine | Windows ouvre le site web de Debian |
| **Sortant** (*outgoing*) | La machine **elle-même** veut sortir | Debian télécharge des mises à jour |

Dans ce TP, on **bloque l'entrant** (sauf 22 et 80) et on **autorise le sortant**.

---

# Partie 2 – Pare-feu UFW sur Debian

**UFW** veut dire *Uncomplicated Firewall*, « pare-feu pas compliqué ». C'est un outil simple pour régler le pare-feu de Linux.

## Étape 1 – Voir les portes ouvertes AVANT le pare-feu

Dans le terminal de Debian, passer en root :

```bash
su -
```

Puis lister les services qui attendent des visiteurs :

```bash
ss -tlnp
```

- **`ss`** affiche les connexions réseau ;
- **`-tlnp`** : seulement les ports **TCP** (`t`), en **écoute** (`l`), en **chiffres** (`n`), avec le **programme** (`p`).

On doit voir au moins **`:22`** (programme `sshd`) et **`:80`** (programme `apache2`).

> [!info] Capture 1 – Les ports en écoute sur Debian
> ![[tp8-capture-01.png]]

---

## Étape 2 – Installer UFW

```bash
apt update
apt install ufw
```

Vérifier son état :

```bash
ufw status
```

Résultat : **`Status: inactive`**. Il est installé, mais pas encore actif.

> [!info] Capture 2 – UFW installé mais inactif
> ![[tp8-capture-02.png]]

---

## Étape 3 – Les règles par défaut

```bash
ufw default deny incoming
ufw default allow outgoing
```

| Commande | Ce qu'elle veut dire |
| --- | --- |
| `default deny incoming` | Par défaut, **on refuse** tout ce qui **entre** |
| `default allow outgoing` | Par défaut, **on autorise** tout ce qui **sort** |

C'est la règle « tout est interdit, sauf ce qui est autorisé ».

> [!info] Capture 3 – Les règles par défaut
> ![[tp8-capture-03.png]]

---

## Étape 4 – Ouvrir SSH (22) et HTTP (80)

```bash
ufw allow 22/tcp
ufw allow 80/tcp
```

- **`allow`** : autoriser ;
- **`22/tcp`** : le port 22, avec le protocole TCP.

> [!warning] Très important : ouvrir SSH AVANT d'activer UFW
> Si tu es connecté à Debian **en SSH** et que tu actives le pare-feu sans avoir autorisé le port 22, la porte se ferme **derrière toi** : tu es coupé et tu ne peux plus te reconnecter. Il faut alors aller directement dans la console de la VM pour réparer.

> [!info] Capture 4 – Ouverture des ports 22 et 80
> ![[tp8-capture-04.png]]

---

## Étape 5 – Activer UFW

```bash
ufw enable
```

UFW prévient que les connexions SSH peuvent être coupées. Comme on a déjà autorisé le port 22, on répond **`y`** (oui).

Résultat : **`Firewall is active and enabled on system startup`**.
Le pare-feu est actif, et il se rallumera tout seul à chaque démarrage.

> [!info] Capture 5 – Activation d'UFW
> ![[tp8-capture-05.png]]

---

## Étape 6 – Vérifier les règles

```bash
ufw status verbose
```

Résultat attendu :

```
Status: active
Default: deny (incoming), allow (outgoing), deny (routed)

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    Anywhere
80/tcp                     ALLOW IN    Anywhere
22/tcp (v6)                ALLOW IN    Anywhere (v6)
80/tcp (v6)                ALLOW IN    Anywhere (v6)
```

| Colonne | Ce qu'elle veut dire |
| --- | --- |
| **To** | Le port concerné |
| **Action** | `ALLOW IN` = entrée autorisée |
| **From** | D'où peuvent venir les visiteurs (`Anywhere` = de partout) |
| **(v6)** | La même règle pour IPv6, la version récente des adresses IP |

> [!success] Capture 6 – `ufw status verbose`
> ![[tp8-capture-06.png]]

---

## Étape 7 – Tester que SSH marche toujours

Depuis l'**hôte Ubuntu** :

```bash
ssh chris@172.16.249.128
```

La connexion doit fonctionner normalement. Quitter avec `exit`.

> [!success] Capture 7 – Connexion SSH réussie malgré le pare-feu
> ![[tp8-capture-07.png]]

---

## Étape 8 – Tester que le site web marche toujours

Depuis **Windows 11**, dans **PowerShell** :

```powershell
Test-NetConnection 172.16.134.134 -Port 80
```

Résultat attendu : **`TcpTestSucceeded : True`**, la porte 80 est ouverte.

Puis dans **Edge** : `http://172.16.134.134` → la page de Christophe s'affiche.

> [!success] Capture 8 – Port 80 joignable et site affiché depuis Windows
> ![[tp8-capture-08.png]]

---

## Étape 9 – Prouver qu'un autre port est bloqué

Toujours depuis **Windows**, on teste une porte **non autorisée**, par exemple le **443** :

```powershell
Test-NetConnection 172.16.134.134 -Port 443
```

Résultat attendu : **`TcpTestSucceeded : False`**, la porte est fermée par UFW.

> [!failure] Capture 9 – Port 443 bloqué par le pare-feu
> ![[tp8-capture-09.png]]

> [!note] Et le site HTTPS du TP Apache ?
> Avec ces règles, le port 443 est fermé : la version HTTPS du site ne marche plus. C'est **normal**, la consigne demande d'ouvrir seulement 22 et 80. Pour ce TP, on utilise la version **port 80** du site.

> [!tip] Et le ping ?
> `ping 172.16.134.134` fonctionne encore : UFW laisse passer le ping par défaut, pour faciliter les diagnostics réseau.

---

## Bonus – Voir les tentatives bloquées

Activer le journal d'UFW :

```bash
ufw logging on
```

Refaire le test du port 443 depuis Windows, puis sur Debian :

```bash
journalctl -k | grep "UFW BLOCK"
```

Chaque ligne est une **tentative refusée**. On y lit **`SRC=172.16.134.136`** (l'IP de Windows, la source) et **`DPT=443`** (le port visé, *destination port*).

> [!tip] Capture 10 (bonus) – Tentatives bloquées dans le journal
> ![[tp8-capture-10.png]]

---

## Les commandes UFW utiles

| Commande | Ce qu'elle fait |
| --- | --- |
| `ufw status verbose` | Affiche l'état et les règles |
| `ufw status numbered` | Affiche les règles avec un numéro |
| `ufw allow 80/tcp` | Ouvre un port |
| `ufw deny 80/tcp` | Ferme un port |
| `ufw delete 2` | Supprime la règle n°2 (voir `status numbered`) |
| `ufw disable` | Désactive le pare-feu |
| `ufw reset` | Efface toutes les règles et repart de zéro |

---

# Partie 3 – Pare-feu Windows Defender sur Windows 11

Windows a son propre pare-feu, **Windows Defender**, déjà **activé** par défaut. Ici, on ne change rien : on **vérifie**.

## Étape 10 – Les 3 profils réseau

Windows utilise **3 profils**, selon l'endroit où se trouve l'ordinateur :

| Profil | Quand | Niveau de prudence |
| --- | --- | --- |
| **Domaine** | Réseau d'entreprise avec un serveur Windows | Moyen |
| **Privé** | Réseau de confiance : maison | Moyen |
| **Public** | Réseau inconnu : gare, café, hôtel | **Le plus strict** |

Voir le profil utilisé par la VM, dans **PowerShell** :

```powershell
Get-NetConnectionProfile
```

Lire la ligne **`NetworkCategory`** : `Public` ou `Private`.

> [!info] Capture 11 – Le profil réseau de Windows
> ![[tp8-capture-11.png]]

---

## Étape 11 – Vérifier que le pare-feu est actif

```powershell
netsh advfirewall show allprofiles state
```

Résultat attendu : **`État   ACTIVÉ`** pour les 3 profils (Domaine, Privé, Public).

> [!success] Capture 12 – Pare-feu actif sur les 3 profils
> ![[tp8-capture-12.png]]

---

## Étape 12 – Ouvrir la console du pare-feu

Touches **Windows + R**, taper **`wf.msc`**, puis **Entrée**.

C'est la console **« Pare-feu Windows Defender avec fonctions avancées de sécurité »**. On y trouve :

- **Règles de trafic entrant** : qui a le droit d'**entrer** ;
- **Règles de trafic sortant** : ce que Windows a le droit d'**envoyer** ;
- en vert ✔ : une règle qui **autorise** ; en rouge ⛔ : une règle qui **bloque**.

> [!info] Capture 13 – La console wf.msc et les règles de trafic entrant
> ![[tp8-capture-13.png]]

---

## Étape 13 – Retrouver notre règle « Autoriser Ping »

Au TP réseau, on a créé une règle pour que Windows réponde au ping. On la retrouve :

```powershell
Get-NetFirewallRule -DisplayName "Autoriser Ping" | Format-List DisplayName, Enabled, Direction, Action
```

Résultat attendu :

```
DisplayName : Autoriser Ping
Enabled     : True
Direction   : Inbound
Action      : Allow
```

| Ligne | Ce qu'elle veut dire |
| --- | --- |
| `Enabled : True` | La règle est **active** |
| `Direction : Inbound` | Elle concerne le trafic **entrant** |
| `Action : Allow` | Elle **autorise** |

> [!success] Capture 14 – La règle « Autoriser Ping »
> ![[tp8-capture-14.png]]

---

## Étape 14 – Compter les règles entrantes actives

```powershell
(Get-NetFirewallRule -Direction Inbound -Enabled True -Action Allow).Count
```

On obtient le **nombre de règles qui laissent entrer quelque chose**. Windows en crée beaucoup tout seul pour ses propres services. Moins il y en a, plus la machine est protégée.

> [!info] Capture 15 – Nombre de règles entrantes actives
> ![[tp8-capture-15.png]]

---

# Partie 4 – Rapport de sécurité

## 1. Ports ouverts

### Serveur Debian (pare-feu UFW)

| Port | Service | État | Pourquoi |
| --- | --- | --- | --- |
| **22/tcp** | SSH | **Ouvert** | Administrer le serveur à distance |
| **80/tcp** | HTTP (Apache) | **Ouvert** | Afficher le site web aux clients |
| 443/tcp | HTTPS | Fermé | Non demandé dans ce TP |
| Tous les autres | — | **Fermés** | Pas nécessaires |

Règles par défaut : **entrant refusé**, **sortant autorisé**.

### Client Windows 11 (pare-feu Windows Defender)

| Élément | État |
| --- | --- |
| Pare-feu | **Actif** sur les 3 profils (Domaine, Privé, Public) |
| Trafic entrant | **Bloqué par défaut**, sauf les règles autorisées |
| Règle ajoutée pendant les TP | « Autoriser Ping » (ICMPv4 entrant) |
| Services ouverts aux autres machines | Aucun nécessaire : Windows est un **client** |

---

## 2. Menaces possibles

| Menace | Explication simple | Qui est visé |
| --- | --- | --- |
| **Scan de ports** | Un pirate « frappe à toutes les portes » pour trouver celles qui sont ouvertes | Debian et Windows |
| **Attaque par force brute** | Un programme essaie des milliers de mots de passe sur SSH | Debian, port 22 |
| **Écoute du réseau** | HTTP n'est pas chiffré : quelqu'un sur le réseau peut lire les pages et les formulaires | Debian, port 80 |
| **Attaque du site web** | Exploiter une faille d'Apache ou du site | Debian, port 80 |
| **Déni de service (DoS)** | Envoyer énormément de requêtes pour saturer le serveur | Debian, port 80 |
| **Service oublié** | Un programme qui écoute sur un port sans qu'on le sache | Debian et Windows |
| **Ping trop ouvert** | Le ping permet de savoir qu'une machine existe et est allumée | Windows |

---

## 3. Mesures de sécurité appliquées

| Mesure | Contre quelle menace |
| --- | --- |
| UFW : **tout est fermé**, sauf 22 et 80 | Scan de ports, services oubliés |
| Sortant autorisé, entrant refusé par défaut | Connexions non prévues vers le serveur |
| SSH : connexion **root interdite** (`PermitRootLogin no`, TP SSH) | Force brute sur le compte administrateur |
| SSH : **authentification par clé** (TP SSH) | Force brute sur les mots de passe |
| SSH : échanges **chiffrés** | Écoute du réseau |
| Pare-feu Windows **actif** sur les 3 profils | Scan de ports et connexions vers Windows |
| Une seule règle entrante ajoutée sur Windows (ping) | Limiter les portes ouvertes |
| Snapshots des VM (TP Snapshots) | Retour rapide en cas de problème |

---

## 4. Améliorations possibles

| Amélioration | Commande ou idée | Ce que ça apporte |
| --- | --- | --- |
| SSH seulement depuis le réseau d'administration | `ufw allow from 172.16.249.0/24 to any port 22 proto tcp` (puis supprimer l'ancienne règle 22) | Seul l'hôte Ubuntu peut se connecter en SSH |
| Passer le site en **HTTPS** | Ouvrir le 443 et utiliser la version 443 du TP Apache | Les pages ne circulent plus en clair |
| Désactiver les mots de passe SSH | `PasswordAuthentication no` | Plus de force brute possible |
| Bloquer automatiquement les attaquants | Installer **fail2ban** | Bannit une IP après plusieurs mots de passe faux |
| Limiter le ping sur Windows | Désactiver la règle « Autoriser Ping » après les TP | La machine se fait plus discrète |
| Faire les **mises à jour** | `apt update && apt upgrade`, Windows Update | Corrige les failles connues |

---

## Ce qu'il faut retenir

- Un **port** = une **porte** de la machine ; un **pare-feu** = le **vigile** qui décide qui entre.
- Règle d'or : **tout est fermé, sauf ce qui est nécessaire**.
- Sur Debian : `ufw default deny incoming`, puis `ufw allow` pour chaque port utile.
- **Toujours autoriser SSH avant `ufw enable`**, sinon on se bloque soi-même.
- Sur Windows : le pare-feu Defender est actif par défaut, avec **3 profils**. On le vérifie avec `wf.msc`.
- Un pare-feu ne suffit pas : il faut aussi des **mots de passe solides**, du **chiffrement** et des **mises à jour**.

---

## Bilan du TP

| Test | Résultat attendu |
| --- | --- |
| UFW actif au démarrage | `Status: active` |
| Ports 22 et 80 autorisés | `ALLOW IN` dans `ufw status` |
| Connexion SSH depuis Ubuntu | Réussie |
| Site web depuis Windows (port 80) | `TcpTestSucceeded : True` |
| Port 443 depuis Windows | `TcpTestSucceeded : False` (bloqué) |
| Pare-feu Windows sur les 3 profils | `ACTIVÉ` |
| Règle « Autoriser Ping » | `Enabled : True`, `Action : Allow` |

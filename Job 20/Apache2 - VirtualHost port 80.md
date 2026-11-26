# TP Serveur web Apache2
## Version 1 : VirtualHost HTTP (port 80)

Serveur : VM Debian 13 · Client : VM Windows 11
VMware Workstation Pro

---

## Objectifs

- Installer **Apache2** sur la VM Debian
- Créer une **page web personnalisée** : nom + présentation de la configuration
- La publier dans un **VirtualHost** dédié, sur le **port 80**
- Ouvrir la page depuis la **VM Windows 11**, dans le navigateur

---

## Architecture du TP

```mermaid
flowchart LR
    W["Client<br/>VM Windows 11<br/>Ethernet0 : 172.16.134.136<br/>navigateur Edge"]
    D["Serveur<br/>VM Debian 13<br/>ens160 : 172.16.134.134<br/>Apache2 – VirtualHost :80<br/>tp-christophe.local"]
    W -- "HTTP<br/>TCP port 80<br/>réseau NAT VMnet8" --> D
```

---

## Plan d'adressage

| Machine | Interface | Réseau | Adresse IP | Rôle |
| --- | --- | --- | --- | --- |
| Debian 13 | ens160 | NAT (VMnet8) | **172.16.134.134** | Serveur web |
| Debian 13 | ens256 | Host-only (VMnet1) | 172.16.249.128 | Administration |
| Windows 11 | Ethernet0 | NAT (VMnet8) | **172.16.134.136** | Client |
| Passerelle NAT | — | VMnet8 | 172.16.134.2 | Fournie par VMware |

Nom du site : **`tp-christophe.local`**

---

## Qu'est-ce qu'un VirtualHost ?

- Un **VirtualHost** permet à un seul Apache d'héberger **plusieurs sites**
- Chaque site a **son nom**, **son dossier** et **ses journaux**
- Apache choisit le site grâce au **nom demandé** par le navigateur (`ServerName`)

| Élément | Valeur dans ce TP |
| --- | --- |
| Nom du site | `tp-christophe.local` |
| Dossier du site | `/var/www/monsite` |
| Fichier de configuration | `/etc/apache2/sites-available/tp-christophe.conf` |
| Port | **80** (HTTP) |

---

## Étape 1 – Installer Apache2

Sur **Debian**, en root (`su -`) :

```bash
apt update
apt install apache2
```

> [!info] Capture 1 – Installation d'apache2
> ![[tp5-80-capture-01.png]]

---

## Étape 2 – Vérifier le service

```bash
systemctl status apache2
ss -tlnp | grep :80
```

Attendu : `active (running)`, et Apache **écoute sur le port 80**

> [!info] Capture 2 – Service actif et port 80 en écoute
> ![[20-capture-02.png.png]]

---

## Étape 3 – Créer le dossier du site

```bash
mkdir -p /var/www/monsite
nano /var/www/monsite/index.html
```

Coller le contenu du fichier `index.html` fourni, puis enregistrer.

```bash
chmod 755 /var/www/monsite
chmod 644 /var/www/monsite/index.html
ls -l /var/www/monsite
```

> [!info] Capture 3 – Le dossier du site et `index.html`
> ![[20-capture-03.png.png]]

---

## Contenu de la page web

- **Titre** : « Bonjour, je suis Christophe »
- **Présentation** : le but de la page et du TP
- **Configuration** : ThinkPad T14s sous Ubuntu, VMware, VM Debian et VM Windows
- **Réseau** : interfaces et adresses IP de chaque machine

> [!tip] Variante – envoyer la page par SCP depuis Ubuntu
> `scp index.html chris@172.16.249.128:/home/chris/`
> puis sur Debian : `cp /home/chris/index.html /var/www/monsite/`

---

## Étape 4 – Créer le VirtualHost

```bash
nano /etc/apache2/sites-available/tp-christophe.conf
```

```apache
<VirtualHost *:80>
    ServerName tp-christophe.local
    ServerAdmin christophe@tp-christophe.local
    DocumentRoot /var/www/monsite

    <Directory /var/www/monsite>
        Options -Indexes
        AllowOverride None
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/tp-christophe_error.log
    CustomLog ${APACHE_LOG_DIR}/tp-christophe_access.log combined
</VirtualHost>
```

---

## Explication des directives

| Directive | Rôle |
| --- | --- |
| `<VirtualHost *:80>` | Site servi sur **toutes les IP**, port **80** |
| `ServerName` | Nom du site, comparé au nom tapé dans le navigateur |
| `ServerAdmin` | Adresse du responsable, affichée sur les pages d'erreur |
| `DocumentRoot` | Dossier contenant les pages du site |
| `Options -Indexes` | Pas de liste des fichiers si `index.html` est absent |
| `Require all granted` | Autorise tout le monde à voir le site |
| `ErrorLog` / `CustomLog` | Journaux d'erreurs et de visites **propres au site** |

---

## Étape 5 – Activer le site

```bash
a2ensite tp-christophe.conf
a2dissite 000-default.conf
apache2ctl configtest
systemctl reload apache2
```

| Commande | Rôle |
| --- | --- |
| `a2ensite` | Active le site (lien dans `sites-enabled`) |
| `a2dissite 000-default` | Désactive le site par défaut d'Apache |
| `apache2ctl configtest` | Vérifie la syntaxe : attendu **`Syntax OK`** |
| `systemctl reload` | Applique la configuration sans couper le service |

> [!info] Capture 5 – Activation du site et `Syntax OK`
> ![[tp5-80-capture-05.png]]

---

## Étape 6 – Contrôler les VirtualHosts

```bash
apache2ctl -S
```

Attendu :

```
*:80    tp-christophe.local (/etc/apache2/sites-enabled/tp-christophe.conf:4)
```

> [!info] Capture 6 – Résultat de `apache2ctl -S`
> ![[tp5-80-capture-06.png]]

---

## Étape 7 – Déclarer le nom sur Windows

Windows doit savoir que `tp-christophe.local` = `172.16.134.134`.
PowerShell **en administrateur** :

```powershell
Add-Content -Path C:\Windows\System32\drivers\etc\hosts -Value "172.16.134.134   tp-christophe.local"
ipconfig /flushdns
```

Le fichier `hosts` fait office de **DNS local**.

---

## Étape 8 – Tester la connexion depuis Windows

PowerShell :

```powershell
ping tp-christophe.local
Test-NetConnection tp-christophe.local -Port 80
```

Attendu : réponses de `172.16.134.134`, puis **`TcpTestSucceeded : True`**

> [!success] Capture 8 – Ping et port 80 joignable
> ![[tp5-80-capture-08.png]]

---

## Étape 9 – Ouvrir la page dans Edge

Sur **Windows 11** :

```
http://tp-christophe.local
```

Attendu : la page personnalisée de Christophe

> [!success] Capture 9 – La page ouverte par son nom
> ![[tp5-80-capture-09.png]]

> [!tip] Accès par l'adresse IP
> `http://172.16.134.134` affiche aussi la page : c'est le seul site actif sur le port 80.

---

## Étape 10 – Prouver la visite côté serveur

Sur **Debian** :

```bash
tail -n 5 /var/log/apache2/tp-christophe_access.log
```

Attendu : des lignes qui commencent par **`172.16.134.136`** (Windows), avec `"GET / HTTP/1.1" 200`

> [!success] Capture 10 – Journal du site avec l'IP de Windows
> ![[20-capture-10.png]]

---

## En cas de problème

| Symptôme | Cause probable | Solution |
| --- | --- | --- |
| Page « Apache2 Debian Default Page » | Site par défaut encore actif | `a2dissite 000-default.conf` puis `reload` |
| Message `AH00558` | Pas de `ServerName` global | Sans gravité ; `Syntax OK` suffit |
| Erreur 403 Forbidden | Droits du fichier | `chmod 644` sur `index.html` |
| Nom introuvable sur Windows | Fichier hosts | PowerShell **admin**, puis `ipconfig /flushdns` |
| Edge lance une recherche | Adresse incomplète | Taper `http://` devant le nom |
| `TcpTestSucceeded : False` | Pare-feu Debian | `ufw allow 80/tcp` (si ufw est installé) |

---

## Le protocole HTTP

- **HTTP** : protocole **client / serveur** du web, port **TCP 80**
- Le navigateur envoie une **requête** `GET /` avec le nom du site (en-tête `Host`)
- Apache choisit le **VirtualHost** grâce à ce nom, puis renvoie la page
- Codes de réponse : `200` OK, `403` interdit, `404` introuvable
- HTTP n'est **pas chiffré** : tout circule en clair (voir la version 443)

---

## Bilan

| Test | Résultat |
| --- | --- |
| Apache2 installé et actif, port 80 | Réussi |
| VirtualHost `tp-christophe.local` actif, `Syntax OK` | Réussi |
| Nom résolu sur Windows (hosts) | Réussi |
| Port 80 joignable depuis Windows | Réussi |
| Page ouverte dans Edge | Réussi |
| Visite de `172.16.134.136` dans le journal | Réussi |

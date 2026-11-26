# TP Serveur web Apache2
## Version 2 : VirtualHost HTTPS (port 443)

Serveur : VM Debian 13 · Client : VM Windows 11
VMware Workstation Pro

---

## Objectifs

- Installer **Apache2** sur la VM Debian
- Créer une **page web personnalisée** : nom + présentation de la configuration
- La publier dans un **VirtualHost HTTPS**, sur le **port 443**, avec un **certificat TLS**
- **Rediriger** le port 80 vers HTTPS
- Ouvrir la page depuis la **VM Windows 11**, dans le navigateur

---

## Architecture du TP

```mermaid
flowchart LR
    W["Client<br/>VM Windows 11<br/>Ethernet0 : 172.16.134.136<br/>navigateur Edge"]
    D["Serveur<br/>VM Debian 13<br/>ens160 : 172.16.134.134<br/>Apache2 + mod_ssl<br/>tp-christophe.local"]
    W -- "HTTP port 80<br/>→ redirection 301" --> D
    W == "HTTPS port 443<br/>flux chiffré TLS" ==> D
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

## HTTP ou HTTPS ?

| | HTTP | HTTPS |
| --- | --- | --- |
| Port | 80 | **443** |
| Chiffrement | Aucun | **TLS** |
| Identité du serveur | Non vérifiée | Prouvée par un **certificat** |
| Données lisibles sur le réseau | Oui | Non |
| Module Apache | Aucun | **`mod_ssl`** |

---

## Étape 1 – Installer Apache2

Sur **Debian**, en root (`su -`) :

```bash
apt update
apt install apache2
systemctl status apache2
```

Attendu : `active (running)`

> [!info] Capture 1 – Installation et service actif
> ![[tp5-443-capture-01.png]]

---

## Étape 2 – Activer le module SSL

```bash
a2enmod ssl
systemctl restart apache2
```

`mod_ssl` ajoute le chiffrement TLS à Apache et fait écouter le **port 443**.

> [!info] Capture 2 – `a2enmod ssl`
> ![[20-443-capture-02.png]]

---

## Étape 3 – Créer le certificat autosigné

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/tp-christophe.key \
  -out /etc/ssl/certs/tp-christophe.crt \
  -subj "/C=FR/O=TP Reseau/CN=tp-christophe.local" \
  -addext "subjectAltName=DNS:tp-christophe.local,IP:172.16.134.134"

chmod 600 /etc/ssl/private/tp-christophe.key
```

> [!info] Capture 3 – Création du certificat et de la clé
> ![[20-443-capture-03.png]]

---

## Explication de la commande openssl

| Option | Rôle |
| --- | --- |
| `req -x509` | Crée directement un certificat **autosigné** |
| `-nodes` | Clé privée sans mot de passe : Apache démarre seul |
| `-days 365` | Valide **1 an** |
| `-newkey rsa:2048` | Nouvelle clé **RSA 2048 bits** |
| `-keyout` / `-out` | Emplacement de la **clé privée** / du **certificat** |
| `CN=tp-christophe.local` | Nom du site inscrit dans le certificat |
| `subjectAltName` | Noms et IP acceptés par les navigateurs |
| `chmod 600` | Clé privée lisible **par root uniquement** |

---

## Vérifier le certificat

```bash
openssl x509 -in /etc/ssl/certs/tp-christophe.crt -noout -subject -dates -ext subjectAltName
```

Attendu :

```
subject=C = FR, O = TP Reseau, CN = tp-christophe.local
DNS:tp-christophe.local, IP Address:172.16.134.134
```

> [!info] Capture 4 – Détails du certificat
> ![[20-443-capture-04.png]]

---

## Étape 4 – Créer le dossier du site

```bash
mkdir -p /var/www/monsite
nano /var/www/monsite/index.html
```

Coller le contenu du fichier `index.html` fourni, puis :

```bash
chmod 755 /var/www/monsite
chmod 644 /var/www/monsite/index.html
```

---

## Étape 5 – Créer le VirtualHost HTTPS

```bash
nano /etc/apache2/sites-available/tp-christophe-ssl.conf
```

```apache
<VirtualHost *:80>
    ServerName tp-christophe.local
    Redirect permanent / https://tp-christophe.local/
</VirtualHost>

<VirtualHost *:443>
    ServerName tp-christophe.local
    ServerAdmin christophe@tp-christophe.local
    DocumentRoot /var/www/monsite

    SSLEngine on
    SSLCertificateFile    /etc/ssl/certs/tp-christophe.crt
    SSLCertificateKeyFile /etc/ssl/private/tp-christophe.key

    <Directory /var/www/monsite>
        Options -Indexes
        AllowOverride None
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/tp-christophe_ssl_error.log
    CustomLog ${APACHE_LOG_DIR}/tp-christophe_ssl_access.log combined
</VirtualHost>
```

---

## Explication des directives

| Directive | Rôle |
| --- | --- |
| `<VirtualHost *:80>` + `Redirect permanent` | Tout visiteur en HTTP est **renvoyé vers HTTPS** (code 301) |
| `<VirtualHost *:443>` | Site servi sur le port **443** |
| `SSLEngine on` | Active le **chiffrement TLS** pour ce site |
| `SSLCertificateFile` | Certificat **public** envoyé au navigateur |
| `SSLCertificateKeyFile` | Clé **privée**, qui reste sur le serveur |
| `DocumentRoot` | Dossier des pages du site |
| `ErrorLog` / `CustomLog` | Journaux propres au site HTTPS |

---

## Étape 6 – Activer le site

```bash
a2ensite tp-christophe-ssl.conf
a2dissite 000-default.conf
apache2ctl configtest
systemctl reload apache2
```

Attendu : **`Syntax OK`**

> [!info] Capture 7 – Activation du site et `Syntax OK`
> ![[tp5-443-capture-07.png]]

---

## Étape 7 – Contrôler ports et VirtualHosts

```bash
apache2ctl -S
ss -tlnp | grep apache2
```

Attendu :

```
*:80     tp-christophe.local (.../tp-christophe-ssl.conf:4)
*:443    tp-christophe.local (.../tp-christophe-ssl.conf:9)
```

Apache écoute sur **80** et **443**

> [!info] Capture 8 – VirtualHosts et ports en écoute
> ![[tp5-443-capture-08.png]]

---

## Étape 8 – Déclarer le nom sur Windows

PowerShell **en administrateur** :

```powershell
Add-Content -Path C:\Windows\System32\drivers\etc\hosts -Value "172.16.134.134   tp-christophe.local"
ipconfig /flushdns
```

Indispensable ici : la redirection et le certificat utilisent le **nom** du site.

> [!info] Capture 9 – Ligne ajoutée dans le fichier hosts
> ![[tp5-443-capture-09.png]]

---

## Étape 9 – Tester les ports depuis Windows

```powershell
Test-NetConnection tp-christophe.local -Port 443
Test-NetConnection tp-christophe.local -Port 80
```

Attendu : **`TcpTestSucceeded : True`** pour les deux

> [!success] Capture 10 – Ports 443 et 80 joignables
> ![[tp5-443-capture-10.png]]

---

## Étape 10 – Ouvrir la page dans Edge

```
https://tp-christophe.local
```

Edge affiche **« Votre connexion n'est pas privée »** (`NET::ERR_CERT_AUTHORITY_INVALID`) : c'est **normal**, le certificat est autosigné.

**Avancé → Continuer vers tp-christophe.local (non sécurisé)**

> [!warning] Capture 11 – Avertissement de certificat dans Edge
> ![[tp5-443-capture-11.png]]

---

## La page en HTTPS

Attendu : la page personnalisée, avec **`https://`** dans la barre d'adresse

> [!success] Capture 12 – La page ouverte en HTTPS
> ![[tp5-443-capture-12.png]]

Clic sur l'icône à gauche de l'adresse → **certificat** : on retrouve `CN = tp-christophe.local`

> [!info] Capture 13 – Détails du certificat dans Edge
> ![[tp5-443-capture-13.png]]

---

## Étape 11 – Tester la redirection

Dans Edge :

```
http://tp-christophe.local
```

Attendu : l'adresse devient **automatiquement** `https://tp-christophe.local`

Vérification en PowerShell :

```powershell
curl.exe -sI http://tp-christophe.local
```

Attendu : `HTTP/1.1 301 Moved Permanently` et `Location: https://tp-christophe.local/`

> [!success] Capture 14 – Redirection 301 vers HTTPS
> ![[tp5-443-capture-14.png]]

---

## Étape 12 – Prouver la visite côté serveur

Sur **Debian** :

```bash
tail -n 5 /var/log/apache2/tp-christophe_ssl_access.log
```

Attendu : des lignes qui commencent par **`172.16.134.136`** (Windows), avec `"GET / HTTP/1.1" 200`

> [!success] Capture 15 – Journal HTTPS avec l'IP de Windows
> ![[tp5-443-capture-15.png]]

---

## Pourquoi l'avertissement du navigateur ?

- Un certificat **autosigné** est signé par le serveur **lui-même**
- Windows ne connaît pas ce signataire : il ne peut pas **garantir l'identité** du site
- Le **chiffrement fonctionne quand même** : les échanges sont illisibles sur le réseau
- En production : certificat signé par une **autorité reconnue** (ex. Let's Encrypt)

> [!tip] Bonus – Supprimer l'avertissement
> Copier `tp-christophe.crt` sur Windows → double-clic → **Installer le certificat** → Ordinateur local → **Autorités de certification racines de confiance**. Puis redémarrer Edge.

---

## Déroulement d'une connexion HTTPS

```mermaid
sequenceDiagram
    participant W as Edge (Windows 11)
    participant A as Apache (Debian)
    W->>A: 1. Connexion TCP port 443
    W->>A: 2. ClientHello : versions TLS et chiffrements acceptés
    A-->>W: 3. ServerHello + certificat tp-christophe.local
    W->>W: 4. Vérification du certificat (autosigné → avertissement)
    W->>A: 5. Échange de clés
    Note over W,A: Clé de session commune : tout est chiffré
    W->>A: 6. GET / (chiffré)
    A-->>W: 7. 200 OK + page (chiffrée)
```

---

## En cas de problème

| Symptôme | Cause probable | Solution |
| --- | --- | --- |
| `Syntax OK` absent, erreur SSL | Module non activé | `a2enmod ssl` puis `restart` |
| Apache ne démarre pas | Chemin de clé ou certificat faux | Vérifier avec `ls -l /etc/ssl/private /etc/ssl/certs` |
| Redirection vers un nom introuvable | Fichier hosts | PowerShell **admin**, puis `ipconfig /flushdns` |
| Page par défaut d'Apache | `000-default` encore actif | `a2dissite 000-default.conf` |
| `TcpTestSucceeded : False` sur 443 | Pare-feu Debian | `ufw allow 443/tcp` (si ufw est installé) |
| Message `AH00558` | Pas de `ServerName` global | Sans gravité |

---

## Bilan

| Test | Résultat |
| --- | --- |
| Apache2 installé, `mod_ssl` activé | Réussi |
| Certificat autosigné créé | Réussi |
| VirtualHosts :80 et :443 actifs, `Syntax OK` | Réussi |
| Ports 80 et 443 joignables depuis Windows | Réussi |
| Page ouverte en HTTPS dans Edge | Réussi |
| HTTP redirigé vers HTTPS (301) | Réussi |
| Visite de `172.16.134.136` dans le journal HTTPS | Réussi |

Par rapport à la version 80, la page est **chiffrée** en transit et le serveur présente un **certificat**.

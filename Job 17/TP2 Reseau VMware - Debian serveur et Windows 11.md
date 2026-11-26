# TP Réseau VMware
## Debian serveur + Windows 11 client

Réseau de test dans VMware Workstation Pro
Hôte : Ubuntu (ThinkPad T14s)

---

## Objectifs

- VM **Debian** (serveur) avec **2 interfaces** : NAT + host-only
- VM **Windows 11** (client) en **NAT uniquement**
- **Ping mutuel** entre les deux systèmes
- **Topologie** documentée + rôle de chaque interface

---

## Les réseaux virtuels de l'hôte

| Réseau | Type | Sous-réseau | IP de l'hôte |
| --- | --- | --- | --- |
| **VMnet8** | NAT | 172.16.134.0/24 | 172.16.134.1 |
| **VMnet1** | Host-only | 172.16.249.0/24 | 172.16.249.1 |

> [!info] `ip a` sur l'hôte Ubuntu : interfaces vmnet1 et vmnet8
> ![[tp2-hote-ip-a.png]]

---

## Topologie du réseau

```mermaid
flowchart TB
    INT((Internet))
    NAT["VMnet8 – NAT<br/>172.16.134.0/24<br/>passerelle 172.16.134.2"]
    HO["VMnet1 – Host-only<br/>172.16.249.0/24"]
    HOST["Hôte Ubuntu<br/>vmnet8 : 172.16.134.1<br/>vmnet1 : 172.16.249.1"]
    DEB["Debian 13 – serveur<br/>ens160 : 172.16.134.134<br/>ens256 : 172.16.249.128"]
    WIN["Windows 11 – client<br/>Ethernet0 : 172.16.134.134"]

    INT --- NAT
    NAT --- HOST
    NAT --- DEB
    NAT --- WIN
    HO --- HOST
    HO --- DEB
```

---

## Plan d'adressage

| Machine     | Interface | Réseau    | Adresse IP     |
| ----------- | --------- | --------- | -------------- |
| Hôte Ubuntu | vmnet8    | NAT       | 172.16.134.1   |
| Hôte Ubuntu | vmnet1    | Host-only | 172.16.249.1   |
| Debian      | ens160    | NAT       | 172.16.134.134 |
| Debian      | ens256    | Host-only | 172.16.249.128 |
| Windows 11  | Ethernet0 | NAT       | 172.16.134.134 |

Passerelle NAT fournie par VMware : `172.16.134.2`

---

## Diagnostic – état de départ de Debian

> [!failure] `ip a` sur Debian : ens160 n'a pas d'adresse IPv4
> ![[tp2-debian-ip-a-avant.png]]

- **ens256** (host-only) : `172.16.249.128/24`, correct
- **ens160** (NAT) : `UP` mais **aucune ligne `inet`**, donc pas d'IP
- Cause : un seul profil NetworkManager (« Wired connection 1 ») pour deux cartes

---

## Correction Debian – un profil par carte

```bash
nmcli connection delete "Wired connection 1"

nmcli connection add type ethernet ifname ens160 con-name nat \
  ipv4.method auto connection.autoconnect yes

nmcli connection add type ethernet ifname ens256 con-name hostonly \
  ipv4.method auto ipv4.never-default yes connection.autoconnect yes

nmcli connection up nat
nmcli connection up hostonly
```

---

## Explication des options

| Option | Effet |
| --- | --- |
| `ifname ens160` | Le profil est lié à **une seule carte** |
| `ipv4.method auto` | Adresse obtenue par **DHCP** (serveur DHCP de VMware) |
| `connection.autoconnect yes` | Profil activé **au démarrage** |
| `ipv4.never-default yes` | Pas de route par défaut sur host-only : **Internet passe par le NAT** |

---

## Vérification Debian

> [!success] `ip a` sur Debian après correction
> ![[tp2-debian-ip-a-apres.png]]

- **ens160** (NAT) : `172.16.134.134/24`
- **ens256** (host-only) : `172.16.249.128/24`

---

## Diagnostic – état de départ de Windows 11

> [!failure] `ipconfig` : Windows a 2 cartes réseau
> ![[tp2-windows-ipconfig-avant.png]]

- **Ethernet0** : NAT, passerelle `172.16.134.2`, correct
- **Ethernet1** : `172.16.249.128` → **host-only**, à supprimer
- Mêmes adresses que Debian : **conflit d'adresses IP**

---

## Correction Windows 11 – NAT uniquement

VM éteinte → **VM → Settings**

1. Sélectionner **Network Adapter 2** → **Remove**
2. **Network Adapter** → **NAT**, **Connected** coché
3. **Advanced… → Generate** : nouvelle adresse MAC, donc nouvelle IP

Autoriser le ping entrant (`cmd` **administrateur**) :

```cmd
netsh advfirewall firewall add rule name="Autoriser Ping" protocol=icmpv4:8,any dir=in action=allow
```

---

## Vérification Windows 11

```cmd
ipconfig /renew
ipconfig
```

Attendu : **une seule carte**, Ethernet0 en `172.16.134.…`, **différente de 172.16.134.134**

> [!success] `ipconfig` sur Windows 11 après correction
> ![[tp2-windows-ipconfig-apres.png]]

---

## Ping Debian → Windows 11

Les deux machines sont sur **VMnet8 (NAT)** :

```bash
ping -c 4 172.16.134.…
```

Attendu : `4 packets transmitted, 4 received, 0% packet loss`

> [!success] Ping réussi depuis Debian
> ![[tp2-ping-debian-windows.png]]

---

## Ping Windows 11 → Debian

On vise l'IP **NAT** de Debian (`ens160`) :

```cmd
ping 172.16.134.134
```

Attendu : `envoyés = 4, reçus = 4, perdus = 0`

> [!success] Ping réussi depuis Windows 11
> ![[tp2-ping-windows-debian.png]]

> [!warning] À savoir
> `172.16.249.128` (host-only de Debian) **ne répond pas** depuis Windows : Windows n'est pas sur VMnet1. C'est voulu.

---

## Bonus – Tester le réseau host-only

Depuis l'**hôte Ubuntu** :

```bash
ping -c 4 172.16.249.128
```

L'hôte est sur VMnet1 : il joint Debian par le réseau privé.

> [!success] Ping hôte → Debian via host-only
> ![[tp2-ping-hote-debian.png]]

---

## Rôle de chaque interface

| Interface | Réseau | Rôle |
| --- | --- | --- |
| Debian **ens160** | NAT | Accès Internet (mises à jour `apt`) + service rendu au client Windows 11 |
| Debian **ens256** | Host-only | Réseau d'**administration** privé : l'hôte gère le serveur (SSH) sans exposition à Internet |
| Windows 11 **Ethernet0** | NAT | Accès Internet + accès au serveur Debian |

---

## Pourquoi deux interfaces sur le serveur ?

- **Séparer les usages** : trafic « service » d'un côté, administration de l'autre
- **Sécurité** : le réseau host-only est isolé, rien de l'extérieur ne l'atteint
- **Accès de secours** : si le NAT tombe, l'hôte garde la main sur le serveur

C'est le principe du réseau d'administration séparé, utilisé en entreprise.

---

## Bilan

| Test | Résultat |
| --- | --- |
| Debian → Windows 11 (NAT) | Réussi |
| Windows 11 → Debian (NAT) | Réussi après la règle ICMP |
| Hôte → Debian (host-only) | Réussi |
| Windows 11 → Debian (host-only) | Échec normal : réseaux séparés |

Problèmes corrigés :
- **Debian** : un profil NetworkManager par carte
- **Windows** : carte host-only retirée, conflit d'IP supprimé

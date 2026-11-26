# TP Réseau VMware
## Debian serveur + Windows 11 client

Réseau de test dans VMware Workstation Pro
Hôte : Ubuntu

---

## Objectifs

- VM **Debian** (serveur) avec **2 interfaces** : NAT + host-only
- VM **Windows 11** (client) en **NAT**
- **Ping mutuel** entre les deux systèmes
- **Topologie** documentée + rôle de chaque interface

---

## Les réseaux virtuels de VMware

| Réseau | Type | Ce qu'il permet |
| --- | --- | --- |
| **VMnet8** | NAT | Accès Internet via l'hôte + communication entre VM du même réseau |
| **VMnet1** | Host-only | Réseau privé **hôte ↔ VM** uniquement, sans Internet |

Voir les plages d'adresses : `sudo vmware-netcfg` sur Ubuntu (Virtual Network Editor)

> [!info] Capture 1 – Virtual Network Editor (VMnet1 et VMnet8 avec leurs sous-réseaux)
> ![[tp2-capture-01.png]]

---

## Topologie du réseau

```mermaid
flowchart TB
    INT((Internet))
    HOST["Hôte Ubuntu<br/>vmnet8 : 172.16.134.1/24<br/>vmnet1 : 172.16.249.1/24"]
    NAT["VMnet8 – NAT<br/>192.168.X.0/24<br/>passerelle .2"]
    HO["VMnet1 – Host-only<br/>72.16.249.128/24"]
    DEB["Debian 13 – serveur<br/>ens160 : NAT<br/>ens256 : host-only"]
    WIN["Windows 11 – client<br/>Ethernet0 : NAT"]

    INT --- NAT
    NAT --- HOST
    NAT --- DEB
    NAT --- WIN
    HO --- HOST
    HO --- DEB
```

---

## Plan d'adressage 

| Machine     | Interface | Réseau    | Adresse IP      |
| ----------- | --------- | --------- | --------------- |
| Hôte Ubuntu | vmnet8    | NAT       | 172.16.134.1/24 |
| Hôte Ubuntu | vmnet1    | Host-only | 172.16.249.1/24 |
| Debian      | ens160    | NAT       | 192.168.X.…     |
| Debian      | ens256    | Host-only | 192.168.Y.…     |
| Windows 11  | Ethernet0 | NAT       | 192.168.X.…     |

Passerelle NAT : `192.168.X.2` (fournie par VMware)

---

## Étape 1 – Ajouter la 2ᵉ carte à Debian

VM éteinte → **VM → Settings → Add… → Network Adapter**

- Carte 1 : **NAT**
- Carte 2 : **Host-only**
- Cocher **Connect at power on**

> [!info] Capture 2 – Paramètres de la VM Debian avec les 2 cartes réseau
> ![[tp2-capture-02.png]]

---

## Étape 2 – Activer les 2 interfaces sur Debian

Repérer les noms des interfaces :

```bash
ip -br a
```

Si une interface est `DOWN`, ajouter dans `/etc/network/interfaces` :

```
auto ens36
iface ens36 inet dhcp
```

Puis : `sudo systemctl restart networking`

---

## Étape 2 (suite) – Vérification Debian

```bash
ip -br a
```

Attendu : **ens33** en `192.168.X.…` et **ens36** en `192.168.Y.…`, toutes les deux `UP`

> [!info] Capture 3 – `ip -br a` sur Debian, les 2 adresses visibles
> ![[tp2-capture-03.png]]

> [!tip] Remarque
> Avec un bureau (NetworkManager), la 2ᵉ interface prend souvent son IP toute seule : `nmcli device status` pour vérifier.

---

## Étape 3 – Configurer Windows 11

1. VM → Settings → Network Adapter → **NAT**
2. Dans `cmd` : `ipconfig` → relever l'**Adresse IPv4**
3. Autoriser le ping entrant (`cmd` **administrateur**) :

```cmd
netsh advfirewall firewall add rule name="Autoriser Ping" protocol=icmpv4:8,any dir=in action=allow
```

> [!info] Capture 4 – `ipconfig` sur Windows 11 + règle `netsh` « Ok. »
> ![[tp2-capture-04.png]]

---

## Étape 4 – Ping Debian → Windows 11

Les deux machines sont sur **VMnet8 (NAT)** : elles se joignent par ce réseau.

```bash
ping -c 4 <IP Windows>
```

Attendu : `4 packets transmitted, 4 received, 0% packet loss`

> [!success] Capture 5 – Ping réussi depuis Debian
> ![[tp2-capture-05.png]]

---

## Étape 5 – Ping Windows 11 → Debian

On vise l'IP **NAT** de Debian (`ens33`) :

```cmd
ping <IP ens33 Debian>
```

Attendu : `envoyés = 4, reçus = 4, perdus = 0`

> [!success] Capture 6 – Ping réussi depuis Windows 11
> ![[tp2-capture-06.png]]

> [!warning] Attention
> L'IP **host-only** de Debian (`ens36`) **ne répond pas** depuis Windows : Windows n'est pas sur VMnet1. C'est normal.

---

## Bonus – Tester le réseau host-only

Depuis l'**hôte Ubuntu**, vers l'IP host-only de Debian :

```bash
ping -c 4 <IP ens36 Debian>
```

Ça marche : l'hôte est sur VMnet1 (interface `vmnet1`)

> [!success] Capture 7 – Ping hôte → Debian via host-only
> ![[tp2-capture-07.png]]

---

## Rôle de chaque interface

| Interface | Réseau | Rôle |
| --- | --- | --- |
| Debian **ens33** | NAT | Accès Internet (mises à jour `apt`) + service rendu aux clients comme Windows 11 |
| Debian **ens36** | Host-only | Réseau d'**administration** privé : l'hôte gère le serveur (SSH) sans exposition à Internet |
| Windows 11 **Ethernet0** | NAT | Accès Internet + accès au serveur Debian |

---

## Pourquoi deux interfaces sur le serveur ?

- **Séparer les usages** : trafic « service » d'un côté, administration de l'autre
- **Sécurité** : le réseau host-only est isolé, rien de l'extérieur ne peut l'atteindre
- **Fiabilité** : si le NAT tombe, l'hôte garde un accès au serveur

C'est le principe d'un réseau d'administration séparé, utilisé en entreprise.

---

## Bilan

| Test | Résultat |
| --- | --- |
| Debian → Windows 11 (NAT) | Réussi |
| Windows 11 → Debian (NAT) | Réussi après la règle ICMP |
| Hôte → Debian (host-only) | Réussi |
| Windows 11 → Debian (host-only) | Échec normal : réseaux séparés |

Le serveur Debian est joignable par le client **et** administrable par l'hôte sur un réseau isolé.

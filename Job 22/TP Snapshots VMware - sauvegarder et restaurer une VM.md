# TP Snapshots – Sauvegarder et restaurer une machine virtuelle

## Ce qu'on va faire

Sur **chaque VM** (Debian et Windows 11), on va :

1. prendre un **snapshot**, c'est-à-dire une « photo » de la VM ;
2. **casser volontairement** quelque chose : supprimer un utilisateur ou un fichier système ;
3. vérifier que c'est bien cassé ;
4. **restaurer** le snapshot ;
5. vérifier que tout est **revenu comme avant**.

---

## C'est quoi, un snapshot ?

Un **snapshot** (en français : *instantané*), c'est une **photo de la machine virtuelle à un moment précis**. Il enregistre l'état du disque, et en option ce qui est ouvert en mémoire.

> [!tip] Pour bien comprendre
> C'est comme le **point de sauvegarde d'un jeu vidéo** : avant un passage difficile, tu sauvegardes. Si tu perds, tu recharges la sauvegarde et tu reviens **exactement** au même endroit.

On peut donc tout casser dans la VM : en restaurant le snapshot, on revient en quelques secondes à l'état de la photo.

```mermaid
flowchart LR
    A["VM en bon état"] --> B["Snapshot<br/>(la photo)"]
    B --> C["Modification<br/>on supprime un utilisateur<br/>ou un fichier"]
    C --> D["VM cassée"]
    D -- "Restaurer le snapshot" --> E["VM revenue<br/>à l'état de la photo"]
```

---

## Les mots à connaître

| Mot | Ce qu'il veut dire |
| --- | --- |
| **Snapshot** | Photo de la VM à un instant donné |
| **Take Snapshot** | Prendre la photo |
| **Revert to Snapshot** | Revenir à la photo, c'est-à-dire **restaurer** |
| **Snapshot Manager** | Fenêtre qui montre toutes les photos d'une VM |
| **Delete Snapshot** | Supprimer une photo (la VM, elle, n'est **pas** supprimée) |

Tout se trouve dans VMware, dans le menu **VM → Snapshot**.

---

# Partie A – VM Debian

## A1 – Préparer : créer un utilisateur de test

On va supprimer un **utilisateur**. Pour ne pas toucher à notre compte `chris`, on crée d'abord un utilisateur de test, **`eleve`**.

Dans le terminal de Debian, passer en **root** (l'administrateur) :

```bash
su -
```

Puis créer l'utilisateur :

```bash
adduser eleve
```

Debian demande un **mot de passe** (à taper deux fois), puis quelques informations : on peut appuyer sur **Entrée** à chaque fois pour les laisser vides.

> [!info] Capture 1 – Création de l'utilisateur `eleve`
> ![[tp7-capture-01.png]]

---

## A2 – Vérifier que l'utilisateur existe

```bash
id eleve
ls /home
```

- **`id eleve`** affiche les informations de l'utilisateur : son numéro (`uid`) et ses groupes.
- **`ls /home`** liste les dossiers personnels : on doit voir **`chris`** et **`eleve`**.

> [!info] Capture 2 – L'utilisateur `eleve` existe
> ![[tp7-capture-02.png]]

---

## A3 – Prendre le snapshot de Debian

1. **Éteindre** la VM Debian proprement :
   ```bash
   poweroff
   ```
2. Dans VMware, sélectionner la VM Debian.
3. Menu **VM → Snapshot → Take Snapshot…**
4. Nom : **`Avant modification`**
5. Description : `Debian OK, utilisateur eleve present`
6. Cliquer sur **Take Snapshot**.

> [!info] Capture 3 – Fenêtre « Take Snapshot » remplie
> ![[tp7-capture-03.png]]

> [!note] Pourquoi éteindre la VM avant ?
> On peut prendre un snapshot avec la VM allumée, mais VMware doit alors aussi enregistrer toute la mémoire : c'est plus long et ça prend plus de place. VM éteinte, c'est plus simple et plus rapide.

---

## A4 – Casser volontairement : supprimer l'utilisateur

Rallumer la VM Debian, ouvrir un terminal, puis :

```bash
su -
deluser --remove-home eleve
```

- **`deluser`** supprime l'utilisateur ;
- **`--remove-home`** supprime aussi son dossier personnel `/home/eleve`.

> [!info] Capture 4 – Suppression de l'utilisateur
> ![[tp7-capture-04.png]]

---

## A5 – Vérifier que c'est cassé

```bash
id eleve
ls /home
```

Résultat attendu :

- `id eleve` répond **`id: 'eleve': no such user`** (l'utilisateur n'existe plus) ;
- `ls /home` ne montre **plus que `chris`**.

> [!failure] Capture 5 – L'utilisateur `eleve` n'existe plus
> ![[tp7-capture-05.png]]

---

## A6 – Restaurer le snapshot de Debian

1. Dans VMware, menu **VM → Snapshot → Revert to Snapshot: Avant modification**.
2. VMware demande de confirmer : cliquer sur **Yes**.

La VM revient **instantanément** à l'état de la photo : elle est éteinte, puisqu'on avait pris le snapshot VM éteinte.

> [!info] Capture 6 – Confirmation « Revert to Snapshot »
> ![[tp7-capture-06.png]]

> [!warning] Attention
> Tout ce qui a été fait **après** le snapshot est **perdu** : fichiers créés, réglages modifiés… C'est le principe : on revient en arrière dans le temps.

---

## A7 – Vérifier que tout est revenu

Rallumer la VM Debian, puis :

```bash
id eleve
ls /home
```

Résultat attendu : **`eleve` est de retour**, avec son dossier `/home/eleve`.

> [!success] Capture 7 – L'utilisateur `eleve` est restauré
> ![[tp7-capture-07.png]]

---

# Partie B – VM Windows 11

## B1 – Repérer le fichier système qu'on va supprimer

On va supprimer le fichier **`hosts`**. C'est un vrai fichier système de Windows : il sert à associer des **noms** à des **adresses IP**, comme un petit annuaire. Au TP Apache, on y a ajouté `tp-christophe.local`.

Ouvrir **PowerShell en administrateur** : clic droit sur le menu Démarrer → **Terminal (administrateur)**.

```powershell
Get-Content C:\Windows\System32\drivers\etc\hosts
```

**`Get-Content`** affiche le contenu d'un fichier. On voit le fichier, avec la ligne `172.16.134.134   tp-christophe.local` à la fin.

> [!info] Capture 8 – Le fichier hosts existe
> ![[tp7-capture-08.png]]

---

## B2 – Prendre le snapshot de Windows

1. **Éteindre** Windows : Démarrer → Marche/Arrêt → **Arrêter**.
2. Dans VMware, sélectionner la VM Windows 11.
3. Menu **VM → Snapshot → Take Snapshot…**
4. Nom : **`Avant modification`**
5. Description : `Windows OK, fichier hosts present`
6. Cliquer sur **Take Snapshot**.

> [!info] Capture 9 – Snapshot de la VM Windows
> ![[tp7-capture-09.png]]

---

## B3 – Casser volontairement : supprimer le fichier hosts

Rallumer Windows, ouvrir **PowerShell en administrateur**, puis :

```powershell
Remove-Item C:\Windows\System32\drivers\etc\hosts
```

**`Remove-Item`** supprime un fichier.

---

## B4 – Vérifier que c'est cassé

```powershell
Get-Content C:\Windows\System32\drivers\etc\hosts
```

Résultat attendu : une erreur en rouge, **« Impossible de trouver le chemin d'accès… car il n'existe pas »**.

> [!failure] Capture 10 – Le fichier hosts a disparu
> ![[tp7-capture-10.png]]

> [!tip] Conséquence visible (si la VM Debian est allumée)
> Dans Edge, `http://tp-christophe.local` **ne fonctionne plus** : Windows ne sait plus à quelle IP correspond ce nom.

---

## B5 – Restaurer le snapshot de Windows

1. Dans VMware, menu **VM → Snapshot → Revert to Snapshot: Avant modification**.
2. Confirmer avec **Yes**.

> [!info] Capture 11 – Restauration du snapshot Windows
> ![[tp7-capture-11.png]]

---

## B6 – Vérifier que tout est revenu

Rallumer Windows, puis dans PowerShell :

```powershell
Get-Content C:\Windows\System32\drivers\etc\hosts
```

Résultat attendu : le fichier est **de retour**, avec la ligne `tp-christophe.local`.

> [!success] Capture 12 – Le fichier hosts est restauré
> ![[tp7-capture-12.png]]

---

# Partie C – Le gestionnaire de snapshots

Menu **VM → Snapshot → Snapshot Manager**.

On y voit une **frise** :

- le point de départ de la VM ;
- la photo **« Avant modification »** ;
- **« You Are Here »** : l'endroit où se trouve la VM maintenant.

Depuis cette fenêtre, on peut :

- **Take Snapshot** : prendre une nouvelle photo ;
- **Go To** : revenir à une photo ;
- **Delete** : supprimer une photo dont on n'a plus besoin.

> [!info] Capture 13 – Snapshot Manager de la VM Debian
> ![[tp7-capture-13.png]]

> [!info] Capture 14 – Snapshot Manager de la VM Windows
> ![[tp7-capture-14.png]]

---

# Partie D – À quoi servent les snapshots ?

## L'intérêt des snapshots

| Intérêt | Exemple concret |
| --- | --- |
| **Tester sans risque** | On essaie une nouvelle configuration : si ça casse tout, on revient en arrière. |
| **Sécuriser une mise à jour** | Snapshot avant une grosse mise à jour de Windows ou de Debian : si elle pose problème, on annule. |
| **Réparer très vite** | Un fichier supprimé par erreur ? Retour à l'état d'avant en **quelques secondes**, au lieu de tout réinstaller. |
| **Apprendre et s'entraîner** | En TP, on peut faire des erreurs : on repart d'une machine propre à chaque fois. |
| **Repartir d'une base propre** | Un snapshot « VM toute neuve » permet de refaire un TP depuis le début. |
| **Garder plusieurs étapes** | Un snapshot à chaque étape importante : on peut revenir à n'importe laquelle. |

---

## Les limites : un snapshot n'est PAS une vraie sauvegarde

> [!warning] À retenir absolument
> - Le snapshot est stocké **sur le même ordinateur** que la VM. Si le disque dur de l'ordinateur tombe en panne, on perd **la VM et ses snapshots**.
> - Le snapshot **dépend du disque de la VM** : il ne fonctionne pas tout seul.
> - Plus on garde de snapshots, plus ils **prennent de place** et plus la VM peut **ralentir**.
>
> Pour une **vraie sauvegarde**, il faut **copier le dossier de la VM** sur un autre support : disque externe, serveur, cloud.

Bonne pratique : prendre un snapshot **juste avant** une modification, puis le **supprimer** quand tout fonctionne bien.

---

## Ce qu'il faut retenir

- Un **snapshot** = une **photo** de la VM à un instant précis.
- **Take Snapshot** pour prendre la photo, **Revert to Snapshot** pour revenir en arrière.
- Tout ce qui est fait **après** le snapshot est **perdu** quand on restaure.
- On prend un snapshot **avant** toute modification risquée.
- Un snapshot **ne remplace pas** une vraie sauvegarde sur un autre support.

---

## Bilan du TP

| Test | VM Debian | VM Windows 11 |
| --- | --- | --- |
| Snapshot « Avant modification » créé | Réussi | Réussi |
| Élément supprimé | Utilisateur `eleve` | Fichier système `hosts` |
| Suppression vérifiée | `no such user` | « Impossible de trouver le chemin » |
| Snapshot restauré | Réussi | Réussi |
| Élément de retour | `eleve` présent | `hosts` présent |

---
title: "Stockage distribué avec GlusterFS"
description: "Comprendre l'architecture de GlusterFS et déployer un cluster de stockage distribué et répliqué sous Debian."
show_toc: true
---

## 😎 Introduction

Dans un environnement informatique d'entreprise, la gestion du stockage est un enjeu stratégique.

Les infrastructures modernes nécessitent une solution qui soit à la fois **scalable**, **hautement disponible**, et capable de **répartir la charge sur plusieurs serveurs**.

**GlusterFS** est une réponse à ces besoins en permettant d'agréger les ressources de stockage locales de plusieurs serveurs en **un seul espace de stockage unifié et distribué**.

![](images/glusterfs-introduction.png)

## 🎯 Objectifs

- ✅ **Comprendre l'architecture de GlusterFS** et son fonctionnement en tant que solution de stockage distribué
- ✅ **Déployer un cluster GlusterFS** sur plusieurs serveurs Linux pour créer un espace de stockage **évolutif et hautement disponible**
- ✅ **Gérer les volumes GlusterFS**
- ✅ **Configurer un stockage répliqué** pour assurer une **tolérance aux pannes et une continuité de service**
- ✅ **Monter un volume GlusterFS sur un client Linux**
- ✅ **Tester la réplication des fichiers**
- ✅ **Vérifier la résilience du stockage**

## 📂 GlusterFS

### Présentation

[GlusterFS](https://fr.wikipedia.org/wiki/GlusterFS) (GNU Cluster File System) est un [système de fichiers distribué](https://fr.wikipedia.org/wiki/Syst%C3%A8me_de_fichiers_distribu%C3%A9) libre ([GPLv2](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html)) disponible sous GNU/Linux et BSD.

Il s'agit d'une plateforme de stockage définie par logiciel. GlusterFS peut être déployé sur du bare metal, des conteneurs, des machines virtuelles et même dans des environnements cloud.

Il est conçu pour agréger les ressources de stockage de plusieurs serveurs en **un seul espace de noms global**. Son objectif est de permettre une [**scalabilité horizontale**](https://fr.wiktionary.org/wiki/scalabilit%C3%A9) et **d’optimiser la gestion du stockage** en supprimant le besoin d’un serveur de stockage centralisé.

Contrairement à une approche de stockage centralisée (comme les NAS ou les SAN), qui nécessitent une machine dédiée au stockage, GlusterFS permet d'utiliser l’espace disque de chaque serveur pour former un **stockage unique et [distribué](https://fr.wikipedia.org/wiki/Syst%C3%A8me_de_fichiers_distribu%C3%A9)**.

L'architecture de GlusterFS repose sur un **ensemble de nœuds connectés en cluster**. Chaque nœud contribue à l’espace de stockage global, ce qui améliore la disponibilité et la tolérance aux pannes. GlusterFS repose donc sur une architecture **sans point unique de défaillance (SPOF)**.

La répartition des fichiers peut se faire selon **plusieurs modes**, permettant soit d’augmenter la capacité totale, soit d’assurer la redondance des données pour plus de sécurité.

Initialement créé par une entreprise indienne rachetée par **Red Hat** en 2011, le projet est aujourd'hui supporté par ce dernier.

Le projet GlusterFS est notamment utilisé dans des contextes comme l’**hébergement cloud**, le **stockage de machines virtuelles**, les **systèmes de fichiers partagés** ou encore les **systèmes Big Data**.

**Documentation officielle de GlusterFS** : [https://docs.gluster.org/en/latest/](https://docs.gluster.org/en/latest/)
{:.alert-info}

### Terminologie

GlusterFS repose sur une architecture modulaire qui se compose de plusieurs éléments fondamentaux.

Un **volume Gluster** est une collection de serveurs appartenant à un **Trusted Storage Pool**, c’est-à-dire un ensemble de nœuds interconnectés qui collaborent pour offrir un espace de stockage unifié.

Sur chaque serveur, un service de gestion appelé **glusterd** s’exécute pour superviser l’intégration des **bricks de stockage** dans l’ensemble du cluster.

Une **brick**, dans le contexte de GlusterFS, est une **unité de stockage qui correspond à un répertoire monté sur un serveur**.  
Ces bricks sont **regroupées dans des volumes**, qui constituent les unités de stockage accessibles par les clients.

Une fois monté sur un client (le **Gluster Client**), un volume GlusterFS est perçu comme un seul et unique espace de stockage, bien que ses données puissent être réparties sur plusieurs machines.

### Schéma de principe

![](images/schema-de-principe-glusterfs.png)

### Avantages

L'utilisation de GlusterFS présente plusieurs avantages :

- **Stockage distribué** : Les données sont réparties sur plusieurs nœuds pour optimiser l’espace et les performances.
- **Réplication** : Assure une **haute disponibilité** en créant plusieurs copies des données sur les différents nœuds.
- **Tolérance aux pannes** : En cas de panne d’un nœud, les données restent accessibles grâce à la réplication.
- **Scalabilité horizontale** : Ajoutez facilement de nouveaux serveurs au cluster pour augmenter la capacité de stockage.
- **Auto-réparation des fichiers** : Les fichiers corrompus ou manquants sont automatiquement restaurés à partir des copies répliquées.
- **Support multi-protocole** : Compatible avec **NFS**, **SMB** et **Object Storage** via des passerelles.
- **Performance optimisée** : Utilise le **hashing distributeur** pour répartir intelligemment les fichiers et réduire les conflits d’accès.
- **Gestion centralisée** : Une interface simple pour surveiller et configurer les clusters.
- **Open source et extensible** : Gratuit, avec une communauté active et de nombreux outils tiers pour l’intégrer à vos environnements.

### Cas d'utilisation

Pour que tu puisses apprécier les avantages d'utiliser un stockage distribué, on peut prendre un cas de figure que tu pourrais rencontrer en environnement professionnel : la mise en place d'un cluster d'hyperviseurs.

Dans un environnement de virtualisation d’entreprise, un des objectifs est d’assurer une **haute disponibilité des machines virtuelles** et de permettre une **scalabilité** de l’infrastructure.

On peut utiliser un serveur centralisé pour stocker les disques des machines virtuelles, comme une baie SAN ou un NAS. Cependant, cette approche crée un **point unique de défaillance**, ce qui peut entraîner une **indisponibilité totale des VMs** en cas de panne du stockage. De plus, cela nécessite de déployer une machine dédiée au stockage...

C’est là que les solutions de stockage distribué telles que **GlusterFS** entrent en jeu. Plutôt que de dépendre d’un unique serveur, tu peux **distribuer le stockage** sur plusieurs hyperviseurs en créant un **volume GlusterFS répliqué**.  
En gros, chaque hyperviseur stocke une copie des fichiers de tes VMs, et tout est **synchronisé en temps réel**.  
Résultat : si un hyperviseur plante, les autres peuvent toujours accéder aux fichiers sans interruption.

L'utilisation d'un stockage distribué permet aussi **d’ajouter facilement de nouveaux hyperviseurs** : il suffit d’intégrer leur stockage local au volume GlusterFS, sans nécessiter de matériel supplémentaire.

### Modes de fonctionnement

GlusterFS prend en charge différents types de volumes, chacun ayant des caractéristiques distinctes en matière de redondance et de distribution des données.  
Ces différents modes de fonctionnement permettent d'adapter le stockage aux besoins spécifiques d’une infrastructure.

Pour t'aider à comprendre ces types de volume, on peut établir certaines correspondances avec des niveaux de RAID, bien qu'il ne s'agisse pas d'équivalence directe.

#### Volumes distribués

![](images/volume-distribue.png)

Un volume distribué répartit les fichiers sur plusieurs bricks sans garantir de redondance, ce qui maximise la capacité totale tout en minimisant les coûts. Cependant, la perte d’un nœud entraîne la perte définitive des fichiers stockés sur ce dernier.

Il n'offre alors aucune redondance mais permet une grande évolutivité de l'espace de stockage. Il s'agit du mode par défaut.

##### Exemple

Si 3 serveurs ont chacun un disque de 2 To, la capacité utile totale sera de 6 To en se fiant au calcul suivant :

`<Taille utilisable> = <taille des bricks> X <nombre de bricks>`

Il peut être comparé à un RAID 0 (striping).

***Commande de création :***

```bash
gluster volume create NEW-VOLNAME [transport [tcp | rdma | tcp,rdma]] NEW-BRICK...
```

***Exemple :***

```bash
gluster volume create test-volume server1:/exp1 server2:/exp2 server3:/exp3 server4:/exp4
```

[Documentation GlusterFS : créer un volume distribué](https://docs.gluster.org/en/latest/Administrator-Guide/Setting-Up-Volumes/#creating-distributed-volumes)

#### Volume répliqué

![](images/volume-replique.png)

Un volume répliqué assure la duplication des données sur plusieurs bricks, ce qui améliore la tolérance aux pannes. Chaque fichier écrit sur le système est copié sur plusieurs nœuds, garantissant ainsi un accès continu aux données même en cas de défaillance d’une machine.

La redondance est maximale mais le nombre de disques n'apporte aucun gain d'espace.

##### Exemple

Si 3 serveurs ont chacun un disque de 2 To, la capacité utile totale sera de 2 To en se fiant au calcul suivant :

`<Taille utilisable> = <taille des bricks>`

Cela équivaut à un RAID 1 (mirroring).

***Commande de création :***

```bash
gluster volume create NEW-VOLNAME [replica COUNT] [transport [tcp |rdma | tcp,rdma]] NEW-BRICK...
```

***Exemple :***

```bash
gluster volume create test-volume replica 3 transport tcp server1:/exp1 server2:/exp2 server3:/exp3
```

[Documentation GlusterFS : créer un volume répliqué](https://docs.gluster.org/en/latest/Administrator-Guide/Setting-Up-Volumes/#creating-replicated-volumes)

#### Volume répliqué distribué

![](images/volume-replique-distribue.png)

Un volume distribué répliqué combine les avantages des deux types précédents en répartissant les fichiers sur des sous-ensembles de bricks répliquées. Cette approche est idéale pour les infrastructures nécessitant à la fois une scalabilité et une protection contre les pertes de données.

Dans ce mode, 4 pairs minimum sont nécessaires.

##### Exemple

Si 4 serveurs ont chacun un disque de 2 To, la capacité utile totale sera de 4 To en se fiant au calcul suivant :

`<Taille utilisable> = <taille des bricks> X (<nombre de bricks> / 2)`

Il peut être comparé à un RAID 10 (ou RAID 1+0).

***Commande de création :***

```bash
gluster volume create NEW-VOLNAME [replica COUNT] [transport [tcp | rdma | tcp,rdma]] NEW-BRICK...
```

***Exemple :***

```bash
gluster volume create test-volume replica 3 transport tcp server1:/exp1 server2:/exp2 server3:/exp3 server4:/exp4 server5:/exp5 server6:/exp6
```

[Documentation GlusterFS : créer un volume répliqué distribué](https://docs.gluster.org/en/latest/Administrator-Guide/Setting-Up-Volumes/#creating-distributed-replicated-volumes)

#### Volume dispersé

Un volume dispersé utilise les codes d’effacement pour optimiser la redondance tout en réduisant la quantité d’espace disque utilisé pour la protection des fichiers.

Le but de ce mode est de scinder les fichiers pour en disperser les fragments sur les bricks composant le volume.

Contrairement à une réplication classique où chaque copie occupe la même quantité d’espace que l’original, le volume dispersé permet de définir un certain nombre de bricks redondantes pour assurer la résilience du système.

Ceux-ci sont utilisés pour obtenir un niveau de fiabilité configurable avec un minimum de perte d'espace. Il est possible de définir le nombre de redondance tant qu'il est strictement inférieur au nombre de bricks divisé par 2.

##### Exemple

Si 3 serveurs ont chacun un disque de 2 To, la capacité utile totale sera de 4 To en se fiant au calcul suivant :

`<Taille utilisable> = <taille des bricks> X (<nombre de bricks> - <redondance>)`

Ce type de volume est similaire au RAID 5 ou RAID 6.

***Commande de création :***

```bash
gluster volume create test-volume [disperse [<COUNT>]] [disperse-data <COUNT>] [redundancy <COUNT>] [transport tcp | rdma | tcp,rdma] <NEW-BRICK>.
```

***Exemple :***

```bash
gluster volume create test-volume disperse 3 redundancy 1 server1:/exp1 server2:/exp2 server3:/exp3
```

[Documentation GlusterFS : créer un volume dispersé](https://docs.gluster.org/en/latest/Administrator-Guide/Setting-Up-Volumes/#creating-dispersed-volumes)

#### Volume dispersé distribué

Enfin, un volume distribué dispersé applique le même principe que le volume dispersé, mais en répartissant les données sur plusieurs ensembles de bricks dispersées. Ce mode est particulièrement utile pour les infrastructures nécessitant une grande scalabilité et un faible coût de stockage.

Les volumes dispersés distribués sont équivalents aux volumes répliqués distribués, mais ils utilisent des sous-volumes dispersés au lieu de volumes répliqués. Le nombre de bricks doit être un multiple du premier sous-volume. Un minimum de 6 pairs est exigé dans ce mode.

Son objectif est de faire évoluer facilement la taille du volume et de répartir la charge sur plusieurs bricks.

##### Exemple

Si 6 serveurs ont chacun un disque de 2 To, la capacité utile totale sera de 5 To en se fiant au calcul suivant :

`<Taille utilisable> = (<taille des bricks> X (<nombre de bricks> - <redondance>)) / 2`

Le volume dispersé distribué peut être vu comme une version distribuée et plus flexible du RAID 6.

***Commande de création :***

```bash
gluster volume create [disperse [<COUNT>]] [disperse-data <COUNT>] [redundancy <COUNT>] [transport tcp | rdma | tcp,rdma] <NEW-BRICK>
```

***Exemple :***

```bash
gluster volume create test-volume disperse 3 redundancy 1 server1:/exp1 server2:/exp2 server3:/exp3 server4:/exp4 server5:/exp5 server6:/exp6
```

[Documentation GlusterFS : créer un volume dispersé distribué](https://docs.gluster.org/en/latest/Administrator-Guide/Setting-Up-Volumes/#creating-distributed-dispersed-volumes)

### Les ports

Comme mentionné précédemment, les nœuds ont besoin d'échanger des informations entre eux. Il en va de même pour les clients qui doivent accéder au stockage. Il est alors nécessaire de s'assurer que certains ports sont ouverts :

- **24007**-**24008 TCP** : Gluster daemon and management
- Puis **un port par brick en partant du port 49152 TCP** (par exemple, si tu as cinq bricks, tu dois ouvrir les ports 49152 à 49156). La plage des ports pour les bricks peut être définie dans le fichier de configuration `/etc/glusterfs/glusterd.vol`.

```bash
wilder@GlusterFSNode1:~$ cat /etc/glusterfs/glusterd.vol
volume management
    type mgmt/glusterd
    option working-directory /var/lib/glusterd
    option transport-type socket
    option transport.socket.keepalive-time 10
    option transport.socket.keepalive-interval 2
    option transport.socket.read-fail-log off
    option transport.socket.listen-port 24007
    option ping-timeout 0
    option event-threads 1
#   option lock-timer 180
#   option transport.address-family inet6
#   option base-port 49152
    option max-port  60999
end-volume
```

## 🔬 Choses à savoir sur GlusterFS

Avant de déployer un cluster de stockage distribué avec **GlusterFS**, il est important de comprendre certains concepts clés pour éviter les erreurs courantes et assurer un fonctionnement optimal.

- Le répertoire de la brick **doit être vide avant la création du volume**, sinon GlusterFS peut refuser de l'utiliser et cela peut aussi amener à des comportements inattendus.

- Le trafic entre les nœuds du cluster n'est pas chiffré par défaut. Cela signifie qu'une personne malveillante qui intercepte les échanges réseau pourrait **analyser les fichiers transmis entre les serveurs**.  
  Dans un environnement de production, il est **fortement recommandé** d'exécuter GlusterFS sur un **réseau isolé** pour éviter tout risque de compromission des données.  
  Deux solutions sont utilisées :
  1. **Créer un réseau privé dédié** pour GlusterFS, isolé du trafic public.
  2. **Utiliser un tunnel VPN** entre les nœuds pour **chiffrer les communications** (ex. WireGuard, OpenVPN, IPSec).

- Pas d'écriture directe sur une brick ! Une erreur courante est d'essayer d'accéder aux fichiers d'un **volume GlusterFS directement sur un nœud du cluster**, en manipulant les données **directement dans le répertoire de la brick**. Ceci est une mauvaise pratique et peut casser la cohérence du volume !  
  La bonne méthode : utiliser un client GlusterFS.  
  Pour accéder à un volume GlusterFS, il faut **le monter sur un client** et **écrire dans le point de montage**, et non dans le répertoire de la brick. Le client peut être installé sur les nœuds du cluster afin d'y accéder directement depuis les nœuds eux-mêmes.

## 🔨 Mise en œuvre

### Les prérequis

L’installation de GlusterFS nécessite plusieurs prérequis.

- GlusterFS nécessite un nombre impair de nœuds pour éviter les problèmes de split-brain. Cela fonctionne avec 2 nœuds, mais ce n'est pas recommandé.
- Chaque machine doit avoir une connectivité réseau fiable avec les autres membres du cluster car il est assez sensible à la latence du réseau.
- Pour assurer des performances optimales, il est préférable d’avoir des nœuds aux caractéristiques matérielles homogènes.

### Les étapes

L’installation se fait en plusieurs étapes.

=> ✨ Tout d’abord, le **service GlusterFS** est installé et activé sur chaque nœud.

=> ✨ Une fois cela fait, il est recommandé de configurer la **résolution des noms** pour que chaque serveur puisse communiquer avec les autres via leur hostname.

=> ✨ La configuration du cluster débute par **l’intégration des nœuds dans le Trusted Storage Pool**. Un premier serveur est utilisé pour envoyer des requêtes d’ajout aux autres machines, leur permettant ainsi de rejoindre le cluster. Ce nœud sera considéré comme le **maître** dans cette procédure.

=> ✨ Une fois le cluster formé, un **volume** peut être créé en spécifiant le **type de stockage souhaité** et en indiquant les bricks impliquées.

=> ✨ Après la création du volume, il est nécessaire de l’**activer** pour qu’il soit accessible par les clients.

=> ✨ En parlant de client, tu peux accéder aux volumes Gluster de plusieurs manières :

- La méthode **Gluster Native Client** : utilisation du paquet GlusterFS-client sur des clients GNU/Linux.
- Une autre option consiste à utiliser **NFS v3** pour accéder aux volumes Gluster depuis des clients GNU/Linux, FreeBSD, macOS, Windows (Workstation et Server).
- Tu peux aussi accéder aux volumes via **CIFS** si tu utilises Windows.

---

### Installation et Configuration d’un Cluster GlusterFS

Dans cet exemple, nous allons déployer un cluster **GlusterFS à 3 nœuds** sous **Debian 12**.

#### Prérequis techniques

Avant d’installer GlusterFS, voici les conditions requises :

- **Trois serveurs Debian 12** avec des adresses IP fixes (3 serveurs au moins, pour éviter les conflits de fichiers et résoudre les problèmes de **split-brain** (décalage entre les copies répliquées).)
- Une machine Debian 12 qui fait office de **client GlusterFS**
- **Accès SSH root** sur chaque machine
- **Un disque dédié au stockage** sur chaque serveur (exemple : `/dev/sdb`)

![](images/architecture-cluster-glusterfs-3-noeuds.png)

---

#### Mise à jour et installation de GlusterFS

✨ Sur **chaque nœud**, lance les commandes suivantes :

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y glusterfs-server
sudo systemctl enable --now glusterd
sudo systemctl status glusterd
```

✨ Vérifie que le service GlusterFS est bien actif avec la commande suivante :

```bash
sudo gluster --version
```

#### Ajout des entrées DNS

Il est conseillé d’ajouter les noms de chaque serveur dans `/etc/hosts` pour faciliter la communication.  
Dans cet exemple, les noms des nœuds sont `node1`, `node2` et `node3`. Modifie ces valeurs pour qu'elles correspondent au nom de tes machines.

```bash
echo "10.10.10.221 node1" | sudo tee -a /etc/hosts
echo "10.10.10.222 node2" | sudo tee -a /etc/hosts
echo "10.10.10.223 node3" | sudo tee -a /etc/hosts
```

Ces commandes sont à exécuter sur chaque nœud.

#### Formation du cluster

✨ Depuis **node1**, ajoute les autres nœuds au **Trusted Storage Pool** :

```bash
wilder@GlusterFSNode1:~$ sudo gluster peer probe node2
peer probe: success
wilder@GlusterFSNode1:~$ sudo gluster peer probe node3
peer probe: success
```

✨ Vérifie que les nœuds sont bien intégrés :

```bash
wilder@GlusterFSNode1:~$ sudo gluster peer status
Number of Peers: 2

Hostname: node2
Uuid: 0ed9980c-8b9e-4159-b8cb-b46c6d36c52d
State: Peer in Cluster (Connected)

Hostname: node3
Uuid: 4e4a5150-69ea-48f4-9646-35e3101c35e8
State: Peer in Cluster (Connected)
```

✨ Il est possible de lister les pairs du pool avec la commande :

```bash
wilder@GlusterFSNode1:~$ sudo gluster pool list
UUID					                Hostname 	State
0ed9980c-8b9e-4159-b8cb-b46c6d36c52d	node2    	Connected
4e4a5150-69ea-48f4-9646-35e3101c35e8	node3    	Connected
85521897-d4af-4788-9e7f-f716c345702f	localhost	Connected
```

Tu peux effectuer cette commande sur n'importe quel nœud.

---

### Répertoires (Bricks)

Sur chacun de nos 3 serveurs, nous avons installé un nouveau disque, identifié par `/dev/sdb`.

✨ Sur chacun des nœuds, crée une partition sur le disque `sdb`. On va utiliser **cfdisk** :

```bash
wilder@GlusterFSNode1:~$ lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   32G  0 disk
├─sda1   8:1    0   31G  0 part /
├─sda2   8:2    0    1K  0 part
└─sda5   8:5    0  975M  0 part [SWAP]
sdb      8:16   0   10G  0 disk
sr0     11:0    1  629M  0 rom
```

✨ Ouvre `cfdisk` :

```bash
wilder@GlusterFSNode1:~$ sudo cfdisk /dev/sdb
```

✨ Dans le menu :

1. Sélectionne **GPT**
2. Sélectionne **New** pour créer une partition.
3. Laisse tout l’espace disponible.
4. Sélectionne **Write** pour enregistrer les changements.
5. Quitte en sélectionnant **Quit**.

✨ Résultat :

```text
wilder@GlusterFSNode1:~$ lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   32G  0 disk
├─sda1   8:1    0   31G  0 part /
├─sda2   8:2    0    1K  0 part
└─sda5   8:5    0  975M  0 part [SWAP]
sdb      8:16   0   10G  0 disk
└─sdb1   8:17   0   10G  0 part
sr0     11:0    1  629M  0 rom
```

```text
wilder@GlusterFSNode2:~$ lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   32G  0 disk
├─sda1   8:1    0   31G  0 part /
├─sda2   8:2    0    1K  0 part
└─sda5   8:5    0  975M  0 part [SWAP]
sdb      8:16   0   10G  0 disk
└─sdb1   8:17   0   10G  0 part
sr0     11:0    1  629M  0 rom
```

```text
wilder@GlusterFSNode3:~$ lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   32G  0 disk
├─sda1   8:1    0   31G  0 part /
├─sda2   8:2    0    1K  0 part
└─sda5   8:5    0  975M  0 part [SWAP]
sdb      8:16   0   10G  0 disk
└─sdb1   8:17   0   10G  0 part
sr0     11:0    1  629M  0 rom
```

✨ Formate la nouvelle partition en XFS :

```bash
wilder@GlusterFSNode1:~$ sudo mkfs.xfs -i size=512 /dev/sdb1
meta-data=/dev/sdb1              isize=512    agcount=4, agsize=655232 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=1, sparse=1, rmapbt=0
         =                       reflink=1    bigtime=1 inobtcount=1 nrext64=0
data     =                       bsize=4096   blocks=2620928, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
log      =internal log           bsize=4096   blocks=16384, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
Discarding blocks...Done.
```

✨ Monte-la sur un répertoire, que tu crées au passage :

```bash
wilder@GlusterFSNode1:~$ sudo mkdir -p /data/brick1
wilder@GlusterFSNode1:~$ sudo mount /dev/sdb1 /data/brick1
```

✨ Vérifie ton point de montage :

```bash
wilder@GlusterFSNode1:~$ df -Th | grep sdb1
/dev/sdb1        xfs         10G    104M  9,9G   2% /data/brick1
```

✨ Ajoute l’entrée dans `/etc/fstab` pour un montage automatique :

```bash
wilder@GlusterFSNode1:~$ echo "/dev/sdb1 /data/brick1 xfs defaults 0 0" | sudo tee -a /etc/fstab
/dev/sdb1 /data/brick1 xfs defaults 0 0
```

✨ Vérifie ton fichier `fstab` :

```bash
wilder@GlusterFSNode1:~$ cat /etc/fstab | grep sdb1
/dev/sdb1 /data/brick1 xfs defaults 0 0
```

N'oublie pas de réaliser la même procédure sur chacun de tes nœuds !
{:.alert-warning}

Maintenant on dispose d'un répertoire sur chaque nœud, qui seront nos bricks.

---

#### Création d’un Volume répliqué GlusterFS

Un volume est une **agrégation de bricks** formant l’espace partagé.

Dans notre cas, les bricks de chaque nœud sont simplement le point de montage `/data/brick1`.

Dans cet exemple, nous allons créer un **volume répliqué** pour garantir une redondance des données sur **3 nœuds**.

On va initier le volume depuis le `node1`.

✨ Depuis **node1**, exécute la commande suivante :

```bash
wilder@GlusterFSNode1:~$ sudo gluster volume create gv0 replica 3 transport tcp node1:/data/brick1 node2:/data/brick1 node3:/data/brick1 force

volume create: gv0: success: please start the volume to access data
```

- **`gluster volume create`** → C’est la commande qui permet de créer un **nouveau volume GlusterFS**.
- **`gv0`** → C’est le **nom du volume** que l’on crée. Tu peux mettre un autre nom (`vol1`, `storage01`, etc.), mais ici, on utilise `gv0` pour "Gluster Volume 0".
- **`replica 3`** → Indique que ce volume est un **volume répliqué** avec **3 copies des données**. Cela signifie que chaque fichier stocké dans GlusterFS sera **répliqué sur les trois nœuds** pour assurer la redondance et la haute disponibilité.
- **`transport tcp`** → Spécifie que la communication entre les nœuds du cluster GlusterFS se fera via le **protocole TCP**. D’autres options comme `rdma` existent, mais `tcp` est le plus couramment utilisé.
- **`node1:/data/brick1 node2:/data/brick1 node3:/data/brick1`**
  - Définit les **bricks (`bricks`)** qui composent le volume.
  - Chaque brick correspond à un **répertoire monté sur un nœud du cluster**.
  - Ici, chaque serveur (**node1, node2, node3**) utilise le répertoire **`/data/brick1`** comme unité de stockage pour GlusterFS.
  - Ces répertoires doivent exister **et être vides** avant d’exécuter la commande.
- **`force`** → Cette option permet de **forcer la création du volume**, même si certaines conditions ne sont pas remplies (par exemple, si les répertoires ne sont pas complètement vides).

✨ Démarre le volume :

```bash
wilder@GlusterFSNode1:~$ sudo gluster volume start gv0
volume start: gv0: success
```

✨ Vérifie l’état du volume :

```bash
wilder@GlusterFSNode1:~$ sudo gluster volume info

Volume Name: gv0
Type: Replicate
Volume ID: fa0f074d-6296-4a94-9256-dabf50c3cdf4
Status: Started
Snapshot Count: 0
Number of Bricks: 1 x 3 = 3
Transport-type: tcp
Bricks:
Brick1: node1:/data/brick1
Brick2: node2:/data/brick1
Brick3: node3:/data/brick1
Options Reconfigured:
cluster.granular-entry-heal: on
storage.fips-mode-rchecksum: on
transport.address-family: inet
nfs.disable: on
performance.client-io-threads: off
```

On vérifie que le volume est marqué **Started** sur la ligne **Status**.

Cette commande peut être lancée depuis n'importe quel nœud participant au cluster.

---

### Montage du Volume sur un Client Linux

[Documentation GlusterFS : installer le client sur une distribution Debian](https://docs.gluster.org/en/main/Administrator-Guide/Setting-Up-Clients/#installing-on-debian-based-distributions)

✨ Sur une machine Debian cliente, installe le paquet `glusterfs-client` :

```bash
wilder@GlusterFSClient:~$ sudo apt install -y glusterfs-client
```

✨ Afin de pouvoir joindre les nœuds du cluster via leur nom, on va rajouter les enregistrements dans le fichier `/etc/hosts` :

```bash
echo "10.10.10.221 node1" | sudo tee -a /etc/hosts
echo "10.10.10.222 node2" | sudo tee -a /etc/hosts
echo "10.10.10.223 node3" | sudo tee -a /etc/hosts
```

✨ Crée un point de montage et monte le volume :

```bash
wilder@GlusterFSClient:~$ sudo mkdir -p /mnt/glusterfs
wilder@GlusterFSClient:~$ sudo mount -t glusterfs node1:/gv0 /mnt/glusterfs
```

✨ Vérifie que le montage est bien effectué :

```bash
wilder@GlusterFSClient:~$ df -h | grep gluster
node1:/gv0          10G    206M  9,8G   3% /mnt/glusterfs
```

✨ Afin d'avoir un montage permanent, même en cas de redémarrage de la machine, déclare le montage dans `/etc/fstab` :

```bash
wilder@GlusterFSClient:~$ echo "node1:/gv0 /mnt/glusterfs glusterfs defaults,_netdev 0 0" | sudo tee -a /etc/fstab
node1:/gv0 /mnt/glusterfs glusterfs defaults,_netdev 0 0
```

✨ Recharge les points de montage :

```bash
wilder@GlusterFSClient:~$ sudo mount -a
```

✨ Vérifie les points de montage :

```bash
wilder@GlusterFSClient:~$ df -Th | grep node1
node1:/gv0       fuse.glusterfs    10G    206M  9,8G   3% /mnt/glusterfs
```

---

### Test d'écriture

✨ On va créer un fichier et voir ce qui se passe sur les nœuds :

```bash
wilder@GlusterFSClient:~$ sudo touch /mnt/glusterfs/test-file.txt
```

Pourquoi utiliser `sudo` ?  
Car nous avons créé le répertoire `/mnt/glusterfs` en utilisant la commande `sudo`, il appartient donc à l'utilisateur `root`.  
Depuis le client tu peux vérifier les droits de ce répertoire :

```bash
wilder@GlusterFSClient:~$ ls -l /mnt/
total 0
drwxr-xr-x 4 root root 116 19 févr. 11:29 glusterfs
```

Maintenant, connecte-toi sur **chaque nœud** de ton cluster (node1, node2, node3) et vérifie si le fichier et le dossier ont été répliqués.

✨ Sur chaque nœud, exécute :

```bash
ls -lah /data/brick1
```

![](images/fichier-replique-sur-les-noeuds.png)

Si tu as un **volume répliqué**, tu devrais voir le fichier `test-file.txt` sur **chaque nœud**.

---

### Vérification du Fonctionnement de la Réplication en Cas de Panne

Tu peux maintenant tester la **tolérance aux pannes** de ta solution.

✨ Éteins un nœud du cluster, par exemple `node2` :

```bash
wilder@GlusterFSNode2:~$ sudo shutdown -h now
```

✨ Depuis le client GlusterFS, crée un autre fichier :

```bash
wilder@GlusterFSClient:~$ sudo touch /mnt/glusterfs/test-after-failure.txt
```

✨ Le fichier est bien présent sur les 2 autres nœuds :

![](images/fichier-cree-pendant-la-panne.png)

✨ Redémarre node2.

✨ Vérifie si la réplication a bien fonctionné. Sur node2, exécute :

```bash
ls -lah /data/brick1
```

![](images/replication-apres-redemarrage-node2.png)

Tu devrais voir **`test-after-failure.txt`** qui a été répliqué automatiquement une fois le nœud revenu en ligne.

La donnée a bien été répliquée depuis le cluster GlusterFS.

## 📑 Commandes utiles

### Surveillance du Cluster

✨ Vérifie la santé du cluster :

```bash
sudo gluster volume status gv0
sudo gluster volume heal gv0 info
```

✨ Pour identifier d’éventuelles erreurs dans le cluster :

```bash
sudo gluster volume heal gv0 statistics
```

GlusterFS écrit son journal dans `/var/log/glusterfs/glusterd.log`.

### Supprimer un volume

✨ Afin de supprimer un volume, il est nécessaire de l'éteindre préalablement :

```bash
wilder@GlusterFSNode1:~$ sudo gluster volume stop gv0
Stopping volume will make its data inaccessible. Do you want to continue? (y/n) y
volume stop: gv0: success
```

✨ Ensuite, tu peux supprimer un volume en utilisant la commande `gluster volume delete` :

```bash
wilder@GlusterFSNode1:~$ sudo gluster volume delete gv0
Deleting volume will erase all information about the volume. Do you want to continue? (y/n) y
volume delete: gv0: success
```

`gluster volume delete` ne supprime pas les données du back-end :
{:.alert-warning}

```bash
wilder@GlusterFSNode1:~$ ls -l /data/brick1/
total 0
drwxr-xr-x 4 root root 95 19 févr. 10:46 gv0
```

Pour supprimer totalement les données des bricks, tu dois les supprimer manuellement :

```bash
wilder@GlusterFSNode1:~$ sudo rm -rf /data/brick1/gv0
```

### Gestion des Pannes

✨ Si un nœud tombe en panne et revient en ligne, il est nécessaire de relancer la synchronisation des fichiers répliqués :

```bash
sudo gluster volume heal gv0 full
```

### Ajout d’un Nouveau Nœud au Cluster

✨ Si l’espace de stockage devient insuffisant, on peut ajouter un nœud supplémentaire :

```bash
sudo gluster peer probe node4
sudo gluster volume add-brick gv0 node4:/data/brick1/gv0
```

### Remplacement d'un nœud

Dans le cas de la défaillance d'un des pairs, son remplacement s'effectue par l'ajout d'une nouvelle machine suivi du retrait de l'ancienne.

✨ Ajout d'une nouvelle machine :

```bash
gluster peer probe node4
```

✨ Récupération du nom de la brick à remplacer :

```bash
gluster volume info all
```

✨ Remplacement de la brick (penser à le faire pour tous les volumes la comprenant) :

```bash
gluster volume replace-brick volume1 node3:/srv/gluster/volume1 node4:/srv/gluster/volume1 commit force
```

✨ Suppression du pair de la grappe :

```bash
gluster peer detach node3
```

## ☝️ Résumé

GlusterFS est une solution puissante et flexible pour le stockage distribué en entreprise. Grâce à ses capacités de scalabilité et de haute disponibilité, il permet de garantir un stockage efficace et redondant, idéal pour les infrastructures de virtualisation, les plateformes web et les solutions de backup.  
Son intégration dans un cluster Linux est relativement simple et sa gestion peut être automatisée grâce à des scripts.

D'autres fonctionnalités permettent d'apporter plus de sécurité ou de fonctionnalités. Tu peux parcourir la documentation pour étudier les différentes configurations d'un stockage GlusterFS.

## 📝 Quiz

{% capture quiz_data %}
[{"question": "Quelle est la principale différence entre un volume GlusterFS et un NAS ?", "options": ["GlusterFS est basé sur un modèle distribué sans point unique de défaillance, tandis qu'un NAS repose sur un serveur centralisé.", "Un NAS offre les meilleures performances que GlusterFS en toutes circonstances.", "GlusterFS nécessite un matériel propriétaire pour fonctionner.", "GlusterFS n'est pas compatible avec les environnements cloud."], "correct": 0}, {"question": "Lors de la création d'un volume GlusterFS, pourquoi est-il impératif que les répertoires des bricks soient vides ?", "options": ["Parce que GlusterFS formate automatiquement ces répertoires avant utilisation.", "Pour éviter des conflits entre les fichiers existants et la gestion interne des métadonnées de GlusterFS.", "Car GlusterFS interdit d'utiliser un répertoire contenant des fichiers.", "Parce que les répertoires sont automatiquement recréés après la création du volume."], "correct": 1}, {"question": "Quelle commande permet d'ajouter un serveur au Trusted Storage Pool dans GlusterFS ?", "options": ["`gluster volume add-brick`", "`gluster peer probe <nom_du_serveur>`", "`gluster volume create <nom_du_volume> replica 3 <serveur1>:<brick1> <serveur2>:<brick2>`", "`gluster pool create <nom_du_cluster>`"], "correct": 1}, {"question": "Quel mode de volume GlusterFS utiliserais-tu pour optimiser la redondance des données en plus de l'espace disque utilisé ?", "options": ["Volume répliqué", "Volume distribué", "Volume dispersé", "Volume distribué répliqué"], "correct": 2}, {"question": "Que se passe-t-il lorsqu'un des nœuds d'un volume répliqué tombe en panne ?", "options": ["Le volume devient complètement inaccessible.", "Les données restent accessibles depuis les autres nœuds grâce à la réplication.", "Il faut recréer manuellement les fichiers perdus sur le nœud en panne.", "Les clients doivent redémarrer leur montage pour retrouver l'accès aux données."], "correct": 1}, {"question": "Sur un cluster GlusterFS en production, pourquoi est-il recommandé d'utiliser un réseau isolé ou un VPN pour les échanges entre nœuds ?", "options": ["Pour éviter la saturation du réseau principal et améliorer les performances.", "Parce que GlusterFS chiffre automatiquement tous les échanges entre les nœuds.", "Pour protéger les données en transit contre les interceptions malveillantes.", "Parce que GlusterFS impose cette configuration pour fonctionner."], "correct": [0, 2]}, {"question": "Quelle commande permet de vérifier l'état d'un volume GlusterFS ?", "options": ["`gluster volume info <nom_du_volume>`", "`gluster volume status <nom_du_volume>`", "`gluster peer status`", "`gluster volume check <nom_du_volume>`"], "correct": 1}, {"question": "Pourquoi est-il déconseillé d'écrire directement dans le répertoire d'une brick GlusterFS ?", "options": ["Cela peut corrompre les métadonnées et casser la cohérence du volume.", "GlusterFS efface automatiquement tout fichier écrit directement dans une brique.", "Parce que l'accès aux fichiers n'est autorisé que via un client GlusterFS.", "Il est impossible d'écrire dans une brique sans monter le volume."], "correct": [0, 2]}, {"question": "Un administrateur exécute `gluster volume heal <nom_du_volume> full`. Quelle est l'utilité de cette commande ?", "options": ["Elle reconstruit les fichiers corrompus sur les briques affectées.", "Elle force une synchronisation immédiate des fichiers entre les nœuds.", "Elle formate les briques concernées et restaure les données.", "Elle crée une sauvegarde complète du volume."], "correct": [0, 1]}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

## 💪 Challenge

### Déploiement d'un Cluster Web Scalable

#### 🎆 Objectif

Dans ce challenge, ton objectif est de **déployer une infrastructure web évolutive**, où **trois serveurs web** (`web1`, `web2`, `web3`) partagent un même espace de stockage synchronisé grâce à **GlusterFS**, et où **un quatrième serveur** (`loadbalancer`) répartit la charge entre eux avec **Nginx**.

#### 📌 Instructions

1. Déploie **3 serveurs web Apache** (`web1`, `web2` et `web3`).
2. Installe `php` sur chacun des serveurs web. `php` permettra d'afficher l'adresse IPv4 du serveur web qui sert la page web lors des **requêtes HTTP**.
3. En t'aidant de la documentation officielle et de la ressource, crée un volume GlusterFS **répliqué entre les serveurs** pour stocker le répertoire `/var/www/html`. Tu appelleras ton volume `web`.
4. Pour accéder aux données du volume GlusterFS à l'aide du client, monte ce volume GlusterFS sur chaque serveur web dans `/mnt/data_web`.
5. Ajoute une **page web d'exemple** (`index.php`) sur un des serveurs. Cette page sera répliquée sur chacun des nœuds du cluster.
6. Ajoute un **Load Balancer Nginx** sur une autre machine Debian pour répartir la charge entre les serveurs web.

#### 🎒 Livrable

Exécute le script suivant pour vérifier que les requêtes sont bien distribuées **entre les différents serveurs web**.

```bash
#!/bin/bash

# Définition de l'URL du Load Balancer
URL="http://10.10.10.224"

echo "Test du Load Balancer Nginx avec 3 requêtes consécutives..."

# Boucle pour exécuter la commande 3 fois
for i in {1..3}; do
    echo "🔹 Requête $i :"
    curl -s "$URL" | grep -E "Cette page est servie par|Adresse IP du serveur web"
    echo "----------------------------------"
    sleep 1  # Pause de 1 seconde entre chaque requête
done

echo "Test terminé !"
```

Remplace l'adresse IP dans la variable `URL` afin qu'elle corresponde à l'adresse IP de ton **loadbalancer**.
{:.alert-info}

#### ☝️ À considérer

- Comme notre volume GlusterFS sera composé des 3 bricks de site statique `/var/www/html` sur chacun des serveurs, et que ce répertoire n'est pas vide par défaut, il faudra supprimer son contenu, afin d'éviter les conflits.
- Une fois le volume GlusterFS effectif, il sera nécessaire de le monter avec le client GlusterFS-client sur chaque nœud (`/mnt/data_web`), afin de pouvoir interagir avec son contenu directement depuis les nœuds du cluster.

#### 🎁 Aide

##### Nginx

✨ Sur ton loadbalancer, installe Nginx et active le démon :

```bash
sudo apt update && sudo apt install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx
```

✨ Crée le fichier de configuration et ajoute la configuration suivante, en prenant soin de modifier les @ip des serveurs web :

```bash
sudo nano /etc/nginx/sites-available/loadbalancer
```

```nginx
upstream backend_servers {
    server web1;
    server web2;
    server web3;
}

server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://backend_servers;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

✨ Désactive le site par défaut :

```bash
sudo rm /etc/nginx/sites-enabled/default
```

✨ Active le nouveau fichier de configuration :

```bash
sudo ln -s /etc/nginx/sites-available/loadbalancer /etc/nginx/sites-enabled/
```

✨ Vérifie que la configuration est correcte :

```bash
sudo nginx -t
```

✨ Si tout est bon, redémarre Nginx pour appliquer les changements :

```bash
sudo systemctl restart nginx
```

✨ Depuis un navigateur ou un terminal, fais un test du loadbalancer (utilise l'adresse IP du loadbalancer) :

```bash
curl http://192.168.1.100
```

##### Page index.php

Page `index.php` à créer dans le **point de montage du volume GlusterFS** (`/mnt/data_web/`) :

```php
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cluster Web avec GlusterFS</title>
    <style>
        body { font-family: Arial, sans-serif; text-align: center; background: #f4f4f4; padding: 50px; }
        h1 { color: #333; }
        .server { font-size: 1.5em; font-weight: bold; background: #ddd; padding: 10px; border-radius: 5px; display: inline-block; }
    </style>
</head>
<body>
    <h1>🚀 Bienvenue sur mon Cluster Web avec GlusterFS !</h1>
    <p class="server">Cette page est servie par : <strong><?php echo gethostname(); ?></strong></p>
    <p class="server">Adresse IP du serveur web : <strong><?php echo $_SERVER['SERVER_ADDR']; ?></strong></p>
</body>
</html>
```

### 🧐 Critères de réussite

- La même page `index.php` est disponible sur **tous les serveurs web**.
- Le **Load Balancer distribue bien les requêtes** entre tous les serveurs web.

---

[Voir la solution](solution){:.alert-info}

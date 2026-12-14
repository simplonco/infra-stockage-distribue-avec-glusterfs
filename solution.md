---
title: "Stockage distribué avec GlusterFS - Solution"
description: "Solution du challenge : cluster web scalable avec un volume GlusterFS répliqué et un load balancer Nginx."
show_toc: true
parent: "Stockage distribué avec GlusterFS"
---

## Préparation des nœuds du cluster

✨ Configuration du fichier `/etc/hosts` sur chaque serveur :

```bash
echo -e "10.10.10.221 web1\n10.10.10.222 web2\n10.10.10.223 web3" | sudo tee -a /etc/hosts
```

Bien évidemment, tu renseigneras tes propres adresses IPv4...
{:.alert-info}

✨ Installation des serveurs web Apache et configuration du démon sur chaque serveur web `web1`, `web2`, `web3` :

```bash
sudo apt update && sudo apt install -y apache2 glusterfs-server
sudo systemctl enable --now apache2
```

✨ Sur chaque serveur web, supprime les données déjà présentes dans `/var/www/html` :

```bash
sudo rm -rf /var/www/html/*
```

---

## Création d’un Volume GlusterFS Répliqué

✨ Sur l’un des serveurs web (`web1` par exemple), ajoute les autres nœuds dans le cluster GlusterFS :

```bash
sudo gluster peer probe web2
sudo gluster peer probe web3
```

✨ Vérifie l’état du cluster :

```bash
sudo gluster peer status
```

✨ Crée le volume GlusterFS nommé `web` en **mode répliqué**, en utilisant `/var/www/html` comme brick :

```bash
sudo gluster volume create web replica 3 transport tcp web1:/var/www/html web2:/var/www/html web3:/var/www/html force
```

✨ Puis démarre le volume et vérifie-le :

```bash
sudo gluster volume start web
sudo gluster volume info
```

---

## Montage du Volume GlusterFS sur les Serveurs Web

✨ Sur chaque nœud, crée un répertoire qui servira de point de montage afin d'accéder au volume depuis les clients GlusterFS (ce qui nous permet de pouvoir manipuler les données du volume GlusterFS à partir de n'importe quel nœud) :

```bash
sudo mkdir -p /mnt/data_web
```

✨ Monte le volume GlusterFS dans `/mnt/data_web` et rends ce montage persistant en renseignant l'entrée dans le fichier `/etc/fstab` :

***Sur web1 :***

```bash
sudo mount -t glusterfs web1:web /mnt/data_web
echo "web1:/web /mnt/data_web glusterfs defaults,_netdev 0 0" | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo mount -a
```

***Sur web2 :***

```bash
sudo mount -t glusterfs web2:web /mnt/data_web
echo "web2:/web /mnt/data_web glusterfs defaults,_netdev 0 0" | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo mount -a
```

***Sur web3 :***

```bash
sudo mount -t glusterfs web3:web /mnt/data_web
echo "web3:/web /mnt/data_web glusterfs defaults,_netdev 0 0" | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo mount -a
```

À partir de là, tu peux manipuler les données du volume Gluster depuis n'importe quel nœud, depuis le répertoire `/mnt/data_web` : ce que tu renseignes dans ce répertoire sera automatiquement inscrit dans `/var/www/html`.
{:.alert-info}

---

## Page Web de Test

✨ Sur l’un des serveurs, crée un fichier `index.php` dans `/mnt/data_web` :

```bash
sudo nano /mnt/data_web/index.php
```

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

✨ Sur chaque serveur web, installe `PHP`, ce qui permet d'afficher le nom du serveur, et relance le démon `apache2`. Profites-en pour installer aussi `curl` :

```bash
sudo apt install -y php libapache2-mod-php
sudo systemctl restart apache2
```

✨ Vérifie que le fichier est bien accessible en local depuis tous les serveurs :

```bash
curl -I http://localhost
```

Normalement, cette commande `curl` doit renvoyer un code HTTP `200 OK`.

---

## Installation et Configuration du Load Balancer Nginx

✨ Sur le serveur `loadbalancer`, ajoute les entrées DNS des serveurs web dans le fichier `/etc/hosts` :

```bash
echo -e "10.10.10.221 web1\n10.10.10.222 web2\n10.10.10.223 web3" | sudo tee -a /etc/hosts
```

✨ Vérifie que tu peux joindre les serveurs web avec leur nom :

```bash
ping web1
ping web2
ping web3
```

✨ Installe `Nginx` :

```bash
sudo apt update && sudo apt install -y nginx
```

✨ Crée une configuration pour équilibrer la charge entre `web1`, `web2`, `web3` :

```bash
sudo nano /etc/nginx/sites-available/loadbalancer
```

✨ Ajoute cette configuration :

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

✨ Vérifie que la configuration est correcte :

```bash
sudo nginx -t
```

✨ Désactive le site par défaut :

```bash
sudo rm /etc/nginx/sites-enabled/default
```

✨ Active la configuration et redémarre Nginx :

```bash
sudo ln -s /etc/nginx/sites-available/loadbalancer /etc/nginx/sites-enabled/
sudo systemctl restart nginx
```

---

## Test du Load Balancer

✨ Sur ton navigateur, accède à l’adresse **IP de `loadbalancer`** :

```text
http://192.168.1.100
```

À chaque rafraîchissement (`F5`), tu devrais voir l'adresse IPv4 des serveurs (`web1`, `web2`, `web3`) s’afficher.

✨ Tu peux aussi tester en ligne de commande avec une requête sur ton loadbalancer :

```bash
curl http://192.168.1.100
```

> Pour t'amuser un peu, tu peux même stopper le démon apache2 sur un des nœuds. Les requêtes web ne seront plus envoyées sur ce nœud. Lorsque tu redémarres le démon, le nœud participe à nouveau au cluster web.

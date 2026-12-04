---
layout: post
title:  "Nuevo album anuel AA"
date:   2026-11-30 10:00:00
categories: Albumes
tags: [Album, Albumes, Anuel AA]
---
En esta práctica instalamos el servidor web Apache y comprobamos que respode en el puerto 80.

## Instalación 

```bash
sudo apt update
sudo apt install apache2
sudo systemctl enable --now apache2
```

## Comprobacion

```bash
systemctl status apache2
curl -I http://localhost
```

Si todo va bien, el navegador mostrara la pagina *It works!*
![Logo apache]('/assets/images/posts/apache/apache-logo.png')
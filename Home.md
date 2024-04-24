# Introducción 
En este proyecto, se utiliza una arquitectura basada en contenedores para desplegar un CMS WordPress con alta disponibilidad. Las instancias de WordPress comparten una única base de datos MySQL, lo que asegura la consistencia de los datos entre las instancias. Además, empleamos NFS (Network File System) para almacenar archivos estáticos y otros datos necesarios para WordPress, permitiendo que ambos instancias de WordPress accedan y gestionen estos archivos de forma eficiente y coherente.

**Virtualización y Contenerización con Docker:** Docker es una plataforma de contenerización que permite virtualizar aplicaciones a nivel de sistema operativo. A través de Docker, podemos empaquetar una aplicación y sus dependencias en un contenedor virtual que puede ejecutarse en cualquier sistema Linux, proporcionando un entorno consistente para el desarrollo y la producción.

**Sistema de Archivos de Red (NFS):** NFS es un protocolo que permite a los usuarios ver y almacenar archivos en una red. En este proyecto, NFS se utiliza para almacenar archivos de wordpress que necesitan ser accedidos y modificados por múltiples instancias de WordPress de manera concurrente.

**Balanceador de Carga con Nginx:** Nginx es un servidor web que también se puede usar como balanceador de carga para distribuir el tráfico entrante entre varias instancias de servidores, aumentando la disponibilidad y el rendimiento de las aplicaciones web. En este proyecto, Nginx dirige las solicitudes a las instancias de WordPress para manejar eficientemente las cargas de tráfico y mejorar la redundancia.

# Instalación Docker 
## Instalación de Docker en Ubuntu 22.04

La instalación de Docker y Docker Compose, se realiza siguiendo las instrucciones oficiales proporcionadas por Docker.

# Instancia - Base de Datos MySQL

La instancia de base de datos proporciona un almacenamiento centralizado y gestionado para todos los datos relacionados con WordPress, utilizando MySQL, un sistema de gestión de bases de datos relacional ampliamente reconocido por su fiabilidad y rendimiento en aplicaciones web.


## Detalles de la Instalación
Utilizamos Docker para desplegar el servidor de MySQL, lo que facilita la escalabilidad y garantiza la consistencia entre diferentes entornos de desarrollo y producción. Aquí está la configuración específica usada para desplegar MySQL mediante Docker Compose:

**Configuración de Docker Compose**: El servicio de base de datos se configura y despliega utilizando Docker Compose, lo que facilita la gestión del entorno de base de datos y asegura la consistencia en diferentes entornos de desarrollo y producción.

### Docker Compose DB
**`docker-compose.yml`**:

```yaml
version: "3.1"
services:
  db:
    image: mysql:5.7
    restart: always
    container_name: wordpress_mysql_db
    ports:
      - "3306:3306"
    environment:
      MYSQL_DATABASE: wordpress_db
      MYSQL_USER: wordpress_user
      MYSQL_PASSWORD: wordpresspassword
      MYSQL_ROOT_PASSWORD: wordpressrootpassword
    volumes:
      - db:/var/lib/mysql
    networks:
      - reto3_network

volumes:
  db:

networks:
  reto3_network:
    driver: bridge
```


**Operación**
Para poner en marcha el servicio de base de datos y asegurarse de que esté funcionando correctamente, sigue estos pasos:

Iniciar el servicio de Base de Datos:
```bash
docker-compose up -d
```
Este comando descarga la imagen de MySQL si es necesario, crea un volumen para la persistencia de datos y lanza el contenedor.

**Verificar el estado del contenedor:**

```bash
docker-compose ps
```
Deberías ver el contenedor wordpress_mysql_db funcionando sin problemas, con esto como "Up".

--- 

# Instancia de Servidor NFS

El servidor NFS (Network File System) juega un papel crucial en este proyecto proporcionando un sistema de almacenamiento compartido que permite a las instancias de WordPress acceder y modificar los mismos archivos de forma sincronizada.
 
## Detalles de la Instalación
### Configuración del Servidor NFS

El servidor NFS se instala y configura en una EC2 máquina Ubuntu, siguiendo estos pasos para asegurar que las instancias de WordPress puedan montar el directorio compartido adecuadamente.

**Instalar el paquete NFS Kernel Server**:
- Actualiza los paquetes e instala el servidor NFS:
```bash
sudo apt update
sudo apt install nfs-kernel-server -y
```

**Crear y Configurar el Directorio Compartido**:
- Elige un directorio para compartir. En este caso, usamos `/var/nfs/wordpress`:
```bash
sudo mkdir -p /var/nfs/wordpress
sudo chown nobody:nogroup /var/nfs/wordpress
sudo chmod 777 /var/nfs/wordpress
```

**Editar el Archivo de Configuración de Exportación**:
- Edita `/etc/exports` para agregar el directorio que deseas compartir:
```bash
sudo nano /etc/exports
```
- Añade la siguiente línea para permitir el acceso a los host en este caso se pone para cualquier host:
```plaintext
/var/nfs/wordpress *(rw,sync,no_subtree_check,no_root_squash)
```

**Aplicar y Reiniciar el Servicio NFS**:
- Exporta las configuraciones y reinicia el servicio NFS para aplicar los cambios:
```bash
sudo exportfs -a
sudo systemctl restart nfs-kernel-server
```

**Configuración del Firewall**:
- Asegura que el firewall Y permita tráfico NFS y SSH:
```bash
sudo ufw allow nfs
sudo ufw allow ssh
sudo ufw enable
```

**Verificar la Configuración del Exportado**:
- Comprueba qué directorios están siendo exportados, a quien, y sus permisos:
```bash
showmount -e localhost
```


---


# Instancia de WordPress

La instancia EC2 de WordPress en este proyecto utiliza Docker para su despliegue y NFS para el almacenamiento compartido de archivos, lo que asegura una gestión eficiente de los medios y otros archivos estáticos entre múltiples instancias.

## Detalles de la Instalación

### Configuración del Cliente NFS
Antes de iniciar las instancias de WordPress, cada servidor debe configurarse con el cliente NFS para permitir el montaje de sistemas de archivos de red.

```bash
sudo apt install nfs-common
```

**Montar el Directorio NFS**
Después de instalar el cliente NFS, Decide un punto de montaje, como `/nfs/wordpress`, y monta el directorio raíz donde WordPress espera sus archivos.
```bash
sudo mkdir -p /nfs/wordpress
sudo mount -t nfs <nfs-ip>:/var/nfs/wordpress /nfs/wordpress
```

Para asegurar que el montaje persista después de reinicios, puedes añadir la siguiente línea a tu archivo `/etc/fstab`:
```bash
<nfs-ip>:/var/nfs/wordpress /nfs/wordpress nfs defaults 0 0
```

### Docker Compose WP
**`docker-compose.yml`**:

```yaml 
version: "3.1"


services:
  wordpress:
    container_name: wordpress
    image: wordpress:latest
    ports:
      - 80:80
    environment:
      WORDPRESS_DB_HOST: ip-externa-db  
      WORDPRESS_DB_USER: wordpress_user
      WORDPRESS_DB_PASSWORD: wordpresspassword
      WORDPRESS_DB_NAME: wordpress_db
    volumes:
      - /nfs/wordpress:/var/www/html
    restart: always
    networks:
      - ubuntu_reto3_network

networks:
  ubuntu_reto3_network:
    external: true
```

**Inicia las instancias de WordPress ejecutando:**
```bash
docker-compose up -d
```
**Verificar el Estado de los Contenedores**
Para asegurarte de que las instancias de WordPress están corriendo correctamente, utiliza:
```bash
docker-compose ps
```
**Problema Común y Solución**
- Problema:
Si aparece un algún tipo de mensaje indicando `WordPress not found in /var/www/html - copying now...` durante el inicio del contenedor, esto podría significar que WordPress no pudo encontrar una instalación existente en el volumen NFS debido a problemas de sincronización o permisos.

- Solución:
Asegúrate de que el montaje NFS funcione correctamente y que ambos contenedores tengan acceso de lectura y escritura al directorio montado:
```bash
ls -ld /nfs/wordpress
sudo chown -R www-data:www-data /nfs/wordpress
sudo chmod -R 775 /nfs/wordpress
```

Estos comandos ajustan los permisos del directorio para que el usuario bajo el cual se ejecuta el servidor web dentro de los contenedores de WordPress (usualmente `www-data`) tenga los permisos adecuados para leer y escribir en el directorio NFS.

---

# Instancia de Balanceador de Carga Nginx

El balanceador de carga Nginx distribuye el tráfico entrante entre las instancias de WordPress, mejorando la disponibilidad y escalabilidad del sistema, y maneja la terminación SSL para asegurar todas las comunicaciones.

## Instalación y Configuración

### Instalación de Nginx y Certbot

Se utiliza Nginx como balanceador de carga y servidor web, y Certbot para gestionar los certificados SSL:

**Instalación de Nginx**:
```bash
sudo apt-get update
sudo apt-get install nginx -y
```

**Instalación de Certbot**:
```bash
sudo apt-get install certbot python3-certbot-nginx -y
```

**Solicitar Certificados SSL**:
```bash
sudo certbot --nginx certonly -d www.reto3.rentevo.site -d reto3.rentevo.site
```

### Configuración del Balanceador de Carga Nginx

Utilizamos Docker para desplegar Nginx, facilitando su configuración y escalabilidad. La configuración se realiza a través de un archivo Docker Compose y un archivo de configuración Nginx.

#### Docker Compose LB
**`docker-compose.yml`**:
```yaml
version: '3.1'

services:
  nginx:
    container_name: nginx
    image: nginx:latest
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    ports:
      - 80:80
      - 443:443
    restart: always
    networks:
      - reto3_network

networks:
  reto3_network:
    driver: bridge
```


## Configuración de Nginx
`nginx.conf`:

```yaml
worker_processes auto;
error_log /var/log/nginx/error.log;
pid /run/nginx.pid;
access_log /var/log/nginx/access.log;

events {
    worker_connections 1024;  ## Default: 1024
}

http {
    upstream backend {
        server wordpress_ip_1;  # Reemplazar con la IP real de la instancia 1 de WordPress
        server wordpress_ip_2;  # Reemplazar con la IP real de la instancia 2 de WordPress
    }

    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;

    server {
        listen 80 ;
        listen [::]:80;
        server_name reto3.rentevo.site www.reto3.rentevo.site;

        return 301 https://$host$request_uri;
    }

    server {
        listen [::]:443 ssl ipv6only=on;
        listen 443 ssl ;
        server_name reto3.rentevo.site www.reto3.rentevo.site;

        ssl_certificate /etc/nginx/ssl/fullchain.pem;
        ssl_certificate_key /etc/nginx/ssl/privkey.pem;
        ssl_dhparam /etc/nginx/ssl/ssl-dhparams.pem;

        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_prefer_server_ciphers on;
        ssl_ciphers "EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH";

        location / {
            proxy_pass http://backend;
            proxy_redirect off;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Host $host;
            proxy_set_header X-Forwarded-Server $host;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}

```

**Operación**
- Verifica la configuración de Nginx:
```
sudo nginx -t
```
- Reinicia Nginx si es necesario y comienza el servicio utilizando Docker Compose:
```
docker-compose up -d
```
Esta configuración de Nginx no solo asegura una distribución eficiente del tráfico a las instancias de WordPress, sino que también maneja la encriptación SSL, asegurando que toda la comunicación hacia y desde el sitio web sea segura.

## Referencias 
- Recursos del curso, como laboratorios y documentación otorgada al estudiante.
- [Docker Documentation](https://docs.docker.com/engine/install/ubuntu/)
- [Nginx as a Load Balancer](https://nginx.org/en/docs/)
- [Setup NFS on Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-set-up-an-nfs-mount-on-ubuntu-20-04)
- [How to Setup Let’s Encrypt](https://www.letscloud.io/community/how-to-set-up-an-nginx-with-certbot-on-ubuntu)
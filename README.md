# LEMP Stack Deployment

This project sets up a **LEMP (Linux, Nginx, MySQL, PHP)** stack on an Ubuntu server.  
The LEMP stack is widely used to host dynamic web applications and is known for its performance and flexibility.

---

## 🚀 Project Overview
The goal of this project is to:
- Deploy an **Nginx** web server
- Install and configure **MySQL** for database management
- Install **PHP** to process dynamic content
- Test and verify the setup with a sample PHP page

---

## 🛠️ Prerequisites
- An Ubuntu server (e.g., AWS EC2, DigitalOcean Droplet, or local VM)
- A user with `sudo` privileges
- Git installed for version control

---

## 📦 Steps to Deploy LEMP

### 1. Update System Packages
```bash
sudo apt update && sudo apt upgrade -y

2. Install Nginx

sudo apt install nginx -y

Verify Nginx:

systemctl status nginx

3. Install MySQL

sudo apt install mysql-server -y

Secure installation:

sudo mysql_secure_installation

4. Install PHP

sudo apt install php-fpm php-mysql -y

5. Configure Nginx to Use PHP

Create a new server block (example for example.com):

sudo nano /etc/nginx/sites-available/example.com

Paste in:

server {
    listen 80;
    server_name example.com www.example.com;

    root /var/www/example.com;
    index index.php index.html index.htm;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }
}

Enable configuration:

sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

6. Test PHP

Create a test file:

sudo nano /var/www/example.com/info.php

Add:

<?php
phpinfo();
?>

Access via browser: http://your_server_ip/info.php

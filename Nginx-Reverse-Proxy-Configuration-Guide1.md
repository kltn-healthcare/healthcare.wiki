# Nginx Reverse Proxy Configuration Guide

This guide explains how to configure Nginx as a reverse proxy for backend services (such as Gitea and Jenkins), including Windows client access.

## 1. Prerequisites
- Nginx installed on your gateway VM/server
- Backend services running (e.g., Gitea, Jenkins)
- Root or sudo access

## 2. Directory Structure
- Main config: `/etc/nginx/nginx.conf`
- Site configs: `/etc/nginx/sites-available/`
- Enabled sites: `/etc/nginx/sites-enabled/`

## 3. Windows Device Access: Hosts File Setup
To access the reverse proxy from a Windows device, add the public IP and domain names to your Windows hosts file:

**Edit:**
    C:\Windows\System32\drivers\etc\hosts

**Add (replace with your Nginx public IP):**
    <NGINX_PUBLIC_IP>    gitea.kltn.internal  jenkins.lab.internal

After saving, you can access the services in your browser using the domain names (e.g., http://gitea.kltn.internal/).

This guide explains how to configure Nginx as a reverse proxy for backend services (such as Gitea and Jenkins).

## 4. Example Combined Site File: lab-gateway.conf
Combine all reverse proxy server blocks into a single file (e.g., `/etc/nginx/sites-available/lab-gateway.conf`).

Example:
```nginx
server {
    listen 80;
    server_name gitea.kltn.internal;
    access_log /var/log/nginx/gitea_access.log;
    error_log  /var/log/nginx/gitea_error.log;
    location / {
        client_max_body_size 512M;
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_connect_timeout 600;
        proxy_send_timeout 600;
        proxy_read_timeout 600;
    }
}

server {
    listen 80;
    server_name jenkins.lab.internal;
    access_log /var/log/nginx/jenkins_access.log;
    error_log  /var/log/nginx/jenkins_error.log;
    location / {
        proxy_pass http://192.168.10.16:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
        proxy_buffering off;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

Place this file in `/etc/nginx/sites-available/` and enable it:
```bash
sudo ln -s /etc/nginx/sites-available/lab-gateway.conf /etc/nginx/sites-enabled/lab-gateway.conf
```
You can add more `server {}` blocks for additional services in the same file.


## 5. Validate and Reload Nginx
Check config and reload:
```bash
sudo nginx -t
sudo systemctl reload nginx
```

## 6. Test Reverse Proxy
From the Nginx VM:
```bash
curl -I -H "Host: gitea.kltn.internal" http://127.0.0.1
curl -I -H "Host: jenkins.lab.internal" http://127.0.0.1
```



## 7. Security Notes
- Only expose port 80 (and 443 for TLS) externally
- Keep backend ports private
- Add new services by adding new `server {}` blocks in your combined site file



## 8. Troubleshooting
- Check `/var/log/nginx/error.log` for errors
- Ensure backend services are running and accessible from Nginx
- If you change the site file, always reload Nginx:
```bash
sudo nginx -t
sudo systemctl reload nginx
```


---
For advanced setups (TLS, load balancing), see Nginx documentation or ask for further examples.

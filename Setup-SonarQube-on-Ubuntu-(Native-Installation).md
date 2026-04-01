This guide covers the professional deployment of SonarQube Community Edition on an Ubuntu server, optimized for a 6GB RAM environment with PostgreSQL 16 and Nginx.

Links to documents:
* [Install Sonarqube on Ubuntu](https://www.fosstechnix.com/install-sonarqube-on-ubuntu-24-04-lts/)

## 1. System Preparation (Kernel Tuning)
Elasticsearch requires specific kernel settings to handle memory mapping and file descriptors.

### 1.1 Update sysctl.conf
Edit `/etc/sysctl.conf` and append the following:
```bash
vm.max_map_count=262144
fs.file-max=65536
```
Apply the settings:
```bash
sudo sysctl -p
```

### 1.2 Update Security Limits
Edit `/etc/security/limits.conf` and add these lines at the end:
```bash
sonarqube - nofile 65536
sonarqube - nproc 4096
```

---

## 2. Install Dependencies (Java 17 & PostgreSQL 16)

### 2.1 Install OpenJDK 17
```bash
sudo apt update
sudo apt install openjdk-17-jdk -y
```

### 2.2 Install PostgreSQL 16
```bash
sudo apt install postgresql-16 postgresql-contrib -y
sudo systemctl enable postgresql
```

### 2.3 Database Configuration
Access the PostgreSQL prompt:
```bash
sudo -i -u postgres psql
```
Execute the following SQL commands:
```sql
CREATE USER sonarqube WITH PASSWORD 'sonar_password';
CREATE DATABASE sonarqube OWNER sonarqube;
GRANT ALL PRIVILEGES ON DATABASE sonarqube TO sonarqube;
\q
```

---

## 3. Install SonarQube

### 3.1 Create System User
```bash
sudo useradd -b /opt/sonarqube -s /bin/bash sonarqube
```

### 3.2 Download and Extract Binaries
```bash
cd /tmp
wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-10.4.1.88267.zip
sudo apt install unzip -y
sudo unzip sonarqube-10.4.1.88267.zip -d /opt
sudo mv /opt/sonarqube-10.4.1.88267 /opt/sonarqube
sudo chown -R sonarqube:sonarqube /opt/sonarqube
```

---

## 4. Configuration and Optimization

### 4.1 Tune sonar.properties
Edit `/opt/sonarqube/conf/sonar.properties`:
```properties
# Database connection
sonar.jdbc.username=sonarqube
sonar.jdbc.password=sonar_password
sonar.jdbc.url=jdbc:postgresql://localhost/sonarqube

# JVM Heap Tuning (Optimized for 6GB RAM server)
sonar.web.javaOpts=-Xmx1G -Xms1G
sonar.ce.javaOpts=-Xmx1G -Xms1G
sonar.search.javaOpts=-Xmx1G -Xms1G
```

### 4.2 Setup Systemd Service with Resource Limits
Create `/etc/systemd/system/sonarqube.service`:
```ini
[Unit]
Description=SonarQube service
Documentation=https://docs.sonarqube.org/latest/
Requires=postgresql.service
After=syslog.target network.target postgresql.service

[Service]
Type=forking
ExecStart=/opt/sonarqube/bin/linux-x86-64/sonar.sh start
ExecStop=/opt/sonarqube/bin/linux-x86-64/sonar.sh stop
User=sonarqube
Group=sonarqube
Restart=on-failure

# Hard Resource Constraints (Cgroups)
MemoryMax=4.5G
MemoryHigh=4G
CPUQuota=90%

# File Descriptors
LimitNOFILE=65536
LimitNPROC=4096

[Install]
WantedBy=multi-user.target
```

Apply and Start the service:
```bash
sudo systemctl daemon-reload
sudo systemctl enable sonarqube
sudo systemctl start sonarqube
```

---

## 5. Nginx Reverse Proxy
Expose SonarQube via `sonarqube.lab.internal`.

Create `/etc/nginx/sites-available/sonar.conf`:
```nginx
server {
    listen 80;
    server_name sonarqube.lab.internal;

    access_log /var/log/nginx/sonar_access.log;
    error_log  /var/log/nginx/sonar_error.log;

    location / {
        proxy_pass http://127.0.0.1:9000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        
        client_max_body_size 100M;
    }
}
```
Enable the configuration:
```bash
sudo ln -s /etc/nginx/sites-available/sonar.conf /etc/nginx/sites-enabled/
sudo systemctl reload nginx
```

---

## 6. Verification
* **Service Status:** `systemctl status sonarqube`
* **Logs:** `tail -f /opt/sonarqube/logs/sonar.log`
* **Web UI:** `http://sonar.lab.internal` (Default: admin/admin)

## Purpose
Set up a Jenkins agent node to:
- Connect to Jenkins master via SSH
- Run Jenkins jobs as `jenkins`
- Build and run Docker pipelines

Tested on Ubuntu 24.04.

## Requirements

- OS: Ubuntu 24.04
- Java: OpenJDK 21
- Jenkins: 2.5xx (on the master)
- Docker Engine: 29.x
- Network: Jenkins master can SSH to agent (port 22)
---

## Steps

### 1. System Preparation
Verify OS and hostname:
```bash
uname -a
hostname
```

### 2. Install Java
Install OpenJDK 21:
```bash
sudo apt update
sudo apt install -y openjdk-21-jre
java -version
```

### 3. Install Docker
Install Docker:
```bash
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: noble
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl status docker
```

### 4. Create Jenkins User
Create and configure `jenkins` user:
```bash
sudo useradd -m -s /bin/bash jenkins
sudo usermod -a -G docker jenkins
sudo systemctl restart docker
```

Verify Docker access:
```bash
su - jenkins
docker ps
docker run hello-world
```

### 5. Configure SSH

#### 5.1 Set Up SSH Directory
Create and configure the `.ssh` directory for the `jenkins` user:
```bash
sudo mkdir -p /home/jenkins/.ssh
sudo chown -R jenkins:jenkins /home/jenkins/.ssh
sudo chmod 700 /home/jenkins/.ssh
```

#### 5.2 Generate SSH Key Pair
On the Jenkins master, generate an SSH key pair:
```bash
ssh-keygen -f ~/.ssh/jenkins_agent_key
```
- Provide a passphrase (optional, can be empty).
- Example output:
```
Generating public/private rsa key pair.
Your identification has been saved in /home/ubuntu/.ssh/jenkins_agent_key
Your public key has been saved in /home/ubuntu/.ssh/jenkins_agent_key.pub
```

#### 5.3 Add Public Key to Agent
Copy the contents of the public key (`~/.ssh/jenkins_agent_key.pub`) to the `authorized_keys` file on the agent:
```bash
sudo nano /home/jenkins/.ssh/authorized_keys
```
Paste the public key, then set the correct permissions:
```bash
sudo chown jenkins:jenkins /home/jenkins/.ssh/authorized_keys
sudo chmod 600 /home/jenkins/.ssh/authorized_keys
```

📌 **Note:** 
Ensure the public key content is copied correctly.
Wrong file permissions or ownership will cause SSH authentication failure.

### 6. Jenkins Master Setup
On Jenkins UI:
- **Manage Jenkins → Nodes → New Node**
- Type: Permanent Agent
- Launch method: SSH
- Credentials: `jenkins` user with private key

### 7. Test Pipeline
Run a test pipeline:
```groovy
pipeline {
  agent any
  stages {
    stage('Docker test') {
      steps {
        sh 'docker version'
        sh 'docker run --rm hello-world'
      }
    }
  }
}
```

**Result:**
- Agent connects successfully
- Docker commands execute without errors
- Pipeline finishes with `SUCCESS`

This document covers the complete setup of the Gitea-Jenkins environment, including service accounts, Docker host configurations, and the automated discovery of organization repositories.

## 1.1. Gitea Bot Account Setup
A dedicated service account is used to handle all automated operations between Gitea and Jenkins.
* Account Name: jenkins-bot
* Organization: Added to the KLTN Organization with the Owner role.
* Authentication: A Personal Access Token (PAT) was generated in Gitea (Settings > Applications). This token is used by Jenkins for all API interactions and repository discovery.

## 1.2. Docker Engine: Insecure Registry Configuration
By default, Docker enforces HTTPS. Since the local Gitea Container Registry operates over HTTP (Port 80), the Jenkins Worker Nodes must be configured to trust this insecure registry.
* File Path: /etc/docker/daemon.json
* Configuration Content:
{
  "insecure-registries": ["gitea.kltn.internal:80"]
}
* Application: Restart the Docker service to apply changes:
  sudo systemctl restart docker

## 1.3. Jenkins Global Credentials
Sensitive authentication data is stored securely in Manage Jenkins > Credentials to be used by the Organization Folder.
| Credential Type | Purpose | ID | Details |
| :--- | :--- | :--- | :--- |
| Username with Password | Gitea Authentication | jenkins-bot | User: jenkins-bot, Pass: Gitea PAT |
| Secret Text | Gitea Image Push | gitea-token-admin | Secret: Admin PAT for Registry Login |
| Secret Text | SonarQube Authentication | sonarqube-token-id | Secret: SonarQube User Token |

## 1.4. Jenkins Organization Folder Setup
This step automates the creation of pipelines for all repositories under a Gitea Organization.
1. Create a New Item: Select Organization Folder.
2. Repository Source: Select Gitea Organization.
3. Server: Select kltn-gitea (mapped to http://gitea.kltn.internal).
4. Credentials: Select the jenkins-bot credential.
5. Owner: Enter KLTN.
6. Discovery: Jenkins will automatically scan the KLTN organization and generate build jobs for any repository containing a Jenkinsfile.

---
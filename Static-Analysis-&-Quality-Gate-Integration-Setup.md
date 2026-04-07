## 3.1. SonarQube Authentication Setup
1. Generate Token: In SonarQube, go to My Account > Security.
2. Name: jenkins-token.
3. Type: User Token.
4. Jenkins Store: Save as sonarqube-token-id in Jenkins Global Credentials.

## 3.2. SonarQube System Configuration
Go to Manage Jenkins > System:

| Field | Value |
| :--- | :--- |
| Name | SonarQube-Server |
| Server URL | http://sonarqube.lab.internal |
| Server authentication token | sonarqube-token-id |

## 3.3. SonarQube Scanner Tool
Go to Manage Jenkins > Global Tool Configuration:
* Name: sonar-scanner
* Install automatically: Enabled (Select latest version).

## 3.4. Webhook Connectivity (Troubleshooting)
Go to SonarQube Administration > Configuration > Webhooks:
* Name: Jenkins-Webhook
* Target URL: http://jenkins.lab.internal/sonarqube-webhook/

Troubleshooting Note: Resolved "Server Unreachable" by using a Static IP and updating the /etc/hosts file on the SonarQube server to ensure direct connectivity to Jenkins.
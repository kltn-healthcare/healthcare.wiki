Document 1: 
1.1. Gitea Bot Account Setup
To establish a secure connection between Gitea and Jenkins, a dedicated service account is required.

Account Name: jenkins-bot.

Role: Assigned as Owner (or high-level collaborator) of the KLTN Organization.

Authentication: Generated a Personal Access Token (PAT) in Gitea (Settings > Applications). This token replaces the account password for API calls and repository discovery.

1.2. Docker Engine: Insecure Registry Setup
By default, Docker requires HTTPS for communication with registries. Since the local Gitea Registry runs on HTTP, the following configuration was applied to all Jenkins Worker Nodes:

File Path: /etc/docker/daemon.json

Configuration:

JSON
{
  "insecure-registries": ["gitea.kltn.internal:80"]
}
Applied Changes: sudo systemctl restart docker to allow pushing images over HTTP.
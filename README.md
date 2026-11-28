# Java CI/CD Pipeline

A Spring Boot app that Jenkins tests, packages, containerizes and deploys after each push.

**Flow:** GitHub push → webhook → Jenkins → Maven test and package → Docker image → container → health check

## Setup (Ubuntu 22.04 or 24.04)

1. Install Java, Maven, Git, curl and Docker:

       sudo apt update
       sudo apt install -y openjdk-21-jdk maven git curl docker.io

2. Install Jenkins (LTS) by following https://www.jenkins.io/doc/book/installing/linux/
3. Let Jenkins use Docker (this gives Jenkins root-level access, so use a practice machine):

       sudo usermod -aG docker jenkins
       sudo systemctl restart jenkins

4. Open http://localhost:8080 and install the suggested plugins.
5. New Item → Pipeline → select "Pipeline script from SCM" → Git → this repository URL,
   branch `*/main`, script path `Jenkinsfile`.
6. Click **Build Now** once. The app is then at http://localhost:8081

## Webhook

1. Run `ngrok http 8080` (needs a free ngrok account).
2. In GitHub: Settings → Webhooks → Add webhook.
3. Payload URL: `https://<your-ngrok-address>/github-webhook/` (keep the final slash).
4. Content type: `application/json`, event: push.

Use a strong Jenkins password, and stop ngrok when you finish.

## Run without Jenkins

    docker build -t java-cicd-app .
    docker run -p 8081:8080 java-cicd-app

## Limitation

Deployment replaces the running container, so there is a short downtime.

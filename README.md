# AWS DevOps Jenkins CI/CD Project

Beginner lab: GitHub -> Jenkins -> Docker image build and verification.

## Prerequisites

- Windows 10/11 with Docker Desktop running (WSL 2 backend recommended)
- Git for Windows
- GitHub account
- PowerShell

> Cost note: The first phase runs locally and does not require AWS resources.
> AWS EC2, storage, networking and data transfer can incur charges. Check your
> AWS account's current Free Tier/credits and billing before launching anything.

## 1. Test the sample application

From this project directory in PowerShell:

```powershell
docker build -t aws-devops-app:v1 .
docker run -d --name aws-devops-app -p 8081:80 aws-devops-app:v1
```

Open http://localhost:8081.

Stop and remove the test container:

```powershell
docker stop aws-devops-app
docker rm aws-devops-app
```

## 2. Start Jenkins locally

```powershell
cd jenkins-setup
docker compose up -d --build
docker compose ps
docker compose exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

Open http://localhost:8080, unlock Jenkins with the displayed password,
install suggested plugins, and create an administrator account.

To stop Jenkins:

```powershell
docker compose down
```

To stop Jenkins and delete its stored data (this permanently removes Jenkins
configuration and jobs):

```powershell
docker compose down -v
```

## 3. Push this project to GitHub

Create an empty GitHub repository named `aws-devops-jenkins-project`.
From the project root (not the jenkins-setup directory):

```powershell
git init
git add .
git commit -m "Initial AWS DevOps Jenkins project"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/aws-devops-jenkins-project.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

## 4. Create the Jenkins pipeline job

1. In Jenkins, select **New Item**.
2. Name it `AWS-DevOps-Pipeline` and choose **Pipeline**.
3. Under Pipeline, choose **Pipeline script from SCM**.
4. Select **Git** and enter your repository URL.
5. Set branch to `*/main`.
6. Set Script Path to `Jenkinsfile`.
7. Save, then select **Build Now**.

The Jenkinsfile checks out the repository, tests the HTML file, builds a Docker
image and verifies that image exists.

## 5. Troubleshooting

- If `docker` is not recognized, start Docker Desktop and reopen PowerShell.
- If port 8080 is busy, change the host side of the port mapping in
  `jenkins-setup/compose.yaml`, for example `8082:8080`, then open port 8082.
- If Jenkins cannot connect to Docker, check that both Compose services are
  running with `docker compose ps` from `jenkins-setup`.
- If the pipeline fails, open the Jenkins build and inspect **Console Output**.

## Project structure

```text
aws-devops-jenkins-project/
├── app/
│   └── index.html
├── jenkins-setup/
│   ├── Dockerfile
│   └── compose.yaml
├── Dockerfile
├── Jenkinsfile
├── .gitignore
└── README.md
```

## Next phase

After the local pipeline works, add AWS deployment using an IAM role and an
EC2 application host. Do not store AWS access keys in source code or commit
them to GitHub. Restrict network access and remove cloud resources when the
lab is finished.

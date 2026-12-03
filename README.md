# Jenkins CI/CD Pipeline — Containerized Flask Calculator

An end-to-end automated CI/CD pipeline built with **Jenkins**, **Docker**, **Docker Hub**, **Docker Compose**, and **GitHub Webhooks** across a distributed two-node **AWS EC2** setup, with infrastructure monitoring and alerting powered by **Amazon CloudWatch** and **Amazon SNS**. Every push to the `main` branch automatically triggers Jenkins to build, push, and redeploy a containerized Python Flask calculator application in **~16–27 seconds** (reduced from 15+ minutes).

---

## Architecture Overview

```mermaid
flowchart LR
    Dev["Developer Push (GitHub: main)"] -->|Webhook POST 44.204.213.151:8080/github-webhook/| Controller["EC2 #1: Jenkins Controller (44.204.213.151)"]
    Controller -->|Passwordless SSH + ubuntu-key| Clone
    subgraph NodeServer["EC2 #2: Node Server (3.92.66.38, node-agent)"]
        Clone["1. Clone Repo"] --> Build["2. Docker Build (flask-app:latest)"]
        Build --> Push["3. Docker Login & Push (DockerHubCred)"]
        Push --> Deploy["4. Docker Compose Up (-d)"]
        Deploy --> App["Flask Calculator Container (3.92.66.38:5000)"]
    end
    Push -->|Push Image| Hub[("Docker Hub: mayursureshnair/flask-app:latest")]
    Hub -->|Compose Image| Deploy
```

### Infrastructure (AWS EC2)

| Server Role | Public IP | OS / Runtime | Key Installed Tools | Purpose | Exposed Port |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Jenkins Controller (Master)** | `44.204.213.151` | Ubuntu Linux | JDK, Jenkins (`2.580.3`, `jenkins.service`) | Orchestrates pipeline jobs, credentials, and GitHub webhook triggers | `8080` (`44.204.213.151:8080`) |
| **Node Server (`node-agent`)** | `3.92.66.38` | Ubuntu Linux (`amd64`) | Java, Docker, Docker Compose | Executes pipeline stages (`agent { label "node" }`) and hosts the running Flask container | `5000` (`3.92.66.38:5000`) |

---

## Project Structure

```text
jenkins/
├── app.py                # Flask calculator application (+, -, *, /) listening on 0.0.0.0:5000
├── templates/
│   └── index.html        # Calculator UI template
├── requirements.txt      # Python dependencies (Flask 3.1.3, Werkzeug, Jinja2, etc.)
├── Dockerfile            # Container image definition (python:3.14-slim)
├── docker-compose.yml    # Service definition exposing 5000:5000 for mayursureshnair/flask-app:latest
├── Jenkinsfile           # 4-stage declarative Jenkins CI/CD pipeline
├── images/               # Project screenshots used in documentation
└── README.md             # Project documentation
```

---

## Setup & Configuration

### 1. Provision EC2 Instances & Install Prerequisites
- **Jenkins Controller EC2 (`44.204.213.151`)**: Installed JDK and Jenkins (`systemctl status jenkins` active and enabled on port `8080`) and opened port `8080` in the EC2 Security Group for UI access (`http://44.204.213.151:8080`) and GitHub webhooks:

  ![Jenkins service running on Controller EC2](images/01-jenkins-controller-service-status.jpg)

- **Jenkins Web Dashboard (`44.204.213.151:8080`) & Node Server EC2 (`3.92.66.38`)**: Installed Java (required for the Jenkins SSH agent), Docker, and Docker Compose on the Node server (`3.92.66.38`, with port `5000` open), and created the `ContainerCICD` pipeline job on the Jenkins dashboard:

  ![Jenkins Dashboard showing ContainerCICD job and executors](images/02-jenkins-dashboard.jpg)

### 2. Passwordless SSH & Jenkins Agent Configuration
- Configured passwordless SSH authentication from the Jenkins Controller (`44.204.213.151`) to the Node Server (`3.92.66.38`).
- Added the Ubuntu private SSH key (`ubuntu-key`, username `ubuntu`) in **Manage Jenkins → Credentials**.
- Registered the worker instance in **Manage Jenkins → Nodes** as `node-agent` with label `node` (matched by `agent { label "node" }` in `Jenkinsfile`) and `1` executor, verified as connected and in sync:

![Jenkins Nodes showing Built-In Node and node-agent in sync](images/03-jenkins-nodes.png)

### 3. Secure Docker Hub Credentials (No Hardcoded Secrets)
- **Jenkins Credentials Store**: Added both `ubuntu-key` (SSH key) and `DockerHubCred` (`Global` scope) under **Manage Jenkins → Credentials** so no sensitive values are exposed in source control:

  ![Jenkins Credentials Store with ubuntu-key and DockerHubCred](images/04-jenkins-credentials.png)

- **Docker Hub Personal Access Token (PAT)**: Configured `DockerHubCred` using a Docker Hub PAT instead of an account password, with **Treat username as secret** enabled so both the username and token are masked in console logs:

  ![DockerHubCred configuration with Treat username as secret](images/06-dockerhub-credential-details.png)

- **Pipeline Credential Binding**: Bound `DockerHubCred` dynamically at runtime in `Jenkinsfile` using `withCredentials([usernamePassword(...)])`:
  ```groovy
  withCredentials([usernamePassword(
      'credentialsId': "DockerHubCred",
      passwordVariable: "DockerHUbPass",
      usernameVariable: "DockerHubUser")]) {
      sh "docker login -u ${env.DockerHubUser} -p ${env.DockerHubPass} "
      sh "docker image tag flask-app:latest ${env.DockerHubUser}/flask-app:latest"
      sh "docker push ${env.DockerHubUser}/flask-app:latest"
  }
  ```

  ![Pipeline credential binding using withCredentials](images/05-pipeline-credential-binding.png)

### 4. GitHub Webhook Integration
- **Clean Pre-Deployment State**: Verified that no prior Docker images or containers were present on the Node server (`3.92.66.38`) using `docker images`, `docker ps`, and `docker ps -a`:

  ![Clean Docker state on Node Server before pipeline execution](images/07-node-clean-docker-state.png)

- **GitHub Webhook Setup**: Configured a webhook under **Settings → Webhooks** in the GitHub repository pointing to `http://44.204.213.151:8080/github-webhook/`:

  ![GitHub repository webhook pointing to Jenkins controller](images/08-github-webhook-config.png)

- **Triggering via Commit**: Pushed a commit to `main` updating `docker-compose.yml`, which automatically sent a webhook event to Jenkins:

  ![GitHub commit triggering the webhook](images/09-github-commit-trigger.png)

---

## Pipeline Stages (`ContainerCICD`)

Defined in `Jenkinsfile` and executed on `node-agent`:

| Stage | Description | Build #19 (Initial Deploy) | Build #21 (App Update) |
| :--- | :--- | :--- | :--- |
| **1. Cloning the Code** | Clones the `main` branch from `https://github.com/mayursureshnair/jenkins.git` into `~/workspace/ContainerCICD` | `582ms` | `379ms` |
| **2. Building the Image** | Builds the Docker image (`docker build -t flask-app:latest .`) using `Dockerfile` (`python:3.14-slim`) | `12s` | `12s` |
| **3. Pushing the Image to Dockerhub** | Authenticates via `DockerHubCred`, tags `mayursureshnair/flask-app:latest`, and pushes to Docker Hub | `3s` | `3s` |
| **4. Deploying on EC2** | Runs `docker compose up -d` to launch or recreate `containercicd-flask-app-1` on port `5000` | `910ms` | `12s` |

> **Performance Improvement:** End-to-end execution dropped from **15+ minutes** to **under 20 seconds** on initial deployment (Build `#19`) and **~25 seconds** average across subsequent zero-conflict redeployments (Builds `#20` and `#21`).

- **GitHub Hook Log**: Jenkins received the push event from GitHub, ran `git ls-remote`, detected changes on `refs/heads/main` in `0.12 sec`, and triggered Build `#19`:

  ![Jenkins GitHub Hook Log detecting commit on main](images/12-github-hook-log.png)

- **Pipeline Execution in Progress**: Stage View showing Build `#19` cloning in `582ms` and building the Docker image:

  ![Pipeline Stage View in progress for Build #19](images/10-pipeline-stage-view-running.png)

- **Pipeline Completion**: All 4 stages completed cleanly in under 20 seconds:

  ![Pipeline Stage View for Build #19](images/11-pipeline-stage-view-build19.png)

---

## Troubleshooting & Fix: Port `5000` Conflict on Redeployment

### Problem
When pushing a new code change while a previous container was already running, `docker run` failed during deployment (Build `#8`) because host port `5000` was already bound by the existing container:

```text
Error response from daemon: failed to set up container networking: driver failed programming external connectivity on endpoint flask-app-container (...): Bind for 0.0.0.0:5000 failed: port is already allocated
ERROR: script returned exit code 1
Finished: FAILURE
```

![Build #8 failure due to port 5000 already allocated](images/16-port-5000-conflict-error.png)

### Solution
Replaced manual `docker run` deployment with **Docker Compose** (`docker compose up -d` in `Jenkinsfile` paired with `docker-compose.yml`). When a newer version is pushed, Docker Compose gracefully stops and recreates `containercicd-flask-app-1` on port `5000` without port-allocation errors:

![Commit testing Docker Compose deployment fix](images/17-commit-fixing-error.png)

### Validation
- Updated `templates/index.html` heading from `Simple Calculator` to **`Simple Calculator v2`** and committed the change to `main`:

  ![Commit updating application UI to Simple Calculator v2](images/18-commit-calculator-v2.png)

- GitHub webhooks automatically triggered Builds `#20` and `#21`, both completing cleanly (`SUCCESS`, ~25s average) with zero port `5000` conflicts:

  ![Pipeline Stage View showing consecutive green builds #19, #20, and #21](images/19-pipeline-builds-19-20-21.png)

---

## Verification

1. **Docker Hub Repository**: Confirmed `mayursureshnair/flask-app:latest` was pushed and updated in Docker Hub:

   ![Docker Hub repository mayursureshnair/flask-app](images/13-dockerhub-repository.png)

2. **Running Container on Node Server (`3.92.66.38`, `docker ps`)**: Confirmed container `containercicd-flask-app-1` running `mayursureshnair/flask-app:latest` (`python app.py`) with port mapping `0.0.0.0:5000->5000/tcp`:

   ![Running container verified with docker ps on Node Server](images/14-node-running-container.jpg)

3. **Live Application (Initial Deployment)**: Verified at `http://3.92.66.38:5000` (**Simple Calculator**: `67 + 67` → `Result: 134.0`):

   ![Live Simple Calculator initial deployment](images/15-flask-calculator-v1-live.jpg)

4. **Live Application (Updated `v2` Deployment)**: Verified the automated redeployment at `http://3.92.66.38:5000` serving **Simple Calculator v2** (`123 + 32` → `Result: 155.0`):

   ![Live Simple Calculator v2 after automated redeployment](images/20-flask-calculator-v2-live.jpg)

---

## Monitoring & Alerting (AWS CloudWatch & Amazon SNS)

Both EC2 instances (**Jenkins Controller Server** and **Node Server**) are monitored in **Amazon CloudWatch** with automated email alerting via **Amazon SNS**.

### 1. CloudWatch Dashboard (`Jenkins-Project`)
Created a unified CloudWatch dashboard tracking `Server-CPUUtilization`, `StatusCheckFailed` (`0` failures), and network traffic (`NetworkIn`, `NetworkOut`, `NetworkPacketsIn`, `NetworkPacketsOut`) for both EC2 instances:

![CloudWatch Dashboard Jenkins-Project monitoring both EC2 instances](images/21-cloudwatch-dashboard.png)

### 2. CloudWatch CPU Alarm & Amazon SNS Notifications
- **CloudWatch Metric Alarm**: Configured `Jenkins Server CPU Alarm` (`AWS/EC2` → `CPUUtilization`, `Average`, `5 minutes` period) with threshold `CPUUtilization >= 50` for `1 datapoint within 5 minutes`:

  ![CloudWatch Alarm configuration for Jenkins Server CPU Alarm](images/22-cloudwatch-alarm-details.png)

- **Amazon SNS Topic**: Linked the alarm to an Amazon SNS Standard topic (`CloudWatch_Alarms_Topic`) with a **Confirmed Email** subscription for real-time alert delivery:

  ![Amazon SNS topic CloudWatch_Alarms_Topic with confirmed email subscription](images/23-sns-topic-subscription.png)

### 3. Stress Testing & Alarm Validation (`stress-ng`)
Installed and ran `stress-ng` in **US East (N. Virginia) (`us-east-1`)** to artificially generate CPU load and validate the end-to-end alerting workflow:

- **Alarm State Triggered**: `Jenkins Server CPU Alarm` transitioned from `OK` to **`In alarm`** under EC2 alarms:

  ![CloudWatch showing Jenkins Server CPU Alarm in ALARM state](images/24-cloudwatch-in-alarm.png)

- **CPU Spike Metric Graph**: CPU utilization spiked above the `50%` threshold line, peaking at **~69.34%**:

  ![CloudWatch CPU utilization spike crossing 50 percent threshold during stress-ng](images/25-cloudwatch-cpu-spike-graph.png)

- **SNS Alert Email (`OK -> ALARM`)**: Received the `ALARM: "Jenkins Server CPU Alarm"` email notification when the 5-minute datapoint reached **`60.47%`**:

  ![AWS SNS email notification for OK to ALARM transition](images/26-sns-email-alarm.jpg)

- **SNS Recovery Email (`ALARM -> OK`)**: After stopping `stress-ng`, CPU utilization dropped to **`12.27%`**, automatically transitioning the alarm back to **`OK`** and sending a recovery email notification:

  ![AWS SNS recovery email notification for ALARM to OK transition](images/27-sns-email-ok.jpg)

---

# Jenkins CI/CD Pipeline — Containerized Flask Calculator

An end-to-end automated CI/CD pipeline built with **Jenkins**, **Docker**, **Docker Hub**, **Docker Compose**, and **GitHub Webhooks** across a distributed two-node **AWS EC2** setup, with infrastructure monitoring and alerting powered by **Amazon CloudWatch** and **Amazon SNS**. Every push to the `main` branch automatically triggers Jenkins to build, push, and redeploy a containerized Python Flask calculator application in **~16–27 seconds** (reduced from 15+ minutes).

---

## Architecture Overview

```mermaid
flowchart LR
    Dev["Developer Push (GitHub: main)"] -->|Webhook POST :8080/github-webhook/| Controller["EC2 #1: Jenkins Controller (Master)"]
    Controller -->|Passwordless SSH + ubuntu-key| Clone
    subgraph NodeServer["EC2 #2: Node Server (node-agent, label: node)"]
        Clone["1. Clone Repo"] --> Build["2. Docker Build (flask-app:latest)"]
        Build --> Push["3. Docker Login & Push (DockerHubCred)"]
        Push --> Deploy["4. Docker Compose Up (-d)"]
        Deploy --> App["Flask Calculator Container (:5000)"]
    end
    Push -->|Push Image| Hub[("Docker Hub: mayursureshnair/flask-app:latest")]
    Hub -->|Compose Image| Deploy
```

### Infrastructure (AWS EC2)

| Server Role | OS / Runtime | Key Installed Tools | Purpose | Exposed Port |
| :--- | :--- | :--- | :--- | :--- |
| **Jenkins Controller (Master)** | Ubuntu Linux | JDK, Jenkins (`2.580.3`, `jenkins.service`) | Orchestrates pipeline jobs, credentials, and GitHub webhook triggers | `8080` (Jenkins UI & Webhook) |
| **Node Server (`node-agent`)** | Ubuntu Linux (`amd64`) | Java, Docker, Docker Compose | Executes pipeline stages (`agent { label "node" }`) and hosts the running Flask container | `5000` (Flask Web App) |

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
- **Jenkins Controller EC2**: Installed JDK and Jenkins (`systemctl status jenkins` active and enabled on port `8080`). Opened port `8080` in the EC2 Security Group for UI access and GitHub webhooks.
- **Node Server EC2 (`node-agent`)**: Installed Java (required for the Jenkins SSH agent), Docker, and Docker Compose. Opened port `5000` in the EC2 Security Group for application access.

![Jenkins service running on Controller EC2](images/01-jenkins-controller-service-status.jpg)

![Jenkins Dashboard showing ContainerCICD job and executors](images/02-jenkins-dashboard.jpg)

### 2. Passwordless SSH & Jenkins Agent Configuration
- Configured passwordless SSH authentication between the Jenkins Controller and the Node Server.
- Added the Ubuntu private SSH key in **Manage Jenkins → Credentials** (`System / Global`):
  - **ID**: `ubuntu-key` (SSH Username `ubuntu` with private key)
- Registered the worker instance in **Manage Jenkins → Nodes**:
  - **Name**: `node-agent`
  - **Label**: `node` (matched by `agent { label "node" }` in `Jenkinsfile`)
  - **Executors**: `1`

![Jenkins Nodes showing Built-In Node and node-agent in sync](images/03-jenkins-nodes.png)

### 3. Secure Docker Hub Credentials (No Hardcoded Secrets)
- Generated a Docker Hub **Personal Access Token (PAT)** instead of using an account password.
- Stored credentials in **Manage Jenkins → Credentials** (`Global` scope):
  - **ID**: `DockerHubCred`
  - **Type**: Username with password (with **Treat username as secret** enabled so both username and token are masked in Jenkins console output).
- Bound the credentials dynamically at runtime in `Jenkinsfile` using `withCredentials([usernamePassword(...)])`:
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

![Jenkins Credentials Store with ubuntu-key and DockerHubCred](images/04-jenkins-credentials.png)

![Pipeline credential binding using withCredentials](images/05-pipeline-credential-binding.png)

![DockerHubCred configuration with Treat username as secret](images/06-dockerhub-credential-details.png)

### 4. GitHub Webhook Integration
- Confirmed a clean pre-deployment Docker state on the Node server (`docker images`, `docker ps`, `docker ps -a` empty).
- In the GitHub repository (**Settings → Webhooks**), added a webhook pointing to:
  ```text
  http://<JENKINS_CONTROLLER_IP>:8080/github-webhook/
  ```
- Any push to the `main` branch sends a webhook event to Jenkins, which checks `git ls-remote` via the **GitHub Hook Log** and automatically triggers the `ContainerCICD` pipeline.

![Clean Docker state on Node Server before pipeline execution](images/07-node-clean-docker-state.png)

![GitHub repository webhook pointing to Jenkins controller](images/08-github-webhook-config.png)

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

![Pipeline Stage View in progress for Build #19](images/10-pipeline-stage-view-running.png)

![Pipeline Stage View for Build #19](images/11-pipeline-stage-view-build19.png)

![Jenkins GitHub Hook Log detecting commit on main](images/12-github-hook-log.png)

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
Replaced manual `docker run` deployment with **Docker Compose** (`docker compose up -d` in `Jenkinsfile` paired with `docker-compose.yml`). When a newer version is pushed:
1. Docker Compose detects the updated configuration/image for the `flask-app` service.
2. It gracefully stops and removes the running container (`containercicd-flask-app-1`) and starts the updated container on port `5000` without port-allocation errors.

![Commit testing Docker Compose deployment fix](images/17-commit-fixing-error.png)

### Validation
- Updated `templates/index.html` heading from `Simple Calculator` to **`Simple Calculator v2`** and pushed to `main`.
- Webhook automatically triggered Builds `#20` and `#21`, both completing cleanly (`SUCCESS`) with no port `5000` errors.

![Commit updating application UI to Simple Calculator v2](images/18-commit-calculator-v2.png)

![Pipeline Stage View showing consecutive green builds #19, #20, and #21](images/19-pipeline-builds-19-20-21.png)

---

## Verification

1. **Docker Hub**: Confirmed `mayursureshnair/flask-app:latest` updated after the pipeline push.
2. **Node Server (`docker ps`)**: Confirmed container `containercicd-flask-app-1` running `mayursureshnair/flask-app:latest` (`python app.py`) with port mapping `0.0.0.0:5000->5000/tcp`.
3. **Live Application**:
   - Initial deployment verified at `http://<NODE_SERVER_IP>:5000` (**Simple Calculator**: `67 + 67` → `Result: 134.0`).
   - Redeployment verified after pushing the UI update (**Simple Calculator v2**: `123 + 32` → `Result: 155.0`).

![Docker Hub repository mayursureshnair/flask-app](images/13-dockerhub-repository.png)

![Running container verified with docker ps on Node Server](images/14-node-running-container.jpg)

![Live Simple Calculator initial deployment](images/15-flask-calculator-v1-live.jpg)

![Live Simple Calculator v2 after automated redeployment](images/20-flask-calculator-v2-live.jpg)

---

## Monitoring & Alerting (AWS CloudWatch & Amazon SNS)

Both EC2 instances (**Jenkins Controller Server** and **Node Server**) are monitored in **Amazon CloudWatch** with automated email alerting via **Amazon SNS**.

### 1. CloudWatch Dashboard (`Jenkins-Project`)
Created a unified CloudWatch dashboard tracking key EC2 metrics across both instances:
- **`Server-CPUUtilization`**: Real-time CPU utilization (`%`) comparison between the Jenkins Controller and Node Server.
- **`StatusCheckFailed`**: Instance/system health checks (`0` failures).
- **Network Throughput & Packets**: `NetworkIn`, `NetworkOut`, `NetworkPacketsIn`, and `NetworkPacketsOut` for both servers.

![CloudWatch Dashboard Jenkins-Project monitoring both EC2 instances](images/21-cloudwatch-dashboard.png)

### 2. CloudWatch CPU Alarm & Amazon SNS Notifications
- **Alarm Name**: `Jenkins Server CPU Alarm` (`AWS/EC2` → `CPUUtilization`, `Average`, `5 minutes` period)
- **Threshold Condition**: `CPUUtilization >= 50` for `1 datapoint within 5 minutes`
- **Notification Action**: Linked to an Amazon SNS Standard topic (`CloudWatch_Alarms_Topic`) with a **Confirmed Email** subscription so alerts are sent immediately when CPU usage crosses 50%.

![CloudWatch Alarm configuration for Jenkins Server CPU Alarm](images/22-cloudwatch-alarm-details.png)

![Amazon SNS topic CloudWatch_Alarms_Topic with confirmed email subscription](images/23-sns-topic-subscription.png)

### 3. Stress Testing & Alarm Validation (`stress-ng`)
- Installed and ran `stress-ng` to artificially generate CPU load and test the alerting pipeline in **US East (N. Virginia) (`us-east-1`)**.
- **Alert Triggered (`OK -> ALARM`)**: CPU utilization crossed the `50%` threshold (5-minute datapoint at **`60.47%`**, peaking up to **~69.34%** on the metric graph), transitioning `Jenkins Server CPU Alarm` to **`In alarm`** and delivering an `ALARM: "Jenkins Server CPU Alarm"` email notification via SNS.
- **Recovery (`ALARM -> OK`)**: After stopping `stress-ng`, CPU utilization dropped to **`12.27%`**, automatically transitioning the alarm back to **`OK`** and sending a recovery email notification.

![CloudWatch showing Jenkins Server CPU Alarm in ALARM state](images/24-cloudwatch-in-alarm.png)

![CloudWatch CPU utilization spike crossing 50 percent threshold during stress-ng](images/25-cloudwatch-cpu-spike-graph.png)

![AWS SNS email notification for OK to ALARM transition](images/26-sns-email-alarm.jpg)

![AWS SNS recovery email notification for ALARM to OK transition](images/27-sns-email-ok.jpg)

---

## Running Locally

### Using Docker Compose
```bash
docker compose up -d
```
Then open `http://localhost:5000` in your browser.

### Using Python Directly
```bash
pip install -r requirements.txt
python app.py
```

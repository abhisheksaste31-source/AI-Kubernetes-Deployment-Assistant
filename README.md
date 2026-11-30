# ☸️ AI Kubernetes Deployment Assistant

> AI-assisted application deployment from GitHub to Kubernetes using MCP, Ollama, Docker and AWS.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-Local%20LLM-black) ![MCP](https://img.shields.io/badge/MCP-Tool%20Integration-blue)

## 📖 Overview

A Python-based DevOps automation project that combines a Streamlit dashboard, local LLM-assisted repository analysis and Model Context Protocol (MCP) tools to simplify application containerization and Kubernetes deployment. It brings repository selection, analysis, image building, publishing and deployment into one workflow.

## ✨ Key Features

- GitHub repository and branch selection
- Rule-based framework detection and Ollama-assisted analysis
- Dockerfile generation when a repository does not provide one
- Docker image build and Docker Hub publishing
- Kubernetes namespace, replica and container port configuration
- Kubernetes deployment and pod status reporting
- AWS LoadBalancer service integration and application URL retrieval
- Modular MCP servers for GitHub, Git, Docker and Kubernetes

## 🏗️ Architecture

![AI Kubernetes Deployment Assistant Architecture](Architucture/Architecture-new.png)

### Architecture Workflow

```mermaid
flowchart TD
 U[User] --> UI[Streamlit Dashboard]
 UI --> O[Python Orchestrator]
 O --> AI[Ollama / Llama 3.1]
 O --> GH[GitHub MCP]
 O --> G[Git MCP]
 G --> W[Local Workspace]
 W --> DF[Dockerfile Generator]
 DF --> D[Docker MCP]
 D --> H[Docker Hub]
 O --> K[Kubernetes MCP]
 H --> C[kOps Kubernetes Cluster on AWS]
 K --> C
 C --> S[AWS LoadBalancer Service]
 S --> A[Application URL]
```

## 📸 Project Screenshots

### Application Screenshot 1

![Application screenshot 1](Architucture/Screenshot%202026-11-30%20180615.png)

### Application Screenshot 2

![Application screenshot 2](Architucture/Screenshot%202026-11-30%20164505.png)

## 🔄 Deployment Workflow

1. Select a GitHub repository and branch in the dashboard.
2. Analyze the repository structure and application framework.
3. Clone the source into a local workspace.
4. Use an existing Dockerfile or generate one based on the detected application type.
5. Build the container image and publish it to Docker Hub.
6. Configure the namespace, replica count and application port.
7. Apply Kubernetes Deployment and LoadBalancer Service resources.
8. Inspect deployment status, pods and the external application URL.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend and orchestration |
| Streamlit | Interactive dashboard |
| MCP / FastMCP | Tool integration |
| Ollama / Llama 3.1 | Local AI-assisted analysis |
| GitHub / Git | Source repository management |
| Docker / Docker Hub | Container build and registry |
| Kubernetes / kubectl | Application orchestration |
| kOps | Kubernetes cluster management |
| AWS | Cloud infrastructure and load balancing |

## 📂 Repository Structure

```text
AI-Kubernetes-Deployment-Assistant/
├── Architucture/          # Architecture assets
├── agent/                 # Agent modules
├── config/                # Application configuration
├── frontend/              # Streamlit UI
│   └── app.py
├── mcp_servers/           # MCP tool servers
├── services/              # Analysis and deployment services
├── tests/                 # Tests
├── workspace/             # Workspace directory
├── .gitignore
├── requirements.txt
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Python 3 and pip
- Git, Docker and kubectl installed
- A running Kubernetes cluster with a configured kubeconfig
- Docker Hub account and GitHub access
- A reachable Ollama server with the configured model installed
- AWS cloud load balancer integration if using AWS external services

### 1. Clone and install

```bash
git clone https://github.com/abhisheksaste31-source/AI-Kubernetes-Deployment-Assistant.git
cd AI-Kubernetes-Deployment-Assistant
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Configure environment

Create a local `.env` file. Example values for settings used by the deployment and Dockerfile services:

```dotenv
DOCKER_USERNAME=your-dockerhub-username
DOCKER_REGISTRY=docker.io
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3.1:8b
```

Configure any GitHub authentication variables required by your local configuration and MCP servers. Never commit real tokens or credentials. The default clone workspace in the current implementation is `/root/ai-k8s-workspaces`; adjust it consistently in the Git server and orchestrator for non-root environments.

### 3. Verify infrastructure

```bash
docker login
kubectl get nodes
kubectl get namespaces
ollama pull llama3.1:8b
```

Run the Ollama command on the host running Ollama, if it is remote.

### 4. Launch the dashboard

```bash
python -m streamlit run frontend/app.py --server.address 127.0.0.1 --server.port 8501
```

Open `http://localhost:8501`. For remote access, use an SSH tunnel or an authenticated HTTPS reverse proxy.

## 🔍 Kubernetes Verification

```bash
kubectl get deployments -n ai-deployments
kubectl get pods -n ai-deployments
kubectl get svc -n ai-deployments
kubectl rollout status deployment/<app-name> -n ai-deployments
kubectl logs deployment/<app-name> -n ai-deployments
```

Replace `<app-name>` with the deployed application name. External load balancer provisioning may take time.

## 🔐 Security & Operational Considerations

- Keep `.env`, tokens, private keys and kubeconfig out of version control.
- Review generated Dockerfiles before building untrusted repositories.
- Use least-privilege IAM and Kubernetes RBAC permissions.
- Exclude sensitive files from container build contexts and public web directories.
- Verify application dependencies, runtime ports and database configuration before deployment.
- Restrict dashboard access and use trusted HTTPS endpoints.
- AWS infrastructure and LoadBalancer services may incur charges.

## 🧪 Project Status & Roadmap

This project is a hands-on DevOps automation implementation. Framework-aware Dockerfile generation and port handling are being refined. Legacy Django compatibility, dependency detection, production-grade readiness probes, secure build isolation and end-to-end validation remain areas for improvement. A running pod or provisioned LoadBalancer does not by itself prove application health.

Planned enhancements include Helm-based deployments, automated security scanning, approval gates, rollback automation, metrics and AI-assisted failure diagnosis.

## 👨‍💻 Author

**Abhishek Saste**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Abhishek%20Saste-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abhisheksaste) [![GitHub](https://img.shields.io/badge/GitHub-abhisheksaste31--source-181717?logo=github&logoColor=white)](https://github.com/abhisheksaste31-source)

## ⭐ Support

If you find this project useful, consider starring the repository and sharing feedback through GitHub Issues.

---

**Built with curiosity for AI, DevOps and cloud-native automation.**

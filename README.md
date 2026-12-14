# End-to-End DevOps Automation Project

## Project Overview

This project demonstrates an end-to-end DevOps automation workflow by integrating Git, GitHub, Jenkins, Python Flask, Pytest, Docker, Docker Hub, Terraform, AWS, Kubernetes (Amazon EKS), Nginx and Amazon CloudWatch.

The main objective is to automate application testing, containerization, infrastructure provisioning, deployment and monitoring using DevOps tools and practices.

## Technologies Used

| Category | Technologies |
|---|---|
| Programming | Python, Flask |
| Version Control | Git, GitHub |
| CI/CD | Jenkins |
| Testing | Pytest |
| Containerization | Docker |
| Container Registry | Docker Hub |
| Infrastructure as Code | Terraform |
| Cloud Platform | AWS |
| Container Orchestration | Kubernetes, Amazon EKS |
| Web Server | Nginx |
| Monitoring | Amazon CloudWatch |
| Logging | CloudWatch Logs, Fluent Bit |

## Project Architecture

```text
Developer
   |
   v
Git and GitHub
   |
   v
Jenkins CI/CD Pipeline
   |
   v
Install Dependencies
   |
   v
Automated Testing (Pytest)
   |
   v
Docker Image Build
   |
   v
Docker Hub
   |
   v
Terraform
   |
   v
AWS Infrastructure
   |
   +----------------------+
   |                      |
   v                      v
AWS EC2 + Nginx       Amazon EKS
                          |
                          v
                  Kubernetes Deployment
                          |
                          v
                     Flask Pods
                          |
                          v
                   Kubernetes Service
                          |
                          v
                    Application
                          |
                          v
                 Amazon CloudWatch
                 Monitoring and Logging
```

## Project Structure

```text
End-to-End-devops-automation/
│
├── app/
│   └── app.py
│
├── tests/
│   ├── __init__.py
│   └── test_app.py
│
├── docker/
│   └── Dockerfile
│
├── k8s/
│   ├── cluster.yaml
│   ├── deployment.yaml
│   └── service.yaml
│
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── .terraform.lock.hcl
│
├── Jenkinsfile
├── requirements.txt
├── .dockerignore
└── .gitignore
```

## Implementation

### 1. Python Flask Application

- Developed a Flask application.
- Created a home endpoint (`/`).
- Created a health-check endpoint (`/health`).

### 2. Git and GitHub

- Created a GitHub repository.
- Managed project files using Git.
- Committed and pushed configuration and application files to GitHub.

### 3. Jenkins CI/CD Pipeline

Created an automated Jenkins pipeline with the following stages:

1. Checkout source code from GitHub.
2. Create a Python virtual environment.
3. Install application dependencies.
4. Execute automated tests using Pytest.
5. Build the Docker image.
6. Verify the Docker image.
7. Authenticate with Docker Hub.
8. Push the Docker image to Docker Hub.

### 4. Automated Testing

Used Pytest to validate the Flask application.

Tests include:
- Home endpoint response.
- Health endpoint response.

Both application tests passed successfully.

### 5. Docker and Docker Hub

- Created a Dockerfile using Python 3.12 slim.
- Containerized the Flask application.
- Built and tested the Docker image.
- Configured Jenkins to push the image automatically to Docker Hub.

**Docker Hub Image:**

`gowthamidakkili/end-to-end-devops-app:1.0`

### 6. Terraform and AWS Infrastructure

Used Terraform to provision AWS infrastructure.

Resources created:
- AWS EC2 instance.
- AWS Security Group.
- HTTP access configuration.
- Nginx web server installation through EC2 user data.

Verified the EC2 web server using its public IP address.

### 7. Kubernetes Deployment Using Amazon EKS

Created an Amazon EKS cluster and managed worker node group.

Implemented:
- Kubernetes Deployment.
- ReplicaSet.
- Two Flask application Pods.
- Readiness and liveness probes.
- NodePort Service.
- Application and health endpoint verification.

Both application Pods reached the Running state.

### 8. Monitoring and Logging Using Amazon CloudWatch

Configured AWS CloudWatch monitoring for Amazon EKS.

Implemented:
- EKS control-plane logging.
- CloudWatch Observability add-on.
- CloudWatch Agent.
- Fluent Bit.
- Container Insights metrics.
- Application and Kubernetes log collection.
- CloudWatch dashboard for CPU and memory utilization.
- EC2 CPU utilization alarm.

Configured one-day log retention to limit stored log data.

## Application Endpoints

| Endpoint | Purpose |
|---|---|
| `/` | Displays the project welcome message |
| `/health` | Returns application health status |

Example health response:

```json
{
  "status": "healthy"
}
```

## Running the Application Locally

Clone the repository:

```bash
git clone https://github.com/gowthamidakkili07-debug/End-to-End-devops-automation.git

cd End-to-End-devops-automation
```

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run tests:

```bash
python -m pytest -v
```

Start the Flask application:

```bash
python app/app.py
```

Open:

- http://localhost:5000
- http://localhost:5000/health

## Key DevOps Concepts Demonstrated

- Continuous Integration and Continuous Delivery (CI/CD).
- Infrastructure as Code (IaC).
- Automated application testing.
- Docker image creation and registry management.
- Kubernetes container orchestration.
- AWS cloud infrastructure provisioning.
- Application health checks.
- Cloud monitoring and centralized logging.
- Automated deployment workflows.

## Project Outcome

Successfully implemented an end-to-end DevOps workflow integrating application development, automated testing, CI/CD, Docker, Terraform, AWS, Kubernetes and CloudWatch.

The project demonstrates practical experience with DevOps automation and cloud-native application deployment.

## Repository

GitHub: https://github.com/gowthamidakkili07-debug/End-to-End-devops-automation

## Project Documentation

[View Complete Project Documentation (PDF)](https://github.com/gowthamidakkili07-debug/End-to-End-devops-automation/blob/main/Project%20Documentation-End-To-End%20Devops%20Automation.pdf)

Docker Hub: https://hub.docker.com/r/gowthamidakkili/end-to-end-devops-app

---

**Note:** AWS resources used during practical implementation are intended to be removed after testing to avoid unnecessary cloud charges.

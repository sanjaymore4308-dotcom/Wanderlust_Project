# Wanderlust Mega Project – DevSecOps + GitOps Deployment on AWS EKS

## Project Overview

This project deploys the full-stack **Wanderlust** application using modern DevOps tools and AWS cloud infrastructure. The original application repository was forked, and I implemented the complete DevSecOps and GitOps workflow around it: automated security scanning, Docker image builds, Kubernetes deployment on AWS EKS, and Argo CD for continuous delivery.

## Technologies Used

| Category | Tools |
|---|---|
| Cloud | AWS (EC2, EKS) |
| Containerization | Docker, Docker Hub |
| CI/CD | Jenkins (CI job + CD job) |
| GitOps | Argo CD |
| Code Quality and Security | SonarQube, Trivy, OWASP Dependency-Check |
| Source Control | GitHub |
| Database and Cache | MongoDB, Redis |
| Notifications | Jenkins email notification (Gmail) |

## Architecture

```
Developer → GitHub → Jenkins CI Job → OWASP → SonarQube → Trivy → Docker Build & Push (Docker Hub)
                          │
                          └─ Triggers Jenkins CD Job → Update image tags in K8s manifests → GitHub
                                                                                              │
                                                       Email notification ← AWS EKS ← Argo CD ┘
```


<img width="853" height="480" alt="DevSecOps+GitOps" src="https://github.com/user-attachments/assets/a1725829-ad29-4c72-bb25-9b6cc53451b2" />


## CI/CD Pipelines

### CI Pipeline (`wonderlust`)

1. Validate parameters
2. Workspace cleanup
3. Git code checkout
4. Trivy filesystem scan
5. OWASP Dependency-Check
6. SonarQube code analysis
7. SonarQube Quality Gate (**Passed**)
8. Export environment variables
9. Docker build and push for frontend and backend
10. Trigger the CD job

### CD Pipeline (`wanderlust_CD`)

1. Workspace cleanup
2. Git checkout
3. Verify Docker image tags
4. Update Kubernetes manifests with the new image tags
5. Commit and push the updated manifests to GitHub
6. Send an email notification with the build status and image names

Argo CD then picks up the manifest change from GitHub and syncs it to the EKS cluster.

## Project Implementation

1. Forked the original Wanderlust application repository.
2. Built Docker images for frontend and backend.
3. Configured Jenkins CI and CD pipelines.
4. Integrated Trivy, OWASP Dependency-Check, and SonarQube for security and quality checks.
5. Pushed Docker images to Docker Hub.
6. Created Kubernetes Deployments and Services.
7. Deployed frontend, backend, MongoDB, and Redis on AWS EKS.
8. Connected Argo CD with GitHub for GitOps-based deployment.
9. Used Argo CD to synchronize Kubernetes manifests and monitor resources.
10. Configured email notifications for CD builds.

## Kubernetes Resources

| Component | Kubernetes Resource |
|---|---|
| Frontend | Deployment + Service |
| Backend | Deployment + Service |
| MongoDB | Deployment + Service |
| Redis | Deployment + Service |

## Challenges Faced & Solutions

### 1. MongoDB and Redis Pods Stuck in Pending State

**Challenge:** MongoDB and Redis pods were stuck in Pending state because both deployments used an unbound PersistentVolumeClaim (PVC).

**Solution:**
- Checked pod events using `kubectl get events`.
- Identified the incorrect PVC dependency.
- Updated the MongoDB and Redis manifests.
- Used `emptyDir` for temporary MongoDB storage.
- Removed the unnecessary PVC volume from Redis.
- Applied the corrected manifests using `kubectl apply`.

**Result:** Both MongoDB and Redis pods reached Running status.

### 2. Persistent Volume and Storage Configuration

**Challenge:** The PVC was waiting for an EBS volume provisioner, but the EBS CSI driver was not configured.

**Solution:**
- Investigated PVC and PV status.
- Removed the dependency on EBS persistent storage for this demo.
- Used Kubernetes `emptyDir` for temporary storage.

**Result:** The application ran without installing the EBS CSI driver.

> **Note:** `emptyDir` is temporary storage. Data can be lost when the pod is deleted or rescheduled. For production, install the EBS CSI driver and use persistent volumes.

### 3. Argo CD OutOfSync and Degraded Status

**Challenge:** Argo CD showed OutOfSync and Degraded because the manifests and existing cluster resources had storage configuration differences.

**Solution:**
- Inspected the Argo CD Application status.
- Checked application resources and sync history.
- Corrected the MongoDB and Redis manifests.
- Applied the updated configurations and re-synced.

**Result:** The corrected resources were deployed and the application reached Healthy status. Auto-sync is currently disabled, so syncs are triggered manually.

### 4. Port Forwarding Error

**Challenge:** Port forwarding failed because port 8080 was already in use.

**Solution:**
- Identified that the local port was occupied.
- Used port 8081 instead.
- Configured the EC2 Security Group inbound rule for TCP port 8081.

**Result:** The frontend was accessible in the browser through port forwarding.

### 5. Failed Pipeline Runs

**Challenge:** CD builds #14 and #16 failed before the pipeline became stable.

**Solution:** Reviewed the console logs, fixed the pipeline issues, and re-ran until builds #17 and #18 succeeded.

**Result:** Stable, successful CD pipeline with email notifications.

### 6. Application Component Communication

**Challenge:** Frontend, backend, MongoDB, and Redis needed to communicate correctly inside the EKS cluster.

**Solution:**
- Configured Kubernetes Services.
- Used service DNS names for MongoDB and Redis connectivity.
- Checked pod and service status using `kubectl`.

**Result:** All components reached Running status.

## What I Learned

- Building a DevSecOps pipeline with shift-left security scanning
- Docker image building and pushing
- Jenkins CI/CD pipeline implementation (CI and CD jobs)
- Kubernetes Deployments, Services, and storage (PV/PVC, `emptyDir`)
- AWS EKS deployment
- GitOps with Argo CD, with Git as the single source of truth
- Kubernetes and pipeline troubleshooting
- Port forwarding and network access via security groups

## Project Screenshots

Add the images in this order (store them in a `screenshots/` folder):

<img width="1917" height="866" alt="Screenshot 2026-12-02 013129" src="https://github.com/user-attachments/assets/a0bc1ae6-daf8-4780-9939-7be5a97697c9" />


<img width="1907" height="860" alt="Screenshot 2026-12-02 012024" src="https://github.com/user-attachments/assets/de0f93ee-b878-4d4c-885d-3e8bc7d0c6c3" />

<img width="1917" height="807" alt="Screenshot 2026-12-02 012900" src="https://github.com/user-attachments/assets/9b8f19aa-a750-4bfe-ae0e-4d99251ec6ff" />

<img width="1916" height="857" alt="Screenshot 2026-12-02 013008" src="https://github.com/user-attachments/assets/ad23ba04-4fde-4d93-92a3-069fa763efa9" />

<img width="1916" height="867" alt="Screenshot 2026-12-02 011637" src="https://github.com/user-attachments/assets/0a54f5a3-af76-432b-9922-8b8966cd1335" />

<img width="1556" height="755" alt="Screenshot 2026-12-02 011934" src="https://github.com/user-attachments/assets/c2583085-748e-49c4-bc3f-133ee578222a" />

<img width="1917" height="796" alt="Screenshot 2026-12-02 012628" src="https://github.com/user-attachments/assets/3c4d9f83-fb8a-4ea3-a19e-f573f2132714" />



```

> Blur public IPs, email addresses, instance IDs, and account names before committing screenshots.

## Repository

GitHub: https://github.com/sanjaymore4308-dotcom/Wanderlust-Mega-Project

---

This project was completed as a hands-on DevOps learning project to gain practical experience with cloud deployment, CI/CD, DevSecOps, Kubernetes, and GitOps.

**Learning by Doing 🚀**

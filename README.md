**GitOps-Based Kubernetes Deployment using Gitea, Harbor & Argo CD**  

**1. Project Overview**  
This project demonstrates a GitOps-based deployment workflow for a containerized Python Flask Infrastructure Monitoring Dashboard using Gitea, Harbor, Argo CD, and Kubernetes.  
The primary objective is to automate application deployment and minimize manual Kubernetes deployment activities by using Git as the single source of truth.  
Gitea is used to manage application code and Kubernetes manifests, Harbor stores container images, and Argo CD continuously monitors the GitOps repository to synchronize the desired application state with the Kubernetes cluster.  
Whenever Kubernetes manifest changes are committed and pushed to the GitOps repository, Argo CD detects the changes and synchronizes the cluster automatically when Auto Sync is enabled.  

**2. Architecture Overview**  
The project follows a GitOps architecture in which Git maintains the desired state of the application, and Argo CD ensures that the Kubernetes cluster matches that state.

**Deployment Flow:**  
1. Application code is maintained in the Gitea repository.  
2. The application container image is built using Podman/Docker.  
3. The container image is tagged and pushed to Harbor Container Registry.  
4. The Kubernetes deployment manifest is updated with the required image version.  
5. Updated manifests are committed and pushed to the GitOps repository.  
6. Argo CD continuously monitors the configured Git repository.  
7. Argo CD detects changes and synchronizes Kubernetes resources.  
8. Kubernetes performs the required application deployment or rolling update.  

**4. Technologies Used**  
Category| Technology  
Source Code Management| Gitea, Git  
GitOps| GitOps  
Continuous Delivery| Argo CD  
Container Registry| Harbor  
Containerization| Podman, Docker  
Container Orchestration| Kubernetes  
Application Framework| Python Flask  
Configuration Management| YAML  
Networking| Kubernetes Service, Ingress  

**5. Key Features**  
- GitOps-based application deployment.  
- Git as the single source of truth.  
- Automated Kubernetes synchronization using Argo CD.  
- Container image management through Harbor.  
- Containerized Python Flask application.  
- Kubernetes Deployment and Service configuration.  
- Ingress-based application access.  
- Namespace-based resource isolation.  
- Declarative application configuration.  
- Application rollout and deployment validation.  

**6. Prerequisites**  
Before implementing this project, ensure the following tools and components are available:  
- Linux environment.  
- Kubernetes cluster.  
- kubectl command-line tool.  
- Gitea Git repository.  
- Harbor Container Registry.  
- Argo CD installed in the Kubernetes cluster.  
- Docker or Podman.  
- Kubernetes Ingress Controller.  
- Python and Flask for application development.  

**7. Repository Structure**  
gitops-argocd-kubernetes-monitoring-dashboard/  
│
├── application/  
│   ├── app.py  
│   ├── requirements.txt  
│   └── Dockerfile  
│
├── manifests/  
│   ├── namespace.yaml  
│   ├── deployment.yaml  
│   ├── service.yaml  
│   └── ingress.yaml  
│
├── argocd/  
│   └── application.yaml  
│
├── architecture/  
│   ├── architecture-overview.png  
│   └── gitops-flow.png  
│
├── screenshots/  
│   ├── argocd-dashboard.png  
│   ├── kubernetes-pods.png  
│   ├── harbor-registry.png  
│   └── application-dashboard.png  
│
└── README.md  

**8. Kubernetes Resources**  
**Namespace:** Creates a separate namespace to isolate application resources from other workloads in the Kubernetes cluster. 
**Deployment:** Manages application pods, container image versions, replica configuration, and rolling updates.  
**Service:** Provides stable internal network access to the application pods.  
**Ingress:** Exposes the application externally through HTTP routing using a Kubernetes Ingress Controller.  
**Image Pull Secret:** For private Harbor repositories, Kubernetes uses an image pull secret to authenticate and retrieve container images. Registry credentials must be stored securely and must never be committed to the Git repository.

**9. Common Kubernetes Commands**  
**Create Namespace:** kubectl apply -f manifests/namespace.yaml  
**Check Application Pods:** kubectl get pods -n monitoring  
**Check Services:** kubectl get svc -n monitoring  
**Check Ingress:** kubectl get ingress -n monitoring  
**Check Deployment Status:** kubectl rollout status deployment/monitoring-dashboard -n monitoring  
**View Application Logs:** kubectl logs <pod-name> -n monitoring  
**Describe Pod:** kubectl describe pod <pod-name> -n monitoring  
**Check Deployment Details:** kubectl get deployment monitoring-dashboard -n monitoring -o wide  

**10. Argo CD Synchronization**  
Argo CD continuously monitors the configured GitOps repository and compares the desired configuration stored in Git with the live Kubernetes cluster state.  
When a Kubernetes manifest is modified, the updated configuration is committed and pushed to Gitea.  
**Example:** 
git add .  
git commit -m "Updated deployment configuration"  
git push origin main  

When Auto Sync is enabled, Argo CD automatically detects the repository changes and applies the updated configuration to the Kubernetes cluster.

**Argo CD Synchronization Features**  
**Automated Sync:**  
Automatically applies changes from the Git repository to the Kubernetes cluster.

**Self-Heal:**  
When enabled, Argo CD detects configuration drift in live Kubernetes resources and reconciles them with the desired state stored in Git.

**Pruning:**  
When enabled, Argo CD can remove resources that are no longer defined in the Git repository.

**11. Validation and Testing**  
The following validation activities were performed during project implementation:
**Replica Scaling Test**  
Updated the replica count in the Kubernetes deployment manifest and verified the corresponding pod scaling after synchronization.

**Container Image Update Test**  
Modified the container image version in the deployment manifest and verified the application rollout in Kubernetes.

**Argo CD Auto Sync Verification**  
Verified that Git repository changes were detected and synchronized with the Kubernetes cluster without manually triggering deployment synchronization.

**Deployment Status Validation**  
Verified pod status, deployment availability, and application accessibility.

**Self-Healing Validation**  
Validated resource reconciliation behavior where applicable, based on the configured Argo CD self-heal settings.

**12. Troubleshooting**  
**Issue 1: ImagePullBackOff**  
**Problem:**  
Kubernetes pods failed to pull container images from the Harbor registry.  

**Possible Cause:**  
- Incorrect image repository or tag.  
- Registry authentication issue.  
- Image pull secret configuration issue.  
- Registry connectivity issue.  

**Resolution:**
- Verified image availability in Harbor.  
- Checked the image name and tag in the deployment manifest.  
- Validated registry authentication configuration.  
- Checked image pull secret configuration.  

**Issue 2: 502 Bad Gateway**  
**Problem:**  
The application was inaccessible through Ingress even though the application deployment was successful.  

**Root Cause:**  
The Flask application was listening only on localhost instead of accepting connections from outside the container.  

**Resolution:**  
Updated the Flask application configuration:  
app.run(host="0.0.0.0", port=8080)  
Rebuilt the container image, pushed the updated image to Harbor, updated the Kubernetes deployment manifest, and verified the application through Ingress.  

**Issue 3: Incorrect Container Image Version**  
**Problem:**  
The application deployment did not use the expected container image version.  

**Root Cause:**  
An incorrect image tag was referenced in the Kubernetes deployment manifest.  

**Resolution:**  
Updated the deployment manifest with the correct image repository and tag, committed the changes to Gitea, and verified synchronization through Argo CD.  

**14. Security Considerations**  
- Never commit passwords, API tokens, or private keys.  
- Store Harbor registry credentials securely using Kubernetes Secrets.  
- Avoid exposing internal server information and infrastructure details.  
- Use sanitized configuration files for public demonstrations.  
- Do not upload confidential company source code or customer data.  

**15. Benefits Achieved**  
- Reduced manual Kubernetes deployment activities.  
- Improved deployment consistency.  
- Automated synchronization between Git and Kubernetes.  
- Centralized container image management.  
- Simplified application rollout and version management.  
- Improved visibility into application deployment status.  
- Better control over the desired application state.  

**16. Future Enhancements  **  
- Integrate Prometheus and Grafana for application monitoring.  
- Implement automated image building and pushing through CI/CD.  
- Introduce Helm charts for Kubernetes deployments.  
- Implement Role-Based Access Control (RBAC).  
- Extend deployment workflows across DEV, QA, and PROD environments.  
- Integrate automated vulnerability scanning using Trivy.  

**17. Learning Outcomes**  
Through this project, I gained practical experience in:  
- GitOps implementation.  
- Gitea repository management.  
- Argo CD configuration and synchronization.  
- Kubernetes application deployment.  
- Harbor container registry management.  
- Docker and Podman image management.  
- Kubernetes networking using Services and Ingress.  
- Application troubleshooting and deployment validation.

**Author**  
Pranjali Jagtap  
DevOps Engineer | Aspiring SRE  
Technologies: Linux | Kubernetes | GitOps | Argo CD | Gitea | Harbor | Podman | Docker | Terraform | Ansible  
LinkedIn: "Pranjali Jagtap" (https://linkedin.com/in/pranjali-jagtap-83755b285)

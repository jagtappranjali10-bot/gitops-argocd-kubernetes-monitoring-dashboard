**GitOps-Based Kubernetes Deployment using Gitea, Harbor & Argo CD**  

**1. Project Overview**  
This project demonstrates a GitOps-based deployment workflow for a containerized Python Flask Infrastructure Monitoring Dashboard (**vm-dashboard**) using **Gitea**, **Harbor**, **Argo CD**, and **Kubernetes**.

The primary objective is to automate application deployment and minimize manual Kubernetes deployment activities by using Git as the single source of truth.
- **Gitea** (`https://gitea.qa.local/PranjaliJ/monitoring-app.git` and `https://gitea.qa.local/PranjaliJ/infra-monitoring-gitops.git`) is used to manage application source code, CI/CD configuration, and Kubernetes manifests.
- **Harbor** (`https://harbor.qa.local`) stores versioned container images under `monitoring-dashboard/monitoring-app`.
- **Argo CD** (`https://argocd.qa.local`) continuously monitors the GitOps repository (`infra-monitoring-gitops`) to synchronize the desired application state with the Kubernetes cluster (`infra-app` namespace).
Whenever Kubernetes manifest changes (such as updating the container image tag to `v4`) are committed and pushed to the GitOps repository, Argo CD detects the changes and synchronizes the cluster automatically when Auto Sync is enabled.

**2. Architecture Overview**  
The project follows a GitOps architecture in which Git maintains the desired state of the application, and Argo CD ensures that the Kubernetes cluster matches that state.

**Deployment Flow**  
1. Application code (`app.py`, `Dockerfile`, `requirements.txt`, `.gitlab-ci.yml`) is maintained in the `monitoring-app` Gitea repository.
2. The application container image is built using **Podman** or **Docker** (configured to run on port `8080`).
3. The container image is tagged (e.g., `v4`) and pushed to the **Harbor** Container Registry (`monitoring-dashboard/monitoring-app`).
4. The Kubernetes deployment manifest (`deployment.yaml`) in `infra-monitoring-gitops` is updated with the required image version.
5. Updated manifests are committed and pushed to the GitOps repository (`main` branch).
6. **Argo CD** continuously monitors the configured Git repository (`infra-monitoring-gitops`).
7. Argo CD detects changes and synchronizes Kubernetes resources in the `infra-app` namespace.
8. **Kubernetes** performs the rolling update and serves the dashboard via Service and Ingress.

**3. Manual Kubernetes Deployment (Traditional Approach)**  
Before adopting GitOps, deployments can be performed manually against the cluster using `kubectl` (aliased as `k` in the terminal environment):

**1. Create the target namespace**  
kubectl apply -f manifests/namespace.yaml

**2. Apply Service, Deployment, and Ingress manifests manually**  
kubectl apply -f manifests/service.yaml
kubectl apply -f manifests/deployment.yaml
kubectl apply -f manifests/ingress.yaml

**3. Verify resources in the namespace**  
kubectl get all -n infra-app
kubectl get ingress -n infra-app

**Manual Image Update & Rollout**
**Update container image directly on the deployment**  
kubectl set image deployment/vm-dashboard \
  monitoring-app=harbor.qa.local/monitoring-dashboard/monitoring-app:v4 \
  -n infra-app

**Monitor rolling update status**  
kubectl rollout status deployment/vm-dashboard -n infra-app

**Roll back if an issue occurs**  
kubectl rollout undo deployment/vm-dashboard -n infra-app  

**4. Technologies Used**  
   ** Category**                   ** Technology **   
Source Code Management               Gitea, Git  
GitOps                               GitOps  
Continuous Delivery                  Argo CD  
Container Registry                   Harbor  
Containerization                     Podman, Docker  
Container Orchestration              Kubernetes   
Application Framework               Python Flask  
Configuration Management            YAML  
Networking                          Kubernetes Service, Ingress  

**5. Key Features**  
- GitOps-based application deployment.  
- Git as the single source of truth.  
- Automated Kubernetes synchronization using Argo CD.   
- Container image management through Harbor.  
- Containerized Python Flask application listening on port 8080.   
- Kubernetes Deployment and Service configuration.  
- Ingress-based application access.  
- Namespace-based resource isolation (infra-app).  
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
├── monitoring-app/  
│   ├── app.py  
│   ├── requirements.txt  
│   └── Dockerfile  
├── monitoring-gitops/  
│   ├── namespace.yaml  
│   ├── deployment.yaml  
│   ├── service.yaml  
│   └── ingress.yaml  
├── gitops-flow.png  
├── screenshots/  
│   ├── argocd-dashboard.png  
│   ├── argocd-application.png  
│   ├── kubernetes-pods.png  
│   ├── harbor-registry.png  
│   ├── application-dashboard.png  
│   ├── gitea-monitoring-app.png  
│   └── gitea-infra-monitoring-gitops.png  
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
- git add .  
- git commit -m "Updated deployment configuration"  
- git push origin main  

When Auto Sync is enabled, Argo CD automatically detects the repository changes and applies the updated configuration to the Kubernetes cluster.

**Argo CD Synchronization Features**  
**1.Automated Sync:**  Automatically applies changes from the Git repository to the Kubernetes cluster.

**2.Self-Heal:**  When enabled, Argo CD detects configuration drift in live Kubernetes resources and reconciles them with the desired state stored in Git.

**3.Pruning:**  When enabled, Argo CD can remove resources that are no longer defined in the Git repository.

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

**13. End-to-End Execution Flow & Commands** 
Here are the commands executed across the full workflow from code/image preparation to GitOps synchronization and pod verification:  
**Step 1: Build, Tag, and Push Image to Harbor**   
**1.Clone application repository**    
- git clone [https://gitea.qa.local/PranjaliJ/monitoring-app.git](https://gitea.qa.local/PranjaliJ/monitoring-app.git)    
- cd monitoring-app    

**2.Build image (using docker or podman)**    
- docker build -t harbor.qa.local/monitoring-dashboard/monitoring-app:v4 .
**Or with podman:**     
- podman build -t harbor.qa.local/monitoring-dashboard/monitoring-app:v4 .  

**3.Log in to Harbor and push the image**    
- podman login harbor.qa.local  
- podman push harbor.qa.local/monitoring-dashboard/monitoring-app:v4  
 
**Step 2: Update Manifests in GitOps Repository & Push to Gitea**   
# 1.Clone GitOps repository  
- git clone [https://gitea.qa.local/PranjaliJ/infra-monitoring-gitops.git](https://gitea.qa.local/PranjaliJ/infra-monitoring-gitops.git)  
- cd infra-monitoring-gitops  

**2.Edit deployment.yaml (and other manifests like namespace.yaml, service.yaml, ingress.yaml)**  
**to reference image tag v4**    
- git status  
- git add manifests/deployment.yaml  
- git commit -m "Updated image to v4"  
- git push origin main
- 
**Step 3: Verify Argo CD Sync & Kubernetes Pods**
**1.Check pods in the infra-app namespace**    
- k get po -n infra-app  

**2.Check deployment, service, and ingress in infra-app**    
- kubectl get deploy,svc,ingress -n infra-app  

**3.Watch rollout progress**    
- kubectl rollout status deployment/vm-dashboard -n infra-app
   
**14. Security Considerations**  
- Never commit passwords, API tokens, or private keys.  
- Store Harbor registry credentials securely using Kubernetes Secrets.  
- Avoid exposing internal server information and infrastructure details (such as internal hostnames or IP addresses in screenshots or docs).  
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

**16. Future Enhancements**  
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

**Author:**  
**Pranjali Jagtap**  
**DevOps Engineer | Aspiring SRE**  
**Technologies:** Linux | Kubernetes | GitOps | Argo CD | Gitea | Harbor | Podman | Docker | Terraform | Ansible  
**LinkedIn:** "Pranjali Jagtap" (https://linkedin.com/in/pranjali-jagtap-83755b285)  

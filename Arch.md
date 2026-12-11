# Jenkins Installation on Docker Desktop Kubernetes – Architecture & Summary

This document explains the automated installation of **Jenkins on Docker Desktop Kubernetes using the official Jenkins Helm Chart**.

The objective is to deploy Jenkins inside Kubernetes and configure dynamic Jenkins agent pods with preinstalled CI/CD tools such as Kaniko and kubectl.

## 1. High-level architecture

```text
                         Developer
                             |
                       Pushes code
                             |
                           GitHub
                             |
                       Jenkins Controller
                       (jenkins namespace)
                             |
                  Kubernetes Plugin schedules
                    a dynamic agent pod
                             |
                 +-----------+-----------+
                 |           |           |
               jnlp        kaniko      kubectl
              agent       container   container
                 |           |           |
          Jenkins link   Build & push   Deploy app
                         image           to Kubernetes
                             |           |
                         Docker Hub   default namespace
```

### Main components

- **Jenkins Controller:** Runs the Jenkins UI, manages jobs and orchestrates pipelines.
- **Jenkins Agent:** A dynamically created Kubernetes pod that executes pipeline stages.
- **JNLP container:** Connects the agent pod to the Jenkins controller.
- **Kaniko container:** Builds and pushes container images without requiring a Docker daemon.
- **Kubectl container:** Communicates with Kubernetes to deploy applications.
- **Kubernetes:** Hosts Jenkins and the application workloads.

JNLP (Java Network Launch Protocol) is the communication mechanism used by a Jenkins Agent to connect back to the Jenkins Controller.

Think of it as a communication bridge between Jenkins Controller and Jenkins Agent

## 2. Installation steps explained

The installation script performs 16 major operations:

| Step | Operation | Purpose |
|---|---|---|
| 1 | Prerequisites | Checks Docker, kubectl, Helm and OpenSSL |
| 2 | Docker validation | Ensures Docker Desktop is running |
| 3 | Kubernetes validation | Checks cluster connectivity and context |
| 4 | Directory creation | Creates Helm configuration directories |
| 5 | Image preloading | Loads Jenkins agent, Kaniko and kubectl images into cluster nodes |
| 6 | Admin password | Generates a secure Jenkins password |
| 7 | Namespace | Creates the `jenkins` namespace |
| 8 | Kubernetes Secret | Stores Jenkins admin credentials securely |
| 9 | Helm repository | Adds the official Jenkins Helm repository |
| 10 | Chart download | Downloads the Jenkins chart locally |
| 11 | Values configuration | Generates customized `values.yaml` |
| 12 | Validation | Runs Helm lint and template validation |
| 13 | Installation | Installs Jenkins using Helm |
| 14 | Readiness | Waits for Jenkins StatefulSet to become ready |
| 15 | RBAC | Grants agent pods deployment permissions in the `default` namespace |
| 16 | Verification | Displays pods, services, PVCs and login details |

## 3. Important configurations

### A. Jenkins Controller

```yaml
controller:
  numExecutors: 0
  serviceType: ClusterIP
  servicePort: 8080
```

- Jenkins controller does not execute pipeline jobs.
- Pipeline execution happens through Kubernetes agents.
- Jenkins UI is accessed using port forwarding.

### B. Dynamic Jenkins Agent

```yaml
agent:
  enabled: true

  customJenkinsLabels:
    - ci-agent
```

Your Jenkinsfile can request this agent using:

```groovy
agent {
    label 'ci-agent'
}
```

The Jenkins Kubernetes plugin dynamically creates an agent pod when a pipeline starts.

### C. Additional tool containers

Every agent pod is configured with additional containers:

| Container | Responsibility |
|---|---|
| `jnlp` | Connects the agent to the Jenkins controller |
| `kaniko` | Builds and pushes container images |
| `kubectl` | Deploys applications to Kubernetes |

Example Jenkins pipeline usage:

```groovy
container('kaniko') {
    sh 'echo Building Docker image'
}

container('kubectl') {
    sh 'kubectl get pods'
}
```

## 4. Security and RBAC

The script configures two important security mechanisms.

### Jenkins admin credentials

- Generates a random password using OpenSSL.
- Stores credentials in a Kubernetes Secret.
- References the existing Secret from Helm values.
- Saves the password locally in `helm/jenkins/admin-password.txt`.

### Jenkins agent permissions

Creates a ServiceAccount:

```yaml
jenkins-agent
```

Creates a Role and RoleBinding in the `default` namespace.

This allows Jenkins agents to manage application deployments without giving them unrestricted `cluster-admin` permissions.

The configured Role grants access to deployments, ReplicaSets, pods and services with the verbs specified in the installation script.

## 5. How to access Jenkins

After successful installation, run:

```bash
kubectl port-forward -n jenkins svc/jenkins 8080:8080
```

Open this URL in your browser:

**http://localhost:8080**

Login details:

| Parameter | Value |
|---|---|
| Username | `admin` |
| Password | Read from `helm/jenkins/admin-password.txt` |

Keep the password file private and do not commit it to Git.

## 6. Expected Kubernetes resources

Check the installation:

```bash
kubectl get all -n jenkins

kubectl get pvc -n jenkins

kubectl get serviceaccount -n jenkins

kubectl get role,rolebinding -n default
```

Expected components include:

- Jenkins StatefulSet
- Jenkins controller pod
- Jenkins Service
- Persistent Volume Claim
- Jenkins agent ServiceAccount
- Dynamic agent pods (created when pipelines execute)

**Note:** Dynamic agent pods are temporary. They are generally created when a pipeline needs an agent and removed after the build completes.

## 7. Complete CI/CD workflow

1. Developer pushes source code to GitHub.
2. Jenkins detects the change or a build is triggered.
3. Jenkins controller reads the `Jenkinsfile`.
4. Jenkins Kubernetes plugin creates a dynamic agent pod using the `ci-agent` label.
5. The JNLP container connects the agent to Jenkins.
6. Pipeline stages execute in the appropriate tool containers.
7. Kaniko builds the application image and pushes it to Docker Hub.
8. Kubectl applies Kubernetes manifests to the target namespace.
9. Kubernetes creates or updates the application resources.

```text
Developer
   |
   v
GitHub Repository
   |
   v
Jenkins Controller
   |
   v
Dynamic Kubernetes Agent Pod
   |
   +-----------------------+
   |                       |
   v                       v
Kaniko                  Kubectl
   |                       |
   v                       v
Build and push          Deploy application
Docker image            to Kubernetes
   |                       |
   v                       v
Docker Hub              Application workload
                           in default namespace
```

## 8. Important commands for students

| Task | Command |
|---|---|
| View Jenkins pods | `kubectl get pods -n jenkins` |
| Watch agent pods | `kubectl get pods -n jenkins -w` |
| View Jenkins logs | `kubectl logs -n jenkins statefulset/jenkins` |
| Check Helm release | `helm list -n jenkins` |
| Check PVC | `kubectl get pvc -n jenkins` |
| Access Jenkins | `kubectl port-forward -n jenkins svc/jenkins 8080:8080` |
| Uninstall Jenkins | `helm uninstall jenkins -n jenkins` |

## 9. Key concepts covered

Students should understand these concepts after completing this exercise:

1. Helm charts and Helm values.
2. Kubernetes StatefulSets.
3. Kubernetes Services.
4. Persistent Volume Claims.
5. Kubernetes Secrets.
6. ServiceAccounts, Roles and RoleBindings (RBAC).
7. Jenkins Controller and Agent architecture.
8. Dynamic Jenkins agents using Kubernetes.
9. Containerized CI/CD tools.
10. Container image building using Kaniko.
11. Kubernetes application deployment using kubectl.

## 10. Important distinction

Jenkins is installed and managed using Helm. The application deployment is performed separately by the Jenkins pipeline using the Kubernetes agent.

This approach demonstrates a Kubernetes-based CI/CD architecture: Jenkins orchestrates the pipeline, ephemeral agent pods execute the work, Kaniko builds and pushes images, and kubectl deploys the application.

### Prerequisites and practical notes

- Docker Desktop must be running with its Kubernetes cluster enabled.
- The current Kubernetes context should point to the intended Docker Desktop cluster.
- The Jenkins controller needs persistent storage for Jenkins home.
- The Docker Hub credential referenced by the pipeline (for example, `dockerhub-credentials`) must be created in Jenkins.
- The agent ServiceAccount and its RoleBinding must exist before a pipeline attempts to deploy.
- The sample Role is namespace-scoped to `default`; deployments to another namespace require corresponding RBAC permissions there.
- The Kaniko and kubectl container images must be compatible with the pipeline commands and cluster environment.
- For production environments, review image versions, credentials handling, resource requests and limits, storage, network exposure, and RBAC permissions before use.

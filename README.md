# GitOps Deployment on Amazon EKS using Argo CD

## Overview

This project demonstrates **GitOps-based Continuous Deployment** using Argo CD and Amazon Elastic Kubernetes Service (EKS).

Kubernetes application configurations are stored in GitHub, and Argo CD continuously monitors the repository to synchronize the desired state with the Kubernetes cluster.

Instead of manually deploying every change, updates are managed through Git.

## Tech Stack

- **Amazon EKS** – Managed Kubernetes service
- **Kubernetes** – Container orchestration
- **Argo CD** – GitOps-based continuous deployment
- **GitHub** – Version control and configuration management
- **Docker** – Containerization
- **Nginx** – Sample application

## Architecture / Workflow

1. Create and maintain Kubernetes YAML manifests.
2. Push configuration changes to the GitHub repository.
3. Argo CD monitors the configured Git repository.
4. Argo CD detects changes in the manifests.
5. Argo CD synchronizes the changes with the EKS cluster.
6. Kubernetes creates or updates the required resources.

**GitHub → Argo CD → Amazon EKS → Kubernetes Applications**

## Repository Structure

```text
gitops-argocd-eks/
│
├── k8s/
│   └── Kubernetes manifests for the first application
│
├── k8s-app2/
│   ├── namespace.yaml
│   ├── deployment.yaml
│   └── service.yaml
│
└── README.md
```

## Applications

This repository contains two sample Kubernetes applications configured for deployment through Argo CD.

| Application | Manifest Path | Namespace |
|---|---|---|
| node-app | `k8s/` | `gitops-demo` |
| node-app-2 | `k8s-app2/` | `github-demo-2` |

The second application uses an Nginx container with a Kubernetes Deployment and ClusterIP Service.

## Argo CD Configuration

The applications were configured with the following settings:

| Setting | Configuration |
|---|---|
| Repository | GitHub |
| Branch | `main` |
| Argo CD Project | `gitops-project` |
| Cluster | Amazon EKS |
| Sync Policy | Automatic |
| Self-Heal | Enabled |
| Prune | Enabled |

### GitOps Features

- **Automatic Sync:** Applies repository changes to the cluster.
- **Self-Heal:** Reconciles manual changes made directly in Kubernetes.
- **Prune:** Removes managed resources that are deleted from Git.
- **Version Control:** Tracks configuration changes through Git commits.

## Useful Commands

Check cluster connection:

```bash
kubectl get nodes
```

View all applications:

```bash
kubectl get applications -n argocd
```

Check application status:

```bash
kubectl get pods -A
```

Check deployments:

```bash
kubectl get deployments -A
```

Check services:

```bash
kubectl get services -A
```

## Testing GitOps Synchronization

To test the GitOps workflow:

1. Open the `k8s-app2/deployment.yaml` file.
2. Change the desired replica count.
3. Commit and push the changes to GitHub.
4. Open the Argo CD dashboard.
5. Check the application's synchronization status.
6. Verify the updated replica count in Kubernetes.

Example:

```bash
kubectl get deployments -n github-demo-2
```

Argo CD detects the Git change and synchronizes the desired configuration with the cluster.

## Learning Outcomes

Through this project, I gained hands-on experience with:

- Kubernetes Deployments, Services and Namespaces.
- Deploying applications on Amazon EKS.
- Installing and configuring Argo CD.
- Creating Argo CD Projects and Applications.
- Implementing GitOps workflows.
- Automatic synchronization and self-healing.
- Managing Kubernetes configurations through GitHub.

## Author

**Syed Minhaj Panjtan**

- GitHub: [@minhajpanjtan64](https://github.com/minhajpanjtan64)
- Project Repository: [gitops-argocd-eks](https://github.com/minhajpanjtan64/gitops-argocd-eks)

---

*This project was created as part of my hands-on learning journey in AWS, Kubernetes, DevOps and GitOps.*

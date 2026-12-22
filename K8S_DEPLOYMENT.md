# Week 11 Containerization & Kubernetes Deployment Evidence

Fill out every field below after deploying `ccd-cloud-deployment` (3 replicas) on **minikube** and/or **AWS EKS**, testing self-healing, and cleaning up the cluster.

- **Student Name:** Sandesh Basnet
- **Student ID:** 77576075
- **Cluster Type Used:** Local minikube with the Docker driver and dedicated ccd-week11 profile.
- **Container Image Built:** ccd-k8s-app:v1
- **Pods Running (`kubectl get pods`):** 3/3 Ready and Running: ccd-cloud-deployment-69ffd5f79-dkdt5, ccd-cloud-deployment-69ffd5f79-qnns2, ccd-cloud-deployment-69ffd5f79-zs87m.
- **Self-Healing Verified (`kubectl delete pod`):** Deleted ccd-cloud-deployment-69ffd5f79-6qw9q. Kubernetes created ccd-cloud-deployment-69ffd5f79-dkdt5 and restored 3/3 ready replicas.
- **Cleanup Confirmed (`minikube stop` / `eksctl delete cluster`):** Yes. Minikube reported the dedicated lab profile as Stopped.

## Reflection & Observations
1. Docker runs one container for a docker run command. A Kubernetes Deployment declares a desired replica count and continuously reconciles pods to maintain it.
2. Both probes check the FastAPI health endpoint on its container port. Readiness controls whether the Service routes traffic to the pod. Liveness lets Kubernetes restart a failing container.
3. The Service returned the diagnostic page with a serving pod hostname. After deletion, the replacement page reported its new hostname, ccd-cloud-deployment-69ffd5f79-dkdt5.
4. Minikube runs the cluster locally using Docker Desktop and local machine resources. EKS manages the Kubernetes control plane on AWS, where a cluster and workers can incur charges.
5. I stopped the ccd-week11 minikube profile and checked that its host status was Stopped. No EKS cluster was created.

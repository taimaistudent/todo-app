# Todo App GitOps Demo

Small Argo CD demo app for K3s.

## Layout

- `k8s/index.html`: the page content to change between deployments.
- `k8s/`: Kustomize manifests watched by Argo CD.
- `argocd/application.yaml`: Argo CD Application pointing at this repository.

The Kubernetes app uses the public `nginx:1.27-alpine` image and serves the HTML from a generated ConfigMap. When `k8s/index.html` changes, Kustomize creates a new ConfigMap name and the Deployment rolls out a new ReplicaSet.

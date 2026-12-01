# gitops-promoter-demo-1

DRY Helm sources for the GitOps Promoter demo. `main` is the dry branch; the Argo CD Source Hydrator writes rendered manifests to `environment/<env>-next`, and GitOps Promoter promotes them to `environment/<env>`.

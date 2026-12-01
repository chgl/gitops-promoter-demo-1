# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/chgl/gitops-promoter-demo-1
# cd into the cloned directory
git checkout 9a5ad7c65dfcb59cc4305504ce57396e07170e93
helm template whoami-a . --namespace repo1-whoami-a --values ./charts/whoami-a/values.yaml --values ./charts/whoami-a/values-production.yaml --include-crds
```

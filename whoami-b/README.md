# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/chgl/gitops-promoter-demo-1
# cd into the cloned directory
git checkout 9a5ad7c65dfcb59cc4305504ce57396e07170e93
helm template whoami-b . --namespace repo1-whoami-b --values ./charts/whoami-b/values.yaml --values ./charts/whoami-b/values-production.yaml --include-crds
```

# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/chgl/gitops-promoter-demo-1
# cd into the cloned directory
git checkout 3fcacb899e0195667931119677093fd5ced6016c
helm template whoami-a . --namespace repo1-whoami-a --values ./charts/whoami-a/values.yaml --values ./charts/whoami-a/values-staging.yaml --include-crds
```

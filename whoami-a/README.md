# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/chgl/gitops-promoter-demo-1
# cd into the cloned directory
git checkout f2c7fa3c664806edb24bbabc8e26c09cc9903c3b
helm template whoami-a . --namespace repo1-whoami-a --values ./charts/whoami-a/values.yaml --values ./charts/whoami-a/values-staging.yaml --include-crds
```

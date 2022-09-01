This demonstration assumes an existing TCE management cluster and a TCE workload cluster where applications will run. The workload cluster implements multi-tenancy through namespaces. Follow the [TCE Documentation](https://tanzucommunityedition.io/docs/v0.12/) to deploy the required workload cluster on your infrastructure.

##  Build a Platform

Once you've deployed a management and workload cluster, follow the [Cluster Setup]() guide to build the platform.

##  Onboarding a Development Team

There is some manual setup required to onboard a new development team to this cluster. See [Onboarding](tce/onboarding/README.md) for details.

##  Platform Conventions

The conventions and assumptions built into this platform are documented [here](CONVENTIONS.md).

##  Example Workload

```yaml
---
apiVersion: carto.run/v1alpha1
kind: Workload
metadata:
  name: webapp-demo
  namespace: dev-team
  labels:
    apps.tanzu.vmware.com/workload-type: web-with-postgres
spec:
  params:
    - name: git_secret
      value: git-credentials
  source:
    git:
      ref:
        branch: main
      url: ssh://git@github.com:22/p-ssanders/tce-demo-webapp.git
  build:
    env:
      - name: BP_JVM_VERSION
        value: "18"
  env:
  - name: SPRING_PROFILES_ACTIVE
    value: cloud
```
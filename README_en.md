# Continuous deployment of containerized applications to a Yandex Managed Service for Kubernetes® cluster using GitLab

You can:

* Deploy applications from a container to a [Managed Service for Kubernetes®](https://yandex.cloud/en/docs/managed-kubernetes) cluster via GitLab using Yandex Cloud tools. See the [tutorial](https://yandex.cloud/en/docs/managed-gitlab/tutorials/gitlab-containers).
* Scan Docker images for vulnerabilities in [Yandex Cloud Registry](https://yandex.cloud/en/docs/cloud-registry) during continuous deployment of Managed Service for Kubernetes® applications via GitLab. See the [tutorial](https://yandex.cloud/en/docs/managed-gitlab/tutorials/cr-scanner-with-k8s-and-gitlab).

Setting up the infrastructure for Managed Service for Kubernetes® and Cloud Registry using Terraform is described in the tutorials. The required configuration files [k8s-and-registry-for-gitlab.tf](k8s-and-registry-for-gitlab.tf) and [k8s-and-registry-for-gitlab.auto.tfvars](k8s-and-registry-for-gitlab.auto.tfvars) are located in this repository.

Before applying the configuration, specify the variable values in the `k8s-and-registry-for-gitlab.auto.tfvars` file.

**Note.** The Yandex Cloud Terraform provider does not support creating API keys for service accounts, while Cloud Registry only accepts API keys for GitLab access (an authorized key returns a 401 error). After applying the configuration, create an API key manually:

```
yc iam api-key create \
  --service-account-name <service_account_name> \
  --scopes yc.cloud-registry.artifacts.push,yc.cloud-registry.artifacts.pull
```

For more information, see the [API key management documentation](https://yandex.cloud/en/docs/iam/operations/authentication/manage-api-keys).

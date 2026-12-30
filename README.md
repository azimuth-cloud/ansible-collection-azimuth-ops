# ansible-collection-azimuth-ops

This [Ansible collection](https://docs.ansible.com/ansible/latest/user_guide/collections_using.html)
contains roles and playbooks for deploying [Azimuth](https://github.com/azimuth-cloud/azimuth) and
all of its dependencies.

It can function in three modes:

1. Deploy Azimuth onto a pre-existing Kubernetes cluster.
2. Provision a single-node [K3S](https://k3s.io/) cluster into an
   [OpenStack](https://www.openstack.org/) project using [OpenTofu](https://opentofu.org/)
   and deploy Azimuth onto it.
3. Provision a single-node K3S cluster into an OpenStack project using OpenTofu, configure
   it as a [Cluster API](https://cluster-api.sigs.k8s.io/) management cluster, use it
   to deploy a high-availability Kubernetes cluster into the same OpenStack project using
   Cluster API and finally deploy Azimuth onto the high-availability cluster.

This collection is designed to be used with a configuration repository that is forked
from [azimuth-config](https://github.com/azimuth-cloud/azimuth-config), and user documentation
for configuration options can be found in that project.

## Python to Go Janitor upgrade

The clusterapi role upgrades the existing Janitor Helm release.
Schedule the first upgrade between cluster deletions, including platform expirations.
Move any site-specific Helm settings into `clusterapi_janitor_openstack_release_values`.
The role retains the volume policy unless you set it explicitly in inventory.
Remove any Python image override so the Go chart selects its own image.

If the role stops before the Helm upgrade, check the release and Deployment before retrying.
Use your configured namespace and release name if they differ from these defaults:

```sh
JANITOR_NAMESPACE=capi-janitor-system
JANITOR_RELEASE=cluster-api-janitor-openstack
helm list --all --namespace "$JANITOR_NAMESPACE"
helm status "$JANITOR_RELEASE" --namespace "$JANITOR_NAMESPACE"
helm history "$JANITOR_RELEASE" --namespace "$JANITOR_NAMESPACE"
kubectl get deployments --namespace "$JANITOR_NAMESPACE" \
  --selector="app.kubernetes.io/instance=$JANITOR_RELEASE" \
  --output='custom-columns=NAME:.metadata.name,REPLICAS:.spec.replicas,IMAGES:.spec.template.spec.containers[*].image'
kubectl get pods --all-namespaces \
  --field-selector='status.phase!=Succeeded,status.phase!=Failed' \
  --output='custom-columns=NAMESPACE:.metadata.namespace,NAME:.metadata.name,IMAGES:.spec.containers[*].image'
```

Inspect the active Pods for any Janitor installation, including custom image names.
If an interrupted run left Python at zero replicas, restore it only after confirming from the Ansible output, Helm history and images that Go never started and no other Janitor is running.

Find the original Python replica count in recorded deployment configuration or the Deployment manifest from the verified pre-Go Python Helm revision; the current zero replicas do not establish the original count:

```sh
PYTHON_REVISION='' # Set to the verified Python revision shown in Helm history.
helm get manifest "$JANITOR_RELEASE" --namespace "$JANITOR_NAMESPACE" \
  --revision="${PYTHON_REVISION:?Set the verified pre-Go Python Helm revision}"
```

Once those checks establish that restoring Python is safe, set the verified Deployment name and original replica count:

```sh
PYTHON_DEPLOYMENT='' # Set to the Python Deployment name verified above.
PYTHON_REPLICAS='' # Set to its original replica count from the manifest or recorded configuration.
kubectl scale "deployment/${PYTHON_DEPLOYMENT:?Set the verified Python Deployment name}" \
  --namespace "$JANITOR_NAMESPACE" --current-replicas=0 \
  --replicas="${PYTHON_REPLICAS:?Set the original Python replica count}"
```

Let Python finish any deletions before retrying the handover.
If the Go upgrade started or its status is unclear, keep Python stopped, check the Helm release and Go controller logs, and repair the Go installation.
See the [Janitor compatibility policy](https://github.com/azimuth-cloud/capi-janitor-openstack-go/blob/v0.1.1/docs/design/python-compatibility-policy.md) for supported credentials and cleanup rules.

## Developing locally

To run the GitHub Actions linters locally, use:

```sh
docker run --rm \
    -e RUN_LOCAL=true \
    --env-file "super-linter.env" \
    -v "$(pwd)":/tmp/lint \
    ghcr.io/super-linter/super-linter:v7.3.0
```

```sh
ansible-lint -c .ansible-lint.yml
```

### MacOS

The super-linter project does not currently build arm64 container images,
therefore running locally on M-series Mac devices requires an additional
`--platform linux/amd64` argument to the `docker run` command above.

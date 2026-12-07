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

## Developing locally

From the root of the collection, run the same checks as the [lint workflow](.github/workflows/lint.yml):

```sh
docker run --rm \
    -e RUN_LOCAL=true \
    --env-file "super-linter.env" \
    -v "$(pwd)":/tmp/lint \
    ghcr.io/super-linter/super-linter:slim-v8.6.0
```

```sh
ansible-lint -c .ansible-lint.yml
```

On an Apple silicon Mac, add `--platform linux/amd64` to the `docker run` command if Docker cannot find an image for your architecture.

### Testing a role on a development instance

Follow the [azimuth-config development guide](https://github.com/azimuth-cloud/azimuth-config/blob/devel/docs/developing/index.md#using-the-dev-environment) to set up your own instance.
With your development environment active, run this from the root of `azimuth-config` to install your checkout in place of the pinned collection:

```sh
ansible-galaxy collection install --force ../ansible-collection-azimuth-ops
```

This assumes the two repositories are in the same parent directory.
Run the playbook that uses the role you changed, and reinstall the collection after further edits.
The [integration workflow](.github/workflows/test-azimuth.yml) shows how CI provisions and tests a deployment with the collection from a pull request.

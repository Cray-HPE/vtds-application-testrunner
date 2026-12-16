# vtds-application-testrunner

An Application Layer implementation for the Virtual Test Development
System (vTDS) that provides a "test runner" platform: a project with one
or more Virtual Blades and no Virtual Nodes, used to run workflows that
deploy and interact with other vTDS-managed clusters.

## Description

Unlike most vTDS clusters, which contain Virtual Nodes and Virtual
Networks, the test runner platform uses the Virtual Blades directly as
its computational resources and only takes advantage of the
provider-granted access to internal and external networks. It is the
simplest vTDS deployment: a basic project within your provider (for
example, a Google Cloud project) containing one or more Virtual Blades
(instances) with the permissions and keys needed to carry out the test
running function.

The layer was written to provide the platform used for automated
OpenCHAMI integration testing. In that use, a GitHub Action reaches the
test runner (a Google Cloud compute instance) over SSH and starts a
test run in a Podman container on it. The run composes a vTDS core
configuration, runs `vtds deploy` to create an OpenCHAMI system and run
the OpenCHAMI tests, commits the results to a branch on GitHub, and then
runs `vtds remove`. See the
[openchami-vtds](https://github.com/Cray-HPE/openchami-vtds)
repository, particularly its `infrastructure/README.md`, for details. The
layer can be adapted to provide a similar service for other products.

### What the layer does

During `deploy`, the layer:

1. generates an RSA key pair with `ssh-keygen` and stores the private
   and public halves as two Provider secrets, for use as GitHub
   deployment keys by the testers (see below);
2. copies `templates/blade/prepare_blade.sh` to `/root` on every Virtual
   Blade (mode 700) and runs it there with the blade class and blade
   instance as arguments.

In its current form, `prepare_blade.sh` only validates its arguments;
it does not install any software. Preparing the runner's software
environment is therefore done outside this layer, or in a future version
of the script. The `prepare` and `validate` operations only check the
layer's state, and `remove` does nothing at this layer (it does not
delete the generated secrets).

## Configuration

The only setting is the names of the secrets that receive the GitHub
deployment keys:

```yaml
application:
  github_deployment_keys:
    private: github-deploy-key
    public: github-deploy-key-public
```

The public key is the one to register as a deployment key on the GitHub
repository the tests need to access. Each `deploy` generates a new key
pair and stores it under these names, so the registered key has to be
updated after a new deployment.

## Standard configuration

`core-configs/vtds-openchami-test-runner.yaml` in
[vtds-configs](https://github.com/Cray-HPE/vtds-configs) builds a test
runner stack using vtds-cluster-mock (no Virtual Nodes),
vtds-platform-ubuntu, vtds-provider-gcp and this layer, together with
the `vtds-provider-gcp-hpe-org.yaml` provider settings.

## Using the layer

The layer requires Python 3.10 or later. Select it as the Application
Layer in your vTDS core configuration.

From PyPI:

```yaml
core:
  layers:
    application:
      package: vtds-application-testrunner
      module: vtds_application_testrunner
      source_type: pypi
      metadata:
        version: null    # null means the latest release
```

From GitHub:

```yaml
core:
  layers:
    application:
      package: vtds-application-testrunner
      module: vtds_application_testrunner
      source_type: git
      metadata:
        url: "git@github.com:Cray-HPE/vtds-application-testrunner.git"
        version: null    # null means the main branch
```

Use this layer with the mock Cluster layer (vtds-cluster-mock). The
mock Cluster layer keeps the platform to a properly deployed project
with an instance in it, without the added complexity of Virtual Nodes
and Virtual Networks that the test runner does not need.

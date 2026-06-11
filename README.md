# Gitea Software Supply Chain Security Workflow

Gitea workflow to demo software supply chain security

## Deploy Gitea

Deploy [Gitea via Helm chart]:

```
oc new-project gitea
helm repo add gitea-charts https://dl.gitea.io/charts/
helm install gitea gitea-charts/gitea -f gitea/values.yaml
```

Create Gitea admin user:

```
oc rsh gitea-d8bfb9c76-vmnlr
Defaulted container "gitea" out of: gitea, init-directories (init), init-app-ini (init), configure-gitea (init)
# gitea admin user create --admin --username <username> --password <password> --email <email>
```

Navigate to Gitea web console using the OpenShift route, log in with newly created admin user:
```
oc get route gitea
```

### Set up Gitea Runner

Build the **job container image** which `runs-on: ubi` uses, substituting the below image `quay.io/example-user/act-runner-image:latest` with your own:

```bash
podman login quay.io
podman build -t quay.io/example-user/act-runner-image:latest act-runner-image/
podman push quay.io/example-user/act-runner-image:latest
```

Set that image in `act-runner/act-runner.configmap.yaml`:

```yaml
labels:
  - ubi:docker://quay.io/example-user/act-runner-image:latest
```

Create a registration token in Gitea (**Administration → Actions → Runners → Create new Runner**), then deploy:

```bash
oc create secret generic act-runner-registration \
  --from-literal=token='<registration-token>'

oc apply -k act-runner/
```

## Create and Configure Workflow

Create a new migration (**+ on top right menu → New Migration**) to import this repository, after optionally creating an organization.

### Generate Cosign key pair

[Generate a Cosign key pair] with the following command:
```
cosign generate-key-pair
```

From your user, organization, or repository, navigate to **Settings → Actions → Secrets → Add secret** and create [Gitea secrets] with the following
secrets with values provided by the above command:

- `COSIGN_PUBLIC_KEY`
- `COSIGN_PRIVATE_KEY`
- `COSIGN_PASSWORD`

### Configure workflow

Store and populate the following secrets:

- `REGISTRY_USER`
- `REGISTRY_PASSWORD`

From this repository's [Gitea Actions workflow], update the following variables with your own:
```
env:
  IMAGE_REGISTRY: 'quay.io'
  IMAGE_NAME: 'quay.io/example-user/ubi10-image'
  REKOR_URL: 'https://rekor.example.com'
```

The repository may disable [Gitea Actions] by default.  To enable, navigate to **Settings → Actions → General → Enable Repository Actions → Update Settings**.

Save, commit, and push to the `main` branch which will trigger a new Gitea Actions run.  Navigate to the Gitea Actions workflow (**Repository → Actions → latest run**) to view.


[Gitea via Helm chart]: https://docs.gitea.com/installation/install-on-kubernetes
[Gitea secrets]: https://docs.gitea.com/usage/secrets
[Generate a Cosign key pair]: https://docs.sigstore.dev/cosign/key_management/signing_with_self-managed_keys/
[Gitea Actions workflow]: .gitea/workflows/gitea-sscs-workflow.yaml
[Gitea Actions]: https://docs.gitea.com/usage/actions/quickstart#use-actions

# Deployments

## Kustomize

<img width="189" alt="image" src="https://github.com/user-attachments/assets/36d1e478-5fc2-4785-bf93-023cf0e8a488" /> 

<img width="206" alt="image" src="https://github.com/user-attachments/assets/c2192d62-ea57-42f6-be98-ebaf01e41af7" /> 

We use Kustomize to deploy the app for staging and production using a `base` folder and `overlays` for staging and production. We also use patch files to customize each deployment strategy.

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

metadata:
  name: shop

namespace: shop-prod

resources:
- ../../base
- namespace.yaml

patches:
  - path: patches/letsencrypt-prod.yaml
  - path: patches/hostname-prod.yaml
```

## Helm atomic installs

By adding the `--atomic` flag we ensure that the installation succeeds completely. If an installation fails for some reason, Helm will run a clean up to uninstall. This way we do not have any partially installed components.

```sh
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --atomic \ 👈
  --namespace ingress-nginx \
  --create-namespace \
  --values values.yaml
```

## Workflows 

This is our GitHub Actions workflow.

- `Create Cluster` - uses Terraform to spin up the VPC, public and private subnets, EC2 instances, and EKS cluster.
- `Ingress Controller` - to control traffic coming in to the cluster
- `Metrics Server` - to send metrics and enable autoscaling
- `External DNS` - to communicate with Route53
- `Cert Manager` - to communicate with the Let's Encrypt certificate issuer 
- `Karpenter` - for autoscaling
- `Shop` - deploys all the microservices for the shop
- `Grafana Cloud monitoring`- sends metrics, logs, traces to Grafana Cloud

We also have a separate workflow to clean up the cluster.

### Parallel jobs

By separating them into jobs we are able to define dependencies and run jobs in parallel where possible.

This also allows us to avoid the one fail all fail situation. For example, even if the `Metrics Server` job fails the other jobs can still continue.

<img width="1584" alt="image" src="https://github.com/user-attachments/assets/25d4eb7a-e98f-4ec8-b44e-0b7117640c0d" />

### Deploy shop for staging or production

<img width="338" alt="image" src="https://github.com/user-attachments/assets/d8bcf6f3-e2db-462c-b78d-7b4496e4969a" />


### Dynamic workflow name with `run-name`

The workflow name dynamically changes according to whether `staging` or `prod` was selected. This makes it easier for us to tell which one has been deployed to the cluster.

<img width="442" alt="image" src="https://github.com/user-attachments/assets/dbc36233-a767-4847-95c4-a4cfe293923d" />


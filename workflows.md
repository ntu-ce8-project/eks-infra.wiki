# Workflows 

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

## Parallel jobs

By separating them into jobs we are able to define dependencies and run jobs in parallel where possible.

<img width="1584" alt="image" src="https://github.com/user-attachments/assets/25d4eb7a-e98f-4ec8-b44e-0b7117640c0d" />

## Deploy shop for staging or production

<img width="337" alt="image" src="https://github.com/user-attachments/assets/04aaebe1-4fd2-41d3-a220-b2f36c91d985" />

## Dynamic workflow name with `run-name`

The workflow name dynamically changes according to whether `staging` or `prod` was selected. This makes it easier for us to tell which one has been deployed to the cluster.

<img width="442" alt="image" src="https://github.com/user-attachments/assets/dbc36233-a767-4847-95c4-a4cfe293923d" />


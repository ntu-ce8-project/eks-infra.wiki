This is our GitHub Actions workflow.

- `Create Cluster` - uses Terraform to spin up the VPC, public and private subnets, EC2 instances, and EKS cluster.
- `Ingress Controller` - to control traffic coming in to the cluster
- `Metrics Server` - to send metrics and enable autoscaling
- `External DNS` - to communicate with Route53
- `Cert Manager` - to communicate with the Let's Encrypt certificate issuer 
- `Karpenter` - for autoscaling
- `Shop` - deploys all the microservices for the shop
- `Grafana Cloud monitoring`- sends metrics, logs, traces to Grafana Cloud

<img width="1584" alt="image" src="https://github.com/user-attachments/assets/25d4eb7a-e98f-4ec8-b44e-0b7117640c0d" />

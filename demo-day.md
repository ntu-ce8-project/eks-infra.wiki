# Demo day

[![asciicast](https://asciinema.org/a/y8is4vDSkKsEBqUnM8uOSqBVM.svg)](https://asciinema.org/a/y8is4vDSkKsEBqUnM8uOSqBVM)

[![asciicast](https://asciinema.org/a/y8is4vDSkKsEBqUnM8uOSqBVM.svg)](https://asciinema.org/a/y8is4vDSkKsEBqUnM8uOSqBVM)

[![asciicast](https://asciinema.org/a/A2u7MZFmNdVWRD3IoyATfGniI.svg)](https://asciinema.org/a/A2u7MZFmNdVWRD3IoyATfGniI)

## Slide deck

View our [slide deck](https://docs.google.com/presentation/d/e/2PACX-1vTMclgvtqjOGqXTai60vaI9ORleg5HHjL73u8lBNbqzfJ46VZ1nfzTGstDB93ewIuiQ55Ylkst00hxh/pub?start=true&loop=true&delayms=3000) for demo day.

## Checklist

This checklist is used to ensure we have everything set up for the demo day.

### Deployment

- [x] [Trigger workflow](https://github.com/ntu-ce8-project/eks-infra/actions/workflows/cluster-creation.yml) to deploy the shop in production with a valid certificate
- [x] Connect to the AWS EKS cluster
- [x] Run dashboards k9s and Headlamp

### Validate certificates

- [x] Make sure that we can visit the shop https://shop.sctp-sandbox.com
- [x] Check that the certificate issued is valid and trusted

### Health check 

- [x] Check the health of the application services https://shop.sctp-sandbox.com/topology
- [x] Run Uptime Kuma on the local machine
- [x] Check status page (prod) http://localhost:3001/status/shop

### Load testing 

- [x] Make sure that we can visit the shop `http` http://shop.sctp-sandbox.com
- [x] Run load testing with Locust and k6 on `http` http://shop.sctp-sandbox.com

### Monitoring

- [x] Check that metrics are being captured in Grafana Cloud dashboard when load tested

### Autoscaling

- [x] Check that HPA is working when load tested
- [x] Check that Karpenter is working when load tested

## Showcase

Items to showcase live on demo day. Fallback to screenshots if live demo fails.

- Show k9s and Headlamp
- Show the app
- Show Grafana Cloud dashboards
- Show load testing with data points and autoscaling

## Demo of HPA

Show nodes in the cluster.

```sh
kubectl get nodes
```

Show all the pods in the cluster.

```sh
kubectl get pods -n shop-prod
```

Run this command to show the current replicas for the `ui`.

```sh
kubectl get hpa ui -n shop-prod --watch
```

Check that you can reach the shop frontend.

```sh
kubectl exec netshoot -- curl http://ui.shop-prod.svc
```

Generate load on the `ui`.

```sh
kubectl run load-generator \
  --image=williamyeh/hey:latest \
  --restart=Never -- -c 10 -q 5 -z 60m http://ui.shop-prod.svc
```

Kill the load generator.

```sh
kubectl delete pod load-generator
```

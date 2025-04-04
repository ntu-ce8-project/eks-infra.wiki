# Demo day checklist

This checklist is used to ensure we have everything set up for the demo day.

## Deployment

- [x] [Trigger workflow](https://github.com/ntu-ce8-project/eks-infra/actions/workflows/cluster-creation.yml) to deploy the shop in production with a valid certificate

## Validate certificates

- [x] Make sure that we can visit the shop https://shop.sctp-sandbox.com
- [x] Check that the certificate issued is valid and trusted

## Health check 

- [x] Check the health of the application services https://shop.sctp-sandbox.com/topology 
- [x] Check status page (prod) http://localhost:3001/status/shop

## Load testing 

- [x] Make sure that we can visit the shop http://shop.sctp-sandbox.com
- [x] Run load testing on `http` http://shop.sctp-sandbox.com

## Monitoring

- [ ] [WIP] Check that metrics are being captured in Grafana dashboard when load tested

## Autoscaling

- [ ] [WIP] Check that autoscaling is working when load tested

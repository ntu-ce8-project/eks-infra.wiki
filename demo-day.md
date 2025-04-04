# Demo day checklist

This checklist is used to ensure we have everything set up for the demo day.

## Deployment

- [ ] [Trigger workflow](https://github.com/ntu-ce8-project/eks-infra/actions/workflows/cluster-creation.yml) to deploy the shop in production with valid certificate

## Validate certificates

- [ ] Make sure that we can visit the shop https://shop.sctp-sandbox.com
- [ ] Check that the certificate issued is valid and trusted

## Health check 

- [ ] Check the health of the application services https://shop.sctp-sandbox.com/topology 
- [ ] [WIP] Check Statuspage https://online-retail-store.statuspage.io/

## Load testing 

- [ ] Make sure that we can visit the shop http://shop.sctp-sandbox.com
- [ ] Run load testing on `http` http://shop.sctp-sandbox.com/topology

## Monitoring

- [ ] [WIP] Check that metrics are being captured in Grafana dashboard when load tested

## Autoscaling

- [ ] [WIP] Check that autoscaling is working when load tested

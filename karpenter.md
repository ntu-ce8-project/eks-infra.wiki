# Karpenter Autoscaler

## TL;DR

Deploy the shop (staging). Remember to deploy Karpenter Autoscaler which is optional.

For Karpenter to work in this demo, we need the EKS cluster to create unschedulable pods. This is done by [triggering HPA to create unschedulable pods](https://github.com/ntu-ce8-project/eks-infra/wiki/hpa).

## Introduction

- The Karpenter Autoscaler requires the necessary permissions, policies, roles and interruption queues (if required) to be set. This is done in Terraform by the karpenter module.
- Once the EKS cluster is up, we further configure Karpenter with helm.
- Important to allow Karpenter provisioned nodes to connect to the EKS cluster. Done by updating aws-auth with the appropriate role created in Terraform.
- Karpenter will be triggered to **provision **additional nodes (scale out) the cluster when there is insufficient pod or resource capacity in the cluster.
- Karpenter will **consolidate **(scale in) the nodes it provisions
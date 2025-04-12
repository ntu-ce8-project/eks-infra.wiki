# Karpenter Autoscaler

## TL;DR

Deploy the shop (staging). Remember to deploy Karpenter Autoscaler which is optional.

For Karpenter to work in this demo, we need the EKS cluster to create unschedulable pods. This is done by [triggering HPA to create unschedulable pods](https://github.com/ntu-ce8-project/eks-infra/wiki/hpa).

## Introduction

- The Karpenter Autoscaler requires the necessary permissions, policies, roles and interruption queues (if required) to be set. This is done in Terraform by the karpenter module.
- Once the EKS cluster is up, we further configure Karpenter with helm.
- Important to allow Karpenter provisioned nodes to connect to the EKS cluster. Done by updating aws-auth with the appropriate role created in Terraform.
- Karpenter will be triggered to **provision** additional nodes (scale out) the cluster when there is insufficient pod or resource capacity in the cluster.
- Karpenter will **consolidate** (scale in) the nodes it provisions.

## Setting NodePool resource limits

Limits prevent Karpenter from creating new instances once the limit is exceeded.

![image](https://github.com/user-attachments/assets/910bc1b8-404b-4f2c-a2d6-99588b967209)

## Controlling instance type

We are also able to control the capacity (e.g. on-demand vs spot) and instance (e.g. t3.medium or t2.micro) type in the NodePool CRD.

![nodeclass](https://github.com/user-attachments/assets/4d3893ff-6591-46c3-8966-ad847b08803a)



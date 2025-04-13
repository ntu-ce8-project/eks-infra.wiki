# Karpenter Autoscaler

## TL;DR

Deploy the shop (staging). Remember to deploy Karpenter Autoscaler which is optional.

For Karpenter to work in this demo, we need the EKS cluster to create unschedulable pods. This is done by [triggering HPA to create unschedulable pods](https://github.com/ntu-ce8-project/eks-infra/wiki/hpa).

## Introduction

![karpenter drawio](https://github.com/user-attachments/assets/babd335f-5f70-4335-ad65-aa8205fa96df)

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

## Karpenter provisioning nodes

In the initial state, we have 4 nodes in the cluster with capacity for one extra pod: 

![431640617-ad0aafc7-07f8-4d30-9db8-5ec2c3053d9d](https://github.com/user-attachments/assets/c1472ace-1b78-41f2-8d4b-1edc07f7c04a)

When there are unschedulable pods by HPA in response to the node generator, Karpenter will evaluate if these pods can be scheduled and provision additional nodes if they fit Karpenter's criteria:

![431642744-0fbd2523-dccf-43b0-9ac4-a837ee3c3d1b](https://github.com/user-attachments/assets/ab7bd9a8-4df3-414b-8ee3-1a7a72ba4128)

 
## Karpenter consolidating nodes

Once the load generator pod is deleted, HPA triggers scale in of the ui deployment replica pods. Karpenter will respond by removing the excess capacity so only an optimum number of nodes are provisioned:

![431640617-ad0aafc7-07f8-4d30-9db8-5ec2c3053d9d](https://github.com/user-attachments/assets/b54fb14b-b111-468c-8221-e0cf23699f78)





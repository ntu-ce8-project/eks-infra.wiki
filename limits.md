# The curious case of EKS cluster limitations

## Pod limitations

Before the project began, we tried to spin up a cluster with `t2.micro` but ran into an issue where we were not even able to deploy a simple `hello-world` pod. The pod is left in a pending state because there are not enough pods in the cluster to assign the deployment.

![image](https://github.com/user-attachments/assets/76c7fe2d-560f-4b36-ace3-3663d1b08cc7)

Initially we thought this was due to CPU and memory resource limitations, so we requested for `t3.medium` instances and continued on our merry way. We would eventually hit this issue [#21](https://github.com/ntu-ce8-project/eks-infra/issues/21 again during the course of the project. As it turns out, the real problem is that there are limits to the number of pods that can be created depending on the instance type that you choose. With `t2.mocro` we have a limit of 4 pods and with `t3.medium` we have a limit of 17 pods.

## Network interfaces

<img width="1591" alt="image" src="https://github.com/user-attachments/assets/23c2c23c-f3f1-4497-bd02-a68cc0a9544d" />

Each instance type supports a maximum number of network interfaces, maximum number of private IPv4 addresses per network interface, and maximum number of IPv6 addresses per network interface. 

The [table](https://docs.aws.amazon.com/ec2/latest/instancetypes/gp.html#gp_network) shows `t2.micro` has 2 network interfaces (ENI) with 2 private IPv4 addresses per interface, which brings us to a maximum of 4 private IPv4 addresses. Similarly, `t3.medium` has a maximum of 18 private IPv4 addresses.

A limitation on the number of private IPv4 address will also affect the number of pods we can have in an EKS cluster because each pod must be assigned a private IPv4 address.

## How many pods can each worker node have?

You can also see a list for all instance types [here](https://github.com/awslabs/amazon-eks-ami/blob/main/templates/shared/runtime/eni-max-pods.txt).

Formula: `n * (m - 1) + 2` – where `n` is the number of network interfaces and `m` is the number of IPv4 addresses per interface.

### `t2.micro`
* `n = 2`
* `m = 2`
* `2 * (2 - 1) + 2 = 4 pods`

### `t3.medium`
* `n = 3`
* `m = 6`
* `3 * (6 - 1) + 2 = 17 pods`

## VPC-CNI plugin

There is a workaround to this problem by using a [VPC-CNI plugin](https://aws.amazon.com/blogs/containers/amazon-vpc-cni-increases-pods-per-node-limits/).

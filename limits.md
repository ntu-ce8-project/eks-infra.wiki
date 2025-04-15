
There exists IP address limits in each instance type. 

<img width="1591" alt="image" src="https://github.com/user-attachments/assets/23c2c23c-f3f1-4497-bd02-a68cc0a9544d" />

Formula: `n * (m - 1) + 2`

t2.micro
n = 2
m = 2
2 * (2 - 1) + 2 = 4 pods

t3.medium
n = 3
m = 6
3 * (6 - 1) + 2 = 17 pods

Document this interesting case when we reached the max pods in the cluster and how we overcame it. See [#21](https://github.com/ntu-ce8-project/eks-infra/issues/21) for details.

https://docs.aws.amazon.com/eks/latest/userguide/choosing-instance-type.html#determine-max-pods 

![image](https://github.com/user-attachments/assets/9e569e5c-a2bc-4066-9a59-7783df5c9d05)

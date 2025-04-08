# Horizontal Pod Autoscaler (HPA)

http://<service-name>.<namespace>.svc

http://ui.shop-staging.svc

k exec netshoot -- curl http://ui.shop-staging.svc

kubectl exec -it netshoot -n default -- bash

kubectl run load-generator \
  --image=williamyeh/hey:latest \
  --restart=Never -- -c 10 -q 5 -z 60m http://ui.shop-staging.svc

Running `hey` load generator before imposing any resource limits. We see that the CPU usage is at 400m. It is steadily increasing

<img width="574" alt="image" src="https://github.com/user-attachments/assets/7906767c-28ea-478a-b7ac-27bdfdbef130" />

We can check the resource limits.

```sh
kubectl describe deploy ui -n shop-staging
```

Before imposing resource limits on `ui`.

<img width="249" alt="image" src="https://github.com/user-attachments/assets/932886d6-90ef-405c-b752-43f63169e732" />

After imposing resource limits on `ui`.

<img width="533" alt="image" src="https://github.com/user-attachments/assets/cdf31621-37e5-47ea-ab8c-ad5985d868ac" />

Before deploying HPA

<img width="573" alt="Image" src="https://github.com/user-attachments/assets/206596f8-48e5-4cb1-b053-effbb60f9a3c" />

after deploying HPA

<img width="646" alt="image" src="https://github.com/user-attachments/assets/6d008c01-a093-44f3-b96a-da9ffecdf7c1" />

Checking the CPU and memory utilization for each node.

```sh
kubectl top node
```

<img width="704" alt="image" src="https://github.com/user-attachments/assets/4d321fd3-4bb5-47f2-8bdf-01ab3088aeb0" />

Check the CPU and memorty utilization for each pod in the `shop-staging` namespace

```sh
kubectl top pod <pod-name> -n shop-staging
```

<img width="575" alt="image" src="https://github.com/user-attachments/assets/2afe6d99-6af7-4a9b-8ead-91a1b6cbf578" />

Drilldown to just the `ui` pod.

```sh
kubectl top pod <pod-name> -n shop-staging
```

<img width="567" alt="image" src="https://github.com/user-attachments/assets/a4fe4c26-ffd6-4964-aadc-b108066d2923" />


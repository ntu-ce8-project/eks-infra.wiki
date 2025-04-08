# Horizontal Pod Autoscaler (HPA)

## TL;DR

Deploy the shop (staging) as per usual. HPA and resource limits have already been configured right out of the box.

Get `hpa` in `--watch` mode.

```sh
kubectl get hpa ui -n shop-staging --watch
```

On a separate terminal, run the load generator.

```sh
kubectl run load-generator \
  --image=williamyeh/hey:latest \
  --restart=Never -- -c 10 -q 5 -z 60m http://ui.shop-staging.svc
```

Watch the magic unfold. 🦄

## Introduction

- We want to use a load generator from within the cluster to hit the shop's frontend.
- Once the frontend is under load, the CPU and memory of the pods should start to increase.
- We set a resource limit on the frontend application to only utilize up to 250m.
- We set a CPU utilization percentage limit of 80% (200m) on the Horizontal Pod Autoscaler for the frontend.
- We sit back, sip some tea, and watch the magic unfold.

## Setting resource limits

We can check the resource limits.

```sh
kubectl describe deploy ui -n shop-staging
```

| Before imposing resource limits | After imposing resource limits |
| -- | -- |
| <img width="249" alt="image" src="https://github.com/user-attachments/assets/932886d6-90ef-405c-b752-43f63169e732" /> | <img width="533" alt="image" src="https://github.com/user-attachments/assets/cdf31621-37e5-47ea-ab8c-ad5985d868ac" /> |

## Configure HPA for the frontend

| Before configuring HPA | After configuring HPA |
| -- | -- |
| <img width="573" alt="Image" src="https://github.com/user-attachments/assets/206596f8-48e5-4cb1-b053-effbb60f9a3c" /> | <img width="646" alt="image" src="https://github.com/user-attachments/assets/6d008c01-a093-44f3-b96a-da9ffecdf7c1" /> |

## CPU and memory utilization

Checking the CPU and memory utilization for each node.

```sh
kubectl top node
```

Check the CPU and memory utilization for each pod in the `shop-staging` namespace

```sh
kubectl top pod <pod-name> -n shop-staging
```

| Nodes | Pods | 
| -- | -- |
| <img width="704" alt="image" src="https://github.com/user-attachments/assets/4d321fd3-4bb5-47f2-8bdf-01ab3088aeb0" /> | <img width="575" alt="image" src="https://github.com/user-attachments/assets/2afe6d99-6af7-4a9b-8ead-91a1b6cbf578" /> |

We can also drill down to just a specific `ui` pod.

```sh
kubectl top pod <pod-name> -n shop-staging
```

<img width="567" alt="image" src="https://github.com/user-attachments/assets/a4fe4c26-ffd6-4964-aadc-b108066d2923" />

## Fully qualified domain name (FQDN)

Each service on the Kubernetes cluster has its own FQDN. This allows us to reach the pod from withint the cluster itself. The format for the FQDN is `http://<service-name>.<namespace>.svc`. Therefore, the frontend can be reached from `http://ui.shop-staging.svc` (in staging) or `http://ui.shop.svc` (in production).

We can verify that it can be reached by running a `curl` command from a different pod.

```sh
kubectl exec netshoot -- curl http://ui.shop-staging.svc
```

## Running the load generator

We are using `hey` to generate the load specifically on the shop's frontend.

```sh
kubectl run load-generator \
  --image=williamyeh/hey:latest \
  --restart=Never -- -c 10 -q 5 -z 60m http://ui.shop-staging.svc
```

Running `hey` load generator before imposing any resource limits. We see that the CPU usage is at 400m. This is why we have to limit the CPU resource to just 250m so that we can trigger additional pods to share the load.

<img width="574" alt="image" src="https://github.com/user-attachments/assets/7906767c-28ea-478a-b7ac-27bdfdbef130" />

## Autoscaling with HPA

See the pods scale up.

```sh
kubectl get hpa ui -n shop-staging --watch
```

We can clearly see the CPU utilization percentage increasing as the load increases and HPA responding by scaling up the pods from 1 to 3 and eventually to 4. And once we kill the load generator the utilization decreases and the pods also scale down accordingly.

<img width="575" alt="image" src="https://github.com/user-attachments/assets/bcc9a356-577a-4a69-b863-232abc2eac72" />

# Vertical Pod Autoscaler

The [Horizontal Pod Autoscaler](../k8s-16-horizontal-pod-autoscaler/) changes the **number** of Pods. A VerticalPodAutoscaler (VPA) changes the **size** of each Pod: it learns how much CPU and memory the containers use and adjusts their requests and limits.

VPA is not part of Kubernetes itself. You install it with [Helm](../k8s-22-helm/). It runs three components:

- **recommender** — watches usage and calculates recommended requests;
- **updater** — applies the recommendations to running Pods;
- **admission controller** — applies them to new Pods when they are created.

## Prerequisites

- Kubernetes 1.33 or newer, for resizing Pods without restarting them. VPA 1.8 supports Kubernetes 1.36–1.38. Check with `kubectl version`.
- The metrics server, as in the HPA demo. k3s and Rancher Desktop include it.

Install VPA. [values-vpa.yml](values-vpa.yml) runs one replica of each component instead of two, which is enough for a laptop:

```bash
helm repo add autoscalers https://kubernetes.github.io/autoscaler
helm install vpa autoscalers/vertical-pod-autoscaler --namespace vpa --create-namespace -f values-vpa.yml --wait
kubectl get pods -n vpa
```

## Apply

```bash
kubectl apply -f kuard.yml -f vpa.yml
```

kuard requests deliberately too little: `10m` CPU and `64Mi` memory. The VPA in [vpa.yml](vpa.yml) starts with `updateMode: "Off"`: it only recommends, it changes nothing.

## See the effect

### Read the recommendation

Within a minute the VPA has a recommendation:

```bash
kubectl get vpa kuard
kubectl describe vpa kuard
```

- **Target** — what VPA would set the requests to: `25m` CPU and `250Mi` memory.
- **Lower Bound** / **Upper Bound** — the range VPA considers fine. The upper bound starts very high, because VPA has little data yet; it narrows over time.
- **Uncapped Target** — the target before any limits you set yourself (see the challenge).

kuard uses far less than `25m` and `250Mi` (`kubectl top pods -l app=kuard`). Those are VPA's minimum recommendations; it never recommends less.

### Let VPA resize the Pods

Open a second terminal to watch the Pods and their requests and limits:

```bash
kubectl get pods -l app=kuard -w -o "custom-columns=NAME:.metadata.name,RESTARTS:.status.containerStatuses[0].restartCount,CPU:.spec.containers[0].resources.requests.cpu,MEMORY:.spec.containers[0].resources.requests.memory,CPU_LIMIT:.spec.containers[0].resources.limits.cpu,MEMORY_LIMIT:.spec.containers[0].resources.limits.memory"
```

In `vpa.yml`, change `updateMode` to `"InPlaceOrRecreate"` and apply it:

```bash
kubectl apply -f vpa.yml
```

Within a minute the requests change to `25m` and `250Mi`. The limits change in the same proportion as in `kuard.yml`. The Pod names stay the same and `RESTARTS` stays 0: the containers were resized **in place**, without a restart.

```bash
kubectl get events --field-selector reason=InPlaceResizedByVPA
```

### Why kuard starts too small

The updater is careful with running Pods:

- It only updates Pods whose requests are **outside** the range between Lower Bound and Upper Bound right away. Pods within the range are left alone for the first 12 hours.
- It only updates Deployments with at least 2 replicas, so there is always a Pod left. That is why `kuard.yml` runs 2 replicas.

If kuard started with too much, for example `500m` CPU, that would be within the (still very wide) range, and nothing would happen during this demo.

### Update modes

| `updateMode` | Effect |
| --- | --- |
| `Off` | Recommend only. A safe way to start. |
| `Initial` | Set requests only when a Pod is created. |
| `Recreate` | Evict Pods to give them new requests. |
| `InPlaceOrRecreate` | Resize running Pods in place; evict only when that is not possible. |
| `InPlace` | Resize in place only, never evict (alpha). |

### HPA and VPA together

Never let HPA and VPA both act on CPU or memory of the same workload. VPA raises the requests, which lowers the utilisation HPA sees, so HPA removes Pods, which raises usage per Pod, and so on.

## Challenge

kuard must never request more than `200Mi` memory. Make the VPA respect that, without changing `kuard.yml`.

Hints:

- `kubectl explain verticalpodautoscaler.spec.resourcePolicy.containerPolicies`
- Compare **Target** and **Uncapped Target** in `kubectl describe vpa kuard`.

## Clean up

```bash
kubectl delete -f vpa.yml -f kuard.yml
helm uninstall vpa --namespace vpa
kubectl delete namespace vpa
```

The chart marks the VPA CRDs with `helm.sh/resource-policy: keep`, so `helm uninstall` leaves them in place. Remove them as well:

```bash
kubectl delete crd verticalpodautoscalers.autoscaling.k8s.io verticalpodautoscalercheckpoints.autoscaling.k8s.io
```

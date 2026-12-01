# Persistent Volumes

In the [Volumes demo](../k8s-17-volumes/) the Pod itself says where its data lives. Here that is split in two:

- a **PersistentVolume** (PV) — a piece of storage, set up by the cluster administrator. Here it is a `hostPath`: the directory `/tmp/workshop` on the node;
- a **PersistentVolumeClaim** (PVC) — a request for storage by the application: "I need 1Gi, ReadWriteOnce, of class `hostpath-pv`".

Kubernetes binds the claim to a volume that matches. The Deployment only refers to the claim, so it does not know or care where the data is stored.

## Prerequisites

`kuard.local` must resolve to `127.0.0.1` in your hosts file. This is set up in the [Ingress example](../k8s-05-ingress/).

## Apply

```bash
kubectl apply -f kuard.yml
kubectl get pv,pvc
```

Both show `STATUS` `Bound`: the claim found the volume. The PVC asks for 1Gi and gets the whole 2Gi volume, because a PV is bound to one claim only.

## See the effect

### Open a shell on the node

`/tmp/workshop` is a directory on the node, not on your own machine. On Rancher Desktop the node runs inside a VM, so you cannot browse to it directly. A debug Pod can.

Look up the name of your node and open a shell on it in a second terminal. Keep it open during the demo:

```bash
kubectl get nodes
kubectl debug node/<node-name> -it --image=busybox:1.37 --profile=general
```

`kubectl debug node/...` creates an ordinary Pod, named `node-debugger-<node-name>-<random>`, with a few special settings:

- it runs on exactly that node (`nodeName`);
- it mounts the node's root directory `/` at `/host` in the container, so the node's `/tmp/workshop` is `/host/tmp/workshop`;
- it shares the node's network and processes (`hostNetwork`, `hostPID`, `hostIPC`), so `ps` shows the node's processes, including the kuard containers.

The other parameters:

- `-it` — attach your terminal to the container, as with `kubectl exec -it`;
- `--image=busybox:1.37` — the container image: a small image with a shell and basic tools;
- `--profile=general` — which privileges the container gets. `general` is a sensible default for most debugging; others, like `netadmin` or `sysadmin`, add capabilities for specific jobs.

The container runs as `root`, so it can change anything on the node. That makes it a powerful troubleshooting tool, and a reason to restrict who may create Pods on a real cluster.

Kubernetes created `/tmp/workshop` when the first Pod started. It belongs to `root`, but kuard runs as user `nobody`. Make it writable for everyone:

```bash
ls -ld /host/tmp/workshop
chmod 777 /host/tmp/workshop
```

### Write a file from a Pod

In your first terminal:

```bash
kubectl exec deploy/kuard -- sh -c 'echo "Hello from $(hostname)" > /mnt/hello.txt'
```

The file appears on the node. In the debug shell:

```bash
cat /host/tmp/workshop/hello.txt
```

Open <http://kuard.local>, go to **File system browser** and open `/mnt`. Refresh a few times: each of the three Pods shows the same file. The access mode `ReadWriteOnce` means one **node** may mount the volume, not one Pod. With a single node all Pods share it.

### Survive a restart

Replace all Pods:

```bash
kubectl rollout restart deployment/kuard
kubectl rollout status deployment/kuard
kubectl exec deploy/kuard -- cat /mnt/hello.txt
```

The new Pods still see the file. `/cache` is an `emptyDir` volume and starts empty in every new Pod.

### Why not in production

A `hostPath` volume ties the data to one node. A Pod that is scheduled on another node finds an empty directory there. Real clusters use network storage that every node can reach, provisioned on demand. See the [next demo](../k8s-19-dynamically-provisioned-pv/).

## Clean up

```bash
kubectl delete -f kuard.yml
```

The PV has `RECLAIM POLICY` `Retain`, the default for a PV you create yourself: deleting it leaves the data on the node. Check in the debug shell, then remove it:

```bash
cat /host/tmp/workshop/hello.txt
rm -r /host/tmp/workshop
exit
```

The debug Pod stays behind after you exit. Delete it:

```bash
kubectl get pods
kubectl delete pod <node-debugger-pod-name>
```

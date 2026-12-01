# Persistent Volumes

In the [Volumes demo](../k8s-17-volumes/) the Pod itself says where its data lives. Here that is split in two:

- a **PersistentVolume** (PV) — a piece of storage, set up by the cluster administrator. Here it is a `hostPath`: a directory on the node;
- a **PersistentVolumeClaim** (PVC) — a request for storage by the application: "I need 1Gi, ReadWriteOnce, of class `hostpath-pv`".

Kubernetes binds the claim to a volume that matches. The Deployment only refers to the claim, so it does not know or care where the data is stored.

## Prerequisites

`kuard.local` must resolve to `127.0.0.1` in your hosts file. This is set up in the [Ingress example](../k8s-05-ingress/).

Create a directory with a text file in it, and point the PV in [kuard.yml](kuard.yml) to it:

- **Windows** — create `C:\workshop` with a file `hello.txt` that contains some text. In `kuard.yml`, change the `hostPath` `path` to `/mnt/c/workshop`: that is how drive C: is reached from the Rancher Desktop VM.
- **Linux** — keep `/tmp/workshop` and run:

  ```bash
  mkdir /tmp/workshop
  echo "Hello from the host" > /tmp/workshop/hello.txt
  ```

## Apply

```bash
kubectl apply -f kuard.yml
kubectl get pv,pvc
```

Both show `STATUS` `Bound`: the claim found the volume. The PVC asks for 1Gi and gets the whole 2Gi volume, because a PV is bound to one claim only.

## See the effect

### Read the file in kuard

Open <http://kuard.local>, go to **File system browser** and open `/mnt/hello.txt`: the file you created on your own machine. Or from the command line:

```bash
kubectl exec deploy/kuard -- cat /mnt/hello.txt
```

Change the text of `hello.txt` and reload the page: kuard sees the change right away. It is the same file, not a copy.

Refresh a few times: each of the three Pods shows the same file. The access mode `ReadWriteOnce` means one **node** may mount the volume, not one Pod. With a single node all Pods share it.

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

Three replicas sharing one `ReadWriteOnce` claim only works because this cluster has a single node. On a cluster with more nodes, Pods on a second node cannot mount the volume and hang in `ContainerCreating`. Use one replica per claim, a StatefulSet that gives every Pod its own claim (see the [StatefulSet demo](../k8s-26-statefulset-simple/)), or storage that supports `ReadWriteMany`. See [Access Modes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes) in the Kubernetes documentation.

## Clean up

```bash
kubectl delete -f kuard.yml
```

The PV has `RECLAIM POLICY` `Retain`, the default for a PV you create yourself: deleting it leaves the data in place. `hello.txt` is still in your directory. Remove the directory yourself (Linux: `rm -r /tmp/workshop`).

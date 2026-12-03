# Volumes

A container's file system starts fresh with every new container. A **volume** gives a Pod storage from outside the container image. The Pod spec says which volumes exist (`volumes`), and each container says where to mount them (`volumeMounts`).

This demo uses two kinds:

- **`hostPath`** — a directory on the node, mounted read-only at `/data`. The data lives outside the cluster, so it outlives every Pod;
- **`emptyDir`** — an empty directory, mounted at `/cache`. Kubernetes creates it when the Pod starts and deletes it when the Pod is deleted. Containers in the same Pod can share it.

## Prerequisites

`kuard.local` must resolve to `127.0.0.1` in your hosts file. This is set up in the [Ingress example](../k8s-05-ingress/).

Create a directory with a text file in it, and point the `hostPath` volume in [kuard.yml](kuard.yml) to it:

- **Windows** — create `C:\workshop` with a file `hello.txt` that contains some text. In `kuard.yml`, change the `hostPath` `path` to `/mnt/c/workshop`: that is how drive C: is reached from the Rancher Desktop VM.
- **Linux** — keep `/tmp/workshop` and run:

  ```bash
  mkdir /tmp/workshop
  echo "Hello from the host" > /tmp/workshop/hello.txt
  ```

## Apply

```bash
kubectl apply -f kuard.yml
kubectl get pods -l app=kuard
```

All three Pods are `Running`. If they hang in `ContainerCreating`, the directory does not exist: `type: Directory` makes Kubernetes check that first. `kubectl describe pod -l app=kuard` shows `hostPath type check failed`.

## See the effect

### hostPath: a directory on the node

Open <http://kuard.local>, go to **File system browser** and open `/data/hello.txt`: the file you created on your own machine. Or from the command line:

```bash
kubectl exec deploy/kuard -- cat /data/hello.txt
```

Change the text of `hello.txt` and reload the page: kuard sees the change right away. It is the same file, not a copy.

The mount is `readOnly`, so the container cannot change it:

```bash
kubectl exec deploy/kuard -- sh -c 'echo test > /data/new.txt'
```

This fails with `Read-only file system`.

### emptyDir: scratch space per Pod

List the Pods and write a file to `/cache` in the first one:

```bash
kubectl get pods -l app=kuard
kubectl exec <pod-1> -- sh -c 'echo "only in this Pod" > /cache/note.txt'
kubectl exec <pod-1> -- ls /cache
kubectl exec <pod-2> -- ls /cache
```

Only the first Pod has `note.txt`: every Pod gets its own `emptyDir`. Now delete that Pod and look again:

```bash
kubectl delete pod <pod-1>
kubectl get pods -l app=kuard
kubectl exec <new-pod> -- ls /cache
```

The Deployment starts a new Pod with a new, empty `/cache`. The file is gone. Use `emptyDir` for data you can lose: a cache, temporary files, or files that one container in the Pod hands to another.

### Why not hostPath in production

A `hostPath` volume ties the data to one node. A Pod that is scheduled on another node finds a different (or no) directory there. It also gives the Pod access to the node's file system, which is a security risk. The [next demo](../k8s-18-persistent-volume/) moves the storage details out of the Pod with a PersistentVolume and PersistentVolumeClaim.

## Clean up

```bash
kubectl delete -f kuard.yml
```

`hello.txt` is still in your directory: Kubernetes never deletes a `hostPath` directory. Remove it yourself (Linux: `rm -r /tmp/workshop`).

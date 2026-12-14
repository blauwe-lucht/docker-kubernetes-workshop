# Decisions

## NetworkPolicy demo

- **Three namespaces (`backend`, `frontend`, `other`)**: one allowed and one blocked client make the effect of a policy visible side by side.
- **busybox clients instead of kuard**: busybox has `wget` and is already used in the Job demo.
- **Default deny first, then an allow policy**: teaches the common pattern and that policies are additive.
- **No Ingress in this demo**: a default deny also blocks traffic from the ingress controller, which would distract from the point.
- **Egress as the first challenge**: students discover that DNS to CoreDNS must be allowed explicitly.
- **Same-namespace access as a second challenge**: shows that a default deny also blocks Pods in the policy's own namespace, and practises `podSelector` in `from`. The clients live in `challenge.yml` so the main demo stays focused on namespaces.
- **`terminationGracePeriodSeconds: 0` on the clients**: `sleep` as PID 1 ignores SIGTERM, so without it the clean up waits 30s per client; the clients hold no state, so killing them at once is safe.

## RBAC demo

- **After NetworkPolicy, before VPA and the Dashboard**: the Dashboard demo binds a ServiceAccount to `cluster-admin`, which students then understand.
- **Real users with client certificates, not `kubectl --as`**: students log in as the user and run into RBAC themselves, and see that Kubernetes has no user objects: the certificate's CN and O are the user and group.
- **Two users, `dev` (manages Deployments) and `auditor` (only reads)**: deploying next to only looking shows the difference between roles side by side; both are refused before `rbac.yml` is applied, which separates authentication from authorization.
- **Bindings to groups (`developers`, `auditors`), named differently from the namespace (`webapp`)**: binding groups is the common practice with an identity provider, and distinct names keep group and namespace apart as concepts.
- **Own Roles (`developer`, `auditor`) instead of the built-in `edit` and `view`**: students read every rule they grant, and see that anything not listed is denied. Reusing a built-in ClusterRole is practised in the "Audit the whole cluster" challenge.
- **First challenge: `kubectl get nodes` for developers**: the Role doesn't allow it, the command is familiar, and the fix needs a self-written ClusterRole plus a ClusterRoleBinding, which also shows that RBAC permissions add up.
- **One kubeconfig file and terminal per user**: the student's own kubeconfig stays untouched, so admin access is never lost, and deleting the files removes the users.
- **Certificates valid for 24 hours**: a client certificate cannot be revoked.
- **No Pod mounting a Secret to show RBAC**: mounts are authorized for the kubelet, not for the Pod or its creator, so RBAC on Secrets does not stop them; that would only show a gotcha.

## Folder numbering

- **`<section>-NN-<description>`, numbered per section in `README.md` order**: the folder list matches the workshop order, so students find the next exercise at a glance.
- **Number the current order, renumber on insert**: planned demos and reorders get their number when they land; renaming later folders is accepted.
- **`k8s-31-create-helm-chart` near the end**: writing a chart is a deeper follow-up to the Helm demo, after students have used several charts.
- **`vagrant-vmware-win11` unnumbered**: it is the author's Windows test VM, not an exercise.

## Helm demo

- **Right after Secret, before External Secrets**: External Secrets (and the planned Sealed Secrets demo) install their components with Helm, so students learn charts and releases first.

## Creating a Helm chart demo

- **Show the `helm create` scaffold, then switch to the ready-made `kuard` chart**: students see the standard chart layout and where to start their own chart, and the `kuard` chart shows what such a chart looks like when it's filled in.

## Horizontal Pod Autoscaler demo

- **Load from kuard's KeyGen workload**: it is built into kuard and started from the browser, so no extra load generator is needed. It runs in one Pod, which also shows that the HPA works on the average over all Pods.

## kind

- **Last, as self-study**: kind is not used during the training. It needs Rancher Desktop's dockerd engine and switches the `kubectl` context, which would affect every demo after it.

## Vertical Pod Autoscaler demo

- **After Helm and HPA**: VPA is installed with its official chart, and its README links back to the HPA demo for the comparison.
- **kuard starts with too small requests**: the updater updates Pods outside the recommended range right away, but leaves Pods within it alone for 12 hours. Starting too small makes the effect visible within minutes, with VPA's default settings.
- **2 replicas**: the updater only updates workloads with at least 2 replicas.
- **One replica per VPA component** (`values-vpa.yml`): the chart's default of 2 is more than a laptop needs.
- **Clean up removes the CRDs explicitly**: the chart keeps them on `helm uninstall`; leftover CRDs not owned by a release block a later install.

## Persistent Volumes demo

- **Students create the file on their own machine, kuard only reads it**: Explorer shows the data outside the cluster directly, and reading needs no write permission for kuard, which runs as `nobody`.
- **Windows path `/mnt/c/workshop`**: drive C: as seen from the Rancher Desktop VM, so the data is in `C:\workshop`.
- **Three replicas on one `ReadWriteOnce` claim (k8s-18), default rolling update (k8s-19)**: acceptable on a single-node lab; the READMEs note that this fails on a multi-node cluster and link to the Kubernetes documentation.

## Resources and probes

- **Containers that run once get no probes**: no Service sends traffic to them, so readiness means nothing, and liveness would only restart a container that is meant to stop.
- **RabbitMQ liveness: `rabbitmq-diagnostics -q ping`, 60s delay, every 30s**: a cheap check that does not restart a node that is slowly rejoining the cluster during the failover demo.
- **Fluent Bit probes on its built-in HTTP server** (`/api/v1/health`, port 2020): the image has no shell, so `exec` probes cannot work.

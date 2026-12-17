# RBAC

Every request to the Kubernetes API is made by someone. Role-Based Access Control (RBAC) decides what that someone may do; without a binding, the answer is: nothing.

This demo creates two users for namespace `webapp`: `dev`, who may deploy the app, and `auditor`, who may only look.

Kubernetes has no user objects. It trusts whoever presents a certificate signed by the cluster's CA: the certificate's CN is the user name, its O the group. In production an identity provider (OIDC) usually fills this role; certificates keep this demo self-contained.

## How RBAC works

RBAC answers one question for every request: may this **subject** perform this **verb** on this **resource**?

- **Subject** — who makes the request: a `User`, a `Group` or a `ServiceAccount`. Users and groups are only names that come from authentication; a ServiceAccount is a Kubernetes object, the identity of a Pod.
- **Resource** — the kind of object, by its plural name and API group: `pods` and `services` in the core group (`""`), `deployments` in group `apps`. Some actions are subresources with their own permission, such as `pods/log`, `pods/exec` and `deployments/scale`. `kubectl api-resources` lists all resources and their groups.
- **Verb** — the action: `get`, `list` and `watch` read; `create`, `update`, `patch`, `delete` and `deletecollection` write. `kubectl get pods` needs `list`, `kubectl get pod <name>` needs `get`, `kubectl scale` needs `patch` on `deployments/scale`.

A role is a list of rules, each combining API groups, resources and verbs:

```yaml
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch"]
```

A role grants nothing until a binding gives it to subjects:

| Object | What it is |
| --- | --- |
| Role | rules for resources in one namespace; lives in that namespace |
| ClusterRole | rules that can be used in any namespace, and for cluster-scoped resources such as nodes and namespaces |
| RoleBinding | gives a Role or ClusterRole to subjects, within the binding's own namespace |
| ClusterRoleBinding | gives a ClusterRole to subjects in the whole cluster |

RBAC only allows: there are no deny rules, and the permissions from all bindings of a subject add up.

## Prerequisites

`openssl`, and admin access to the cluster (your normal `kubectl`).

## Apply

Create the namespace:

```bash
kubectl apply -f namespace.yml
```

### Create the users

For each user: create a key and a certificate request, let the cluster sign it, and write a kubeconfig file with the cluster address and the signed certificate. The certificate is valid for 24 hours (`expirationSeconds`).

PowerShell — run the block for `dev`/`developers`, then again with `$user = "auditor"; $group = "auditors"`:

```powershell
$user = "dev"; $group = "developers"
openssl genrsa -out "$user.key" 2048
openssl req -new -key "$user.key" -subj "/CN=$user/O=$group" -out "$user.csr"
@"
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: $user
spec:
  request: $([Convert]::ToBase64String([IO.File]::ReadAllBytes("$PWD\$user.csr")))
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400
  usages: ["client auth"]
"@ | kubectl apply -f -
kubectl certificate approve $user
kubectl wait csr/$user --for=jsonpath='{.status.certificate}'
$server = kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}'
$ca = kubectl config view --raw --minify -o jsonpath='{.clusters[0].cluster.certificate-authority-data}'
$cert = kubectl get csr $user -o jsonpath='{.status.certificate}'
kubectl config --kubeconfig "$user.kubeconfig" set-cluster workshop --server=$server
kubectl config --kubeconfig "$user.kubeconfig" set clusters.workshop.certificate-authority-data $ca
kubectl config --kubeconfig "$user.kubeconfig" set-credentials $user --client-key="$user.key" --embed-certs=true
kubectl config --kubeconfig "$user.kubeconfig" set users.$user.client-certificate-data $cert
kubectl config --kubeconfig "$user.kubeconfig" set-context $user --cluster=workshop --user=$user --namespace=webapp
kubectl config --kubeconfig "$user.kubeconfig" use-context $user
```

Bash — run the block for `dev`/`developers`, then again with `user=auditor; group=auditors`:

```bash
user=dev; group=developers
openssl genrsa -out "$user.key" 2048
openssl req -new -key "$user.key" -subj "/CN=$user/O=$group" -out "$user.csr"
kubectl apply -f - <<EOF
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: $user
spec:
  request: $(base64 -w0 "$user.csr")
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400
  usages: ["client auth"]
EOF
kubectl certificate approve "$user"
kubectl wait "csr/$user" --for=jsonpath='{.status.certificate}'
server=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
ca=$(kubectl config view --raw --minify -o jsonpath='{.clusters[0].cluster.certificate-authority-data}')
cert=$(kubectl get csr "$user" -o jsonpath='{.status.certificate}')
kubectl config --kubeconfig "$user.kubeconfig" set-cluster workshop --server="$server"
kubectl config --kubeconfig "$user.kubeconfig" set clusters.workshop.certificate-authority-data "$ca"
kubectl config --kubeconfig "$user.kubeconfig" set-credentials "$user" --client-key="$user.key" --embed-certs=true
kubectl config --kubeconfig "$user.kubeconfig" set "users.$user.client-certificate-data" "$cert"
kubectl config --kubeconfig "$user.kubeconfig" set-context "$user" --cluster=workshop --user="$user" --namespace=webapp
kubectl config --kubeconfig "$user.kubeconfig" use-context "$user"
```

`kubectl get csr` shows both requests as `Approved,Issued`.

### One terminal per user

Open two extra terminals in this folder and point `kubectl` at a user's kubeconfig. Your first terminal stays admin.

| Terminal | User | PowerShell | Bash |
| --- | --- | --- | --- |
| 1 | admin | — | — |
| 2 | `dev` | `$env:KUBECONFIG = "$PWD\dev.kubeconfig"` | `export KUBECONFIG="$PWD/dev.kubeconfig"` |
| 3 | `auditor` | `$env:KUBECONFIG = "$PWD\auditor.kubeconfig"` | `export KUBECONFIG="$PWD/auditor.kubeconfig"` |

Check who you are in each terminal:

```bash
kubectl auth whoami
```

The users' contexts default to namespace `webapp`, so their commands need no `-n`.

## See the effect

### Authenticated, but no access

Terminal 2 (`dev`):

```bash
kubectl apply -f kuard.yml
```

Terminal 3 (`auditor`):

```bash
kubectl get pods
```

Both are `Forbidden`: the cluster knows who they are (authentication), but nothing allows them anything (authorization).

### Grant access

`rbac.yml` holds a Role and a RoleBinding per group, in `webapp`. Role `developer` may manage Deployments (including scaling them) and read Pods and their logs; group `developers` gets it. Role `auditor` may only read Deployments and Pods; group `auditors` gets it.

In terminal 1 (admin):

```bash
kubectl apply -f rbac.yml
```

In terminal 2 (`dev`) deploy and scale the app; another namespace is still forbidden:

```bash
kubectl apply -f kuard.yml
kubectl scale deployment kuard --replicas=3
kubectl logs deployment/kuard
kubectl get pods -n default
kubectl get secrets
```

User `dev` may create and change Deployments in namespace `webapp`, but has no access to the `default` namespace, nor to anything the Role doesn't list, such as Secrets.

In terminal 3 (`auditor`) let the auditor look, but don't touch:

```bash
kubectl get deployments,pods
kubectl scale deployment kuard --replicas=1
kubectl delete deployment kuard
kubectl get secrets
```

The scale, delete and Secrets are forbidden: Role `auditor` only allows the read verbs on Deployments and Pods.

Compare what each user may do, in terminals 2 and 3:

```bash
kubectl auth can-i --list
```

### What `rbac.yml` shows

Each Role lists exactly what its group needs: whatever isn't listed is denied. A RoleBinding can also refer to a ClusterRole, which defines the permissions once for use in many namespaces. Kubernetes ships general-purpose ClusterRoles such as `view`, `edit` and `admin`: `kubectl get clusterroles`, `kubectl describe clusterrole edit`.

The bindings name groups, not users: a new developer only needs a certificate (or identity provider account) with the right group. A certificate can't be revoked before it expires, which is why it gets a short lifetime (24 hours).

Pods get permissions the same way: a RoleBinding with a ServiceAccount as subject, for apps that call the Kubernetes API.

## Challenges

### Developers see the nodes

`dev` wants to see the cluster's nodes, but `kubectl get nodes` is `Forbidden`. Allow it for all `developers`, without giving them more than that.

Hints:

- `kubectl api-resources --namespaced=false`: nodes belong to no namespace, so a RoleBinding can't grant them.
- No built-in ClusterRole only reads nodes: `kubectl create clusterrole --help`.
- After your change, `dev` still has no access to Pods in `default`.

### Audit the whole cluster

`auditor` must be able to look in every namespace, for example `kubectl get pods -n kube-system`.

Hints:

- A RoleBinding only applies in its own namespace.
- Which ClusterRole can you reuse?

## Clean up

Terminal 1 (admin):

```bash
kubectl delete -f namespace.yml
kubectl delete csr dev auditor
```

Deleting the namespace also deletes the app and RoleBindings in it. ClusterRoles and ClusterRoleBindings belong to no namespace: delete the ones you created in the challenges yourself. Then close terminals 2 and 3, and delete the files `dev.*` and `auditor.*`.

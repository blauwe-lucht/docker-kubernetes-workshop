# Helm

Installing an application such as a web server, a database or a monitoring stack takes many manifests: a Deployment, a Service, an Ingress, a ConfigMap, RBAC and more. Writing and maintaining those yourself is a lot of work. Helm is the package manager for Kubernetes: someone else packages the manifests, and you install them with one command.

The terms:

- **chart** — a package: templates for Kubernetes manifests plus default settings;
- **repository** — a place where charts are published, like a package source for `apt` or `winget`;
- **values** — the settings of a chart. Every chart has defaults; you override the ones you need;
- **release** — one installation of a chart in your cluster, with a name you choose. You can install the same chart several times under different release names.

Helm renders the templates with your values into plain Kubernetes manifests and applies them. It remembers every version of a release, so you can see the history and roll back.

This demo installs the [nginx chart from CloudPirates](https://artifacthub.io/packages/helm/cloudpirates-nginx/nginx) and then configures it to serve a small game from a Git repository.

## Prerequisites

### Install Helm

See <https://helm.sh/docs/intro/install/>.

Windows:

```cmd
winget install Helm.Helm
```

Linux:

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4 | bash
```

Check the installation:

```bash
helm version
```

### Hosts file

`samtris.local` must resolve to `127.0.0.1`, the same way as `kuard.local` in the [Ingress example](../k8s-05-ingress/).

Linux:

```bash
echo "127.0.0.1 samtris.local" | sudo tee -a /etc/hosts
```

Windows, in a terminal opened as Administrator:

```cmd
echo 127.0.0.1 samtris.local >> C:\Windows\System32\drivers\etc\hosts
```

## Apply

### Add the repository

```bash
helm repo add cloudpirates https://cloudpirates-io.github.io/helm-charts/
helm repo update cloudpirates
helm search repo cloudpirates/nginx
```

`helm repo add` registers the repository under the name `cloudpirates`. `helm repo update` downloads its current list of charts, and `helm search repo` shows the latest chart version and the nginx version it installs (`APP VERSION`).

### Install the chart with its defaults

```bash
helm install my-first-helm-release cloudpirates/nginx
```

`my-first-helm-release` is the release name, `cloudpirates/nginx` is the chart.

## See the effect

### What Helm created

```bash
helm list
kubectl get all -l app.kubernetes.io/instance=my-first-helm-release
```

`helm list` shows the release, its revision and chart version. The chart created a Deployment, a ReplicaSet, a Pod and a Service, all named after the release. Helm labels everything it creates with `app.kubernetes.io/instance=<release name>`, which is how the `kubectl` command above finds them.

The defaults give a working nginx with its welcome page, but no Ingress, so you cannot reach it from your browser yet.

### Find the values you can set

Each chart documents its own values. For this chart:

- the [README of the nginx chart on Artifact Hub](https://artifacthub.io/packages/helm/cloudpirates-nginx/nginx) lists every value with its default and a description. [Artifact Hub](https://artifacthub.io) is the place to search for charts in general;
- the [chart's source on GitHub](https://github.com/CloudPirates-io/helm-charts/tree/main/charts/nginx) has the same README and the templates, if you want to see what a value does exactly.

Or ask Helm for the default values of the chart version you are using:

```bash
helm show values cloudpirates/nginx
```

### Upgrade with your own values

[values.yml](values.yml) overrides a few defaults:

- `ingress` — create an Ingress for `samtris.local` with the `traefik` ingress class;
- `cloneStaticSiteFromGit` — clone a Git repository with a static website into nginx before it starts, instead of the welcome page. Here it is [samtris](https://github.com/samegens/samtrisjs), a small browser game.
- `service.type: ClusterIP` — the default, written out to show the setting: the Ingress makes nginx reachable from outside.

```bash
helm upgrade my-first-helm-release cloudpirates/nginx -f values.yml
```

Open <http://samtris.local>.

Watch the Pods during the upgrade with `kubectl get pods -w`: the new Pod has an init container (`git-clone-repository`) that clones the site before nginx starts.

```bash
helm list
helm history my-first-helm-release
helm get values my-first-helm-release
```

The release is at revision 2. `helm get values` shows the values you supplied; everything else uses the chart's defaults.

Values you leave out of an upgrade go back to their defaults. Always pass all your values files on every `helm upgrade`, which is why you keep them in a file in Git.

### Roll back

```bash
helm rollback my-first-helm-release
helm history my-first-helm-release
```

`helm rollback` without a revision number goes back to the previous revision. It does not delete revision 2: it creates revision 3 with the settings of revision 1. The Ingress is gone and <http://samtris.local> no longer works.

To go back to the game, roll back to revision 2:

```bash
helm rollback my-first-helm-release 2
```

## Clean up

```bash
helm uninstall my-first-helm-release
```

This deletes everything the release created, including its history. `helm delete` does the same.

The `cloudpirates` repository stays registered; later demos do not need it. Remove it with `helm repo remove cloudpirates` if you want.

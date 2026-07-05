# OpenSearch on k3s — deployment runbook

Target: 3-node k3s cluster (server 192.168.122.10, agents .11/.12), managed
from `chotta` over the SSH tunnel to port 6443, Traefik ingress, local-path
storage. Single-node OpenSearch + Dashboards + Fluent Bit, sized for
~4GB RAM / 2 vCPU per VM.

All commands below run on `chotta` unless noted otherwise.

---

## Step 0 — Prerequisite: vm.max_map_count

OpenSearch (like Elasticsearch) needs `vm.max_map_count >= 262144` on
whichever node actually schedules the pod. The chart's default init
container will try to set this itself via a privileged sysctl container,
but on some k3s/containerd setups that's blocked. Safer to set it on the
host once, on **all three** guests:

```bash
# Run this on each of k3s-server, k3s-agent, k3s-agent2 (or via ssh from chotta)
sudo sysctl -w vm.max_map_count=262144
echo 'vm.max_map_count=262144' | sudo tee -a /etc/sysctl.d/99-opensearch.conf
```

If you've done this on all nodes, you can optionally set
`sysctlInit.enabled: false` in `opensearch-values.yaml` to skip the
privileged init container. Leaving it `true` (the default in the file
provided) is also fine — it's a harmless no-op if the value's already set.

## Step 1 — Verify cluster access from chotta

```bash
kubectl get nodes -o wide
helm version
```

You should see all 3 nodes Ready.

## Step 2 — Create namespace

```bash
kubectl create namespace logging
```

## Step 3 — Add Helm repos

```bash
helm repo add opensearch https://opensearch-project.github.io/helm-charts/
helm repo add fluent https://fluent.github.io/helm-charts
helm repo update
```

## Step 4 — Install OpenSearch (single node)

```bash
helm install opensearch opensearch/opensearch \
  -n logging \
  -f opensearch-values.yaml
```

Watch it come up (first boot on local-path storage can take a couple
minutes):

```bash
kubectl -n logging get pods -w
```

Once the pod is `Running` and `1/1 Ready`, sanity-check it directly:

```bash
kubectl -n logging port-forward svc/opensearch-cluster-master 9200:9200
# in another terminal:
curl http://localhost:9200
curl http://localhost:9200/_cluster/health?pretty
```

You should get a JSON response with `"status": "green"` or `"yellow"`
(yellow is normal for a single node — no replicas to spread).

> If the service name doesn't match, check the actual name with
> `kubectl -n logging get svc` and update `opensearch-dashboards-values.yaml`
> and `fluent-bit-values.yaml` accordingly — it's derived from
> `<release-name>-<nodeGroup>`.

## Step 5 — Install OpenSearch Dashboards

```bash
helm install opensearch-dashboards opensearch/opensearch-dashboards \
  -n logging \
  -f opensearch-dashboards-values.yaml
```

```bash
kubectl -n logging get pods -w
```

## Step 6 — Install Fluent Bit (log shipper)

```bash
helm install fluent-bit fluent/fluent-bit \
  -n logging \
  -f fluent-bit-values.yaml
```

Confirm one pod per node:

```bash
kubectl -n logging get pods -o wide -l app.kubernetes.io/name=fluent-bit
```

You should see 3 pods, one on each of server/agent/agent2.

## Step 7 — Expose Dashboards through Traefik

The values file already sets up an Ingress with host
`opensearch.home.arpa`. Confirm it registered:

```bash
kubectl -n logging get ingress
```

Point that hostname at your k3s-server IP (or bertha, if you're routing
through it) — either add it to your local DNS, or for a quick test add to
`/etc/hosts` on chotta:

```bash
echo "192.168.122.10 opensearch.home.arpa" | sudo tee -a /etc/hosts
```

Then browse to `http://opensearch.home.arpa/`. Since your SSH tunnel
forwards port 6443 (the k8s API) — not 80/443 — you'll need a way to reach
Traefik's ingress ports on the k3s-server VM. Options:

- If bertha routes traffic to the libvirt network already, browse directly
  to `192.168.122.10` (add the Host header override or DNS entry above).
- Otherwise, add another SSH tunnel for port 80 (and 443 if using TLS):
  ```bash
  ssh -L 8080:192.168.122.10:80 bertha
  # then browse to http://opensearch.home.arpa:8080/ with /etc/hosts pointing
  # opensearch.home.arpa to 127.0.0.1
  ```
- Or, for the quickest sanity check with no DNS/ingress fuss at all, just
  port-forward Dashboards directly:
  ```bash
  kubectl -n logging port-forward svc/opensearch-dashboards 5601:5601
  # browse to http://localhost:5601
  ```

## Step 8 — Verify logs are flowing

In Dashboards: **Menu → Discover**, create an index pattern matching
`k3s-logs*`, and you should see log documents from all 3 nodes flowing in
within a few minutes.

From the CLI, you can also check directly:

```bash
kubectl -n logging port-forward svc/opensearch-cluster-master 9200:9200
curl "http://localhost:9200/k3s-logs*/_count?pretty"
```

---

## Troubleshooting

- **OpenSearch pod stuck in `Init` or `CrashLoopBackOff`**: check
  `kubectl -n logging logs <pod> -c init-sysctl` and
  `kubectl -n logging describe pod <pod>` — usually `vm.max_map_count` (see
  Step 0) or insufficient memory (check `kubectl -n logging top pod` and
  compare against node capacity with `kubectl describe node <node>`).
- **PVC stuck `Pending`**: confirm `local-path` is the default
  StorageClass: `kubectl get storageclass`.
- **Dashboards can't reach OpenSearch**: verify the `opensearchHosts` value
  matches the actual service name/port from
  `kubectl -n logging get svc`.
- **Fluent Bit not shipping logs**: check
  `kubectl -n logging logs -l app.kubernetes.io/name=fluent-bit` for
  connection errors to the OpenSearch output; the OpenSearch output plugin
  needs `Suppress_Type_Name On` for OpenSearch 2.x+ (already set).

## Uninstall / cleanup

```bash
helm uninstall fluent-bit -n logging
helm uninstall opensearch-dashboards -n logging
helm uninstall opensearch -n logging
kubectl delete pvc -n logging --all   # only if you want to wipe stored data
kubectl delete namespace logging
```

## Next steps once this is stable

- Re-enable the security plugin (TLS + auth) if this ever needs to be
  reachable outside your trusted LAN — see the note in
  `opensearch-values.yaml`.
- Add resource-based alerts or a retention/ILM policy so a single 10Gi PVC
  doesn't fill up silently.
- If you outgrow single-node, this same chart supports multi-node
  clusters — but that's a real jump in RAM (each data node wants its own
  1-2GB+ heap), so only worth it if you upgrade the VMs.

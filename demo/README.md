# DataPower on OpenShift — Demo Walkthrough

This demo shows how IBM DataPower Gateway is deployed and managed as a containerised
workload on OpenShift using the DataPower Operator.

The cluster used for this demo is provisioned via **IBM TechZone** — an OpenShift 4.19
cluster running on IBM Cloud infrastructure with 3 worker nodes (4 vCPU / 16GB RAM each).

---

## Cluster Setup (Prerequisites)

These steps are performed once to prepare the cluster. Apply the commands & files in this exact order:

### 1. Create cluster role and cluster role bindings
```bash
oc apply -f Prerequisites/datapower-operator-vpa-recommender-clusterrole.yaml
oc apply -f Prerequisites/datapower-operator-vpa-recommender-clusterrolebinding.yaml
```

### 2. Create the `datapower` namespace
```bash
oc new-project datapower
```

### 3. Apply the CatalogSource
Registers the IBM DataPower Operator catalog with OLM.
```bash
oc apply -f Prerequisites/ibm-datapower-operator-catalog-catalogsource.yaml
```

### 4. Apply the OperatorGroup
Scopes the operator to the `datapower` namespace.
```bash
oc apply -f Prerequisites/operator-group.yaml
```

### 5. Apply the Subscription
Tells OLM to install the DataPower Operator from channel `v1.18-sc2`.
```bash
oc apply -f Prerequisites/operator-subscription.yaml
```

Verify the operator is running:
```bash
oc get csv -n datapower
oc get pods -n datapower
```

Wait until the CSV shows `Succeeded` and the operator pod is `Running`.

### 6. Create the IBM Entitlement Key pull secret
Required for OCP to pull the DataPower container image from `icr.io`.
Get your key from: **https://myibm.ibm.com/products-services/containerlibrary**

```bash
oc create secret docker-registry ibm-entitlement-key \
  --docker-server=icr.io \
  --docker-username=iamapikey \
  --docker-password=<YOUR_ENTITLEMENT_KEY> \
  -n datapower

oc create secret docker-registry ibm-entitlement-key-cp \
  --docker-server=cp.icr.io \
  --docker-username=iamapikey \
  --docker-password=<YOUR_ENTITLEMENT_KEY> \
  -n datapower
```

> Do NOT store your entitlement key in any file committed to git.

---

## Demo Steps

---

## Step 1 — Secret  (`demo/01-secret.yaml`)

**What it is:** A Kubernetes `Secret` stores sensitive data (like passwords) base64-encoded
and separate from application config. The DataPower Operator reads this to set the
admin user password inside the gateway container.

**Key teaching points:**
- Secrets are never stored in plain text in the pod spec
- They are mounted as environment variables or files inside the container
- In production, use a vault (HashiCorp Vault) instead of plain Secrets

```bash
oc apply -f demo/01-secret.yaml
oc get secret datapower-admin-credentials -n datapower
oc describe secret datapower-admin-credentials -n datapower
```

> Notice: `oc describe` shows the key names but NOT the values — Kubernetes protects secret data.

---

## Step 2 — ConfigMap  (`demo/02-configmap.yaml`)

**What it is:** A `ConfigMap` stores non-sensitive configuration data as key/value pairs
or flat files. Here it holds a DataPower startup config file that gets mounted into the pod.

**Key teaching points:**
- Decouples configuration from the container image (12-factor app principle)
- Changes to a ConfigMap can be applied without rebuilding the image
- DataPower reads config files from a well-known directory at startup

```bash
oc apply -f demo/02-configmap.yaml
oc get configmap datapower-gateway-config -n datapower
oc describe configmap datapower-gateway-config -n datapower
```

> Show the config data is human-readable — unlike a Secret.

---

## Step 3 — DataPowerService  (`demo/03-datapowerservice.yaml`)

**What it is:** A `DataPowerService` is a Custom Resource (CR) defined by the DataPower
Operator. The operator watches for this CR and creates all the necessary Kubernetes
objects on your behalf.

**Key teaching points:**
- The Operator pattern: a controller loop that reconciles desired vs actual state
- You declare *what* you want, not *how* to build it
- The operator creates a StatefulSet, Services, and config volumes automatically

```bash
oc apply -f demo/03-datapowerservice.yaml
oc get datapowerservice -n datapower
oc describe datapowerservice datapower-demo -n datapower
```

---

## Step 4 — Watch the StatefulSet

The operator translates the `DataPowerService` into a `StatefulSet`.

**Why a StatefulSet and not a Deployment?**
- DataPower pods have stable network identities (needed for clustering)
- Persistent storage can be attached per-pod in order
- Pods are created/deleted in a predictable sequence

```bash
# Watch the StatefulSet appear and its pod come up
oc get statefulset -n datapower -w

# Watch the pod lifecycle
oc get pods -n datapower -w
```

---

## Step 5 — Inspect the running Pod

```bash
# Get the pod name
oc get pods -n datapower

# View logs
oc logs datapower-demo-0 -n datapower

# Exec into the pod (DataPower CLI)
oc exec -it datapower-demo-0 -n datapower -- bash
# if this doesn't work, just load pod terminal in GUI
```

Inside the container, show:
```bash
# Config file mounted from the ConfigMap
# The operator mounts ConfigMap data under the init/dpapp path
cat /opt/ibm/datapower/init/dpapp/config/default/0/startup.cfg
```

---

## Step 6 — Access the DataPower WebGUI

The DataPower WebGUI runs on port 9090 inside the pod. It is enabled via the `web-mgmt`
stanza in the ConfigMap (`demo/02-configmap.yaml`). This is a key demo point — the UI
is not baked into the image, it is **configured in** via a Kubernetes ConfigMap.

Use port-forward to access it locally:

```bash
oc port-forward pod/datapower-demo-0 9090:9090 -n datapower
```

Then open your browser to:
```
https://localhost:9090
```

Accept the self-signed certificate warning, then log in with:
- **Username:** `admin`
- **Password:** the value from `demo/01-secret.yaml`

**What to show in the WebGUI:**
- The Default domain is active
- Go to **Status → Logs → System Log** to show live logs
- Point out that any config changes made here would be **ephemeral** — if the pod restarts,
  the ConfigMap config is what gets reapplied. This reinforces why GitOps-managed
  ConfigMaps are the correct way to manage DataPower config in containers.

---

## Step 7 — Show self-healing (Operator reconciliation)

Delete the pod and watch the StatefulSet controller recreate it automatically:

```bash
oc delete pod datapower-demo-0 -n datapower
oc get pods -n datapower -w
```

> The pod comes back because the StatefulSet desired replica count is still 1.
> This is the core value of running stateful workloads on Kubernetes.

---

## Step 8 — Show config change propagation

Edit the ConfigMap and show how config changes are managed:

```bash
oc edit configmap datapower-gateway-config -n datapower
```

> In production, a GitOps pipeline (Argo CD) would manage these changes,
> ensuring config is version-controlled and auditable.

---

## Architecture Summary

```
                        ┌─────────────────────────────┐
                        │      OCP Namespace: datapower│
                        │                              │
  oc apply CR  ──────▶  │  DataPowerService (CR)       │
                        │         │                    │
                        │         ▼                    │
                        │  DataPower Operator          │
                        │  (controller loop)           │
                        │         │                    │
                        │    ┌────┴─────┐              │
                        │    ▼          ▼              │
                        │ StatefulSet  Service         │
                        │    │                         │
                        │    ▼                         │
                        │  Pod: datapower-demo-0       │
                        │   ├── Secret (admin creds)   │
                        │   └── ConfigMap (gateway cfg)│
                        └─────────────────────────────┘
```

---

## Cleanup

```bash
oc delete -f demo/03-datapowerservice.yaml
oc delete -f demo/02-configmap.yaml
oc delete -f demo/01-secret.yaml
```

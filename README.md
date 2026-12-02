# Deploying Prometheus and Grafana on K3d (GitHub Codespaces Lab)

This guide documents the end-to-end setup for deploying **Prometheus** and **Grafana** onto a local **K3d** Kubernetes cluster inside **GitHub Codespaces** using **Helm**.

---

## 1. Repository Overview & Configuration Files

The repository (`saichander2311/Prometheus-Grafana-K3d-`) contains two custom Helm values files tailored for a lightweight lab environment:

<img width="940" height="454" alt="image" src="https://github.com/user-attachments/assets/8e8b3efb-f67a-4069-b6bf-643eea0b2249" />

### `prometheus-values.yaml`
* **Alertmanager:** Disabled (`enabled: false`) to minimize pod count.
* **Pushgateway:** Disabled (`enabled: false`) as only node and cluster metrics are required.
* **kube-state-metrics:** Enabled (`enabled: true`) to expose Kubernetes object state metrics.
* **Node Exporter:** Enabled (`enabled: true`) with `hostRootFsMount.enabled: true` to collect host CPU, RAM, and disk metrics.
* **Prometheus Server:** Configured with `replicaCount: 1` and persistence disabled for ephemeral lab usage.

<img width="940" height="447" alt="image" src="https://github.com/user-attachments/assets/45cc069a-d6f2-4a8b-92d9-901abba149d3" />

### `grafana-values.yaml`
* **Replicas:** Single pod (`replicas: 1`).
* **Authentication:** Explicit admin credentials configured (`adminUser: admin`, `adminPassword: admin123`).
* **Persistence:** Disabled (`persistence.enabled: false`); dashboards and settings live in memory.
* **Datasources:** Automatically provisions Prometheus on startup:
  * **Name:** `Prometheus`
  * **Type:** `prometheus`
  * **URL:** `http://prometheus-server.monitoring.svc.cluster.local`
  * **Access:** `proxy` (`isDefault: true`)

---

## 2. Creating the GitHub Codespace

<img width="940" height="445" alt="image" src="https://github.com/user-attachments/assets/3cd48462-161c-42bb-af8a-2f241086fc34" />

1. Navigate to the `Prometheus-Grafana-K3d-` repository on GitHub.
2. Click the green **<> Code** button and select the **Codespaces** tab.

3. <img width="940" height="446" alt="image" src="https://github.com/user-attachments/assets/15a331eb-5d26-4cfe-8159-d9c048d7249f" />

4. Click the three dots (`...`) and choose **Manage Codespaces** (or click **Create codespace on main** dropdown -> **Configure and create codespace**).
5. <img width="940" height="443" alt="image" src="https://github.com/user-attachments/assets/cb6298bb-dc1f-4b22-910f-ced14f46f92a" />
<img width="940" height="440" alt="image" src="https://github.com/user-attachments/assets/b1dcd607-8827-4811-a1d6-12ff1a38b8ac" />

6. Configure the workspace options:
   * **Branch:** `main`
   * **Region:** `Southeast Asia` (or your preferred region)
   * **Machine type:** `4-core`
7. Click **Create codespace** to launch the browser-based VS Code environment.
8. <img width="940" height="420" alt="image" src="https://github.com/user-attachments/assets/f691b187-d172-48fa-bd92-7a453bec1044" />


---

## 3. Installing K3d and Creating the Cluster

Open the integrated terminal in Codespaces and run the following commands to install K3d and spin up a single-node cluster without Traefik:
<img width="940" height="446" alt="image" src="https://github.com/user-attachments/assets/0e7e7df8-4301-436d-9f5b-fb1d01cba8d8" />


```bash
# Install K3d
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash

# Verify K3d version
k3d version

# Create a K3d cluster named 'ai-devops-lab' with Traefik disabled
k3d cluster create ai-devops-lab --servers 1 --agents 0 --k3s-arg "--disable=traefik@server:0"

# Verify the cluster node is Ready
kubectl get nodes -o wide
```

---

## 4. Adding Helm Repositories
<img width="940" height="158" alt="image" src="https://github.com/user-attachments/assets/af3c74ac-0375-4cb9-ac48-a64e7697a021" />

Add the official `prometheus-community` and `grafana` Helm chart repositories and update the local index:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

---

## 5. Creating the `monitoring` Namespace

Verify existing pods and namespaces, then create a dedicated `monitoring` namespace:

<img width="940" height="167" alt="image" src="https://github.com/user-attachments/assets/48875008-d798-45b5-aea1-41d810046f1e" />

<img width="940" height="179" alt="image" src="https://github.com/user-attachments/assets/4de88cac-2e78-4183-b1d4-3cfe396e0ece" />

<img width="940" height="237" alt="image" src="https://github.com/user-attachments/assets/d7f20941-748e-4a71-83f6-3b4c38fc37a1" />

```bash
kubectl get pods -A
kubectl get ns
kubectl create namespace monitoring
kubectl get ns
```

---

## 6. Deploying Prometheus with Helm

Install the Prometheus chart into the `monitoring` namespace using the custom `prometheus-values.yaml` file:

<img width="940" height="431" alt="image" src="https://github.com/user-attachments/assets/0502fc53-2d5e-4b8f-8c8b-5430c7c0f05d" />

```bash
helm upgrade --install prometheus prometheus-community/prometheus   --namespace monitoring   -f /workspaces/Prometheus-Grafana-K3d-/prometheus-values.yaml
```

### Verify Prometheus Deployment

Check the running pods, Helm releases, and internal service DNS URL:

<img width="940" height="339" alt="image" src="https://github.com/user-attachments/assets/d3246a94-b2cb-4d47-a485-94ee72ba3d65" />

<img width="940" height="69" alt="image" src="https://github.com/user-attachments/assets/c0be8a21-8ac9-4e64-b31c-1fa82f6d6aae" />

```bash
kubectl get pods -A
kubectl get pods -n monitoring
helm list -A

# Verify the internal cluster DNS URL used by Grafana
kubectl get svc prometheus-server -n monitoring   -o jsonpath='http://{.metadata.name}.{.metadata.namespace}.svc.cluster.local{"
"}'
```
<img width="940" height="74" alt="image" src="https://github.com/user-attachments/assets/17c12d05-a4a9-464b-9b3b-742bb1adf5da" />

Expected output for the DNS URL:
```text
http://prometheus-server.monitoring.svc.cluster.local
```

---

## 7. Deploying Grafana with Helm

Install Grafana into the `monitoring` namespace using `grafana-values.yaml`:

<img width="940" height="457" alt="image" src="https://github.com/user-attachments/assets/740bdb5d-cc4d-4da0-aa1c-17ac1ce6f56a" />

```bash
helm upgrade --install grafana grafana/grafana   --namespace monitoring   -f /workspaces/Prometheus-Grafana-K3d-/grafana-values.yaml
```

Verify that the Grafana pod starts alongside the Prometheus pods:

<img width="940" height="213" alt="image" src="https://github.com/user-attachments/assets/bb2c1628-7fbf-4321-9ff1-9d4b5cd2bf0f" />

```bash
kubectl get pods -n monitoring
```

---

## 8. Accessing Grafana & Querying Metrics

<img width="940" height="473" alt="image" src="https://github.com/user-attachments/assets/f8e33df4-5398-4cbf-b3fe-5cbc1f64892b" />


1. Forward local port `3000` to the Grafana deployment:
   ```bash
   kubectl port-forward -n monitoring deployment/grafana 3000:3000
   ```
2. Open the forwarded port URL provided by GitHub Codespaces (e.g., `https://<codespace-name>-3000.app.github.dev/login`).
3. Log in using the credentials defined in `grafana-values.yaml`:
   * **Username:** `admin`
   * **Password:** `admin123`

<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/efcf7980-de91-4332-8ed1-817a8ba0108f" />

5. Navigate to **Explore** in the left sidebar, ensure **Prometheus** is selected as the datasource, enter the query `up`, and run it to confirm metrics are being scraped successfully.

<img width="940" height="442" alt="image" src="https://github.com/user-attachments/assets/0266c13d-2046-4530-825d-073134977d92" />


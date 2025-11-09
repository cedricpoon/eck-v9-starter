# eck-v9-starter

Elastic Cloud on Kubernetes (ECK) v9 starter template for testing and development. This repository contains ready-to-use Kubernetes manifests for deploying Elasticsearch, Kibana, and Fleet Server on Kubernetes.

## Overview

This starter template provides a complete Elastic Stack deployment using ECK (Elastic Cloud on Kubernetes) version 9.2.0, including:

- **Elasticsearch** - Search and analytics engine
- **Kibana** - Visualization and management UI
- **Fleet Server** - Centralized agent management
- **Kubernetes Integration** - Pre-configured for Kubernetes observability

## Prerequisites

- Kubernetes cluster (1.24+)
- [Elastic Cloud on Kubernetes (ECK) Operator](https://www.elastic.co/guide/en/cloud-on-k8s/current/k8s-install-helm.html) installed
- NGINX Ingress Controller (for Kibana access)
- `kubectl` configured to access your cluster
- Sufficient cluster resources:
  - At least 4 CPU cores
  - At least 8GB RAM
  - At least 2GB storage (adjustable)

## Components

### elasticsearch.yaml
- Creates `elastic-stack` namespace
- Deploys Elasticsearch 9.2.0 with:
  - Single node configuration
  - 8Gi memory, 4 CPU
  - 2Gi persistent storage
  - Memory-mapped files disabled for compatibility

### kibana.yaml
- Deploys Kibana 9.2.0
- Pre-configured Fleet policies:
  - Fleet Server policy with Kubernetes integration
  - Elastic Agent policy with system monitoring
- NGINX Ingress for external access (kibana.minikube.local)
- Pre-installed packages: system, elastic_agent, fleet_server, kubernetes

### fleet.yaml
- Fleet Server Agent deployment as DaemonSet
- RBAC configuration for Kubernetes API access
- Service account with cluster-wide read permissions
- Mounts `/var/log/containers` for log collection

## Quick Start

1. **Install ECK Operator** (if not already installed):
   ```bash
   kubectl create -f https://download.elastic.co/downloads/eck/2.11.0/crds.yaml
   kubectl apply -f https://download.elastic.co/downloads/eck/2.11.0/operator.yaml
   ```

2. **Deploy the Elastic Stack**:
   ```bash
   # Apply manifests in order
   kubectl apply -f elasticsearch.yaml
   kubectl apply -f kibana.yaml
   kubectl apply -f fleet.yaml
   ```

3. **Wait for resources to be ready**:
   ```bash
   kubectl get elasticsearch -n elastic-stack
   kubectl get kibana -n elastic-stack
   kubectl get agent -n elastic-stack
   ```

4. **Get Elasticsearch credentials**:
   ```bash
   # Get the default user password
   kubectl get secret elasticsearch-es-elastic-user -n elastic-stack -o jsonpath='{.data.elastic}' | base64 -d
   ```

5. **Access Kibana**:
   - Add `kibana.minikube.local` to your `/etc/hosts` pointing to your ingress IP
   - Or port-forward: `kubectl port-forward service/kibana-kb-http -n elastic-stack 5601:5601`
   - Navigate to `http://localhost:5601`
   - Username: `elastic`
   - Password: (from step 4)

## Configuration

### Storage
Default storage class is `standard`. Modify `storageClassName` in `elasticsearch.yaml` to match your cluster's storage class.

### Resources
Adjust CPU and memory limits in:
- `elasticsearch.yaml` - Elasticsearch node resources
- `fleet.yaml` - Agent resources (if needed)

### Ingress
The Kibana ingress is configured for `kibana.minikube.local`. Update the `host` field in `kibana.yaml` to match your domain or remove the ingress if using port-forwarding.

### Fleet Policies
Fleet policies are pre-configured in `kibana.yaml`. You can modify:
- Package versions
- Input configurations
- Monitoring settings

## Monitoring

The deployment includes:
- **System metrics** - CPU, memory, disk, network
- **Kubernetes metrics** - Pods, nodes, namespaces
- **Log collection** - Container logs from `/var/log/containers`

View metrics and logs in Kibana under:
- Observability → Metrics
- Observability → Logs

## Troubleshooting

### Check pod status:
```bash
kubectl get pods -n elastic-stack
```

### View Elasticsearch logs:
```bash
kubectl logs -f statefulset/elasticsearch-es-default -n elastic-stack
```

### View Kibana logs:
```bash
kubectl logs -f deployment/kibana-kb -n elastic-stack
```

### View Fleet Server logs:
```bash
kubectl logs -f daemonset/fleet-server-agent -n elastic-stack
```

### Check Elasticsearch health:
```bash
kubectl get elasticsearch elasticsearch -n elastic-stack -o jsonpath='{.status.health}'
```

## License

Apache License 2.0 - See [LICENSE](LICENSE) file for details.

## Notes

- This is a **testing/development** configuration. For production, consider:
  - Multi-node Elasticsearch cluster
  - Resource limits appropriate for your workload
  - Persistent volume backups
  - TLS/SSL configuration
  - Network policies
  - Resource quotas
- The configuration uses `node.store.allow_mmap: false` for compatibility. Enable memory mapping in production if supported.
- Fleet Server runs as a DaemonSet with root privileges to access host logs. Review security implications for production use.

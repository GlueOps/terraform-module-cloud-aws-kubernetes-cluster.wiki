```bash
helm repo add projectcalico https://docs.tigera.io/calico/charts
helm repo update
helm install calico projectcalico/tigera-operator --version v3.30.4  --namespace tigera-operator -f calico.yaml --create-namespace
```
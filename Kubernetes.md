### Get Control Plane component statuses:
`kubectl get componentstatus`

### Delete pods/deployments based on label:
`kubectl get deployment -n some-namespace -l app=myapplabel`

### Generate list of all deployments with memory/cpu requests/limits
```bash
kubectl get deployments -o=json | jq --raw-output '.items[] | "deployment;\(.metadata.name);\(.spec.replicas);\(.spec.template.spec.containers[0].resources.limits.cpu);\(.spec.template.spec.containers[0].resources.requests.cpu);\(.spec.template.spec.containers[0].resources.limits.memory);\(.spec.template.spec.containers[0].resources.requests.memory)"' 
```
```bash
kubectl get statefulsets -o=json | jq --raw-output '.items[] | "statefulset;\(.metadata.name);\(.spec.replicas);\(.spec.template.spec.containers[0].resources.limits.cpu);\(.spec.template.spec.containers[0].resources.requests.cpu);\(.spec.template.spec.containers[0].resources.limits.memory);\(.spec.template.spec.containers[0].resources.requests.memory)"'
```

### Run busybox for network troubleshooting:

```bash
kubectl run -it busybox --image=busybox --restart=Never -- sh
```
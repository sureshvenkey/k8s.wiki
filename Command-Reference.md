Welcome to the k8s wiki!
1. To know pods are placed in which nodes
`kubectl get pods -o wide`
2. To create a pod using yaml file
kubectl run pod --name redis --image redis --dry-run client -o yaml > pod.yaml

Welcome to the k8s wiki!
1. To know pods are placed in which nodes
```
kubectl get pods -o wide
```
2. To create a pod using yaml file  
```
kubectl run pod --name redis --image redis --dry-run client -o yaml > pod.yaml
```
3. Create an NGINX Pod / Generate POD Manifest YAML file (-o yaml). Don't create it(--dry-run)
```
kubectl run nginx --image=nginx
kubectl run nginx --image=nginx --dry-run=client -o yaml
```
4. Create a deployment Generate Deployment YAML file (-o yaml). Don't create it(--dry-run)
```
kubectl create deployment --image=nginx nginx
kubectl create deployment --image=nginx nginx --dry-run=client -o yaml
```
5. Generate Deployment YAML file (-o yaml). Don't create it(--dry-run) with 4 Replicas (--replicas=4)
```
kubectl create deployment --image=nginx nginx --dry-run=client -o yaml > nginx-deployment.yaml
```







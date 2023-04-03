# Welcome to the Kubernetes-lab-setup wiki!

## Usefull commands
1. `kubectl get nodes` -> get nodes (on master node)
2. `kubectl get pods --all-namespaces` -> get all pods
3. `kubectl describe pods/<pod_name> -n kube-system` -> get info about specific pod
4. `kubectl logs <pod_name> -n kube-system` -> get logs from specific pod
5. `systemctl status kubelet.service` -> info about kubelet.service
6. `systemctl restart kubelet.service` -> reset kubelet
7. `kubeadm token create --print-join-command` -> get command to run on worker to join it to master node (must be run on master)
8. `systemctl status crio` -> info about CRI-O (Container Runtime Interface)
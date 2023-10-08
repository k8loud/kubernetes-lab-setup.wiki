[How to Install Ubuntu Server on VirtualBox](https://hibbard.eu/install-ubuntu-virtual-box/)

[Install Kubernetes Cluster on Ubuntu 22.04 with kubeadm](https://computingforgeeks.com/install-kubernetes-cluster-ubuntu-jammy/)

[Create OpenStack instance](https://www.combell.com/en/help/kb/create-an-openstack-linux-instance-and-connect-to-it-via-internet/)

[Create .vmdk image from .ova](https://www.youtube.com/watch?v=OO9Uh9bXm04&ab_channel=ZarigaTongy)
```
tar xvf <imgname.ova>
openstack image create <imgname> --container-format ova --disk-format vmdk --file <imgname.vmdk> --private
```

[Kubernetes requirements](https://docs.oracle.com/en/operating-systems/olcne/1.1/relnotes/hosts.html)

### user_data execution failure (Terraform)
Check
- /var/log/cloud-init.log
- /var/log/cloud-init-output.log
See: <https://minikube.sigs.k8s.io/docs/tutorials/nvidia/>

First, install Nvidia container toolkit: <https://docs.nvidia.com/datacenter/tesla/tesla-installation-notes/index.html>

```shell
# Configure Nvidia container toolkit:
sudo nvidia-ctk runtime configure --runtime=docker && sudo systemctl restart docker
# Start minikube with GPU support
minikube start --driver docker --container-runtime docker --gpus all
```

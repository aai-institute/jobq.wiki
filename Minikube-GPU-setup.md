See: <https://minikube.sigs.k8s.io/docs/tutorials/nvidia/>

```shell
# Configure Nvidia container toolkit:
sudo nvidia-ctk runtime configure --runtime=docker && sudo systemctl restart docker
# Start minikube with GPU support
minikube start --driver docker --container-runtime docker --gpus all
```

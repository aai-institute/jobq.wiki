Dev environment

## Container Runtime: Colima

Create a new Colima instance, with the `qemu` virtualization backend (note: the disk will automatically grow if needed):

```
$ brew install colima docker
$ colima start --cpu 4 --memory 12 --disk 20 --network-address --vm-type qemu
```

Optionally, you can append a name for the new instance at the end of the command line.

<!--
If you have not run this command before, you might have to install Rosetta on your system as well:

```
$ softwareupdate --install-rosetta
```
-->

In order to tear down an existing Colima instance (optionally passing the name of the instance):

```
$ colima delete
```

## Kubernetes: Minikube

Install minikube:

```
$ brew install minikube
```

Create a cluster:

```
$ minikube start --driver=docker
```

Test your setup by running a simple pod:

```
$ kubectl run --attach -it --rm --restart=Never --image hello-world test

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (arm64v8)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/

pod "test" deleted
```

## Install Kueue

[Install](https://kueue.sigs.k8s.io/docs/installation/) the manifests for Kueue:

```
$ VERSION=v0.6.1 kubectl apply --server-side -f https://github.com/kubernetes-sigs/kueue/releases/download/$VERSION/manifests.yaml
```
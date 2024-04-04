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
```
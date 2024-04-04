Dev environment

## Container Runtime: Colima

Create a new Colima instance, with the `vz` virtualization backend:

```
$ brew install colima docker
$ colima start --cpu 4 --memory 8 --vm-type vz --vz-rosetta --disk 80
```

In order to tear down an existing Colima instance:

```
$ colima delete
```
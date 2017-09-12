## Quick Start a Simulate Cluster on One Machine

Create PhxQueue image:

```sh
docker build --rm -t phxqueue .
docker images | grep phxqueue
```

Run PhxQueue container:

```sh
dokcer run --name=phxqueue_1 phxqueue
docker ls -a | grep phxqueue
```

Run `bash` from PhxQueue container:

```sh
docker exec -it phxqueue_1 bash
```
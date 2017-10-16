Start simulate cluster on one machine.

Pull PhxQueue image:

```sh
docker pull phxqueue/phxqueue
docker images | grep phxqueue
```

Run PhxQueue container:

```sh
docker run --name=phxqueue_1 phxqueue/phxqueue
docker ps -a | grep phxqueue
```

Run `bash` from PhxQueue container in another terminal:

```sh
docker exec -it phxqueue_1 bash
```
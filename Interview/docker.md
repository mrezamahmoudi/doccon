# Docker for SRE interviews

## Docker, containers, and VMs

Docker builds, distributes, and runs container images. An image packages an application with its dependencies and default settings. A container is an instance created from that image.

On Linux, containers share the host kernel. Namespaces isolate what processes can see, such as process IDs and network interfaces. Control groups (`cgroups`) account for and limit resource usage, such as CPU and memory. A CPU limit controls how much CPU time a container can use. CPU pinning is a separate setting.

A VM runs a guest operating system with its own kernel on a hypervisor. Starting a container usually takes less time because the host kernel is already running and Docker can start the application processes directly in an isolated environment. Containers also avoid installing application dependencies directly on the host. A writable bind mount gives a container access to the selected host files.

## Images, containers, and basic commands

An image has read-only filesystem layers and metadata. Containers created from the same image share those read-only layers and each gets its own writable layer. Think of the image as a class and the containers as its instances. A container keeps its writable layer when stopped and loses it when removed.

| Item | What it does |
| --- | --- |
| `Dockerfile` | Describes how to build an image. |
| `docker build -t myapp .` | Builds and tags an image from the current directory. |
| `docker pull nginx` | Downloads the image from a registry. |
| `docker run nginx` | Creates and starts a container. By default, Docker pulls the image if it is missing locally. |

Use `--name` to choose a container name. When omitted, Docker generates one. Place options before the image name.

```bash
docker run -d --name web -p 127.0.0.1:8080:80 nginx
```

Here `-d` runs the container in the background. The browser on the Docker host connects to `http://localhost:8080`, and Docker forwards the connection to port `80` in the container. `-p` reads as `[host_ip:]host_port:container_port`. The loopback IP limits this example to the Docker host.

**If the container exits right away**, use `docker ps -a` to see its state, `docker logs web` to check the application output, and `docker inspect web` to check the exit code and whether it was marked as out of memory.

## Volumes and mounts

| Mount type | Example | What to remember |
| --- | --- | --- |
| Named volume | `-v app-data:/data` | Docker manages the storage. The name lets you attach the same volume to a replacement container. |
| Anonymous volume | `-v /data` | Docker manages the storage and generates the name. |
| Bind mount | `-v /srv/data:/data` | Mounts a specific path from the Docker host at the given path inside the container. |
| `tmpfs` | `--tmpfs /scratch` | Temporary, memory-backed storage on Linux. Its contents are lost when the container stops. |

Named and anonymous volumes are both Docker volumes. Bind mounts and `tmpfs` are separate mount types. A volume has its own lifecycle, so it can keep data after the container is removed. For example, attach a database volume to a replacement container at the database's data directory.

For a local volume on a standard rootful Linux Docker Engine with default settings, the data typically lives under `/var/lib/docker/volumes/<name>/_data`. Use `docker volume inspect app-data` and read `Mountpoint` to find the actual path. Docker Desktop on macOS stores Linux container volumes inside its Linux VM. The default volume driver is `local`. The driver and its options can change where data is stored.

## Docker network drivers

| Driver | Interview answer |
| --- | --- |
| `bridge` | The default on Linux for standalone containers. A user-defined bridge connects containers on one Docker host and lets them resolve each other by name. Publish a port when a browser on the host needs access. |
| `host` | On Linux, the container shares the host's network namespace. The application binds directly to a host port. Two applications trying to bind the same address and port can collide. |
| `none` | The container has only its loopback interface. |
| `overlay` | A Docker network that spans multiple hosts in Swarm mode. This is the expected answer when asked for a shared Docker network across hosts. |
| `macvlan` and `ipvlan` | Connect containers to the physical network. Macvlan gives each container its own MAC address. IPvlan can share the parent interface's MAC address. Communication across hosts depends on the underlying network or routing. |

If `app` and `redis` share a user-defined bridge, `app` can reach Redis at `redis:6379` without publishing the Redis port. Inside `app`, `localhost` refers to `app` itself. [Docker network drivers](https://docs.docker.com/engine/network/drivers/)

## Remembering the order around the colon

For these short forms, read **outside first, inside second**.

| Syntax | Left side | Right side |
| --- | --- | --- |
| Docker publish `-p 8080:80` | Port on the Docker host | Port in the container |
| Docker mount `-v /srv/data:/data` | Host path or, with a named volume, the volume name | Path in the container |
| `kubectl port-forward pod/web 8080:80` | Local port on the machine running `kubectl` | Port in the Pod |

For `kubectl port-forward`, ask **where did I run the command?** If you SSH into a server and run it there, the left-hand port opens on that server. Traffic goes from the local listener to the Pod. Swapping the numbers changes the ports while keeping that direction. An address such as `127.0.0.1:8080` describes one endpoint, with its IP followed by its port.

In Kubernetes YAML, `hostPath.path` is a path on the node and `volumeMounts[].mountPath` is a path in the container. In a Service, `port` is the Service port and `targetPort` is the destination port on the Pod.

## Docker and Kubernetes runtimes

Once a Pod is assigned to a node, **kubelet** uses the **Container Runtime Interface (CRI)** to ask a runtime such as **containerd** or **CRI-O** to pull the image and start the containers.

**Dockershim** was Kubernetes' built-in adapter between kubelet and Docker Engine. Kubernetes removed it in **v1.24**. The separate **cri-dockerd** adapter can connect kubelet to Docker Engine. [Kubernetes container runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)

An image built with Docker can be pushed to a registry and run by a compatible runtime such as containerd. Image format, operating system, and CPU architecture need to be compatible. Building with Docker and running with containerd is a valid setup. [Kubernetes dockershim FAQ](https://v1-35.docs.kubernetes.io/dockershim/)

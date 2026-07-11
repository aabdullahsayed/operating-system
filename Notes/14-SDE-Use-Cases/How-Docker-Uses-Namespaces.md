# How Docker Uses Namespaces

## The problem
You want to run multiple isolated applications on one physical/virtual machine, each thinking it has its own filesystem, network stack, and process tree — without the overhead of a full separate OS (a VM) for each.

## Why care?
This explains what a "container" actually *is* at the OS level — not magic, just clever use of existing Linux kernel features. Understanding this demystifies container security, resource limits, and debugging container networking issues.

## The core mechanism: Linux namespaces
A **namespace** partitions a specific kind of kernel resource so that processes inside it see only their own isolated view. Docker (and all container runtimes) combine several namespace types:

| Namespace | Isolates |
|---|---|
| **PID** | Process IDs — container sees its own process tree, starting from PID 1 |
| **NET** | Network — container gets its own IP, ports, routing table |
| **MNT** | Mount points — container has its own filesystem view |
| **UTS** | Hostname — container can have its own hostname |
| **IPC** | Inter-process communication — isolates shared memory/semaphores between containers |
| **USER** | User/group IDs — container's "root" can map to an unprivileged host user |

```bash
# See the namespaces a running container's process is using
docker inspect --format '{{.State.Pid}}' <container_id>
ls -la /proc/<pid>/ns/
```

## Combined with cgroups (resource limits)
Namespaces provide *isolation* (can't see other containers), while **cgroups** (control groups) provide *resource limiting* (CPU, memory caps) — together, these two kernel features are essentially what "a container" is.
```bash
docker run --memory=512m --cpus=1 myapp    # cgroups enforce these limits
```

## Why containers are lighter than VMs
A VM virtualizes an entire hardware stack, running a full separate kernel. A container shares the **host's kernel** and just gets an isolated *view* of it via namespaces — no separate kernel boot, no hardware emulation. This is why containers start in milliseconds and VMs take seconds-to-minutes.

## Practical example
Two Docker containers can both have a process with PID 1 inside them (each sees itself as PID 1, because of PID namespace isolation) while on the host machine, `ps aux` shows them as two entirely different, non-1 PIDs.

# Milestone 002 — Resource Isolation & Containers

## 1. Overview

| Property | Value |
|---|---|
| Status | Completed |
| Started | November 24, 2026 |
| Completed | December 30, 2026 |
| Phase | Systems Foundations |
| Previous milestone | [001 — Linux & Virtualization](001-linux-virtualization.md) |
| Next milestone | 003 — Initial Gateway & Workers |

This milestone investigates the Linux mechanisms underlying containerization, resource management, and workload isolation.

Rather than starting with Docker as an infrastructure tool, the milestone progressively explores the individual kernel primitives that make container environments possible, constructs a minimal container manually, and then investigates how Docker combines these mechanisms into a container management system.

The ultimate objective is to establish the systems foundations required to design, deploy, operate, and optimize distributed AI inference workloads.

## 2. Objectives

- Understand Linux process scheduling and CPU contention.
- Investigate process visibility and resource isolation through namespaces.
- Understand resource accounting and enforcement through cgroups v2.
- Experimentally verify CPU throttling and memory exhaustion behavior.
- Distinguish resource isolation, failure isolation, and performance isolation.
- Construct a minimal container environment using native Linux mechanisms.
- Develop a foundational understanding of executable loading and virtual memory.
- Investigate Docker's architecture and runtime components.
- Understand layered filesystems, copy-up, and container lifecycle management.
- Connect these mechanisms to future inference infrastructure requirements.

## 3. Experimental Environment

### Hardware and virtualization

| Component | Configuration |
|---|---|
| Physical host | MacBook Pro M3 Pro |
| Host memory | 36 GB |
| Virtualization | UTM/QEMU |
| Virtual machines | 2 |
| CPU allocation | 2 vCPUs per VM |
| Memory allocation | 4 GB per VM |
| Guest operating system | Ubuntu 24.04 LTS |
| Architecture | aarch64 |
| Kernel during experiments | 6.8.0-149-generic |

### Network configuration

| Component | Address |
|---|---|
| VM1 | 192.168.96.3 |
| VM2 | 192.168.96.2 |
| NAT gateway | 192.168.96.1 |

Most experiments were conducted on VM1. VM2 remained available as an independent guest-kernel failure domain.

### Container environment

| Component | Configuration |
|---|---|
| Docker | 29.1.3 |
| containerd | 2.2.1 |
| runc | 1.3.4 |
| Cgroup version | v2 |
| Cgroup driver | systemd |
| Storage driver | overlayfs |
| Storage backend | containerd OverlayFS snapshotter |
| Container image | ubuntu:24.04 |
| Image platform | linux/arm64 |

Docker was installed on VM1 using Ubuntu's `docker.io` package.

## 4. Architecture

### Initial architecture

The target lab architecture consists of a gateway and two workers distributed across two Linux virtual machines.

```text
Physical Host
│
├── VM1
│   ├── Linux Kernel
│   ├── Gateway
│   └── Worker A
│
└── VM2
    ├── Linux Kernel
    └── Worker B
```

Each VM provides an independent guest kernel and execution environment. Both VMs still share the physical machine and its underlying resources.

### Container execution model

During this milestone, the following execution model was investigated on VM1:

```text
Docker CLI
    │
    │ HTTP over Unix domain socket
    ▼
dockerd
    │
    │ containerd API
    ▼
containerd
    │
    ▼
containerd-shim
    │
    ├── runc (short-lived runtime operations)
    │
    └── Container processes
            │
            ├── Namespaces
            ├── Cgroups
            ├── Virtual memory
            └── OverlayFS
                    │
                    ▼
              Linux Kernel
```

This diagram represents logical component responsibilities, not a literal persistent process hierarchy.

The observed process hierarchy for a running container was:

```text
systemd(1)
└── containerd-shim
    └── bash
```

The gateway and distributed inference workers remain target application components. They have not yet been implemented as persistent services.

## 5. Experiments and Observations

### 5.1 Process Scheduling and CPU Contention

CPU-intensive workloads were introduced on a VM with two virtual CPUs.

Four continuously running workloads competed for available CPU time. Under contention, each initially received approximately 50% of one CPU.

Adjusting the nice value of one workload reduced its CPU share relative to competing workloads.

Observed load averages included approximately 2.41 and 2.86 during different contention experiments.

#### Findings

- The scheduler distributes CPU time among runnable processes.
- Nice values influence relative scheduling priority.
- Scheduling priority does not impose a hard CPU consumption limit.
- Load average represents workload demand over time rather than instantaneous CPU utilization.
- Multiple processes can compete for the same execution resources without belonging to separate isolation environments.

### 5.2 Linux Namespaces

#### PID namespace

A separate PID namespace was created using `unshare`.

```bash
sudo unshare --pid --fork --mount-proc /bin/bash
```

The isolated Bash process observed itself as PID 1, while the parent namespace identified the same process using a different PID.

This demonstrated that process identifiers are relative to PID namespaces.

Processes in an ancestor PID namespace can observe processes in descendant namespaces. Processes in a descendant namespace cannot directly observe processes belonging exclusively to ancestor namespaces.

The namespace's PID 1 process also has special lifecycle responsibilities.

#### Mount namespace

A separate mount namespace was created and a temporary filesystem mounted at:

```text
/mnt/lab-test
```

Files created within the temporary mount were visible inside the isolated mount namespace but not through the corresponding path in the original namespace.

Files accessed through unchanged shared mounts remained visible to both environments.

This demonstrated that mount namespaces isolate mount topology, not necessarily the underlying filesystem objects.

#### User namespace

An attempt to create an unprivileged user namespace with root mapping failed:

```text
write failed /proc/self/uid_map: Operation not permitted
```

An alternative experiment created a user namespace without UID/GID mappings.

The process observed an overflow identity of 65534, while the original namespace continued to identify the underlying file ownership using UID 1000.

The experiment demonstrated that user and group identifiers are interpreted relative to user namespace mappings.

Host security settings were not modified to bypass the restriction.

### 5.3 CPU Resource Control

CPU resource limits were configured using systemd-managed cgroups v2.

```bash
sudo systemd-run \
    --unit=lab-worker-v2 \
    --property=CPUQuota=50% \
    --property=RuntimeMaxSec=300 \
    /bin/bash -c 'for i in 1 2 3; do yes > /dev/null & done; wait'
```

The resulting CPU controller configuration was:

```text
cpu.max = 50000 100000
```

This permits the cgroup to consume an aggregate of 50 milliseconds of CPU execution time per 100-millisecond scheduling period.

In a VM with two virtual CPUs, this represents approximately 25% of total available CPU capacity.

Observed controller measurements included:

| Metric | Initial observation | Later observation |
|---|---:|---:|
| usage_usec | 4,651,144 | 14,136,019 |
| nr_periods | 92 | 282 |
| nr_throttled | 92 | 282 |
| throttled_usec | 13,677,357 | 42,077,496 |

The increase in CPU usage was consistent with the configured quota.

#### Findings

- CPU quotas apply collectively to processes belonging to a cgroup.
- A CPU quota establishes an upper bound rather than a guaranteed allocation.
- Multiple processes may consume their shared quota concurrently.
- Once the available quota is exhausted, affected workloads are throttled until runtime becomes available.
- Aggregate throttling duration is not necessarily equivalent to elapsed wall-clock time.
- Namespace membership and cgroup membership are independent.

### 5.4 Memory Resource Control

A Python workload attempted to allocate and access 400 MiB of anonymous memory.

The workload was executed with the following limits:

```text
MemoryMax = 256 MiB
MemorySwapMax = 0
```

The process was terminated before completing its allocation.

The kernel reported:

```text
constraint=CONSTRAINT_MEMCG
```

The systemd service reported:

```text
Result=oom-kill
```

Selected victim measurements:

| Metric | Observed value |
|---|---:|
| Total virtual memory | 426,940 KiB |
| Anonymous RSS | 261,504 KiB |
| File-backed RSS | 6,016 KiB |
| Page table memory | 584 KiB |

The VM still had available memory when the workload was terminated.

#### Findings

- Memory exhaustion can occur within a cgroup independently of system-wide memory exhaustion.
- Virtual memory size and resident memory consumption are distinct.
- Memory limits apply to accounted memory usage, not simply application allocation requests.
- The kernel may attempt memory reclaim before invoking the OOM killer.
- Memory limits are not physical memory reservations.

### 5.5 Failure Isolation

A temporary HTTP gateway and a memory-intensive worker were placed in separate systemd service cgroups.

The gateway exposed a health endpoint at:

```text
http://127.0.0.1:8080/health
```

The worker was deliberately subjected to a memory limit that it could not satisfy.

Observed results:

| Component | Result |
|---|---|
| Worker | Terminated by cgroup-local OOM killer |
| Gateway | Remained active |
| Gateway health before failure | HTTP 200 |
| Gateway health after failure | HTTP 200 |

The experiment established that a workload-local memory failure does not necessarily terminate other workloads sharing the same kernel.

It did not establish uninterrupted request availability or latency during the failure itself.

**Failure isolation does not imply performance isolation.**

Workloads may remain operational while experiencing contention for CPU time, memory bandwidth, storage, or network resources.

### 5.6 Manual Container Construction

A minimal root filesystem was constructed at:

```text
/opt/lab-rootfs
```

The initial filesystem contained:

```text
lab-rootfs/
├── bin/
├── dev/
├── etc/
├── proc/
└── tmp/
```

Attempting to execute Bash inside this environment initially failed because the required executable and runtime dependencies were missing.

Copying the Bash executable alone was insufficient.

Inspection of its ELF program headers and dynamic dependencies identified the need for:

```text
/lib/ld-linux-aarch64.so.1
/lib/aarch64-linux-gnu/libtinfo.so.6
/lib/aarch64-linux-gnu/libc.so.6
```

After the required files were provided, Bash executed successfully within the new root filesystem.

The environment was subsequently combined with PID and mount namespaces:

```bash
sudo unshare \
    --pid \
    --fork \
    --mount \
    --propagation private \
    --mount-proc=/opt/lab-rootfs/proc \
    chroot /opt/lab-rootfs /bin/bash
```

Inside the environment:

```text
echo $$              → 1
pwd                  → /
echo /proc/[0-9]*    → /proc/1
```

The parent namespace continued to observe the isolated Bash process using its original host-relative PID.

#### Findings

- `chroot` changes the process's root directory but does not create a PID namespace.
- A mount namespace provides an independent mount topology.
- A procfs mount exposes process information associated with its PID namespace.
- Executable loading depends on the executable format and runtime dependencies.
- The dynamic linker executes within the application process.
- A minimal root filesystem does not require an independent kernel.

The resulting environment was educational rather than a production-grade security boundary.

### 5.7 Virtual Memory and Demand Paging

A Python workload reserved a 1 GiB private anonymous memory mapping.

Memory measurements were collected at five stages:

1. Before creating the mapping.
2. Immediately after reserving virtual address space.
3. After writing a single byte.
4. After touching every page within the first 64 MiB.
5. After releasing the mapping.

All measurements below are in KiB.

| Stage | VmSize | VmRSS | RssAnon | RssFile | VmPTE |
|---|---:|---:|---:|---:|---:|
| Baseline | 17,508 | 9,676 | 3,744 | 5,932 | 80 |
| Reserve 1 GiB | 1,066,084 | 9,676 | 3,744 | 5,932 | 80 |
| Write one byte | 1,066,084 | 9,680 | 3,748 | 5,932 | 88 |
| Touch 64 MiB | 1,066,084 | 75,212 | 69,280 | 5,932 | 212 |
| Release mapping | 17,508 | 9,676 | 3,744 | 5,932 | 80 |

The experiment demonstrated that reserving virtual address space does not immediately require an equivalent amount of physical memory.

Physical memory consumption increased as pages were accessed.

Page table memory also increased as additional mappings became necessary.

#### Findings

- Virtual address spaces are independent of physical memory layout.
- Virtual memory mappings can exist before physical pages are allocated.
- Page faults can trigger allocation and mapping of physical pages.
- The MMU translates virtual addresses using page tables and cached translations.
- RSS measures resident memory mapped into a process.
- PSS proportionally attributes shared resident memory.
- Summing process RSS values can overestimate unique physical memory consumption.
- File-backed pages may be shared across independent process address spaces.

The exact hardware translation sequence and TLB behavior were not directly traced during this experiment.

### 5.8 Combining Namespaces and Cgroups

The manually constructed container was executed within a systemd-managed cgroup.

```bash
sudo systemd-run \
    --unit=lab-container-v4 \
    --pty \
    --property=CPUQuota=50% \
    --property=MemoryMax=128M \
    --property=MemorySwapMax=0 \
    --property=OOMPolicy=continue \
    /usr/bin/unshare \
        --pid \
        --fork \
        --mount \
        --propagation private \
        --mount-proc=/opt/lab-rootfs/proc \
        /usr/sbin/chroot /opt/lab-rootfs /bin/bash
```

The resulting environment combined:

- An independent PID namespace.
- An independent mount namespace.
- A minimal root filesystem.
- A shared CPU quota.
- A shared memory limit.

#### CPU enforcement

Three CPU-intensive Bash workloads were introduced.

Over approximately ten seconds, the following controller changes were observed:

| Metric | Delta |
|---|---:|
| usage_usec | 5,007,993 |
| nr_periods | 100 |
| nr_throttled | 100 |
| throttled_usec | 14,939,318 |

The workloads collectively consumed approximately five CPU seconds over ten seconds of elapsed time.

This was consistent with the configured CPU quota of 50% of one CPU.

#### Memory enforcement

A background Bash process repeatedly doubled the size of a string until the cgroup memory limit was reached.

The last successfully reported string size was 16 MiB.

The process was subsequently terminated by the OOM killer.

| Metric | Observed value |
|---|---:|
| memory.max | 134,217,728 bytes |
| memory.peak | 134,217,728 bytes |
| memory.events: max | 35 |
| memory.events: oom | 1 |
| memory.events: oom_kill | 1 |
| memory.events: oom_group_kill | 0 |
| Victim anonymous RSS | 130,276 KiB |

The difference between the reported string size and actual memory consumption illustrates the importance of temporary allocations, runtime overhead, and peak memory usage.

The exact sequence of internal Bash allocations was not traced.

The background workload was terminated while the namespace's PID 1 Bash process remained operational.

This was consistent with:

```text
memory.oom.group = 0
OOMPolicy = continue
```

#### Findings

Resource accounting, resource visibility, and process lifecycle represent distinct isolation boundaries.

A workload may be isolated from other workloads through cgroups while still sharing a PID namespace lifecycle dependency.

### 5.9 Docker Architecture and IPC

Docker was installed after investigating the underlying Linux mechanisms manually.

The following components were identified:

| Component | Responsibility |
|---|---|
| Docker CLI | Client interface |
| dockerd | Container engine API and orchestration |
| containerd | Container and image lifecycle management |
| containerd-shim | Workload supervision and lifecycle mediation |
| runc | Low-level OCI runtime operations |
| Linux kernel | Execution, isolation and resource enforcement |

Docker's API was accessed directly through its Unix domain socket:

```bash
sudo curl \
    --unix-socket /run/docker.sock \
    http://localhost/_ping
```

Observed response:

```text
OK
```

The socket was owned by `root:docker` with permissions `0660`.

Inspection showed that systemd and dockerd held file descriptors referencing the same listening socket:

```text
systemd: fd=62
dockerd: fd=4
```

The Docker service configuration included:

```text
ExecStart=/usr/bin/dockerd -H fd:// \
    --containerd=/run/containerd/containerd.sock
```

This established the configured socket activation architecture and the distinction between process-local file descriptor numbers and underlying kernel objects.

The experiment did not directly test daemon restart behavior or on-demand service activation.

#### Findings

- HTTP is an application protocol and does not inherently require TCP.
- Unix domain sockets support local interprocess communication.
- File descriptors are process-local references to kernel-managed objects.
- Multiple processes may hold references to the same underlying socket.
- Management components and running workloads have different lifecycle responsibilities.
- A container engine orchestrates resource configuration; the kernel enforces it.

### 5.10 Docker Runtime Inspection

A Docker container was started with explicit CPU and memory limits.

```bash
sudo docker run --rm -it \
    --name lab-docker-v1 \
    --cpus=0.5 \
    --memory=128m \
    --memory-swap=128m \
    ubuntu:24.04 /bin/bash
```

Inside the container:

```text
PID:             1
Kernel:          6.8.0-149-generic
Architecture:    aarch64
cpu.max:         50000 100000
memory.max:      134217728
memory.swap.max: 0
```

From VM1, the same Bash process was identified as PID 98691.

```text
Name:   bash
Pid:    98691
PPid:   98667
NSpid:  98691 1
```

Namespace identifiers were compared between the container process and the VM's ordinary shell.

| Namespace | Relationship |
|---|---|
| PID | Separate |
| Mount | Separate |
| Network | Separate |
| IPC | Separate |
| UTS | Separate |
| Cgroup | Separate |
| User | Shared |
| Time | Shared |

The container's cgroup was located under:

```text
/system.slice/docker-<container-id>.scope
```

The Docker daemon and containerd occupied separate service cgroups.

The observed process hierarchy was:

```text
systemd(1)
└── containerd-shim(98667)
    └── bash(98691)
```

No persistent standalone runc process was observed after container initialization.

#### Findings

- Docker containers execute using the VM's existing Linux kernel.
- The Ubuntu container image provides userspace files rather than an independent kernel.
- Docker configures the same cgroup controllers previously manipulated manually.
- Container resource accounting follows cgroup membership rather than process ancestry.
- Not every namespace type is necessarily isolated by default.
- Runtime management and workload execution are separate responsibilities.

### 5.11 Filesystem Layers and Copy-Up

Two containers were started from the same Ubuntu image.

The actual storage configuration was:

```text
Storage Driver: overlayfs
driver-type: io.containerd.snapshotter.v1
```

Inspection of `/proc/self/mountinfo` revealed the following filesystem architecture:

| Layer | Container A | Container B |
|---|---|---|
| Shared base | snapshots/1/fs | snapshots/1/fs |
| Intermediate lower layer | snapshots/2/fs | snapshots/4/fs |
| Writable upper layer | snapshots/3/fs | snapshots/5/fs |
| Work directory | snapshots/3/work | snapshots/5/work |

```text
Container A             Container B
     │                       │
Upper snapshot 3        Upper snapshot 5
     │                       │
Lower snapshot 2        Lower snapshot 4
     │                       │
     └───────────┬───────────┘
                 │
         Shared snapshot 1
```

The intermediate snapshots are consistent with container-specific initialization layers, although their exact contents and purpose were not independently verified.

#### Filesystem isolation

Container A created:

```text
/lab-test.txt
/etc/lab-marker
```

Neither file was visible in container B.

Container A also appended a marker to:

```text
/etc/os-release
```

This path resolved through a symbolic link to:

```text
/usr/lib/os-release
```

Container B continued to observe the original file contents.

#### Filesystem changes

Docker reported:

```text
A /lab-test.txt
C /usr
C /usr/lib
C /usr/lib/os-release
C /etc
A /etc/lab-marker
```

No filesystem changes were reported for container B.

Direct inspection of container A's writable snapshot confirmed the presence of the added files and the modified release file.

| File | Size |
|---|---:|
| lab-test.txt | 23 bytes |
| etc/lab-marker | 12 bytes |
| usr/lib/os-release | 425 bytes |

The modified file contained the expected marker:

```text
LAB_MARKER="container-a"
```

#### Container lifecycle

Both containers were removed automatically upon exit because they had been created with `--rm`.

The Ubuntu image remained available.

A newly created container did not contain the previously added files and exposed the original release information.

#### Findings

- Containers can share underlying image layers while maintaining independent writable filesystem state.
- OverlayFS presents multiple filesystem layers through a unified mount.
- New files are created in the writable upper layer.
- Modification of a lower-layer file can trigger copy-up.
- Filesystem copy-up is distinct from virtual memory copy-on-write.
- Mount namespace isolation does not inherently prevent underlying file sharing.
- Independent writable layers do not automatically impose independent storage capacity limits.
- Container and image lifecycles are distinct.

## 6. Consolidated Technical Findings

### Isolation is multidimensional

A container is not a single kernel primitive. It is an execution environment constructed through the composition of several mechanisms.

| Mechanism | Responsibility |
|---|---|
| Namespaces | Isolation of resource views |
| Cgroups | Resource accounting and control |
| OverlayFS | Layered filesystem composition |
| Virtual memory | Address translation, protection and memory sharing |
| Container runtime | Environment configuration and execution |
| Runtime supervisor | Workload lifecycle management |
| Security mechanisms | Privilege and operation restrictions |

These mechanisms address different concerns and cannot generally substitute for one another.

### Resource limits are not reservations

CPU quotas constrain maximum CPU consumption but do not guarantee execution time.

Memory limits constrain accounted memory consumption but do not reserve physical memory.

A system may experience global resource pressure even when individual workloads remain within their configured limits.

### Isolation does not eliminate sharing

Independent processes may share:

- A Linux kernel.
- Physical CPUs.
- File-backed memory pages.
- Storage devices.
- Network interfaces.
- Memory bandwidth and hardware caches.

Sharing can improve resource efficiency while introducing contention and shared failure dependencies.

### Copy-on-write exists at different abstraction levels

| Property | Virtual memory CoW | OverlayFS copy-up |
|---|---|---|
| Abstraction | Memory management | Filesystem |
| Shared object | Physical memory page | Lower-layer file |
| Trigger | Write-protection fault | Filesystem modification |
| Typical granularity | Page | File |
| Private result | Anonymous memory page | Upper-layer file |

Both mechanisms defer duplication until modification requires a private representation.

Their implementations and lifecycle semantics are different.

### Logical architecture differs from process hierarchy

The component that manages a workload is not necessarily its persistent parent process.

Similarly, resource accounting does not necessarily follow process ancestry.

These distinctions are important when designing management systems, supervisors, and distributed control planes.

## 7. Misconceptions and Corrections

| Initial assumption | Corrected understanding |
|---|---|
| A CPU quota guarantees CPU time. | A quota establishes an upper bound. |
| Memory exhaustion necessarily means the host has exhausted RAM. | A cgroup may experience local OOM independently. |
| Mount namespaces follow PID namespace visibility rules. | Mount topology and propagation have different semantics. |
| A container's root filesystem provides process isolation. | Root directory configuration and PID isolation are independent. |
| Copying an executable is sufficient to run it in a minimal filesystem. | Dynamically linked executables require an interpreter and runtime libraries. |
| Reserving virtual memory immediately allocates physical memory. | Physical pages may be allocated on demand. |
| Identical file contents imply shared page-cache pages. | Sharing generally depends on underlying file identity. |
| Independent file opens necessarily access different underlying files. | Separate open file descriptions may reference the same inode. |
| Static linking eliminates operating-system compatibility requirements. | Executable format, ISA and operating-system ABI remain relevant. |
| An Ubuntu container image supplies its own kernel. | The container uses the existing Linux kernel. |
| Docker daemon resource consumption belongs to the managed container's cgroup. | Resource accounting follows actual cgroup membership. |
| Containers using the same image share newly created files. | Each container has independent writable filesystem state by default. |
| OverlayFS copy-up is implemented through virtual memory page faults. | Filesystem copy-up and memory CoW are separate mechanisms. |
| Every lower layer is identical between containers using the same image. | Container-specific intermediate layers may exist. |

## 8. Relevance to AI Inference Infrastructure

### Worker resource management

Inference workers may consume substantial CPU, memory, storage and accelerator resources.

Understanding resource accounting is necessary for:

- Worker placement.
- Capacity planning.
- Resource budgeting.
- Workload admission.
- Scheduling.
- Overload prevention.

### Model memory sharing

Multiple processes mapping the same underlying read-only model file may share physical file-backed pages.

For example, two workers each requiring a 4 GiB model and 512 MiB of private memory could theoretically consume 5 GiB rather than 9 GiB of unique physical memory when model pages are fully resident and shared.

This example excludes additional overhead and assumes compatible file mappings.

CPU-side page sharing does not automatically imply GPU-side model weight sharing.

### Failure management

A worker-local failure may be contained by resource isolation mechanisms.

However, application-level failure propagation remains possible when traffic is redirected to surviving workers.

The future gateway must therefore consider:

- Health monitoring.
- Request deadlines.
- Backpressure.
- Admission control.
- Load balancing.
- Retry policies.
- Cascading failure prevention.

### Memory management abstractions

Operating-system concepts such as paging, indirection, non-contiguous allocation, fragmentation and copy-on-write provide useful foundations for understanding inference-engine memory management.

PagedAttention is an example of applying related principles to KV-cache allocation.

The analogy is conceptual: inference-engine block management is not identical to hardware virtual address translation.

### Management architecture

Docker's separation of client, API, engine, runtime, supervisor and storage components provides an example of explicit architectural boundaries.

Similar concerns will arise when designing inference control planes and execution workers.

## 9. Deferred Investigations

This milestone establishes foundational understanding rather than exhaustive mastery of Linux internals.

The following investigations are intentionally deferred and should be revisited through the systems developed in subsequent milestones.

| Topic | Future application context |
|---|---|
| System call tracing | Gateway and worker execution |
| ELF loading and dynamic linking | Worker startup and cold-start analysis |
| Process creation and supervision | Worker lifecycle management |
| Page table hierarchies | Memory-mapped files and worker memory |
| MMU and address translation | Memory access behavior |
| TLB behavior and locality | Storage and inference performance |
| File-backed pages and page cache | Model loading and storage engine access |
| Memory reclaim and cgroup accounting | Worker memory budgeting |
| VFS, inodes and dentries | Storage engine and filesystem access |
| Buffered I/O and writeback | Persistence and crash recovery |
| Asynchronous I/O and epoll | Gateway networking |
| OverlayFS implementation internals | Container storage performance |
| Container networking | Gateway-to-worker communication |
| Container security | Workload deployment and orchestration |
| Storage capacity isolation | Resource scheduling |

### Investigation methodology

Future investigations should increasingly be conducted through the behavior of the systems being built rather than exclusively through isolated demonstrations.

The objective is to connect implementation decisions to observable operating-system and hardware behavior.

Potential instrumentation includes:

```text
strace
perf
/proc
/sys
eBPF
Application-level profiling
Controlled workload benchmarks
```

System call tracing alone cannot expose every hardware-level event. Address translation and TLB investigations require appropriate instrumentation, and virtualized environments may restrict access to hardware performance counters.

## 10. Personal Technical Reflection

This milestone significantly changed my understanding of Linux and systems engineering.

I initially approached containers primarily as isolated application environments. Through the experiments, I developed a better understanding of the individual operating-system mechanisms that make those environments possible.

One of the most important realizations was that Linux abstractions have value beyond operating-system engineering. Concepts such as virtual memory, paging, resource accounting and isolation can provide useful foundations for understanding distributed systems and AI inference infrastructure.

Another important realization was the importance of architectural boundaries.

Investigating Docker's separation of client, API, daemon, lifecycle management, runtime supervision and filesystem management reinforced my desire to understand how complex systems are designed and eventually become capable of designing similar systems myself.

The areas I particularly want to understand more deeply are virtual memory and filesystem internals, including:

- File-backed memory pages.
- Virtual-to-physical address translation.
- Page tables and TLB behavior.
- System calls and their interactions with kernel subsystems.
- Filesystem access and page-cache behavior.

I do not want to limit this understanding to theoretical definitions or small isolated experiments.

As the lab evolves, I want to investigate these mechanisms through systems that I am building, trace their execution, observe their resource consumption, and understand the relationship between application behavior and underlying infrastructure.

Although many of the topics explored during this milestone are interesting enough to justify independent study, the project must remain aligned with its primary objective: developing expertise in distributed AI inference infrastructure.

Deeper specialization should emerge progressively as the project introduces real engineering requirements.

## 11. Completion Criteria and Next Steps

### Completion criteria

- [x] Investigate Linux process scheduling and CPU contention.
- [x] Explore PID, mount and user namespaces.
- [x] Configure and inspect cgroups v2.
- [x] Verify CPU quota enforcement.
- [x] Verify memory limit enforcement and local OOM behavior.
- [x] Demonstrate workload-local failure isolation.
- [x] Construct a minimal container environment manually.
- [x] Investigate executable loading and runtime dependencies.
- [x] Investigate virtual memory and demand paging.
- [x] Combine namespace isolation and resource controls.
- [x] Investigate Docker's architecture and IPC mechanisms.
- [x] Inspect Docker's runtime environment through Linux interfaces.
- [x] Verify filesystem isolation and OverlayFS copy-up.
- [x] Verify container removal and image preservation.
- [x] Complete and review the technical reflection.
- [x] Identify limitations and deferred investigations.

### Experimental limitations

The milestone did not directly verify:

- Hardware-level address translation and TLB activity.
- Physical page-cache sharing between Docker containers.
- Exact page-cache charging behavior across competing cgroups.
- The internal sequence of OverlayFS copy-up operations.
- Docker daemon failure and restart behavior.
- Container security mechanisms in depth.
- Storage exhaustion and disk quota enforcement.
- Gateway latency during worker failure.

These limitations do not prevent milestone completion. They define opportunities for deeper investigation.

### Final status

**Milestone 002 — Completed.**

The lab now has an experimentally established foundation in Linux execution environments, resource isolation, virtual memory, container construction, and Docker architecture.

The next milestone transitions from foundational infrastructure experiments toward implementing the initial gateway and simulated inference workers.

Subsequent investigations will increasingly use those implementations to explore networking, asynchronous I/O, system calls, resource consumption, and application-level resilience.

The project will continue following a first-principles, experiment-driven, spiral learning approach.
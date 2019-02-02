*** Introduction
- **Container** runtimes like runC, containerd or rkt are good at running containers on a single host
- **Container Orchestrator** is a single controller / management unit that manages the lifetime of a a cluster of container nodes together.
- With a **Container Image**, we bundle the application, its dependentencies, its runtime and configuration together and use this to create an **isolated executable environment** known as **Container**.

*** Why do you need Orchestrator?
- Container orchestrators are tools which groups hosts together to for a cluster.

We need to ensure our applications:
 - are fault tolerant
 - can scale and do this on-demand
 - can discover and communicate to other apps
 - accessible from the outside world
 - can update/rollback with minimal downtime

*** Container Orchestrators

- Docker Swarm
- Kubernates
- Marathon (Mesos Marathon)
- Amazon ECS
- Nomad (Hashicorp Nomad)


*** Container Orchestrator can

* Bring multiple hosts together and make them part of a cluster
* Schedule containers to run on different hosts
* Help containers running on one host reach out to containers running on other hosts in the cluster
* Bind containers and storage
* Bind containers of similar type to a higher-level construct, like services, so we don't have to deal with individual containers
* Keep resource usage in-check, and optimise it when necessary
* Allow secure access to applications running inside containers

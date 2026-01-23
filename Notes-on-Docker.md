## January 22nd, 2026

### Quick introduction to some Docker concepts

Docker is still kind of confusing...
I realized I needed to go back to square one and go through the core Docker concepts. The best way to do this is to go over the lecture slides (will do soon) and the Introduction [here](https://docker-curriculum.com/). The notes are below:

### What is Docker?
- Docker is an open-source project which automates the deployment of software applications inside containers by providing an additional layer of abstraction and automation of OS-level virtualization on Linux (to dumb it down, it's a tool that allows developers, sys-admins, etc. to easily deploy their applications in a sandbox (called containers) to run on the host OS like Linux)
- Key benefit of Docker --> allows users to package an application with all of its dependencies into a standardized unit for software development
- How is Docker different from virtual machines... containers don't have high overhead and therefore they allow for more efficient usage of the underlying system and resources

### What are containers?
- Industry standard = use VMs to run software applications
- VMs run applications inside a guest OS which runs on virtual hardware powered by the server's host OS
- Containers leverage low-level mechanics of the host OS and provide most of the isolation of VMs at a fraction of the computing power
- Anzar's note: Docker basically does what a VM does but it has no overhead... Docker rocks!

### Why use containers?
- Containers = logical packing mechanism in which applications can be abstracted from the environment in which they actually run
- This is a decoupling... it allows container-based applications to be deployed easily and consistently, regardless of whether the target environment is a private data center, the public cloud, or even a developer's personal laptop
- Essentially, containers give developers the ability to create predictable environments that are isolated from the rest of the applications and can be run anywhere
- Operations POV --> containers give more granular control over resources giving your infrastructure improved efficiency which can result in better utilization of compute resources

### KEY CONSENSUS
Containers have seen widespread adoption by companies like Google, Facebook, Netflix, and Salesforce. These companies leverage containers to make large engineering teams more productive and to improve utilization of compute resources. Actually, Google credited containers for eliminating the need for an entire data center.

### Images? Containers? Volumes? What is all this?!
- Image = snapshot of everything your app needs
- Includes: OS base, app code, dependencies, environment setup
- An image is NOT running... it's just instructions

- Container = running instance of an image
- Containers are LIVE, ISOLATED PROCESSES created from images
- Containers can be started and stopped
- Each container gets its own filesystem, memory, CPU slice
- When container dies, its internal data dies with it (unless you use volumes... see below)

- Volume = persistent storage location outside the container lifecycle
- Volumes survive container restarts and deletions

### Quick extra note - Docker Hub
Docker Hub is a repository of Docker images.

### Final Thoughts
I think I have a much better idea of Docker now. The basics at least. I'm going to go through the lecture slides to have a better idea + go through the Docker HW assignment again to see how everything was run. I'm happy I took the time to go through all of this again!

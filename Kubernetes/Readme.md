# Kubernetes Notes


## ❓ Questions & Answers

<details>
<summary><b>Question-1: I learnt and understood docker. It helps to containers and package all the code and dependencies together in a single container or in simple terms we can say a single box. This solves the problem that developers and testers can remain on the same page. And, solves the problem "Runs on my machine". But why do I even need docker if I can deploy my microservices project seperately each service on the AWS.</b></summary>

<br>

**Ans:** If we do not have docker then let's say we deployed one microservice by adding dependency Java-version 21 but developer used Java-version 25 in the code. Then our application will create issues. And, we will be having multiple dependencies. So, a bigger issue comes out and that is dependencies and versions management. So, we simply package all the dependencies together in a docker container, developers work on them, we create image of it and deploy the same. So, no version or dependency issue.

We can also run multiple isolated microservices on the same EC2 instance. This is possible without Docker too, but Docker makes isolation and management easier.

</details>

---

<details>
<summary><b>Question-2: Where does Kubernetes come into the picture?</b></summary>

<br>

**Ans:** Now suppose our Student Service receives a huge amount of traffic and we need 10 instances of it.
Docker allows us to create those 10 containers. But who will manage them, distribute traffic, replace failed containers and automatically scale them?
That's where Kubernetes comes into the picture.
We can run multiple containers together in a single machine using Docker compose for better management or when we are using multiple machines we need Kubernetes for sure.  #

</details>


| Section Break |
| :--- |

##  Core Concepts & Architecture

> **Kubernetes (K8s):** An open-source container orchestration platform used to automate the deployment, scaling and management of containerized applications.

###  Features of Kubernetes

- Automatic scaling (when configured), increase the number of replicas automatically.
- Self-healing: if a container goes down it creates a new one automatically.
- Load balancing.
- Service discovery.
- Rolling updates and rollbacks.
- Management of containers across multiple machines.
- Declarative configuration.

### 🔄 Reconciliation

> **Reconciliation:** Kubernetes continuously compares the actual state with the desired state and works to eliminate the difference. This process is called reconciliation.

###  Cluster, Node, and Pod

- **Cluster:** A collection of nodes managed by Kubernetes.
- **Node:** A physical or virtual machine that is part of a Kubernetes cluster. It can have multiple pods of same or even diff-diff microservices.
- **Pod:** The smallest deployable unit in Kubernetes, responsible for running a single microservice.

![Kubernetes Cluster](./images/pic1.png)
### 📈 How Scaling Works

#### Horizontal Pod Scaling (adding more Pod replicas)

If you scale service-a from 1 Pod to 4 Pods, the Kubernetes scheduler places those extra Pods onto whichever Nodes in the cluster have enough free CPU and memory. Two of those service-a Pods might land on Node 1 alongside other microservices, while the other two land on Node 2.

#### Node Scaling (when Nodes run out of room)

If existing Nodes in the cluster don't have enough spare capacity to schedule the extra Pods your microservices need, a cluster autoscaler provisions additional Nodes (new VMs) to expand the cluster's total resource pool, and new Pods can be scheduled there.

A single node can contain multiple pods, including pods belonging to different microservices.

### 📦 Hierarchy & Shared Resources Inside a Pod

`Cluster → Node → Pod → Container`

A Pod can have multiple containers of the same microservice, which are responsible for running that single microservice. But in 90% of the cases, one microservice would have a single container.

When Kubernetes creates a Pod, it sets up shared resources for the Pod as a whole, and every container inside that Pod shares them:

- **Network namespace (same IP & localhost):** All containers in the same Pod share one IP address and port space. Container B can talk to Container A over localhost:<port>.
- **Storage volumes:** Containers in the same Pod can mount the same volume and read/write files in a shared directory.
- **Lifecycle & co-location:** Kubernetes always schedules all containers of a Pod onto the exact same Node together.


| Section Break |
| :--- |
---

### 🏗️ Kubernetes Architecture

Kubernetes architecture is broadly divided into two parts:
- Control Plane (Master Node): Responsible for managing the cluster and making decisions.
- Worker Nodes: Responsible for running the actual applications.

![Kubernetes Cluster](./images/pic2.png)


Think of the Control Plane as the **brain** and Worker Nodes as the **hands** of Kubernetes.

### 3. Control Plane components

There are four main components you need to understand at this stage.

* **🔀 API Server**
  The central communication point of Kubernetes. Whenever you execute a `kubectl` command, the request goes to the API Server.
  *Think of it as the entry point to Kubernetes.*

---

* **📅 Scheduler**
  Decides on which node a newly created, unscheduled pod should run, considering available CPU, memory and other constraints.
  *Decides where the pod should run.*

---

* **⚙️ Controller Manager**
  Runs controllers that continuously monitor the cluster and work to maintain the desired state.
  *Ensures that what you requested is maintained.*

---

* **🗄️ etcd**
  A distributed key-value database that stores Kubernetes cluster state and configuration.
  *Acts as the database of Kubernetes itself, not your application.*

---

### 4. Worker Node components

* **🔲 Kubelet**
  An agent running on each node that communicates with the API Server and ensures that the containers assigned to its node are running as expected.

---

* **⇄ Kube-proxy**
  Manages network rules on the node that enable Kubernetes Services to route traffic to the appropriate pods.

---

* **📦 Container Runtime**
  Responsible for actually running and managing containers.
  Examples: containerd, CRI-O.






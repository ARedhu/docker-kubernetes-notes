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


| Section Break |
| :--- |
---

---

## 🖥️ Minikube and kubectl

### 1. Why do we need Minikube?

In production, companies generally run Kubernetes clusters on cloud infrastructure such as AWS, Google Cloud or Azure.

But as developers, we don't want to purchase multiple servers or pay cloud charges just to learn Kubernetes.

This is where Minikube comes into the picture.

> **Minikube** is a tool that allows us to create and run a local Kubernetes cluster on our computer for learning, development and testing purposes.. By default, Minikube creates a single-node Kubernetes cluster where both the control plane and worker components run on the same node. It also supports multi-node clusters. But in production both the control plane and worker nodes generally works on seperate nodes/machines.

![Kubernetes Cluster](./images/pic3.png)

### 2. What is kubectl?

> **kubectl** is a command-line tool used to communicate with and manage a Kubernetes cluster through its API Server.

Remember how the Docker CLI communicates with the Docker daemon? Similarly, kubectl communicates with the Kubernetes API Server.



---

### Practical: Setting up Kubernetes Locally

1. **Install Prerequisites:** Ensure **Docker Desktop** is installed and running, along with **`kubectl`** (the Kubernetes CLI).
2. **Install Minikube:** Install Minikube via your package manager (e.g., `winget install -e --id Kubernetes.minikube` on Windows) and open a fresh terminal so the `PATH` updates.
3. **Start the Cluster:** Launch Minikube using Docker as the driver: ` minikube start --driver=docker `

###  Important commands

| Command | Purpose |
| :--- | :--- |
| `minikube start` | Starts the local cluster |
| `minikube stop` | Stops the local cluster |
| `minikube delete` | Deletes the local cluster |
| `minikube status` | Checks cluster status |
| `minikube dashboard` | Opens the Kubernetes dashboard |
| `kubectl get nodes` | Lists all nodes |
| `kubectl get pods` | Lists pods in the current namespace |
| `kubectl get pods -A` | Lists pods across all namespaces |
| `kubectl cluster-info` | Displays cluster information |
| `kubectl get namespaces` | Lists all namespaces |


---

### 📦 Pods vs. Containers & Scaling

In Docker, we directly create and manage containers. However, in Kubernetes, we generally create Pods, and Kubernetes manages the containers inside them.
<details>
<summary><b>Why do we need Pods instead of directly managing containers?</b></summary>

<br>

Sometimes, an application requires multiple closely related containers to work together.
For example, suppose your Student Service requires another container that collects and forwards its application logs as sidecar container. But remember one application container per Pod is the most common approach. Multiple containers should be placed inside a Pod only when they are closely dependent on each other.

</details>

<details>
<summary><b>How does scaling work with Pods?</b></summary>

<br>

Suppose your Student Service receives significantly more requests than your Course Service.
Instead of adding more Student Service containers inside an existing Pod, Kubernetes creates more replicas of the Student Service Pod. This is horizontal scaling.

</details>

**NOTE**: Two containers inside a single POD can communicate using localhost as they share the same resources (ip-address, memory etc.)

---

### Practical: Creating Your First Pod (Nginx)

Using a simple `nginx` image first—with Docker Desktop and Minikube running—keeps the focus on Kubernetes basics before moving to Spring Boot apps.

| Step | Action | Command | Notes                                                                   |
| :--- | :--- | :--- |:------------------------------------------------------------------------|
| **1** | Create Pod | `kubectl run my-pod --image=nginx` | Creates Pod with name `my-pod` from the `nginx` image                   |
| **2** | List Pods | `kubectl get pods` | Shows running pods                                                      |
| **3** | Inspect Pod | `kubectl describe pod my-pod` | Shows Pod IP, node, image, status, and events                           |
| **4** | View Logs | `kubectl logs my-pod` | Prints container logs                                                   |
| **5** | Access App | `kubectl port-forward pod/my-pod 8080:80` | Open `http://localhost:8080` for Nginx welcome page. (`Ctrl+C` to stop) |
| **6** | Delete Pod | `kubectl delete pod my-pod` | Removes the Pod                                                         |




### ⚙️ Imperative vs. Declarative Management

There are two approaches to managing Kubernetes resources.

| Aspect | Imperative approach | Declarative approach |
| :--- | :--- | :--- |
| **How it works** | Directly executing commands | Defining the desired state in YAML |
| **Best suited for** | Useful for quick testing | Preferred for real-world projects |
| **Example command** | `kubectl run` | `kubectl apply -f` |



Create a file named pod.yaml.
```yaml
apiVersion: v1 # We can't change the version to anything. It depends on the type of pod we are creating. 
kind: Pod # Like here we defined the type of pod we are creating.
metadata: # we can change the things inside of metadata.
  name: my-pod
  labels:
    app: nginx
spec:
  containers: # Here, it's an array of containers. But we prefer to keep only one and if needed then one sidecar.
    - name: nginx-container
      image: nginx
      ports:
        - containerPort: 80 # Port on which the container listens, it is not the outside world port. It is the container inside port.
```
Understanding the YAML structure is important because you will see a similar structure throughout Kubernetes.



- To start the pod: `kubectl apply -f pod.yaml`
- To delete the resource/pod using the same file: `kubectl delete -f pod.yaml`


<details>
<summary><b> ❓ What happens when a Pod crashes?</b></summary>

<br>
There is an important distinction here.
If a container inside a Pod crashes, the Kubelet can restart the container according to its restart policy.

However, if an entire standalone Pod is deleted or lost, Kubernetes does not automatically create a replacement Pod unless it is managed by an appropriate controller, such as a ReplicaSet.

This is why, in real-world applications, we generally use Deployments instead of directly creating standalone Pods.

</details>

---

## 🗂️ Namespaces

When we want to separate things on the basis of environment(like dev, QA, production) then we can use namespace there. `namespace = environment` for most of the cases. Namespaces help organize environments, teams and projects.

> **Namespace:** A Namespace is a mechanism in Kubernetes used to logically organize and separate resources within a single Kubernetes cluster.

Think of Namespaces as folders on your computer.
We can have a file named `student.java` inside two different folders without any naming conflict.
Similarly, Kubernetes allows us to have two Pods with the same name, provided they belong to different Namespaces.

![Kubernetes Cluster](./images/pic4.png)

<details>
<summary><b>❓ Can Pods from different Namespaces communicate?</b></summary>

<br>

**Yes, by default.** Namespaces give logical separation, not network isolation—so a Pod in one Namespace (like `dev`) can reach a service in another (like `prod`) unless restricted. Use **Network Policies** (when supported by your cluster network) to block or limit cross-namespace traffic.

</details>

---

### ⚖️ Node vs. Namespace

Do not confuse a Namespace with a Node.

| Node | Namespace |
| :--- | :--- |
| Physical or virtual machine | Logical grouping of resources |
| Provides CPU and memory | Organizes resources |
| Runs Pods | Groups Pods and other resources |
| Infrastructure-level concept | Organization-level concept |

Pods belonging to the same Namespace can run on different Nodes. Similarly, a single Node can run Pods belonging to different Namespaces.


### Default Namespaces in Kubernetes

Whenever you create a Kubernetes cluster, some Namespaces are already available.

| Namespace | Purpose                                                |
| :--- |:-------------------------------------------------------|
| `default` | Default location for user-created namespaced resources |
| `kube-system` | Kubernetes system components etc.                      |


<details>
<summary><b>❓ Are all Kubernetes resources part of a Namespace?</b></summary>

<br>
No. Kubernetes resources are divided into two categories:

| Namespaced resources   | Cluster-scoped resources |
|:-----------------------| :--- |
| Pods                   | Nodes |
| Deployments            | Namespaces |
| PersistentVolumeClaims | PersistentVolumes |

</details>

---

###  Working with Namespaces

| Action | Command |
| :--- | :--- |
| Create a Namespace | `kubectl create namespace dev` |
| Create a Pod inside `dev` | `kubectl run my-pod --image=nginx -n dev` |
| List Pods in a specific Namespace | `kubectl get pods -n dev` |
| List Pods across all Namespaces | `kubectl get pods -A` |
| Delete a Namespace | `kubectl delete namespace dev` |

> ⚠️ **Important:** Deleting a Namespace also deletes the namespaced resources inside it, including **Pods**, **Deployments**, and **Services**. Be careful when executing this command.


#### Declarative Way (YAML)

Create `namespace.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
````

Apply it:

```bash
kubectl apply -f namespace.yaml
```

To create a Pod inside this Namespace using YAML, simply add the `namespace` field inside `metadata`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
  namespace: dev
```


| Section Break |
| :--- |
---

## 🔁 ReplicaSets and Deployments

Standalone Pods have several limitations:
- If an entire Pod is deleted, no replacement Pod is automatically created.
- If a Node fails, the standalone Pod is not automatically recreated on another Node.
- Maintaining multiple identical Pods manually is difficult.
- Scaling the application becomes inconvenient.

To solve these problems, Kubernetes provides **ReplicaSets**.

### What is a ReplicaSet?

A **ReplicaSet** is a Kubernetes resource that ensures a specified number of replica Pods are maintained at any given time.

Suppose you want three instances of your Student Service running at all times. You create a ReplicaSet with the desired replica count of `3`. If one Pod is deleted, the ReplicaSet controller detects that only two Pods remain and creates a new Pod to restore the desired count. Similarly, if you change the desired count from `3` to `5`, it creates two additional Pods. This is how Kubernetes achieves Pod-level self-healing and horizontal scaling.

![Kubernetes Cluster](./images/pic5.png)
### Creating a ReplicaSet using YAML

Create a file named `replicaset.yaml`:

```yaml
# API group and version for ReplicaSet (must be plural 'apps/v1', not 'app/v1')
apiVersion: apps/v1

# Type of Kubernetes resource to create
kind: ReplicaSet

# Metadata that identifies this ReplicaSet in the cluster
metadata:
  name: nginx-replicaset

# Desired state specification for the ReplicaSet
spec:
  # Desired number of identical Pod replicas to keep running at all times
  replicas: 3

  # Selector tells the ReplicaSet which Pods belong to it and should be managed
  selector:
    matchLabels:
      app: nginx

  # Blueprint/template used by the ReplicaSet to create new Pods
  template:
    metadata:
      # Labels applied to each created Pod (must match spec.selector.matchLabels)
      labels:
        app: nginx

    # Specification for each Pod created from this template
    spec:
      # List of containers running inside each Pod
      containers:
        # Name of the container
        - name: nginx-container
          # Container image pulled from Docker Hub
          image: nginx
          # Ports exposed by the container
          ports:
            # Port the application listens on inside the container (singular 'containerPort')
            - containerPort: 80
```

Three important new fields in this YAML:

| Field      | Purpose |
|:-----------| :--- |
| `replicas` | Desired number of Pods |
| `selector` | Identifies Pods that the ReplicaSet should manage |
| `template` | Blueprint used to create new Pods |
| `label`    | A key-value pair attached to a Kubernetes resource to identify or categorize it. |

### Practical: Working with ReplicaSets

*Prerequisite: Make sure your Minikube cluster is running.*

| Step | Action | Command |
| :--- | :--- | :--- |
| **Step 1** | Create the ReplicaSet | `kubectl apply -f replicaset.yaml` |
| **Step 2** | Verify the ReplicaSet | `kubectl get replicasets` |
| **Step 3** | Check the Pods | `kubectl get pods` |
| **Step 4** | Manually delete any one Pod *(replace with your actual Pod name)* | `kubectl delete pod nginx-replicaset-abc12` |
| **Step 5** | Scale the ReplicaSet | `kubectl scale replicaset nginx-replicaset --replicas=5` |
| **Step 6** | Clean up | `kubectl delete -f replicaset.yaml` |

---

## Deployments

### Why Do We Need Deployments if We Already Have ReplicaSets?

Suppose you have deployed **version 1** of your Student Service and now have **version 2** ready. You want to update all running Pods without unnecessarily interrupting the application, and you want to revert to **version 1** if version 2 has a bug.

A **ReplicaSet** alone does not provide built-in rolling updates or rollout history and rollback management. **Deployments** solve this by managing ReplicaSets for you.

### What is a Deployment?

A **Deployment** is a Kubernetes resource that manages ReplicaSets and provides declarative application deployment, scaling, rolling updates, and rollbacks.
![Kubernetes Cluster](./images/pic6.png)
```text
Deployment → ReplicaSet → Pods → Containers
```

When you create a Deployment:
1. The **Deployment controller** creates a ReplicaSet.
2. The **ReplicaSet controller** creates the required Pods.
3. The **Scheduler** assigns Pods to Nodes.
4. The **Kubelet** and **container runtime** start the containers.

### Rolling Updates and Rollbacks

#### Rolling Update
Suppose three Pods of your Student Service are running **version 1**. When you update the Deployment to **version 2**, Kubernetes creates a new ReplicaSet and gradually scales it up while scaling down the old ReplicaSet.

- Helps maintain application availability during updates.
- The old ReplicaSet can remain available with zero running Pods so Kubernetes can retain rollout history.

> **Note:** Rolling updates help achieve zero-downtime deployments, but proper readiness probes, sufficient resources, and application compatibility are also necessary.

#### Rollback
If you discover a bug in **version 2**, you can roll back the Deployment to the previous revision. Kubernetes restores the previous Pod template by scaling the appropriate ReplicaSets.

### Creating a Deployment using YAML

Create a file named `deployment.yaml`. It is similar to a ReplicaSet manifest, using `kind: Deployment` under `apiVersion: apps/v1`:


### Practical: Working with Deployments

*Prerequisite: Make sure your cluster (such as Minikube) is running.*

| Step | Action | Command(s) |
| :--- | :--- | :--- |
| **Step 1** | Create the Deployment | `kubectl apply -f deployment.yaml` |
| **Step 2** | Verify Deployment, ReplicaSet, and Pods | `kubectl get deployments`<br>`kubectl get replicasets`<br>`kubectl get pods` |
| **Step 3** | Scale the Deployment | `kubectl scale deployment nginx-deployment --replicas=5` |
| **Step 4** | Perform and monitor a rolling update | `kubectl set image deployment/nginx-deployment nginx-container=nginx:1.28`<br>`kubectl rollout status deployment/nginx-deployment`<br>`kubectl get rs` |
| **Step 5** | Check rollout history | `kubectl rollout history deployment/nginx-deployment` |
| **Step 6** | Perform a rollback | `kubectl rollout undo deployment/nginx-deployment` |
| **Step 7** | Verify the restored image | `kubectl describe deployment nginx-deployment` |
> **Best Practice:** For real-world projects, prefer updating your YAML manifest files in version control and applying them declaratively rather than relying exclusively on imperative commands, so your configuration files stay consistent with the cluster.

| Section Break |
| :--- |
---

## 🌐 Kubernetes Services

### Why Do We Need Kubernetes Services?

Suppose we have deployed our Student Service with three replica Pods. Each Pod receives its own IP address.

Now we have several problems:
- Every Pod has a different IP address.
- When a Pod is replaced, its IP address may change. Also, it should automatically become accessible.
- Requests need to be distributed among multiple replica Pods.

We cannot keep updating the IP addresses in our API Gateway configuration whenever Pods are replaced.

To solve these problems, Kubernetes provides **Services**.



### What Is a Kubernetes Service?

A **Service** is a Kubernetes resource that provides a stable network endpoint for accessing a group of Pods and distributes network traffic among their available endpoints.

Instead of communicating directly with individual Pods, the API Gateway communicates using the Kubernetes Service.

![Kubernetes Cluster](./images/pic7.png)

### How Does a Service Identify Its Pods?

Remember the **labels and selectors** concept from our ReplicaSet lesson? Kubernetes Services use the same concept to match target Pods.



## Types of Kubernetes Services

There are four main Service types in Kubernetes:

| Service type | Purpose |
| :--- | :--- |
| `ClusterIP` | Internal cluster communication |
| `NodePort` | Access through a Node's IP and port |
| `LoadBalancer` | Access through an external load balancer |
| `ExternalName` | Maps a Service name to an external DNS name |

> **Important:** Remember our **Student Service** and **Course Service**—those two application microservices are different from the Kubernetes **Service** concept we are talking about here. Those microservices run inside containers inside Pods created via a Deployment. Separately, we create a Kubernetes Service for a group of Pods (for example, Student Service Pods) so other Pods in the same cluster can reach it via `ClusterIP`, or external traffic can reach it via `NodePort`. `ClusterIP` is the default Service type.

---

## NodePort YAML Example

```yaml
apiVersion: v1
kind: Service

metadata:
  name: student-service
  
spec:
  type: NodePort
#  type: ClusterIP 
  
  selector:
    app: student # matches Pods having the label "app: student" and provides a single stable internal endpoint for them
  ports:
    - port: 8080 # port exposed by the Kubernets Service for communication with other services
      targetPort: 8081 # internal port on which the application service is listening inside the container
      nodePort: 30080  # for external communication. 
```

> NodePort is build on top of ClusterIP so if we use NodePort, it will do the job of ClusterIP as well. 

### Key Concepts

- **Service Discovery** is the theoretical concept of dynamically finding service locations at runtime.
- **Eureka** is a service registry where various application services register themselves and act as **Eureka clients**.
- **OpenFeign** helps make HTTP/API requests between microservices cleanly using declarative interfaces.


### Do We Still Need Eureka If We Use Kubernetes?

**Not necessarily.** Kubernetes provides built-in service discovery and load balancing, so Eureka can often be removed when all your microservices are deployed inside Kubernetes.
However, you can still use **OpenFeign** for making HTTP requests between microservices.

Now only the API Gateway needs external exposure in this example. Student Service and Course Service remain internally accessible through ClusterIP Services.


| Section Break |
| :--- |
---




## Why Do We Need Persistent Storage?

Self-healing of Pods does not mean self-healing of application data. Therefore, we need storage whose lifecycle is independent of the Pod.



## 💾 PersistentVolume (PV)

A **PersistentVolume (PV)** is a Kubernetes resource representing a piece of storage in the cluster whose lifecycle is independent of individual Pods.

The underlying storage(means the actual disk/hardware to store data) can be provided by: local disk, AWS EBS, Azure disk, Google Persistent Disk, Network File System (NFS)

Have you noticed one thing it is not the actual storage or disk or the hardware device. It simply represents that storage. Also it is independent of namespaces. It is common for the whole cluster.

## PersistentVolumeClaim (PVC)
A PersistentVolumeClaim (PVC) is simply a storage request from your app (like "give me 5 GiB of storage") that Kubernetes matches to a PersistentVolume without you having to worry about the underlying disk.

![Kubernetes Cluster](./images/pic8.png)
### Why Can't a Pod Directly Request a Physical Storage Disk?
The separation between **PV** and **PVC** allows developers to work independently of the underlying storage infrastructure.


There are two ways of providing PersistentVolumes:

### 1. Static Provisioning
An administrator manually creates a PV. A PVC then requests storage and binds to a suitable available PV.

### 2. Dynamic Provisioning
When a PVC requests storage, Kubernetes uses a configured `StorageClass` and storage provisioner to automatically provision the required volume.

> Dynamic provisioning is commonly used in modern cloud-based Kubernetes environments.



## What is a StorageClass?

A **StorageClass** is a Kubernetes resource that defines how persistent storage should be dynamically provisioned.

Different StorageClasses can represent different types of storage, such as: Standard disks, High-performance SSDs, Network storage

Check the available StorageClasses in Minikube:

```bash
kubectl get storageclass
```

Minikube normally provides a default `StorageClass` named `standard`. If a suitable default `StorageClass` exists, you can create a PVC without manually creating a PV.


## Access Modes

Access modes describe how a persistent volume can be mounted.

| Access Mode | Meaning |
| :--- | :--- |
| **ReadWriteOnce (RWO)** | Read and write from a single Node |
| **ReadOnlyMany (ROX)** | Read-only from multiple Nodes |
| **ReadWriteMany (RWX)** | Read and write from multiple Nodes |
| **ReadWriteOncePod (RWOP)** | Read and write from a single Pod |

*Not every storage provider supports every access mode.*

> **Important:** `ReadWriteOnce` means a single **Node**, not necessarily a single Pod. Multiple Pods on the same Node may be able to access that volume.


### Create a PersistentVolume

Create a file named `pv.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolume

metadata:
  name: demo-pv

spec:
  capacity:
    storage: 1Gi # Amount of storage this volume provides (1 Gibibyte)

  accessModes:
    - ReadWriteOnce

  # What happens to the data when the PVC using this PV is deleted:
  # Retain = keep the volume and data so an admin can recover/clean it manually
  persistentVolumeReclaimPolicy: Retain

  # Links this PV to PVCs that ask for the same storageClassName ("manual")
  storageClassName: manual

  # Uses a folder on the Node's own filesystem as storage (good for local/Minikube demos)
  hostPath:
    path: /mnt/data/k8s-demo # Folder path on the Node where data will be stored
    type: DirectoryOrCreate # Creates the folder automatically if it does not already exist
```


### Create a PersistentVolumeClaim

Create a file named `pvc.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: demo-pvc

spec:
  accessModes:
    - ReadWriteOnce # it is not necessary to match but PV must have this access mode as well. As PV can have multiple access modes.

  storageClassName: manual # this should match with the storageClassName of PV.

  resources:
    requests:
      storage: 1Gi # Also PV must have greater than or equal to the requested storage. 
```

### Create a Pod That Uses the PVC

Create a file named `pod.yaml`:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: storage-pod

spec:
  containers:
    - name: busybox-container
      image: busybox
      command: ["sleep", "3600"] # Keeps the container alive for 3600 seconds (1 hour) so you can exec into it and test

      volumeMounts:
        - name: demo-storage # Must match the volume name defined under spec.volumes below
          mountPath: /app/data # Directory path inside the container where the volume will appear

  volumes:
    - name: demo-storage # Logical volume name referenced by containers via volumeMounts
      persistentVolumeClaim: # Name of the PersistentVolumeClaim (in the same namespace) to mount
        claimName: demo-pvc # Must match with the name of pvc resource. 
```

Now we can create a file inside the pod. Delete the pod. And, then create a new pod. We will still be able to see the file because of Persistent Storage. 
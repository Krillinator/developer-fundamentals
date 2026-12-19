---
icon: LiGoal
---
# Overview

Throughout these modules, we've explored **Kubernetes**, its architecture, and how it manages containerized applications.

---

# Introduction

The journey began with Docker and containerization, followed by Kubernetes and container orchestration. From deploying a simple Flask application to configuring storage, networking, autoscaling, and exploring OpenShift, each module introduced another part of the application lifecycle.

Kubernetes can initially seem overwhelming because of the number of components and resources involved. However, most of these concepts share a common purpose: describing how applications should run and allowing Kubernetes to maintain that state.

---

# Revisiting Kubernetes

**Kubernetes** is an open-source container orchestration platform designed to automate the deployment, scaling, and management of containerized applications.

Rather than manually starting containers, monitoring their health, and replacing them when something goes wrong, Kubernetes handles much of this automatically.

| Concept | Purpose |
|---|---|
| Containerization | Packages applications and their dependencies |
| Orchestration | Coordinates and manages containers |
| Declarative Configuration | Describes the desired state of resources |
| Reconciliation | Works towards maintaining the desired state |
| Self-healing | Replaces failed containers and Pods |
| Scalability | Adjusts application capacity based on demand |

These concepts form the foundation of Kubernetes.

---

# Kubernetes Architecture

A Kubernetes cluster consists of a **Control Plane** and one or more **Worker Nodes**. The Control Plane manages the cluster, while the Worker Nodes run the application workloads.

| Component | Responsibility |
|---|---|
| API Server | Provides access to the Kubernetes API |
| etcd | Stores cluster configuration and state |
| Scheduler | Determines which Nodes should run new Pods |
| Controller Manager | Runs controllers that maintain the desired state |
| kubelet | Ensures containers are running on a Node as specified |
| Container Runtime | Runs containers |
| kube-proxy | Implements Service networking in clusters that use it |

Each component has a specific responsibility, but together they allow Kubernetes to manage applications across multiple machines.

Read more: https://kubernetes.io/docs/concepts/architecture/

---

# Kubernetes Resources

Throughout the course, several Kubernetes resources have been introduced. Each serves a different purpose within the cluster.

| Resource | Purpose |
|---|---|
| Pod | Runs one or more containers |
| ReplicaSet | Maintains a specified number of Pod replicas |
| Deployment | Manages ReplicaSets and application updates |
| Service | Provides stable network access to Pods |
| Namespace | Organizes and separates resources |
| ConfigMap | Stores non-sensitive configuration |
| Secret | Stores sensitive configuration |
| Volume | Provides storage to containers |
| PersistentVolume | Represents persistent storage |
| PersistentVolumeClaim | Requests persistent storage |
| HorizontalPodAutoscaler | Automatically adjusts the number of replicas |
| ResourceQuota | Restricts resource consumption within a Namespace |
| LimitRange | Defines resource defaults and constraints |
| CustomResourceDefinition | Introduces new resource types |

These resources can be configured individually or combined to build more complex application environments.

Read more: https://kubernetes.io/docs/concepts/

---

# Extending Kubernetes

Kubernetes provides a foundation for container orchestration, but its capabilities can be extended through additional platforms, tools, and custom resources.

![[kubernetes-ecosystem-summary.png]]

| Technology | Purpose |
|---|---|
| Red Hat OpenShift | Extends Kubernetes into an application platform |
| OKD | Provides the open-source community distribution behind OpenShift |
| Operators | Automates application-specific administrative tasks |
| Operator Lifecycle Manager | Manages the installation and lifecycle of Operators |
| Istio | Manages network communication through a Service Mesh |
| Prometheus | Collects metrics and monitors applications |
| Grafana | Visualizes metrics and monitoring data |
| Helm | Packages and manages Kubernetes applications |

The Kubernetes ecosystem is extensive, and different organizations use different combinations of technologies depending on their requirements.

It's worth remembering that not every application requires all these tools. Additional complexity should solve an actual problem.

---

# Continuing Your Learning

Kubernetes is a large ecosystem that continues to evolve. The official documentation is one of the most valuable resources when learning new concepts, investigating problems, or configuring applications.

## Official Documentation

| Resource | Description |
|---|---|
| [Kubernetes Documentation](https://kubernetes.io/docs/) | Official Kubernetes documentation |
| [Kubernetes Concepts](https://kubernetes.io/docs/concepts/) | Detailed explanations of Kubernetes concepts |
| [Kubernetes Tasks](https://kubernetes.io/docs/tasks/) | Practical configuration guides |
| [Kubernetes Tutorials](https://kubernetes.io/docs/tutorials/) | Hands-on exercises |
| [Kubernetes API Reference](https://kubernetes.io/docs/reference/kubernetes-api/) | Resource definitions and configuration options |
| [Kubernetes GitHub](https://github.com/kubernetes/kubernetes) | Source code and open-source development |
| [CNCF Landscape](https://landscape.cncf.io/) | Explore the cloud-native ecosystem |

## Additional Technologies

| Technology | Documentation |
|---|---|
| Docker | https://docs.docker.com/ |
| Kind | https://kind.sigs.k8s.io/ |
| OpenShift | https://docs.redhat.com/ |
| OKD | https://docs.okd.io/ |
| Istio | https://istio.io/latest/docs/ |
| Helm | https://helm.sh/docs/ |
| Prometheus | https://prometheus.io/docs/ |
| Grafana | https://grafana.com/docs/ |

## Topics Worth Exploring

There are several areas of Kubernetes that are worth exploring further.

| Topic | Description |
|---|---|
| StatefulSets | Managing applications that require stable identities |
| DaemonSets | Running workloads across Nodes |
| Jobs & CronJobs | Running temporary and scheduled workloads |
| RBAC | Managing permissions and access control |
| Network Policies | Restricting network communication |
| Gateway API | Configuring application networking |
| Helm | Packaging reusable Kubernetes configurations |
| GitOps | Managing infrastructure through Git repositories |
| Observability | Understanding application health through metrics, logs, and traces |
| Cluster Administration | Installing, maintaining, and upgrading clusters |

## Practising Independently

The best way to become comfortable with Kubernetes is to continue experimenting. A local Kind cluster provides a free environment where resources can be created, modified, and deleted without affecting a production system.

Try deploying a different application, introducing a database, deliberately breaking a configuration, or investigating why a Pod fails to start.

Troubleshooting is just as important as successfully deploying an application.

---

# Final Thoughts

Kubernetes is not about memorizing YAML configurations or knowing every available resource. It's about understanding how applications, infrastructure, and automation work together.

Throughout the course, we've explored how to package applications, deploy them, manage their configuration, expose them over a network, scale them, and extend the platform with additional functionality.

These concepts provide a foundation for working with modern software development, cloud infrastructure, DevOps, and distributed systems.

There's always more to learn, but understanding the fundamentals makes exploring new technologies considerably easier. Keep experimenting, stay curious, and use the documentation.

**This concludes the Kubernetes course.**
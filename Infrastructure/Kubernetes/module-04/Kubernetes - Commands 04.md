---
icon: LiTerminal
---
# Table of Contents
- [[#Connecting to OpenShift]]
- [[#Cluster Information]]
- [[#Projects & Namespaces]]
- [[#Pods]]
- [[#Deployments & ReplicaSets]]
- [[#Services & Routes]]
- [[#ConfigMaps & Secrets]]
- [[#Storage & Volumes]]
- [[#Resource Management & Autoscaling]]
- [[#Operators]]
- [[#Istio & Service Mesh]]
- [[#Working with YAML Files]]
- [[#Permissions & Access Control]]
- [[#Getting Help]]
- [[#Quick OpenShift Troubleshooting]]
- [[#Useful CLI Options]]
- [[#Common Resource Abbreviations]]
- [[#Further Reading]]

---

# OpenShift Command Reference

A quick reference for commonly used OpenShift and `oc` commands covered throughout the OpenShift modules.

The OpenShift CLI (`oc`) builds on the Kubernetes CLI (`kubectl`). Most Kubernetes commands work the same way, but `oc` introduces additional commands for OpenShift-specific resources and functionality.

---

## Connecting to OpenShift

| Command | What it does |
|---|---|
| `oc login <server>` | Connect to an OpenShift cluster |
| `oc login --token=<token> --server=<server>` | Authenticate using an access token |
| `oc logout` | Log out of the current session |
| `oc whoami` | Display the currently authenticated user |
| `oc whoami --show-server` | Display the current API Server address |
| `oc status` | Display an overview of the current project |

The login command can be retrieved from the OpenShift web console by selecting **Copy login command**.

> [!NOTE]
> Authentication tokens are sensitive. Avoid sharing them or including them in Git repositories.

---

## Cluster Information

| Command | What it does |
|---|---|
| `oc version` | Display client and server version information |
| `oc cluster-info` | Display information about the cluster |
| `oc config current-context` | Display the currently selected context |
| `oc config get-contexts` | List available contexts |
| `oc config use-context <context>` | Switch to another context |
| `oc api-resources` | List available resource types |
| `oc api-versions` | List supported API versions |
| `oc get nodes` | List Nodes within the cluster |

Some cluster-wide resources may be restricted depending on the permissions associated with the authenticated user.

---

## Projects & Namespaces

| Command | What it does |
|---|---|
| `oc projects` | List accessible OpenShift projects |
| `oc project` | Display the currently selected project |
| `oc project <name>` | Switch to another project |
| `oc new-project <name>` | Create a new OpenShift project |
| `oc get namespaces` | List accessible namespaces |
| `oc get all` | List common resources within the current project |

Example:

```shell
oc project PROJECT-NAME-dev
```

An OpenShift Project builds on the Kubernetes Namespace concept by introducing additional project management and access control functionality.

---

## Pods

| Command | What it does |
|---|---|
| `oc get pods` | List Pods |
| `oc get pods -o wide` | Display additional Pod information |
| `oc get pods -A` | List Pods across accessible namespaces |
| `oc get pods -w` | Watch Pods for changes |
| `oc describe pod <name>` | Display detailed Pod information |
| `oc logs <pod-name>` | Display container logs |
| `oc logs <pod-name> --previous` | Display logs from the previous container instance |
| `oc logs -f <pod-name>` | Continuously follow container logs |
| `oc exec -it <pod-name> -- sh` | Open an interactive shell inside a container |
| `oc rsh <pod-name>` | Open a remote shell inside a container |
| `oc delete pod <name>` | Delete a Pod |

Example:

```shell
oc rsh app-one-xxxxxxxx-xxxxx
```

This provides access to the container's environment, allowing files, mounted Volumes, and application configuration to be investigated.

---

## Deployments & ReplicaSets

| Command | What it does |
|---|---|
| `oc get deployments` | List Deployments |
| `oc get replicasets` | List ReplicaSets |
| `oc describe deployment <name>` | Display detailed Deployment information |
| `oc scale deployment <name> --replicas=3` | Change the desired replica count |
| `oc rollout restart deployment/<name>` | Restart a Deployment's Pods |
| `oc rollout status deployment/<name>` | Monitor the progress of a rollout |
| `oc rollout history deployment/<name>` | Display rollout history |
| `oc rollout undo deployment/<name>` | Roll back to a previous revision |
| `oc delete deployment <name>` | Delete a Deployment |

Example:

```shell
oc scale deployment app-one --replicas=3
```

The Deployment and ReplicaSet controllers work towards maintaining the desired number of Pods.

If another controller, such as an HPA or Operator, manages the replica count, manual changes may be overwritten.

---

## Services & Routes

| Command | What it does |
|---|---|
| `oc get services` | List Services |
| `oc describe service <name>` | Display detailed Service information |
| `oc get endpointslices` | List network endpoints associated with Services |
| `oc get routes` | List OpenShift Routes |
| `oc describe route <name>` | Display detailed Route information |
| `oc expose service <name>` | Create a Route for an existing Service |
| `oc port-forward service/<name> 8080:5000` | Provide temporary local access to a Service |
| `oc delete route <name>` | Delete a Route |

Example:

```shell
oc expose service app-one
oc get routes
```

While a Kubernetes Service provides stable network access to an application, an OpenShift Route allows external HTTP or HTTPS traffic to reach that Service.

![[openshift-route-service-pod-diagram.png]]

---

## ConfigMaps & Secrets

| Command | What it does |
|---|---|
| `oc get configmaps` | List ConfigMaps |
| `oc describe configmap <name>` | Display ConfigMap information |
| `oc get secrets` | List Secrets |
| `oc describe secret <name>` | Display Secret metadata and key information |
| `oc create configmap <name> --from-literal=MESSAGE=Hello` | Create a ConfigMap containing a key-value pair |
| `oc create secret generic <name> --from-literal=API_KEY=example` | Create a Secret containing a key-value pair |
| `oc set env deployment/<name> --from=configmap/<name>` | Configure environment variables from a ConfigMap |
| `oc set env deployment/<name> --from=secret/<name>` | Configure environment variables from a Secret |

ConfigMaps and Secrets separate application configuration from the container image. Their values can be introduced through environment variables or mounted as files using Volumes.

> [!NOTE]
> Secret values are not automatically encrypted simply because they're stored in a Secret. Avoid exposing sensitive values in terminal output, command history, or configuration files.

---

## Storage & Volumes

| Command | What it does |
|---|---|
| `oc get pv` | List accessible PersistentVolumes |
| `oc get pvc` | List PersistentVolumeClaims |
| `oc get storageclasses` | List available StorageClasses |
| `oc describe pvc <name>` | Display detailed information about a storage claim |
| `oc describe pod <name>` | Inspect Volumes and container mounts |

Volumes such as `emptyDir` are configured within a Pod specification rather than created as independent resources.

PersistentVolumeClaims allow applications to request storage that can survive Pod replacement.

---

## Resource Management & Autoscaling

| Command | What it does |
|---|---|
| `oc get resourcequota` | List ResourceQuotas |
| `oc describe resourcequota` | Display resource quotas and current allocations |
| `oc get limitrange` | List LimitRanges |
| `oc describe limitrange` | Display resource defaults and constraints |
| `oc adm top pods` | Display Pod CPU and memory usage |
| `oc adm top nodes` | Display Node CPU and memory usage |
| `oc get hpa` | List HorizontalPodAutoscalers |
| `oc describe hpa <name>` | Display autoscaling configuration and status |
| `oc get hpa -w` | Watch autoscaling activity |

Example:

```shell
oc describe limitrange
```

A LimitRange can introduce default CPU and memory requests and limits when they haven't been explicitly configured.

A ResourceQuota restricts the total resources that can be allocated within a namespace, while an HPA adjusts the number of application replicas based on configured metrics.

The `oc adm top` commands require an available metrics API and sufficient permissions.

---

## Operators

| Command | What it does |
|---|---|
| `oc get operatorgroups` | List OperatorGroups |
| `oc get packagemanifests` | List discoverable Operator packages |
| `oc get catalogsources -A` | List Operator catalogs |
| `oc get subscriptions` | List Operator Subscriptions |
| `oc get installplans` | List Operator installation plans |
| `oc get csv` | List ClusterServiceVersions |
| `oc get crd` | List Custom Resource Definitions |
| `oc auth can-i create operatorgroups` | Check permission to create OperatorGroups |

These resources are associated with Operator Lifecycle Manager (OLM), which manages the installation and lifecycle of Operators distributed through OLM.

Example:

```shell
oc get operatorgroups
oc auth can-i create operatorgroups
```

An OperatorGroup defines the namespace scope for an Operator installed through classic OLM.

The Developer Sandbox restricts certain administrative operations, which prevents installing Operators through classic OLM within the project used throughout the course.

### Exploring Existing Operators

| Command | What it does |
|---|---|
| `oc api-resources --api-group=workspace.devfile.io` | List DevWorkspace resource types |
| `oc get devworkspaces` | List DevWorkspace resources |
| `oc get devworkspaces -o yaml` | Inspect DevWorkspace configurations |
| `oc get deployment <name> -o yaml` | Inspect a Deployment and its owner references |

The OpenShift Web Terminal is an example of functionality managed through an existing Operator.

Inspecting the `ownerReferences` field of a resource can help identify which resource owns it.

---

## Istio & Service Mesh

| Command | What it does |
|---|---|
| `oc api-resources --api-group=networking.istio.io` | List Istio networking resource types |
| `oc get istios -A` | List Istio instances managed through the Sail Operator API |
| `oc get servicemeshcontrolplanes -A` | List older OpenShift Service Mesh control planes |
| `oc get virtualservices` | List VirtualServices |
| `oc get destinationrules` | List DestinationRules |
| `oc get gateways.networking.istio.io` | List Istio Gateways |
| `oc get pods -n istio-system` | Inspect Pods in the Istio Control Plane namespace |
| `oc auth can-i create istios.sailoperator.io` | Check permission to create an Istio instance |
| `oc auth can-i create virtualservices.networking.istio.io` | Check permission to create VirtualServices |

Example:

```shell
oc api-resources --api-group=networking.istio.io
```

The existence of Istio resource types doesn't necessarily mean that an active Service Mesh is running.

Although certain Istio resources could be created within the Developer Sandbox, no active Istio instance was confirmed, and permission to provision one was restricted.

---

## Working with YAML Files

| Command | What it does |
|---|---|
| `oc apply -f <file>.yaml` | Create or update resources |
| `oc apply -f <directory>/` | Apply configuration files from a directory |
| `oc delete -f <file>.yaml` | Delete resources defined in a configuration file |
| `oc get <resource> <name> -o yaml` | Display a resource's current API representation |
| `oc edit <resource> <name>` | Edit an existing resource directly |
| `oc diff -f <file>.yaml` | Preview differences between local and existing configuration |
| `oc apply -f <file>.yaml --dry-run=server` | Validate configuration through the API Server without persisting it |

Example:

```shell
oc apply -f deployment.yaml
oc apply -f service.yaml
```

The configuration describes the desired state of the resources. Kubernetes receives the configuration through the API Server, and its controllers work towards maintaining that state.

Local YAML files are not continuously monitored by Kubernetes.

---

## Permissions & Access Control

| Command | What it does |
|---|---|
| `oc whoami` | Display the authenticated user |
| `oc auth can-i --list` | List authorization rules within the current namespace |
| `oc auth can-i create deployments` | Check permission to create Deployments |
| `oc auth can-i delete pods` | Check permission to delete Pods |
| `oc auth can-i list secrets` | Check permission to list Secrets |
| `oc auth can-i create operatorgroups` | Check permission to create OperatorGroups |
| `oc auth can-i list catalogsources --all-namespaces` | Check cluster-wide access to Operator catalogs |
| `oc get roles` | List Roles |
| `oc get rolebindings` | List RoleBindings |

Example:

```shell
oc auth can-i create operatorgroups
```

Expected result within the Developer Sandbox:

```text
no
```

OpenShift uses **Role-Based Access Control (RBAC)** to determine which actions a user is authorized to perform.

A resource type being available doesn't necessarily mean that the authenticated user has permission to create or manage it.

---

## Getting Help

| Command | What it does |
|---|---|
| `oc --help` | Display available commands |
| `oc get --help` | Display help for the `get` command |
| `oc adm --help` | Display administrative commands |
| `oc expose --help` | Display help for exposing resources |
| `oc explain deployment` | Explain the Deployment resource |
| `oc explain deployment.spec` | Explain Deployment configuration fields |
| `oc explain route.spec` | Explain OpenShift Route configuration |
| `oc api-resources` | Discover available resource types |

Example:

```shell
oc explain route.spec
```

The `explain` command provides documentation about resource definitions directly from the command line, making it useful when writing YAML configurations.

---

# Quick OpenShift Troubleshooting

| Question | Command |
|---|---|
| Which user am I authenticated as? | `oc whoami` |
| Which cluster am I connected to? | `oc whoami --show-server` |
| Which project am I working in? | `oc project` |
| What resources are running? | `oc get all` |
| Why isn't a Pod running? | `oc describe pod <name>` |
| Why did a container crash? | `oc logs <pod-name> --previous` |
| What events have occurred? | `oc get events` |
| What is the application outputting? | `oc logs <pod-name>` |
| How do I access a container? | `oc rsh <pod-name>` |
| How do I restart the application? | `oc rollout restart deployment/app-one` |
| Where can I access the application? | `oc get routes` |
| How much CPU and memory is being used? | `oc adm top pods` |
| What resource restrictions exist? | `oc describe resourcequota` |
| What resource defaults are configured? | `oc describe limitrange` |
| Is autoscaling working? | `oc describe hpa <name>` |
| Am I allowed to perform an action? | `oc auth can-i <verb> <resource>` |
| Which resource types are available? | `oc api-resources` |
| How do I inspect a resource's configuration? | `oc get <resource> <name> -o yaml` |
| How do I learn about a configuration field? | `oc explain <resource>.<field>` |

---

## Useful CLI Options

| Option | What it does |
|---|---|
| `-o wide` | Display additional information |
| `-o yaml` | Display resources in YAML format |
| `-o json` | Display resources in JSON format |
| `-A` | Include resources across all namespaces |
| `-n <namespace>` | Specify a namespace |
| `-f <file>` | Specify a configuration file |
| `-w` | Watch a resource for changes |
| `-l <selector>` | Filter resources using labels |
| `-c <container>` | Specify a container within a Pod |
| `-it` | Enable interactive terminal access |
| `--previous` | Access logs from the previous container instance |
| `--replicas=<number>` | Specify the desired replica count |
| `--dry-run=server` | Process a request without persisting changes |
| `--help` | Display command documentation |

---

## Common Resource Abbreviations

| Resource | Abbreviation |
|---|---|
| Pods | `po` |
| Deployments | `deploy` |
| ReplicaSets | `rs` |
| Services | `svc` |
| Namespaces | `ns` |
| ConfigMaps | `cm` |
| PersistentVolumes | `pv` |
| PersistentVolumeClaims | `pvc` |
| HorizontalPodAutoscalers | `hpa` |
| ResourceQuotas | `quota` |
| CustomResourceDefinitions | `crd` |
| ClusterServiceVersions | `csv` |
| VirtualServices | `vs` |
| DestinationRules | `dr` |

Available abbreviations can also be discovered using:

```shell
oc api-resources
```

---

# Further Reading

| Resource | Documentation |
|---|---|
| Red Hat OpenShift Documentation | https://docs.redhat.com/ |
| OpenShift CLI Documentation | https://docs.okd.io/latest/cli_reference/ |
| OKD Documentation | https://docs.okd.io/ |
| Kubernetes CLI Reference | https://kubernetes.io/docs/reference/kubectl/ |
| Operator Framework | https://operatorframework.io/ |
| Operator Lifecycle Manager | https://olm.operatorframework.io/ |
| Istio Documentation | https://istio.io/latest/docs/ |

> [!TIP]
> There's no need to memorize every command. Understanding what the resources do and knowing how to investigate them is far more valuable.
>
> Start with `oc --help`, discover resources through `oc api-resources`, and explore configuration fields using `oc explain`.
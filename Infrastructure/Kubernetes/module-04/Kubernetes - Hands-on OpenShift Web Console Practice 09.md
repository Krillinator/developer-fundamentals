---
icon: LiTestTubeDiagonal
---
# Overview

![[lab-image.jpg]]


In this lesson, we'll set up our first **Red Hat OpenShift Developer Sandbox** and deploy an application using one of the Docker images we've already created.

Our goal is to create a free development environment, connect to it, deploy our existing Flask application, and make it accessible through an OpenShift Route.

> [!danger] Complete This Lesson in One Sitting: Recommended  
> I recommend completing this lesson in one sitting. OpenShift Developer Sandbox environments may automatically idle applications after periods of inactivity, scaling Deployments down to zero replicas. Taking a long break could therefore leave our application in a different state than expected.
> 
> If you want to practice troubleshooting, it is instead recommended to take a longer break.

---

# Introduction

In the previous lessons, we explored how OpenShift builds on Kubernetes by introducing additional tools for managing and deploying applications.

Now it's time to put that knowledge into practice. 
We'll use Red Hat's **Developer Sandbox**, which is a hosted environment where we can experiment with OpenShift without needing to pay (no credit card needed).

> [!IMPORTANT]- Learning Environment vs. Professional Environment
> In this hands-on exercise, we'll be using the **OpenShift Developer Sandbox** to manually deploy and manage our existing Docker images. This allows us to focus on container orchestration without setting up an entire production environment.
>
> As for professional environments, deployments are typically managed through **CI/CD pipelines and GitOps**, rather than manually running commands. These workflows automate building, testing, and deploying applications.

---

# 1. Understanding the Developer Sandbox

The **Red Hat Developer Sandbox** provides temporary access to a hosted OpenShift environment.

![[openshift-developer-sandbox-what-is-it-explained.png|429]]
*Source: https://developers.redhat.com/developer-sandbox

Rather than installing OpenShift on our own computer, we'll use an existing cluster managed by Red Hat.

This means we can focus on deploying and managing applications instead of configuring control-plane Nodes, networking, and cluster infrastructure.

|Component|Responsibility|
|---|---|
|Docker|Builds our application images|
|Container Registry|Stores images so OpenShift can retrieve them|
|OpenShift|Runs and orchestrates our containers|
|Developer Sandbox|Provides access to a hosted OpenShift environment|

Our workflow will look something like this:
1. OpenShift uses a Deployment
2. Kubernetes creates and schedules the Pod (Flask Application)
3. The container runtime pulls the image from the Container Registry
4. A Service and Route expose our application
5. Application is now accessible to the Web

Notice that most of these components should already be familiar from our Kubernetes lessons.

The main difference is that we're now using a hosted OpenShift cluster and introducing a **Route** to expose our application.

> [!NOTE] Developer Sandbox Limitations  
> The Developer Sandbox is intended for learning and development. It provides limited resources and permissions, meaning we cannot freely modify cluster-wide settings or install every Operator.
> 
> Access is time-limited, so we shouldn't treat it as a permanent production environment.

---

# 2. Creating a Red Hat Developer Account

Before we can access OpenShift, we need a Red Hat account.

![[openshift-developer-sandbox-start-here.png]]

Open the following website: [**https://developers.redhat.com/developer-sandbox**](https://developers.redhat.com/developer-sandbox)

Simply click "Start your sandbox for free". Make sure to first register an account on Red Hat before continuing. Depending on the registration process, Red Hat may require additional verification, such as confirming an email address or phone number.

> [!NOTE] Do We Need a Paid Subscription?  
> No paid OpenShift subscription is required for the Developer Sandbox.
> 
> However, the Sandbox has usage limits and a limited access period. Red Hat's current terms should be checked during registration.

---

# 3. Activating Our Developer Sandbox

Once verification is complete, you should be redirected to this page (see figure, images may vary over time as Red Hat updates its graphical user interface).

![[openshift-first-login-click-try-it.png|476]]
*Figure: Shows first time setup for developer-sandbox, where users are directed to click 'try it'*

Once activated, Red Hat should provide access to the OpenShift web console.

![[openshift-projects.png]]
*Figure: Showing Projects in OpenShift web console*

A Project is a way to organize the Kubernetes resources, such as: Deployments, Pods, Services, ConfigMaps, and Secrets. A Project is technically built on a **Kubernetes Namespace**, so it's much like a workspace.

The console is a graphical interface where we can inspect and manage our applications.

> [!IMPORTANT] Sandbox Availability  
> Sandbox access depends on Red Hat's current availability and eligibility requirements. If activation isn't offered, we may need to use another OpenShift learning environment.

---

# 4. Exploring the OpenShift Console

We'll use the **Core platform** interface to manage our applications and Kubernetes resources.

![[openshift-coreplatform.png|375]]

Start by navigating to **Home / Projects**.
Select your personal development Project (usually ending in `-dev`) and explore its details.

![[openshift-projects-details-labels-namespace.png|272]]
*Figure: Project Details showing Labels*

These Project Labels are the same **Labels** we previously encountered in Kubernetes.
Let's Try out the terminal next:

![[openshift-terminal-navigation.png|402]]
*Figure: Terminal Selected at the top Navigation Bar*


This will open up a page at the bottom of the screen that looks something like our next figure:

![[openshift-terminal-project-selection.png]]
*Figure: Terminal initialization for project*

Clicking `Start` may take up to a minute to initialize.
Once that's completed, try out the following commands and explore its output:

``` shell
# Show current authenticated user
oc whoami

# Show OpenShift API server
oc whoami --show-server

# Show current Project
oc project

# Show available Projects
oc projects

# Show OpenShift and Kubernetes versions
oc version

# List Pods (this will become important later)
oc get pods

# List Deployments
oc get deployments

# List ReplicaSets
oc get replicasets

# List Services
oc get services

# List Routes (should be empty)
oc get routes

# List ConfigMaps (Contains a couple of Certificate Authorities)
oc get configmaps

# List Secrets (names and metadata only)
oc get secrets

# Show recent events (did everything succeed?)
oc get events --sort-by=.metadata.creationTimestamp

# List supported Kubernetes and OpenShift resource types
oc api-resources

# Show the YAML configuration of the current Project
oc get namespace "$(oc project -q)" -o yaml

# Check if you can create Pods
oc auth can-i create pods

# Check if you can create Deployments
oc auth can-i create deployments

# Check if you can delete Secrets
oc auth can-i delete secrets
```

Although the terminal is great for a more hands-on approach, let's take our time to explore the OpenShift console, more specifically its Pods, Deployments, and configurations.

We'll find our Pods and Deployments in the `Workloads` dropdown:

![[openshift-workloads-pods-deployments-navigation.png|265]]

Note however, something interesting has happened in OpenShift: **we haven't deployed our own application yet, but these resources already exist!** 

**Deployment & ReplicaSet**
You should find a Deployment with a name resembling `workspace22d716a4c7ae47fe`.

This Deployment was likely created when we started the Web Terminal. OpenShift uses it to manage the development workspace that provides our terminal environment.

Just by looking at the overview within the **Details** tab, we can see our Pod count, as well as an option to increase the number of Pods.

![[openshift-deployments-details-pod-increase.png|461]]

Increasing the Pod count won't work here, so feel free to click the button. This brings us to the next question: "Why did nothing happen?" Well, something actually did happen, just not what we expected. Let's explore!

The Pod count briefly increases, but the DevWorkspace controller likely restores it to 1 because this Deployment is managed by **OpenShift's Web Terminal**.

We can confirm the scaling activity by opening the terminal and running:

``` shell
oc describe deployment workspadeID123etc..
```

Scroll down to **Events**:

![[openshift-deployments-details-results-terminal.png]]

This confirms that Kubernetes increased the replica count before it was reduced again.

**But why..?**
Our Deployment belongs to a **DevWorkspace**, which OpenShift uses to provide our Web Terminal. The DevWorkspace controller manages this workspace and its configuration. It likely expects only one replica, so when we manually increase the count, it restores the Deployment to its intended state. 

When we deploy our own application later, we'll be able to control its replica count without this workspace-specific restriction.

**Investigating why reconciliation happens (OPTIONAL)**
Let's verify this by navigating to Workloads -> ReplicaSets:

![[openshift-workloads-replicasets-navigation.png|215]]

Open the `yaml` tab and investigate the following:

```yaml
ownerReferences:
  - kind: Deployment
    name: workspace22d716a4c7ae47fe
    controller: true
```

This means that our workspace Deployment is its rightful owner.

We also find something else that's quite interesting:

``` yaml
Labels:
  controller.devfile.io/devworkspace_name=terminal-dw24w7
```

This shows that the Deployment is associated with a DevWorkspace named `terminal-dw24w7`, suggesting that it was created to support our OpenShift Web Terminal.

By further investigating the `yaml`we find the following:

``` yaml
spec:
  replicas: 1

status:
  replicas: 1
  readyReplicas: 1
  availableReplicas: 1
```

We can confirm that the specified number of replicas is set to 1, our Deployment did not, in fact, change!

Let's do one last investigative effort with: 

``` shell
oc get deployment workspace22d716a4c7ae47fe -o yaml --show-managed-fields
```

And the results are compelling:

``` shell
ownerReferences:
  - kind: DevWorkspace
    name: terminal-dw24w7
    controller: true
```

Notice that the owner is a **DevWorkspace** named `terminal-dw24w7`, and that `controller` is set to `true`. This confirms that our Deployment is controlled by the DevWorkspace resource.
This is a very convincing explanation to our earlier problem with the automatic reconciliation. 

**Moving on**
Be sure to also explore the Secrets & ConfigMaps:

![[openshift-workloads-secrets-configmaps-navigation.png|266]]

Surprisingly, there are already several ConfigMaps, including `kube-root-ca.crt`, `openshift-service-ca.crt`, and some workspace-related configurations.

**CA stands for Certificate Authority.** This certificate helps applications verify the identity of the Kubernetes API server when communicating over TLS. We don't need to memorize these names. The important thing is recognizing that ConfigMaps aren't exclusively created by developers; the platform uses them too.

We can also confirm that one of our secrets are TLS related simply by looking at the Secrets tab:

![[openshift-secrets-navigation.png]]

Note the marked `Type`. Click the link, and open the `yaml` tab and look for the `key`. 
This is sensitive details that should never be exposed.

**Finding the pods**
We can inspect **exactly what the Pod is running**, including its containers, images, processes, and logs. 

Try:

``` shell
oc get pods
oc describe pod <pod-name>
```

This should output a large result of text, let's deep-dive:

**web-terminal-tooling**

![[openshift-pod-containers-results-terminal.png]]

Provides the tools and shell environment for your OpenShift Web Terminal.

**web-terminal-exec**

![[openshift-pod-containers-results-2-terminal.png]]

Connects the browser to the terminal so commands can be executed remotely

**To summarize**
The Developer Sandbox isn't an empty environment. OpenShift has already prepared resources to support our development workspace, security, and other platform features.

The most interesting discovery is that **the same Kubernetes resources we've been learning about are also used by OpenShift itself**.

---

# 5. Connecting to OpenShift Using the CLI

Although the OpenShift console and its **Online Terminal** provides a graphical interface & tooling, we'll continue using our local terminal throughout the exercises. OpenShift provides a command-line tool called `oc` which is similar to `kubectl`, but includes additional commands for OpenShift-specific resources.

For example:

|Kubernetes|OpenShift|
|---|---|
|`kubectl get pods`|`oc get pods`|
|`kubectl get deployments`|`oc get deployments`|
|`kubectl get services`|`oc get services`|
|—|`oc get routes`|
|—|`oc get projects`|
Most familiar Kubernetes commands also work through `oc`.

To interact with OpenShift from our own terminal, we need to install the **OpenShift CLI (**`oc`**)**.
The installation process differs depending on our operating system.

> [!NOTE]- macOS  
> On macOS, we can install the OpenShift CLI using [Homebrew](https://brew.sh/).
> 
> Open a terminal and run:
> 
> ``` shell
> brew install openshift-cli
> ```

> [!NOTE]- Windows  
> Download the OpenShift CLI for Windows from the [OpenShift Client Downloads](https://mirror.openshift.com/pub/openshift-v4/clients/ocp/stable/).
> Download the Windows ZIP archive and extract it.
> 
> Move `oc.exe` into a directory included in your system's `PATH` so it can be run from any terminal.

> [!NOTE]- Linux  
> Download the OpenShift CLI for Linux from the [OpenShift Client Downloads](https://mirror.openshift.com/pub/openshift-v4/clients/ocp/stable/).
> 
> Extract the downloaded archive:
> 
> ``` shell
> tar -xvf openshift-client-linux.tar.gz
> ```
> 
> Move the `oc` executable into a directory included in your `PATH`:
> 
> ``` shell
> sudo mv oc /usr/local/bin/
> ```

**Verifying the Installation**

Once installed, open a terminal and verify that the CLI is available:

```
oc version --client
```

We should see information about the installed OpenShift CLI version.

**Logging In**
Now that the CLI is installed, let's connect to the OpenShift cluster. 
Return to the OpenShift console, open the user menu in the top-right corner, and select **Copy login command**. 

![[openshift-co-login-command-navigation.png|257]]

Follow the authentication instructions, copy the generated `oc login` command, and run it in your terminal.

> [!WARNING] Login Credentials  
> The generated command may contain an authentication token. Treat this token as sensitive information. Avoid sharing it or committing it to Git.

Once connected, verify our current identity:

``` shell
oc whoami
```

Next, inspect the project we're currently using:

``` shell
oc project
```

We can also list the projects available to our account:

``` shell
oc projects
```

We've now connected our local terminal to a remote OpenShift cluster!

We can use the same `oc` commands we previously ran in the OpenShift Web Terminal, but directly from our own computer.

---

# 6. Preparing The Docker Image

In the previous lessons, an image was published: `app-one`, to a container registry. Since the image is already available online, we don't need to build or upload it again. Instead, we can tell OpenShift where to find it, and the cluster will download it for us.

We'll finally be using our previously published image from Docker Hub!

Open [Docker Hub](https://hub.docker.com/) and sign in to your account. 
Navigate to **My Hub --> Repositories** and locate the repository containing `app-one`.

Open the repository and check which image tags are available. For example, if we previously published the `latest` tag, our image reference would look like this:
	`docker.io/YOUR_USERNAME/app-one:1.x`

Before deploying the application, let's make sure OpenShift will be able to access it.

Open a terminal and run:

``` shell
docker pull YOUR_USERNAME/app-one:1.x
```

If the image downloads successfully, we've confirmed that it exists in the registry and that our Docker client can access it.

> [!NOTE] Public vs. Private Images  
> For this exercise, make sure the Docker Hub repository is **public**. This allows OpenShift to download the image without additional authentication. Private repositories require registry credentials, typically provided through an image pull Secret.

> [!IMPORTANT]- Container Compatibility  
> OpenShift commonly runs containers using arbitrary non-root user IDs, which may require adjustments to our image. Our Flask application also needs to listen on `0.0.0.0` instead of `127.0.0.1` to be accessible outside its container. Our current configuration may not work as expected, but that's fine! We'll explore and fix these issues in upcoming lessons.

---

# 7. Deploying The Application

Let's finally deploy the application to OpenShift. We're now nearing the end!

Begin by verifying that we're connected to the Sandbox:

``` shell
oc whoami
```

Apply the related `yaml` files that we created in our earlier lessons:

``` shell
oc apply -f configmap.yaml
oc apply -f secret.yaml
oc apply -f deployment.yaml
oc apply -f service.yaml
```
*Do **NOT** apply `hpa.yaml` just yet.*

Let's inspect what was created:

``` shell
oc get deployments
oc get replicasets
oc get pods
oc get services
oc get configmaps
oc get secrets
```

Check rollout status:

``` shell
oc rollout status deployment/app-one
```

> [!WARNING]- Mac Users: CPU Architecture Issues  
> If you're using a Mac with Apple Silicon, your Docker image may have been built for **ARM64**, while OpenShift may be running on **AMD64**. This can cause the application to crash repeatedly.
> 
> Check the Pods:
> 
> ``` shell
> oc get pods -l app=app-one
> ```
> 
> You may encounter a `CrashLoopBackOff`. Inspect the Pod's events or retrieve the previous container logs:
> 
> ``` shell
> oc logs deployment/app-one --previous
> ```
> 
> An architecture mismatch may produce:
> 
> ``` shell
> exec /usr/local/bin/python: exec format error
> ```
> 
> This means Linux cannot execute the Python binary inside our container. Let's verify the image's architecture:
> 
> ``` shell
> docker pull USERNAME/app-one:1.4.1
> docker image inspect USERNAME/app-one:1.4.1 --format '{{.Os}}/{{.Architecture}}'
> ```
> 
> If the image uses `linux/arm64` and OpenShift requires `linux/amd64`, rebuild and publish it for AMD64:
> 
> ``` shell
> docker buildx build --platform linux/amd64 \
>   -t USERNAME/app-one:1.4.2 \
>   --push .
> ```
> 
> Finally, update the image version in `deployment.yaml` to `1.4.2` and apply the changes:
> 
> ``` shell
> oc apply -f deployment.yaml
> oc rollout status deployment/app-one
> ```

Run:

``` shell
oc describe deployment app-one
```

Look for information such as:
- The container image being used.
- The desired number of replicas.
- The Pod template.
- The Deployment's current status.

These are the same Kubernetes concepts we've previously explored using `kind`.

---

# 8. Exposing Our Application

Previously, we learned that a **Service** provides a stable network endpoint for communicating with Pods.

OpenShift introduces another resource called a **Route**, which allows external users to access a Service through a hostname.

Our networking structure will look like this:

```
Web Browser
	OpenShift Route
		Service (app-one:5000)
			Flask Pods (port 5000)
```

Let's verify that `service.yaml` exists:

``` shell
oc get services
```

Inspect our Service:

``` shell
oc describe service app-one
```

Remember that our Flask application uses port `5000`. Our existing Service should forward traffic to that port.  Our Service allows communication within the cluster, but we want to access the Flask application from our own browser.

Let's investigate whether or not routes come pre-configured:

``` shell
oc get routes
```

`No resources found in krillinator-dev namespace` - Meaning: no `route.yaml` is configured yet.

**What is a Route?**
A **Route is an OpenShift-specific resource**, not a standard Kubernetes resource. OpenShift extends the Kubernetes API with additional resources such as Routes. 
> *Read more: https://docs.okd.io/4.22/rest_api/network_apis/route-route-openshift-io-v1.html 

We can declaratively define it as a `route.yaml`. Let's begin by creating one:

``` yaml
apiVersion: route.openshift.io/v1
kind: Route

metadata:
  name: app-one

spec:
  to:
    kind: Service
    name: app-one
  port:
    targetPort: 5000
```

**Why are we omitting hostname?**
OpenShift can automatically generate a hostname for our Route. Since we're using the Developer Sandbox, we don't need a custom domain. In production, we might define `host` to make our application accessible through a specific domain, such as `www.example.com`.

However, if we are to apply this configuration, we'll be responsible for proper TLS and DNS configuration as well as Cluster permissions. If you wish to learn more about securing routes, check out the documentation:
> *Read more: https://docs.okd.io/4.22/networking/ingress_load_balancing/routes/securing-routes.html

Finalize by applying the related file through the OpenShift CLI:

``` shell
oc apply -f route.yaml
```

Let's investigate next.

---

# 9. Accessing The Application

Let's investigate whether or not we can access the Python Flask application through OpenShift.

Verify that OpenShift created route:

```
oc get routes
```

We should now see a Route named `app-one` with an automatically generated hostname.

![[openshift-routes-get-routes-results-terminal.png]]

Copy & Paste that hostname into your browser. Now try and access the `/weather` endpoint as such: `http://app-one-krillinator-dev.apps.rm1.0a51.p1.openshiftapps.com/weather`

---

# 10. Applying a Horizontal Pod Autoscaler

We're going to configure automatic scaling using our own Horizontal Pod Autoscaler. 
Before applying HPA, verify that OpenShift supports it which is a great way to learn about the many different permissions that exists within OpenShift Clusters and its users.

Run:

``` shell
oc auth can-i create horizontalpodautoscalers
```

Expected output: `yes`
This confirms that the account has permission to create HPAs in the current project. Great!

An HPA that scales based on CPU utilization needs access to CPU metrics. To check whether metrics are available to us, run:

``` shell
oc adm top pods
```

This displays the current CPU and memory usage of our Pod. If metrics are unavailable, our HPA may not be able to calculate the desired number of replicas. 
Expected output: `MEMORY, CPU, MEMORY`

Since we already have our own `hpa.yaml`, let's apply it to OpenShift:

``` shell
oc apply -f hpa.yaml
```

Verify that the HPA was created:

``` shell
oc get hpa
```

The output should display our HPA, its target Deployment, current utilization, and replica limits.

To investigate the HPA in more detail:

``` shell
oc describe hpa app-one-hpa
```

This shows the current CPU utilization, desired replicas, scaling conditions, and recent events.

![[openshift-describe-hpa-results-terminal.png]]

While we successfully verified the availability of the metrics, we still have no idea how much of that data is restricted or how many resources our application may consume. This may be OpenShift Developer Sandbox restricting resources.

Check the project's resource quotas by running:

``` shell
oc describe quota
```

Even if our HPA requests additional replicas, OpenShift may prevent them from being created if they would exceed the project's resource limits.

![[openshift-resource-quota-allocation-results-terminal.png|344]]

As for the figure above: 
- **Used:** The amount of resources currently allocated within the project.
- **Hard:** The maximum amount of resources the project is allowed to allocate.

Looking at the output, we can see that our current resource allocations are well below the maximum allowed quotas, allowing us to proceed with applying our HPA.

Before we move on, let's explore our current `deployment.yaml` again, there is something that we have missed talking about.

``` yaml
resources:
  requests:
    cpu: 100m
    memory: 64Mi
```

We never specified any **limits**. 
However, when running `oc describe quota compute-deploy`, notice the output:

``` text
Resource          Used     Hard
limits.cpu        3        30
limits.memory     3000Mi   30Gi
requests.cpu      300m     3
requests.memory   192Mi    30Gi
```

So where did those CPU and memory limits come from? Most likely, OpenShift automatically assigned them through a `LimitRange`.

Let's investigate:

``` shell
oc get limitrange
oc describe limitrange
```

![[openshift-describe-limitrange-results-terminal.png]]

This LimitRange can also define minimum and maximum resource allocations, preventing developers from configuring resources outside permitted boundaries. Interestingly, OpenShift Developer Sandbox has already configured a LimitRange for our project.

Looking at the figure above, we can identify the following default values:

| Resource | Default Request | Default Limit |
|---|---|---|
| CPU | 10m | 1 (1000m) |
| Memory | 64Mi | 1000Mi |

If we deploy a container without specifying any resource requests or limits, Kubernetes automatically assigns these default values when creating the Pod.

However, remember that we already specified our own CPU request of `100m` and memory request of `64Mi` in our Deployment. Since we didn't specify any limits, Kubernetes preserved our requests and automatically assigned the default limits.

Notice that the `Min` and `Max` columns are empty. This means that our particular LimitRange does not enforce explicit minimum or maximum values. It simply provides defaults.

---
# What's Next?

So far, we've explored how OpenShift manages and orchestrates our applications.

Be mindful that the upcoming two bonus modules are not available for Sandbox, and are therefore marked as optional.
In the next optional lesson, we'll explore **Operators** and how they extend Kubernetes by automating complex tasks such as application configuration, upgrades, backups, and recovery.

Continue on: [[Kubernetes - Hands-on Operators Practice 10 (optional)]]
Continue on: [[Kubernetes - Hands-on Istio Practice 11 (optional)]]

If you do not wish to do the optional lessons, continue on: [[Kubernetes - Summary]]
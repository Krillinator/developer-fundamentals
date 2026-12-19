---
icon: LiBook
---
# Table of Contents

1. [[#Overview|Overview]]
2. [[#Introduction|Introduction]]
3. [[#Understanding OpenShift Builds|Understanding OpenShift Builds]]
4. [[#Understanding BuildConfigs|Understanding BuildConfigs]]
5. [[#Understanding Build Strategies|Understanding Build Strategies]]
    - [[#Docker Strategy|Docker Strategy]]
    - [[#Source-to-Image (S2I) Strategy|Source-to-Image (S2I) Strategy]]
    - [[#Custom Strategy|Custom Strategy]]
6. [[#Creating a BuildConfig|Creating a BuildConfig]]
7. [[#Understanding Build Triggers|Understanding Build Triggers]]
8. [[#Understanding ImageStreams|Understanding ImageStreams]]
9. [[#What's Next?|What's Next?]]

---

# Overview

![[Logotype_RH_OpenShiftContainerPlatform_wLogo_CMYK_Black.jpg]]

In this lesson, we'll explore **OpenShift Builds**, which automate the process of creating container images from application source code. We'll learn about **BuildConfigs**, different build strategies, build triggers, and how **ImageStreams** help manage container image references.

---

# Introduction

We've previously built Docker images manually, pushed them to container registries, and deployed them using Kubernetes. However, repeating these steps whenever application code changes can become time-consuming.

OpenShift provides **Builds** to automate parts of this process, making it easier to integrate image creation into **Continuous Integration and Continuous Delivery (CI/CD)** workflows.

---

# Understanding OpenShift Builds

An **OpenShift Build** is the process of transforming an input into an output. For example, OpenShift can retrieve application source code from a GitHub repository, build a container image, and push it to a container registry.

``` text
Git Repository
	OpenShift Build
		Container Image
			Container Registry
```

This is similar to the Docker build process we've already performed, except the build runs within the OpenShift environment.

---

# Understanding BuildConfigs

A **BuildConfig** is an OpenShift-specific resource that defines how a Build should run. Think of the **BuildConfig as the blueprint** and the **Build as its execution**. It specifies the source code, build strategy, output destination, and optional triggers. 

For example, a BuildConfig could retrieve `app-one` from GitHub, build a container image, and store it in OpenShift's internal registry.

> A **BuildConfig** defines how container images are built within OpenShift using **Dockerfile, Source-to-Image (S2I), or Custom** strategies. Builds run inside the cluster and can push their results to a container registry. They can be triggered manually, through webhooks, or by image changes. Each Build is numbered and linked to its BuildConfig, and Builds can also run without producing an output image, such as when testing code.
> 
> Source: 
> https://docs.okd.io/4.19/rest_api/workloads_apis/buildconfig-build-openshift-io-v1.html

BuildConfig Example:

``` yaml
apiVersion: build.openshift.io/v1  
kind: BuildConfig  

metadata:  
  name: sample-app  

spec:  
  runPolicy: Serial  
  source:  
    type: Git  
    git:  
      uri: https://github.com/sample/app.git  
      
  strategy:  
    type: Source  
    sourceStrategy:  
      from:  
        kind: ImageStreamTag  
        name: nodejs:18  
        
  output:  
    to:  
      kind: ImageStreamTag  
      name: sample-app:latest  
      
  triggers:  
  - type: GitHub  
    github:  
      secret: webhooksecret  
  - type: ImageChange  
  - type: ConfigChange
```

> [!NOTE]- BuildConfig vs Build  
> A **BuildConfig** defines the instructions for creating an image.
> 
> A **Build** is an individual execution of those instructions.
> 
> One BuildConfig can produce multiple Builds over time.

---

# Understanding Build Strategies

OpenShift supports different **build strategies**, which determine how source code and other inputs are transformed into outputs.

The three strategies covered here are:

| Strategy                  | Description                                                      |
| ------------------------- | ---------------------------------------------------------------- |
| **Docker**                | Builds a container image using a Dockerfile.                     |
| **Source-to-Image (S2I)** | Builds a container image from source code using a builder image. |
| **Custom**                | Uses a custom builder image containing the build logic.          |
## Docker Strategy

The **Docker strategy** builds container images using an existing Dockerfile, similar to running `docker build` locally. For example, OpenShift can use the Dockerfile in our `app-one` repository to build an image directly within the cluster.

## Source-to-Image (S2I) Strategy

**Source-to-Image (S2I)** combines application source code with a **builder image** containing the necessary runtime and build tools, such as Python or Node.js. This allows OpenShift to build runnable container images **without requiring a Dockerfile**, such as building our Flask application directly from GitHub.

> [!HINT]- When Should You Use S2I?  
> **S2I** is useful for quickly building applications without writing or maintaining a Dockerfile. It uses predefined builder images, making it easier to standardize builds across development teams.
> 
> However, **Dockerfiles offer greater flexibility and portability**, since they explicitly define how an image is built and can be used across different container platforms. Use **S2I for simplicity and standardized builds**, and **Dockerfiles when you need more control or portability**.

## Custom Strategy

The **Custom strategy** uses a custom builder image to define the build process, offering greater flexibility. Unlike Docker and S2I, it can also produce other artifacts, such as **JAR files or Python packages**, but requires developers to maintain their own build logic.

> [!HINT]- When Should You Use Custom Builds?  
> **Custom Builds** are useful when Dockerfile and S2I strategies cannot handle specific build requirements, such as generating **JAR files, Python packages, or other artifacts** using specialized tools.
> 
> They provide **greater flexibility and control** over the build process but require developers to create and maintain their own builder images. Use **Custom Builds for specialized workflows**, and prefer Dockerfile or S2I strategies for standard container image builds.

---

# Creating a BuildConfig

Just like Kubernetes Deployments, OpenShift BuildConfigs can be defined using YAML files.

For example, the following BuildConfig uses **Source-to-Image** to build a Node.js application from a Git repository.

```
apiVersion: build.openshift.io/v1
kind: BuildConfig
metadata:
  name: example-build
spec:
  source:
    type: Git
    git:
      uri: https://github.com/example/example-app.git

  strategy:
    type: Source
    sourceStrategy:
      from:
        kind: ImageStreamTag
        name: nodejs:latest
        namespace: openshift

  output:
    to:
      kind: ImageStreamTag
      name: example:latest
```

> [!NOTE]- Example Configuration  
> The Git repository and builder image in this example are illustrative. They must be replaced with an accessible repository and an available builder image before running the configuration.

Let's examine the most important fields:

|Field|Description|
|---|---|
|`source`|Specifies where the application source code is located.|
|`strategy`|Defines how the application should be built.|
|`output`|Specifies where the resulting image should be stored or referenced.|
|`triggers`|Optionally defines events that automatically start new Builds.|

We can create the BuildConfig using:

``` shell
oc apply -f buildconfig.yaml
```

And inspect it using:

``` shell
oc get buildconfigs
```

To manually start a Build:

``` shell
oc start-build example-build
```

This creates a new Build based on the BuildConfig.

Optional reading content: https://openshift.guide/getting-started/crds.html#_buildconfig

---

# Understanding Build Triggers

Although Builds can be started manually, OpenShift also supports **build triggers** that automatically start Builds when certain events occur.

The three trigger types covered here are:

|Trigger|Description|
|---|---|
|**Webhook**|Starts a Build when an external service sends a request.|
|**Image Change**|Starts a Build when a referenced image changes.|
|**Configuration Change**|Starts an initial Build when a BuildConfig is created.|

**Webhook triggers** are commonly used with GitHub. For example, GitHub can notify OpenShift when new code is pushed to a repository, automatically starting a Build.

**Image Change triggers** can rebuild an application when a referenced builder or base image is updated, helping applications incorporate newer dependencies or security fixes.

**Configuration Change triggers** start a Build when a new BuildConfig is created with that trigger configured.

> [!IMPORTANT]- Build Triggers Require Configuration  
> A BuildConfig doesn't automatically detect every change in a Git repository.
> 
> To start Builds when code changes, we can configure a webhook or another automation mechanism.

---

# Understanding ImageStreams

An **ImageStream** is an OpenShift resource that keeps track of container images and their versions. 

For example, imagine we've built our `app-one` application and pushed its image to a container registry:

```
app-one:latest
```

The `latest` tag points to a particular image. However, when we build and push a newer version using the same tag, **the tag now points to a different image**.

**ImageStreams** allow **OpenShift** to track container image versions and react to updates, making them useful for automating Builds and Deployments The main benefit is **automation**. By tracking image changes, OpenShift can trigger new Builds or update applications when configured to do so.

> [!NOTE]- What Is an Image Digest?  
> Every container image has a **digest**, which identifies its exact contents. Unlike tags such as `latest`, a digest doesn't change when the tag is reassigned to another image.
> 
> ImageStreams use these references to track which image versions their tags point to.
> Think of it as a unique fingerpint.

---

# What's Next?

We'll explore **OpenShift Operators**, which extend Kubernetes to automate the installation, configuration, and ongoing management of applications and services.

Continue on: [[Kubernetes - OpenShift Operators (theory)|OpenShift Operators]]
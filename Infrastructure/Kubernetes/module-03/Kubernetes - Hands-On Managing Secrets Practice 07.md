---
icon: LiTestTubeDiagonal
---
# Overview

![[lab-image.jpg]]

**Intro**
In the previous lessons, we learned how Kubernetes manages application configuration using ConfigMaps, Secrets, and Volumes. Now we'll put that knowledge into practice by updating `app-two` to retrieve an API key from a **Kubernetes Secret mounted as a file**, without storing the key directly inside the Python code.

**Goal**
The goal is to create a Secret, mount it as a Volume, and update the Flask application to read the API key from a file. You'll know you've succeeded when `app-two` can access the mounted Secret, confirm that the API key is configured, and retrieve updated values without restarting the Pod.

---

# 1. Preparing The Application

Before configuring Kubernetes, let's prepare the Flask application to read an API key from a file. Open `app-two/app.py` and add the following endpoint to the existing Flask application:

``` python
from pathlib import Path
from flask import jsonify

@app.route("/secret")
def secret():
    secret_path = Path("/app/secrets/API_KEY")

    if not secret_path.is_file():
        return jsonify({
            "status": "error",
            "message": "API key file is missing"
        }), 500

    api_key = secret_path.read_text().strip()

    if not api_key:
        return jsonify({
            "status": "error",
            "message": "API key is empty"
        }), 500

    return jsonify({
        "status": "success",
        "message": "API key is configured"
    })
```

The endpoint reads a file called `API_KEY` from `/app/secrets`. If the file doesn't exist or contains an empty value, Flask returns an error. Otherwise, it confirms that the API key is available without displaying its contents.

Notice that we haven't created `/app/secrets` or provided the actual API key anywhere in the Python code. Kubernetes will make the directory and Secret file available when we configure the Volume.

**Your task** is to update `app-two` with this endpoint, build a new Docker image, and publish it to a relevant registry. Use the Docker commands from the previous exercises.

> [!SUCCESS]- Answer  
> From the directory containing your Dockerfile:
> 
> ``` shell
> docker build -t <username>/app-two:1.3 .
> docker login
> docker push <username>/app-two:1.3
> ```
> 
> Replace `<username>` with your Docker Hub username. Make sure `app-two/requirements.txt` includes Flask and that your Dockerfile installs the dependencies.

---

# 2. Creating The Kubernetes Secret

The application expects a file called `API_KEY` inside `/app/secrets`, but we don't want to create this file manually or include sensitive information in the Docker image. Instead, we'll create a Kubernetes Secret and mount its contents into the container.

Inside the `app-two` directory, create a file called `secret.yaml`. The task is to define a Secret with the following properties:

|Field|Value|
|---|---|
|Resource type|`Secret`|
|Name|`app-two-secret`|
|Secret type|`Opaque`|
|Key|`API_KEY`|
|Value|`example-api-key-123`|

We've previously learned that Kubernetes Secrets can store values using either `data` or `stringData`. For this exercise, use `stringData` so we can provide the fictional API key as ordinary text.

Start by exploring the available fields using `kubectl explain`:

``` shell
kubectl explain secret
kubectl explain secret.stringData
kubectl explain secret.type
```

> [!SUCCESS]- Answer  
> Inside `app-two/secret.yaml`:
> 
> ```
> apiVersion: v1
> kind: Secret
> 
> metadata:
>   name: app-two-secret
> 
> type: Opaque
> 
> stringData:
>   API_KEY: "example-api-key-123"
> ```
> 
> `Opaque` allows us to store arbitrary key-value information. The `stringData` field accepts ordinary strings, which Kubernetes converts into the Secret's `data` representation.

---

# 3. Applying and Inspecting The Secret

Now that we've created the Secret manifest, we need to apply it to the Kubernetes cluster. Remember that writing a YAML file doesn't automatically create a resource in Kubernetes.

**Your task** is to apply `secret.yaml`, verify that the Secret exists, and inspect its metadata and stored keys. Use the `kubectl` commands we've learned in previous lessons, or explore the available options:

``` shell
kubectl apply --help
kubectl get secrets
```

> [!SUCCESS]- Answer  
> From the `app-two` directory, apply the Secret:
> 
> ```
> kubectl apply -f secret.yaml
> ```
> 
> List the available Secrets and inspect ours:
> 
> ```
> kubectl get secrets
> kubectl describe secret app-two-secret
> ```
> 
> You should see the `API_KEY` key and its size, but not the actual value.

## Inspecting the Stored Value

Let's investigate how Kubernetes represents the value we provided through `stringData`. Retrieve the Secret as YAML and examine its `data` section:

``` shell
kubectl get secret app-two-secret -o yaml
```

You should notice that the API key is no longer displayed as ordinary text. **Why is that?** Think back to the previous lesson about Secrets and Base64 encoding.

> [!SUCCESS]- Answer  
> Kubernetes represents the value under `data` using Base64 encoding. We can retrieve and decode our fictional API key:
> 
> ```
> kubectl get secret app-two-secret -o jsonpath='{.data.API_KEY}' | base64 --decode
> ```
> 
> Expected output:
> 
> ```
> example-api-key-123
> ```
> 
> Remember that **Base64 is not encryption**. Anyone with sufficient permission to retrieve the Secret can decode its value.

---

# 4. Mounting The Secret in the Deployment

We've successfully created a Secret, but the application still doesn't have access to it. Creating a Secret doesn't automatically make its contents available inside containers, so we need to configure the Deployment to mount it as a Volume.

Open `app-two/deployment.yaml`. Your task is to update the container image to version `1.3`, define a Volume named `app-secrets` that references `app-two-secret`, and mount it as a read-only directory at `/app/secrets`.

Remember that Kubernetes uses two fields when working with Volumes: `volumes` defines storage at the Pod level, while `volumeMounts` specifies where that storage appears inside a container.

Explore these fields using:

``` shell
kubectl explain deployment.spec.template.spec.volumes
kubectl explain deployment.spec.template.spec.containers.volumeMounts
kubectl explain deployment.spec.template.spec.volumes.secret
```

> [!SUCCESS]- Answer  
> Inside `app-two/deployment.yaml`, update the Pod template:
> 
> ```
> spec:
>   template:
>     spec:
>       containers:
>         - name: app-two
>           image: <username>/app-two:1.2
> 
>           volumeMounts:
>             - name: app-secrets
>               mountPath: /app/secrets
>               readOnly: true
> 
>       volumes:
>         - name: app-secrets
>           secret:
>             secretName: app-two-secret
> ```
> 
> Keep your existing Deployment configuration, including any other container settings.
> 
> The `secretName` field references our Kubernetes Secret. Each key inside the Secret becomes a file in the mounted directory, meaning `API_KEY` becomes `/app/secrets/API_KEY`.

**Why do we use** `**app-secrets**` **twice?**

The name connects the Volume defined at the Pod level to the mount configured inside the container. Kubernetes uses this connection to determine which storage should appear at `/app/secrets`.

**Who creates** `**/app/secrets/API_KEY**`**?**

Kubernetes prepares the mount directory and makes the Secret's contents available as files. We don't need to create the directory or file manually.

---

# 5. Deploying The Changes

Now that we've configured the Secret Volume, it's time to apply the changes. The task is to update the Deployment and verify that Kubernetes successfully starts the new application version.

Remember the commands used to apply YAML configurations and monitor Rolling Updates. If needed, explore the available rollout commands:

``` shell
kubectl rollout --help
```

> [!SUCCESS]- Answer  
> From the `app-two` directory, apply the updated Deployment and wait for the rollout:
> 
> ```
> kubectl apply -f deployment.yaml
> kubectl rollout status deployment/app-two
> ```
> 
> Verify the Deployment:
> 
> ```
> kubectl get deployment app-two -o wide
> ```
> 
> The Deployment should now use version `1.2`.

---

# 6. Verifying The Secret Inside the Container

The Deployment now references `app-two-secret`, but how can we confirm that Kubernetes mounted it correctly? We've previously used `kubectl exec` to execute commands inside running containers, so we can use the same approach to inspect `/app/secrets`.

**Your task** is to verify that the directory contains an `API_KEY` file and that the file isn't empty. Remember the commands we used when exploring the `emptyDir` Volume, and use `kubectl exec --help` if you need to review the syntax.

> [!SUCCESS]- Answer  
> List the mounted directory:
> 
> ```
> kubectl exec deployment/app-two -- ls -la /app/secrets
> ```
> 
> You should see a file named `API_KEY`, possibly displayed as a symbolic link to Kubernetes-managed Secret data.
> 
> We can also check whether the file contains a non-empty value without displaying it:
> 
> ```
> kubectl exec deployment/app-two -- sh -c 'test -s /app/secrets/API_KEY && echo "API_KEY is configured"'
> ```
> 
> Expected output:
> 
> ```
> API_KEY is configured
> ```
> 
> The `test -s` command checks whether the file exists and has a size greater than zero.

> [!IMPORTANT] Secret Access  
> Although our application can read the Secret, this doesn't mean everyone should have access to it. Kubernetes Secrets separate sensitive information from application code, while Kubernetes permissions help control who can retrieve them.
> 
> Avoid displaying real credentials in logs, terminals, or application responses.

---

# 7. Testing The Application in the Browser

Now let's verify that the Flask application can retrieve the API key from the mounted file. The `/secret` endpoint checks whether `/app/secrets/API_KEY` exists, reads its contents, and returns a JSON response without exposing the value.

**Your task** is to access the application using port-forwarding and verify the response in your browser. If you need a reminder, explore the available options:

``` shell
kubectl port-forward --help
```

> [!SUCCESS]- Answer  
> Forward port `5000` to our application:
> 
> ```
> kubectl port-forward deployment/app-two 5000:5000
> ```
> 
> Open your browser and visit:
> 
> [http://localhost:5000/secret](http://localhost:5000/secret)
> 
> Expected response:
> 
> ```
> {
>   "status": "success",
>   "message": "API key is configured"
> }
> ```
> 
> If the file is missing or empty, the endpoint returns an error instead.

![[kubernetes-secrets-app-two-browser-result.png]]

We've now confirmed that our application can read a Kubernetes Secret through a mounted Volume without including the sensitive value in its source code or exposing it to the user.

---

# 8. Updating The Secret

What happens if we need to change an API key? An external service might issue a new credential after the previous one expires, and we shouldn't need to modify the Python code or rebuild the Docker image whenever this happens.

Open `app-two/secret.yaml` and change the fictional API key:

``` yaml
stringData:
  API_KEY: "updated-api-key-456"
```

**Your task** is to apply the updated Secret and determine whether the mounted file receives the new value without restarting the Pod. Remember that mounted Secret Volumes behave differently from environment variables.

> [!SUCCESS]- Answer  
> Apply the updated Secret:
> 
> ```
> kubectl apply -f secret.yaml
> ```
> 
> Kubernetes periodically updates mounted Secret files when the underlying Secret changes. We can inspect the file inside our container:
> 
> ```
> kubectl exec deployment/app-two -- cat /app/secrets/API_KEY
> ```
> 
> Once Kubernetes has propagated the update, the expected output is:
> 
> ```
> updated-api-key-456
> ```
> 
> Unlike environment variables, mounted Secret files normally receive updated values without restarting the Pod. The update isn't necessarily immediate, so you may need to wait briefly before checking again.
> 
> Only display the value directly because we're using a fictional API key. Avoid doing this with real credentials.

**What happens to the Flask application?**

The endpoint reads the Secret file each time someone visits `/secret`, allowing it to retrieve updated values without restarting. However, the endpoint only confirms that a value exists; it doesn't reveal which API key is currently being used.

> [!IMPORTANT] Updating Mounted Secrets  
> Kubernetes can automatically update mounted Secret files, provided they're mounted normally rather than through `subPath`. Applications must also read the updated file to use the new value.
> 
> If an application loads a Secret only once during startup, it may continue using the old value until restarted.

---

# 9. Exploring Secret File Permissions

We've previously learned how file permissions control access to files and directories. Since Kubernetes mounts Secrets as files, we can inspect their permissions inside the container to understand who can read them.

**Your task** is to examine the mounted Secret using the Linux commands we've learned. Start by listing the directory:

``` shell
kubectl exec deployment/app-two -- ls -l /app/secrets
```

Notice that Kubernetes may display symbolic links rather than ordinary files. To inspect the permissions of the actual Secret file, we'll need to follow the symbolic link.

> [!SUCCESS]- Answer  
> Inspect the target file using:
> 
> ```
> kubectl exec deployment/app-two -- ls -L -l /app/secrets/API_KEY
> ```
> 
> By default, Kubernetes Secret Volume files commonly use permission mode `0644`, unless configured otherwise. We can restrict their permissions by adding `defaultMode`:
> 
> ```
> volumes:
>   - name: app-secrets
>     secret:
>       secretName: app-two-secret
>       defaultMode: 0400
> ```
> 
> This makes the files readable only by their owner. The application must run with a user identity that can read them.

> [!NOTE] File Permissions and Container Users  
> Restricting file permissions is useful, but the container's user and group configuration also matters. For example, a container running as a non-root user may not be able to read a root-owned Secret file configured with `0400`.

---

# What's Next?

Now that we've learned how to manage Kubernetes Secrets, mount them as files, and retrieve their contents from our application, we'll explore **Service Binding**. We'll use these concepts to understand how applications authenticate with external services and communicate with APIs.

Continue on: [[Infrastructure/Kubernetes/module-03/Kubernetes - Service Binding]]
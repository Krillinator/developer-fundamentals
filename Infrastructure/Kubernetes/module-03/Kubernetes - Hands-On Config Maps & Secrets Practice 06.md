---
icon: LiTestTubeDiagonal
---
# Overview

![[lab-image.jpg]]

**Intro**  
In the previous lesson, we configured `app-one` to use **ConfigMaps and Secrets**. 
Now it's time to apply those concepts to `app-two`.

**Goal**  
The goal is to configure `app-two` to use its own ConfigMap and Secret, update the Flask application to read environment variables, and verify that everything works.

You'll know you've succeeded when `app-two` **can read its configuration from a ConfigMap, access an API key from a Secret, and display the configured message in your browser**, just like `app-one`.

---

# 1. Inspecting Our Existing Deployment

Before making any changes, let's inspect our existing `app-two` Deployment.

Start by listing the Deployments:

``` shell
kubectl get deployments
```

Next, use `kubectl describe` to inspect `app-two`:

``` shell
kubectl describe deployment app-two
```

Look for the following information:
- **Image:** Which Docker image and version is the application using?
- **Environment:** Are any environment variables already configured?

---

# 2. Preparing Our Application

Our application needs to read configuration from environment variables before Kubernetes can provide it.

Open `app-two/app.py` and inspect the Flask route that returns a response.

``` python
import os
from flask import Flask

app = Flask(__name__)  

@app.route("/")
def home():
    api_key = os.getenv("API_KEY")
    message = os.getenv("MESSAGE", "Hello World!")
    return message + api_key        

app.run(host="0.0.0.0", port=5000)
```
*Note: we're only displaying the API_KEY here for debugging purposes*. *Sensitive credentials should - normally - never be exposed*

Now that we've modified our application, we'll need to publish a new Docker image.
Build a new version using a tag, then push it to the registry.

> [!TIP]- Need More Help?  
> From the directory containing `app-two`'s Dockerfile:
> 
> ``` shell
> docker build -t <username>/app-two:1.2 .
> docker login
> docker push <username>/app-two:1.2
> ```
> 
> Replace `<username>` with your Docker Hub username. Version `1.2` is only an example; use a new version appropriate for your project.

When finished, make sure the newly uploaded image is also reflected within the deployment.
It is also recommended to update the metadata annotation within the same deployment.

---

# 3. Creating Our ConfigMap

Inside the `app-two` directory, create a file named `configmap.yaml`.
* kind
* apiVersion
* metadata

The task is to create a ConfigMap with the following values:

| Key       | Value                 |
| --------- | --------------------- |
| `MESSAGE` | `Hello from app-two!` |
| `APP_ENV` | `development`         |
If you're unsure where the configuration values belong, explore the resource:

``` shell
kubectl explain configmap
kubectl explain configmap.data
```

> [!SUCCESS]- Answer
> 
> ```
> apiVersion: v1
> kind: ConfigMap
> 
> metadata:
>   name: app-two-config
> 
> data:
>   MESSAGE: "Hello from app-two!"
>   APP_ENV: "development"
> ```

Once you've created the file, apply it using `kubectl`.

> [!SUCCESS]- Answer  
> From the `app-two` directory:
> 
> ```
> kubectl apply -f configmap.yaml
> ```

Let's verify that Kubernetes has created our ConfigMap.

``` shell
kubectl get configmaps
```

Find `app-two-config` in the output, then inspect it using `kubectl describe`.

> [!SUCCESS]- Answer
> 
> ```
> kubectl describe configmap app-two-config
> ```
> 
> Look for the `Data` section. You should find `MESSAGE` and `APP_ENV` with their configured values.

> [!NOTE] ConfigMaps Are Independent Resources  
> Creating a ConfigMap doesn't automatically provide its values to our application. We still need to tell the Deployment how to use it.

---

# 4. Connecting Our ConfigMap to the Deployment

Open `app-two/deployment.yaml` and locate the container configuration.

Now, introduce an environment variable named `MESSAGE` that retrieves its value from our ConfigMap.

Remember that Kubernetes uses `valueFrom` and `configMapKeyRef` to reference a specific ConfigMap key.

Explore the available fields:

``` shell
kubectl explain deployment.spec.template.spec.containers.env
```

For more information:

``` shell
kubectl explain deployment.spec.template.spec.containers.env.valueFrom.configMapKeyRef
```

> [!SUCCESS]- Answer  
> Add the following inside your existing container configuration:
> 
> ``` yaml
> env:
>   - name: MESSAGE
>     valueFrom:
>       configMapKeyRef:
>         name: app-two-config
>         key: MESSAGE
> ```
> 
> Keep your existing container image, ports, and other settings.

Apply the updated Deployment and wait for the Rolling Update to finish.

> [!SUCCESS]- Answer
> 
> ``` shell
> kubectl apply -f deployment.yaml
> kubectl rollout status deployment/app-two
> ```

Once the rollout completes, let's check whether the environment variable is available inside our container.

> [!TIP] Exploring Environment Variables  
> We previously used `kubectl exec` together with `printenv` to inspect environment variables inside a container.
> 
> Try retrieving only the `MESSAGE` variable.

> [!SUCCESS]- Answer
> 
> ```
> kubectl exec deployment/app-two -- printenv MESSAGE
> ```
> 
> Expected output:
> 
> ```
> Hello from app-two!
> ```

---

# 5. Creating Our Secret

Our application also needs an API key. Rather than placing it directly inside our Deployment, we'll store it in a separate Kubernetes Secret.

Create a file named `secret.yaml` inside the `app-two` directory.

This time, create an `Opaque` Secret with the following information:

|Field|Value|
|---|---|
|Name|`app-two-secret`|
|Key|`API_KEY`|
|Value|`example-app-two-key-456`|

Use `stringData` so we don't need to manually encode our fictional API key.

If you need help discovering the fields:

``` shell
kubectl explain secret
kubectl explain secret.stringData
```

> [!SUCCESS]- Answer
> 
> ``` yaml
> apiVersion: v1
> kind: Secret
> 
> metadata:
>   name: app-two-secret
> 
> type: Opaque
> 
> stringData:
>   API_KEY: "example-app-two-key-456"
> ```

Apply your Secret:

> [!SUCCESS]- Answer
> 
> ``` shell
> kubectl apply -f secret.yaml
> ```

Now verify that it exists:

```
kubectl get secrets
```

Inspect the Secret using `kubectl describe`.

> [!SUCCESS]- Answer
> 
> ```
> kubectl describe secret app-two-secret
> ```
> 
> You should find the `API_KEY` entry and its size under `Data`, but not the actual value.

> [!IMPORTANT] Example Credentials  
> We're using a fictional API key for this exercise. Real credentials shouldn't be committed to Git as plaintext or Base64-encoded values.
> 
> As discussed in the previous lesson, production environments require additional measures such as RBAC, encryption at rest, and secure secret-management workflows.

---

# 6. Connecting The Secret to the Deployment

Open `app-two/deployment.yaml` and find the `env` section we introduced earlier.

 Add another environment variable named `API_KEY`, this time retrieving its value from `app-two-secret`.

Remember that Secrets use `secretKeyRef` rather than `configMapKeyRef`.

If you need a reminder:

```
kubectl explain deployment.spec.template.spec.containers.env.valueFrom.secretKeyRef
```

> [!SUCCESS]- Answer  
> Your container's `env` section should now contain both variables:
> 
> ``` yaml
> env:
>   - name: MESSAGE
>     valueFrom:
>       configMapKeyRef:
>         name: app-two-config
>         key: MESSAGE
> 
>   - name: API_KEY
>     valueFrom:
>       secretKeyRef:
>         name: app-two-secret
>         key: API_KEY
> ```

Apply your updated Deployment and wait for the rollout to complete.

> [!SUCCESS]- Answer
> 
> ``` shell
> kubectl apply -f deployment.yaml
> kubectl rollout status deployment/app-two
> ```

Let's verify that the API key is available without printing its value.

> [!SUCCESS]- Answer
> 
> ``` shell
> kubectl exec deployment/app-two -- sh -c 'test -n "$API_KEY" && echo "API_KEY is configured"'
> ```
> 
> Expected output:
> 
> ```
> API_KEY is configured
> ```

> [!NOTE] Why Not Print the API Key?  
> We want to confirm that the variable exists without unnecessarily exposing its value. This is a good habit when working with sensitive configuration.

---

# 7. Verifying Our Application in the Browser

**Make sure the application works.**
First, check the Deployment:

``` shell
kubectl get deployments
```

Find `app-two` and confirm that its desired replicas are available.

Next, temporarily access the application using port-forwarding.

> [!TIP] Port-Forwarding  
> The general structure is:
> 
> ```
> kubectl port-forward deployment/<deployment-name> <local-port>:<container-port>
> ```
> 
> Since `app-one` may already be using port `5000` on your computer, you can use local port `5001` for `app-two`.

> [!SUCCESS]- Answer
> 
> ```
> kubectl port-forward deployment/app-two 5001:5000
> ```
> 
> Keep the terminal running while testing.

Open the browser and visit:

[**http://localhost:5001**](http://localhost:5001)

This confirms that our Flask application is receiving the message from its ConfigMap.

---

# 8. Managing Configuration Changes

What happens when we update a ConfigMap that's already being used by a running application?

Open `app-two/configmap.yaml` and change the `MESSAGE` value to:

``` yaml
data:
  MESSAGE: "Our app-two configuration has changed!"
  APP_ENV: "development"
```

Apply the updated ConfigMap.

> [!SUCCESS]- Answer
> 
> ```
> kubectl apply -f configmap.yaml
> ```

Now check the environment variable inside the running application:

``` shell
kubectl exec deployment/app-two -- printenv MESSAGE
```

**Did the value change?**
Think back to how Kubernetes provides environment variables when a container starts.

Try finding the appropriate command using:

``` shell
kubectl rollout --help
```

> [!SUCCESS]- Answer  
> Restart the Deployment:
> 
> ```
> kubectl rollout restart deployment/app-two
> ```
> 
> Wait for the rollout:
> 
> ```
> kubectl rollout status deployment/app-two
> ```
> 
> Then inspect the environment variable again:
> 
> ```
> kubectl exec deployment/app-two -- printenv MESSAGE
> ```
> 
> Expected output:
> 
> ```
> Our app-two configuration has changed!
> ```

If you still have port-forwarding running, refresh your browser. Otherwise, start it again and visit [**http://localhost:5001**](http://localhost:5001).

You should now see the updated message.

---

# What's Next?

We've now configured both applications to use **ConfigMaps and Secrets**, but we've also learned that Kubernetes Secrets need additional security measures.

Next, we'll explore how Kubernetes protects sensitive information and how we can improve our Secret-management workflow.

Continue on: [[Infrastructure/Kubernetes/module-03/Kubernetes - Securing Secrets (theory)]]
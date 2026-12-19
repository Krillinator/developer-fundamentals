---
icon: LiTestTubeDiagonal
---
# Overview

![[lab-image.jpg]]


In this exercise, we'll connect our second Flask application, `app-two`, to **OpenWeather** using a Kubernetes Secret.

We've already completed this process for `app-one`. This time, you'll repeat the same steps with less guidance to practice working with **Secrets, Volumes, Docker images, Deployments, and external APIs**.

---

# Introduction

`app-one` can already retrieve weather information from OpenWeather. Now it's time to configure `app-two` to do the same.

We'll reuse our existing OpenWeather API key, but keep the applications' Kubernetes Secrets separate. *(although you could generate a new key)*

By the end, both applications should be able to retrieve weather information independently.

---

# Preparing The Application

Start by opening the `app-two` project directory.

Create a `requirements.txt` file containing:

```text
flask
requests
```

Next, update the Dockerfile so that it installs these dependencies.

Use the following Dockerfile

``` Dockerfile
FROM python:3.13-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
```

---

# Configuring Secrets

Previously, we created a Secret named `app-two-secret`.
Let's replace its fictional API key with the real key from our OpenWeather account.

> [!SUCCESS]- Answer
>
> The `stringData` field.
>
> ```yaml
> apiVersion: v1
> kind: Secret
>
> metadata:
>   name: app-two-secret
>
> type: Opaque
>
> stringData:
>   API_KEY: "YOUR_OPENWEATHER_API_KEY"
> ```
>
> Replace the placeholder with your actual API key.
>
> Don't commit this file containing a real credential to Git.

Now apply the updated Secret.

Use `kubectl --help` or `kubectl apply --help` to find the command.

> [!SUCCESS]- Answer
>
> ```bash
> kubectl apply -f secret.yaml
> ```
>
> This creates or updates the Secret in our cluster.

Next, open `deployment.yaml`.

Make sure you delete the following: 

``` yaml
- name: API_KEY
  valueFrom:
    secretKeyRef:
      name: app-two-secret
      key: API_KEY
```

> *"Why are we deleting this?"*
 > We have previously moved our secret, away from the `configMap.yaml` into `secrets.yaml`. 

Next up is `volumeMounts` & `volumes`

Find out more about how to configure this with: 

``` shell
kubectl explain pod.spec.volumes
kubectl explain pod.spec.containers.volumeMounts
```

For `volumes`, look for the following values: `name` & `secret`
For `volumeMounts`, look for the following values: `name`, `mountPath` & `readOnly`

> [!SUCCESS]- Answer
>
> Add the following configuration to the existing Deployment's Pod template:
>
> ```yaml
> spec:
>   template:
>     spec:
>       containers:
>         - name: app-two
>           volumeMounts:
>             - name: app-secrets
>               mountPath: /app/secrets # Path for secrets to be stored
>               readOnly: true
>
>       volumes:
>         - name: app-secrets # Define the volume
>           secret:
>             secretName: app-two-secret # Name of the secrets.yaml
> ```
>
> Merge these fields into your existing Deployment rather than replacing its other settings.
>
> Kubernetes makes the `API_KEY` available at `/app/secrets/API_KEY`.

> [!WARNING] Protecting Credentials
> Kubernetes Secrets help separate credentials from application code, but they aren't automatically encrypted at rest in every cluster.
>
> Never commit real API keys to Git or expose them through public endpoints.

---

# Connecting to OpenWeather

Open `app-two/app.py` and use the following code:

```python
from pathlib import Path
from flask import Flask, jsonify
from typing import Final
import requests

app = Flask(__name__)

@app.route("/")
def home():
    return jsonify({
        "message": "Welcome to app-two",
        "weather": "/weather"
    })

@app.route("/weather")
def weather():
    API_URL: Final = "https://api.openweathermap.org/data/2.5/weather"
    API_TIMEOUT: Final = 5
    API_KEY: Final = Path("/app/secrets/API_KEY").read_text().strip()

    response = requests.get(
        API_URL,
        params={
            "q": "Stockholm,SE",
            "appid": API_KEY,
            "units": "metric"
        },
        timeout=API_TIMEOUT
    )

    response.raise_for_status()
    data = response.json()

    return jsonify({
        "city": data["name"],
        "temperature": data["main"]["temp"],
        "description": data["weather"][0]["description"]
    })

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

Our application now reads the API key from the Secret Volume and uses it to authenticate an HTTPS request to OpenWeather.

**Why don't we write the actual API key directly inside our Python code?**

> [!SUCCESS]- Answer
>
> Keeping credentials separate from source code reduces the risk of accidentally exposing them through Git repositories or shared files.
>
> Kubernetes provides the credential to our application through the mounted Secret.

---

# Building and Deploying

The application code has changed, but Kubernetes is still running the previous Docker image.
We need to build a new image and deploy it.

From the directory containing the Dockerfile, build a new image for `app-two`.
Use an appropriate version `username/app-two:x.x` .

**Which Docker command builds an image and assigns it a name and tag?**
Use `docker build --help`.

> [!SUCCESS]- Answer
>
> ```bash
> docker build -t <username>/app-two:1.5 .
> ```
>
> The `-t` option assigns the image name and version tag.
>
> The `.` specifies the current directory as the build context.

Next, publish the image to Docker Hub.
**Which Docker command uploads an image to a registry?**

Use `docker --help` or the command's help documentation.

> [!SUCCESS]- Answer
>
> ```bash
> docker push <username>/app-two:1.5
> ```
>
> The image becomes available in the registry, assuming you're authenticated and have permission to push it.

Open `app-two/deployment.yaml`. Update the container image to the new version.

**Which field determines the Docker image used by our container?**

> [!SUCCESS]- Answer
>
> The `image` field.
>
> ```yaml
> containers:
>   - name: app-two
>     image: <username>/app-two:1.5
> ```
>
> Keep the existing Deployment configuration, including its labels, selectors, resources, and Secret Volume.

Apply the updated Deployment.

Then use `kubectl rollout --help` to find the command that checks whether the update has completed.

> [!SUCCESS]- Answer
>
> ```bash
> kubectl apply -f deployment.yaml
> kubectl rollout status deployment/app-two
> ```
>
> Kubernetes performs a rolling update, replacing the previous Pods with Pods running the new image.

---

# Testing The Application

The updated application should now be running inside Kubernetes.
Verify that it can communicate with OpenWeather.

**Which kubectl command lists the Pods running in our namespace?**

> [!SUCCESS]- Answer
>
> ```bash
> kubectl get pods
> ```
>
> Check that the new `app-two` Pods are running and ready.


Use `kubectl port-forward --help` to find how to forward local port `5001` to port `5000` in the `app-two` Deployment.

> [!SUCCESS]- Answer
>
> ```bash
> kubectl port-forward deployment/app-two 5000:5000
> ```
>
> This allows us to access the application through `localhost:5001`.


Open your browser and visit: http://localhost:5000/weather

Alternatively, use:

```bash
curl http://localhost:5000/weather
```

If everything works, the application should return JSON similar to:

```json
{
  "city": "Stockholm",
  "temperature": 8.5,
  "description": "clear sky"
}
```

The temperature and description will depend on the current weather.

**What happens between our browser, Flask, Kubernetes Secret, and OpenWeather when we visit `/weather`?**

> [!SUCCESS]- Answer
>
> 1. Our browser sends an HTTP request to the Flask application.
> 2. Flask reads the API key from the mounted Kubernetes Secret.
> 3. Flask sends an authenticated HTTPS request to OpenWeather.
> 4. OpenWeather returns weather information as JSON.
> 5. Flask returns the selected information to our browser.
>
> The API key is used by Flask and isn't included in the response returned to the browser.

---

## Inspecting Our Secret Volume (optional)

We've mounted `app-two-secret` inside our container at `/app/secrets`. Let's explore how Kubernetes stores the API key and which permissions protect it.

First, list the contents of our Secret directory:

``` shell
kubectl exec deployment/app-two -- ls -la /app/secrets
```

You should see something similar to: 

![[kubernetes-permissions-secrets-directory-results-terminal.png]]

Notice that `API_KEY` is a **symbolic link**, pointing to the actual file managed by Kubernetes.

> [!HINT]- Understanding Symbolic Links  
> A **symbolic link (symlink)** is a file that points to another file or directory, similar to a shortcut.
> 
> This allows Kubernetes to update the underlying Secret file while keeping the path `/app/secrets/API_KEY` unchanged.
> 
> When using `ls -la`, symbolic links typically display `lrwxrwxrwx`. However, these aren't the permissions of the actual file.
> 

To inspect the permissions of the real file, follow the symbolic link using `-L`:

``` shell
kubectl exec deployment/app-two -- ls -lL /app/secrets/API_KEY
```

By default, the result should resemble: 
	`-rw-r--r-- 1 root root 32 Nov 12 13:06 /app/secrets/API_KEY`

The permissions `rw-r--r--` (0644) mean the owner can read and write the file, while other users can read it.

---

### Restricting Access With defaultMode (optional)

So, because the API key is readable by every user inside the container, anyone can read it—not just its owner. We can change these permissions directly in our Deployment.

**Do this**
Open `deployment.yaml` and update the Secret Volume:

``` yaml
volumes:
  - name: app-secrets
    secret:
      secretName: app-two-secret
      defaultMode: 0400
```
*Read more about Linux Permissions: [[Linux - Permissions]]*

The `defaultMode: 0400` setting makes the mounted Secret files **readable only by their owner**.

Apply the updated Deployment:

``` shell
kubectl apply -f deployment.yaml
kubectl rollout status deployment/app-two
```

Now inspect the permissions again:

``` shell
kubectl exec deployment/app-two -- ls -lL /app/secrets/API_KEY
```

The result should resemble:

``` shell
-r-------- 1 root root 32 Nov 12 13:06 /app/secrets/API_KEY
```

The API key is still accessible to our Flask application because our container currently runs as `root`.

---

### Reading the API Key (optional)

We can also read the file directly using `cat`:

``` shell
kubectl exec deployment/app-two -- cat /app/secrets/API_KEY
```

This prints the actual OpenWeather API key stored in our Kubernetes Secret.

**Only do this in your private terminal.** 
Avoid sharing the output, committing it to Git, or including it in screenshots, as it isn't encrypted!

We've now verified that our Secret is mounted correctly and explored how Kubernetes and Linux permissions control access to its contents.

---

# What's Next?

We've practiced managing credentials, mounting Secret Volumes, building Docker images, performing rolling updates, and testing our applications.

Next, we'll review what we've learned about **Deployments, ReplicaSets, Services, ConfigMaps, Secrets, Volumes, and external APIs**.

Continue on: [[Kubernetes - Knowledge Check 06|Knowledge Check 06]]

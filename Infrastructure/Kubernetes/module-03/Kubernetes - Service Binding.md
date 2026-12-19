---
icon: LiUnplug
---
# Table of Contents

1. [[#Overview|Overview]]
2. [[#Introduction|Introduction]]
3. [[#Understanding External Services|Understanding External Services]]
4. [[#Understanding Service Binding|Understanding Service Binding]]
5. [[#Creating The OpenWeather Account]]
6. [[#Preparing The Kubernetes Secret]]
7. [[#Connecting The Application to OpenWeather]]
8. [[#Deploying Changes]]
9. [[#Testing The External Connection]]
10. [[#What's Next?|What's Next?]]

---

# Overview

![[undraw_connected-world_anke(1).svg|368]]

In this lesson, we'll learn how Kubernetes applications communicate with external services using APIs. We'll create a free OpenWeather account, obtain an API key, and use the existing Kubernetes Secret to authenticate requests from the Flask application.

We'll also explore **Service Binding**, which describes how applications are connected to external services and provided with the credentials they need.

---

# Introduction

Imagine the `app-one` application needs to display the current temperature in Stockholm. We could build the own weather monitoring system, but that would require collecting and processing large amounts of weather data.

Instead, we can use an existing external service. OpenWeather provides weather information through an API, allowing the application to request current conditions without managing the underlying weather infrastructure.

Unlike the public APIs we've previously explored, OpenWeather requires an **API key** to authenticate the requests. This makes it a useful example for combining Kubernetes Secrets, Volumes, and external services.

---

# Understanding External Services

An **external service** is a system that the application communicates with outside its own environment. These services often provide APIs that allow applications to request information or perform actions.

Here are some common examples:

|External Service|Purpose|
|---|---|
|Weather API|Retrieve weather information|
|Payment API|Process payments|
|AI API|Analyze or generate content|
|Email API|Send notifications|
|Cloud database|Store and retrieve information|

Most web APIs communicate using HTTP or HTTPS and return information in formats such as **JSON**.

For example, the Flask application can send an HTTPS request to OpenWeather and receive the current temperature, humidity, and weather description for a particular location.

![[kubernetes-web-communication-api-json-response-diagram.png]]

The communication follows a simple process:
1. A user sends a request to our Flask application running inside Kubernetes.
2. Flask sends an authenticated HTTPS request to OpenWeather.
3. OpenWeather validates the API key and processes the request.
4. OpenWeather returns weather information as JSON.
5. Flask processes the response and returns the relevant information to the user.

And since OpenWeather runs outside the Kubernetes cluster, we don't need to create another Pod or Service to host it.

> [!NOTE]- Why OpenWeather?  
> We've chosen **OpenWeather** because its free Current Weather API allows us to register without a credit card, obtain an API key, and practice real authentication using Kubernetes Secrets. This lets us focus on **Service Binding** without introducing unnecessary costs or complexity.

---

# Understanding Service Binding

Some external services require authentication before applications can access their functionality. OpenWeather, for example, requires an API key that identifies the account making the request.

**Service Binding** describes the process of connecting an application to an external service and making the necessary connection information available to it.

In the exercise, this involves creating an OpenWeather account, obtaining an API key, storing that key in a Kubernetes Secret, and mounting the Secret inside the application container.

|Component|Responsibility|
|---|---|
|OpenWeather|Provides weather information through an API|
|API key|Authenticates our requests|
|Kubernetes Secret|Stores the API key|
|Secret Volume|Makes the key available as a file|
|Flask application|Reads the key and communicates with OpenWeather|

We've already learned how Kubernetes Secrets and Volumes work. This time, we'll use them to authenticate with a real external service.

---

# Creating The OpenWeather Account

Before connecting the application, we need an OpenWeather account and an API key.
OpenWeather provides a free plan for its Current Weather API, which is sufficient for this exercise. We won't need its paid One Call API subscription. Visit the OpenWeather registration page: [https://home.openweathermap.org/users/sign_up](https://home.openweathermap.org/users/sign_up)

Create an account using your email address and password, then follow the instructions to verify your email.

After signing in, you'll have access to the OpenWeather account dashboard, where you can manage API keys and review the account information.


![[openweather-api-price-plan.png]]
_Figure: as of November 9, 2026. Pricing may change, so please verify the current prices on the_
https://home.openweathermap.org/subscriptions

Open the **API keys** section of your OpenWeather account:
https://home.openweathermap.org/api_keys

OpenWeather normally provides a default API key after registration. You can also generate another key if necessary.

An API key is a unique string used to authenticate API requests. Unlike a password used to sign in to a website, this credential is intended for programmatic access.

We'll use OpenWeather's **Current Weather API**:

``` URL
https://api.openweathermap.org/data/2.5/weather
```

This endpoint accepts several parameters:

| Parameter | Purpose                    | Example          |
| --------- | -------------------------- | ---------------- |
| `q`       | Specifies the city         | `Stockholm,SE`   |
| `appid`   | Provides the API key       | Our Secret value |
| `units`   | Controls temperature units | `metric`         |

For example, an authenticated request would contain these parameters:

``` text
q=Stockholm,SE
appid=YOUR_API_KEY
units=metric
```

The `appid` parameter is required. OpenWeather uses it to authenticate the request and determine whether the account has access to the requested API.

---

# Preparing The Kubernetes Secret

In the previous exercise, we created a Kubernetes Secret named `app-one-secret` and mounted it inside the container at `/app/secrets`.

Our Flask application could then retrieve the API key using:

``` python
from pathlib import Path

api_key = Path("/app/secrets/API_KEY").read_text().strip()
```

However, our previous Secret contained a fictional value. We now need to replace it with the real API key from OpenWeather.

Open `app-one/secret.yaml` and update the `API_KEY` field:

``` yaml
apiVersion: v1
kind: Secret

metadata:
  name: app-one-secret

type: Opaque

stringData:
  API_KEY: "YOUR_OPENWEATHER_API_KEY"
```

Replace `YOUR_OPENWEATHER_API_KEY` with the API key from your OpenWeather account.

Apply the updated Secret:

``` shell
kubectl apply -f secret.yaml
```

Our existing Deployment should already mount this Secret at `/app/secrets`. Kubernetes will update the mounted file, although the change may not appear immediately.

> [!DANGER] Exposing Real Credentials  
> Storing real API keys in YAML files can be dangerous. If someone gains unauthorized access to our files, server, or Kubernetes cluster, they could retrieve and misuse our credentials. `.gitignore` **doesn't protect against this, and Kubernetes Secrets aren't necessarily encrypted at rest.**
> 
> Since we're working locally with a free API key, the risk is relatively low, so we don't need to worry too much for this exercise. However, it's important to understand these risks and use proper credential management, encryption, and access controls in production.

---

# Connecting The Application to OpenWeather

Now that our Kubernetes Secret contains a valid API key, we can update our Flask application to communicate with OpenWeather. 

But first, our application needs a Python library for making HTTPS requests. Until now, we've installed Flask directly through our Dockerfile, but we can manage our Python dependencies using a `requirements.txt` file instead. Unless you're working with Python, this isn't essential to understand to this lesson.

Inside `app-one`, create a new file called `requirements.txt`:

``` text
flask
requests
```

The `flask` library provides our web application, while `requests` allows Python to communicate with external APIs using HTTP and HTTPS.

Next, open `app-one/Dockerfile`. If it currently contains:

``` Dockerfile
RUN pip install flask
```

Replace that instruction with:

``` Dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
```

Make sure these instructions appear before the Dockerfile copies and runs `app.py`. This allows Docker to install our dependencies when building the image. 

Final result:

``` Dockerfile
FROM python:3.13-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
```

Open `app-one/app.py` and replace the previous `/secret` endpoint with the following code. Keep your existing Flask initialization and any unrelated routes.

``` python
from pathlib import Path
from flask import Flask, jsonify
from typing import Final
import requests

app = Flask(__name__)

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

Our endpoint reads the API key from the mounted Secret, sends an authenticated HTTPS request to OpenWeather, and returns a simplified JSON response containing the city's name, temperature, and weather description.

Notice that our Python code doesn't contain the actual API key. The credential remains inside Kubernetes, and our application reads it when making the request.

> [!NOTE] Error Handling  
> To keep this example short, we haven't included detailed error handling. If OpenWeather is unavailable or returns an unsuccessful status code, the request can raise an exception.
> 
> Production applications should handle connection errors, invalid credentials, timeouts, and unexpected responses gracefully.

---

# Deploying Changes

We've updated our Flask application, but Kubernetes is still running the previous Docker image. We need to rebuild the image and update our Deployment before the new `/weather` endpoint becomes available.

From the directory containing the Dockerfile, build a new image and publish the image in a relevant Registry.

Then open `app-one/deployment.yaml` and update the container image to version `1.5`.

Make sure the existing Secret Volume configuration remains in place:

``` yaml
spec:
  template:
    spec:
      containers:
        - name: app-one
          image: <username>/app-one:1.5
          imagePullPolicy: IfNotPresent

          volumeMounts:
            - name: app-secrets
              mountPath: /app/secrets
              readOnly: true

      volumes:
        - name: app-secrets
          secret:
            secretName: app-one-secret
```

This is the relevant portion of the Pod template. Keep your existing Deployment metadata, labels, selectors, and other settings.

Apply the updated Deployment and wait for Kubernetes to finish its Rolling Update:

``` shell
kubectl apply -f deployment.yaml
kubectl rollout status deployment/app-one
```

Our application should now be running version `1.5`, with the new `/weather` endpoint and access to the OpenWeather API key.

---

# Testing The External Connection

Let's verify that the application can authenticate with OpenWeather and retrieve real weather information.

Start by forwarding port `5000`:

``` shell
kubectl port-forward deployment/app-one 5000:5000
```

Then open your browser and visit: [http://localhost:5000/weather](http://localhost:5000/weather)

If everything works, Flask should return JSON resembling:

![[kubernetes-openweather-endpoint-showcase.png]]

We can also test the endpoint using:

``` shell
curl http://localhost:5000/weather
```

Our application has now authenticated with a real external API using a Kubernetes Secret!

Notice that the browser only communicates with our Flask application. Flask retrieves the credential from the mounted Secret, contacts OpenWeather, and returns the selected weather information.

---

# What's Next?

Next, let's finalize these changes on app-two as well.

Continue on: [[Kubernetes - Hands-on Service Binding Practice 08]]
---
icon: LiTestTubeDiagonal
---
# Overview

![[lab-image.jpg]]

We've covered the core Docker workflow: 
* Dockerfiles
* images
* containers 
* registries

Now it's time to put those pieces together without a guided Docker walkthrough.

To make these modules as straightforward as possible, you'll be given a small Python application. The Python side is already taken care of, meaning you need no prior Python knowledge for these modules.

Your job is simply to decide how to **containerize, build and run the application**, then publish the finished image to **Docker Hub**.

---

# 1. Prepare the Application

Create a new project:

```bash
mkdir docker-python
cd docker-python
```

Create a new file somewhere on the computer and name it: `app.py`.

Add the following code within the file:

```python
print("Hello from Docker!")
```

Save the file.

You can easily verify that the application works with:

```bash
python3 app.py
```

You should see:

```text
Hello from Docker!
```

The project should now look like:

```text
docker-python/
 app.py
```

---

# 2. Dockerize

Starting with only `app.py`, complete the Docker workflow we've covered so far.

When you're finished, you should have:
- Created a Dockerfile.
- Built and tagged a Docker image.
- Verified that the image exists locally.
- Run and tested the application in a container.
- Inspected the stopped container.
- Published the image to Docker Hub.

Use the following name and tag for your local image:

```text
python-hello:v1
```

The application should produce:

```text
Hello from Docker!
```

The project should now look like:

```text
docker-python/
 app.py
 Dockerfile
```

---

# 3. Publish to Docker Hub

Once your image works locally, publish it to your Docker Hub account.

Log in if necessary:

```bash
docker login
```

Docker Hub images use the naming structure:

```text
<username>/<repository>:<tag>
```

Tag your finished image for your Docker Hub account:

```bash
docker tag python-hello:v1 <username>/python-hello:v1
```

Then push it:

```bash
docker push <username>/python-hello:v1
```

> Replace `<username>` with your Docker Hub username.

After the push completes, verify that the image appears in your Docker Hub repository.

---

# Expected Result

Your application should run successfully from the image, and the finished image should exist both **locally** and in a **container registry**.

---

Check out the solution:

> [!success]- Solution
> Your finished project should contain:
>
> ```text
> docker-python/
>   app.py
>   Dockerfile
> ```
>
> A possible Dockerfile is:
>
> ```dockerfile
> FROM python:3.13-slim
>
> WORKDIR /app
>
> COPY app.py .
>
> CMD ["python", "app.py"]
> ```
>
> Build and tag the image:
>
> ```bash
> docker build -t python-hello:v1 .
> ```
>
> Verify the image:
>
> ```bash
> docker image ls
> ```
>
> Run a container:
>
> ```bash
> docker run python-hello:v1
> ```
>
> You should see:
>
> ```text
> Hello from Docker!
> ```
>
> Inspect the container:
>
> ```bash
> docker container ls -a
> ```
>
> Tag the image for Docker Hub:
>
> ```bash
> docker tag python-hello:v1 <username>/python-hello:v1
> ```
>
> Push it:
>
> ```bash
> docker push <username>/python-hello:v1
> ```
>
> The complete workflow was:
>
> ```text
> app.py
>    │
>    ▼
> Dockerfile
>    │
>    │ docker build
>    ▼
> Image
>    │
>    │ docker run
>    ▼
> Container
>    │
>    │ docker push
>    ▼
> Docker Hub
> ```

---

# What's next?

Test your Docker Knowledge.

Continue: [[Kubernetes - Knowledge Check 01]]
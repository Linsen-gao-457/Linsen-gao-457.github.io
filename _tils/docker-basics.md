---
title: "Docker basics: from Python code to a running container"
date: 2026-12-25
description: "Wheel, image, container, registry."
tags:
  - docker
  - python
  - packaging
published: true
---

Today I took a tiny Python web app, `gift-picker`, from [source code](https://github.com/Linsen-gao-457/gift-picker) to a running container. This post walks through each step.

## TL;DR

```text
code → wheel → image → registry → container
```

| Thing      | What it is                                                            |
| ---------- | --------------------------------------------------------------------- |
| Wheel      | My code and its metadata in one installable file                      |
| Dockerfile | The recipe for building an image from source code                     |
| Image      | The finished package: Linux files, Python, and my app                 |
| Container  | A running instance of an image                                        |
| Registry   | A place to store and share images( we may push and pull docker files) |

## Wheel

A wheel is a single installable file that contains code and its metadata. One command line to builds it:

```bash
uv build --wheel    # code → wheel, saved in dist/
```

## The Dockerfile

A Dockerfile is a text file with step-by-step instructions for building an image. It doesn't run the app itself.

```dockerfile
FROM python:3.12-slim
COPY dist/*.whl /tmp/
RUN pip install --no-cache-dir /tmp/*.whl
CMD ["gift-picker"]
```

- `FROM` starts from a small Linux image with Python 3.12.
- `COPY` copies the wheel into the image.
- `RUN` runs while the image is being built. Here, it installs the app.
- `CMD` sets the command that runs when a container starts.

`docker build` reads the file from top to bottom and produces the image:

```bash
docker build -t gift-picker:1.0 .         # wheel → image
```

`-t` gives the image a name and a tag. The `.` tells Docker to use the files in the current folder.

## From image to container

An image doesn't do anything by itself. To use the app, I start a container from the image:

```bash
docker run --rm -p 127.0.0.1:8000:8000 gift-picker:1.0    # image → container
```

- `-p 127.0.0.1:8000:8000` connects port 8000 on my computer to port 8000 in the container.
- `--rm` deletes the container when it stops. The image stays, so I can start a new container at any time.
  The app is now running, so I can test it from another terminal:

```bash
curl "http://localhost:8000/?budget=50"
```

It returns gift ideas that fit the budget:

```json
{
  "budget": 50.0,
  "gifts": [
    "handwritten card",
    "box of chocolates",
    "Canadian sparkling wine",
    "icewine"
  ]
}
```

## Sharing the image with a registry

So far, the image exists only on my computer. To run it on another machine without rebuilding it, I can push it to a registry. Docker Hub is a common choice, but to practise, I ran a registry locally:

```bash
docker run -d --name registry -p 127.0.0.1:5001:5000 registry:2
```

Then I gave the image a name that includes the registry address and pushed it:

```bash
docker tag gift-picker:1.0 localhost:5001/gift-picker:1.0
docker push localhost:5001/gift-picker:1.0    # image → registry
```

Git stores how to make the app. A registry stores the finished app.

## Some Docker Commands

- `docker ps` lists containers. `docker images` lists images.
- `docker run` creates a new container. `docker start` restarts an old one.
- `docker rm` removes a container. `docker rmi` removes an image.
- `-p 5001:5000` means port 5001 on my computer goes to port 5000 in the container.
- `docker run` pulls the image automatically if it isn't on my computer.

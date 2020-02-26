Singularity
---

## What is Singularity?

`Singularity` is a containerization tool similar to `Docker`, but it works better for High-Performance Clusters (HPCs).

## What kind of things that Singularity can do?

1. `Singularity` can run containers without root access. (`Docker` needs root access)
2. `Singularity` can pull `Docker` image and convert it into `Singularity` automatically.
3. `Singularity` can convert `Singularity` image to `Docker` image.

## How Singularity works when running without root access?
Let's say we want to use `Docker` images
1. Pull an image from DockerHub with `singularity pull docker://[user-name]/[repo-name]:[tag]`.
2. `Singularity` will create an image file based on the image you pulled just now. Let's say you pulled `centos7:latest`, and you can find a file named `centos.sif` in your working directory.
3. Then we can run an interactive container base on the image we pulled by `singularity shell centos7.sif`
4. Then `Singularity` will bind your home directory to that container automatically (you can also bind more paths if you want).
4. That's it.

## Why our project may need Singularity?
Before clarifying it, there are two things we cannot do until now:
1. We cannot run an interactive container on OpenShift and still can't make it after trying many methods (not sure right now, still trying to find a way to do so).
2. We cannot build an image from the container running on OpenShift, which means even if we can run an interactive container and make some changes to it on OpenShift, we cannot build an image from it.
3. We only have one Power 9 environment which is [Satori](https://mit-satori.github.io).

Now we have two options to deploy the AI workflow to OpenShift:
- Option 1: Use BuildConfig on OpenShift to build our AI workflow images.
  1. Figure out every step to run an AI workflow (e.g. BigGAN)
  2. Write the steps in BuildConfig and Dockerfile.
  3. Put the Dockerfile into our project repo.
  4. Upload BuildConfig to OpenShift and start building the image.
- Option 2: Use Singularity
  1. Deploy the AI workflow in Singularity container on Satori
  2. Build a new image from that container
  3. Convert the `Singularity` image to `Docker` image
  4. Push the image to `Docker Hub` or OpenShift.
  5. Deploy the image on OpenShift.
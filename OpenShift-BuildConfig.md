## What is BuildConfig
If you know `Docker Compose`, then I can tell you that [`BuildConfig`](https://docs.openshift.com/container-platform/3.11/dev_guide/builds/index.html) is very similar to [`Docker Compose`](https://github.com/BU-CLOUD-S20/Cloud-native-deployments-of-bare-metal-high-performance-AI-workflows/wiki/Singularity), but it's only for `OpenShift` and can do more things on `OpenShift`.

If you DO NOT know `Docker Compose`, then the following information may be helpful for you to understand it:

> `BuildConfig` is used to **BUILD|DEPLOY|UPDATE** images **automatically** on OpenShift, it can deploy multiple containers automatically at once.

## What can BuildConfig do?
1. It can read `Dockerfile` from various sources (must contain `Dockerfile`) from `Github Repo`, `Inline Dockerfile`, `Binary`, `Existing Image`.
2. Then it can build the image based on the `Dockerfile`
3. You can also specify some triggers after finishing building the image, like execute some scripts, or pull another `GitHub repo`.
4. After the build, OpenShift will automatically deploy this image which results in creating a pod and a container that runs our application in that pod.

![](https://www.lucidchart.com/publicSegments/view/bd92d2c1-1efc-4282-a31f-7194276e0dc0/image.png)

## BuildConfig workflow for our project
![](https://www.lucidchart.com/publicSegments/view/efa4368d-e041-4743-9bd3-5f7966268de0/image.png)


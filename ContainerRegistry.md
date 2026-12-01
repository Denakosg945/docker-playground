# Container registry (GitHub Packages / ghcr.io)

So far the images exist only on your machine. To run them somewhere else (a server, a classmate's laptop, Kubernetes) you **push** them to a registry. GitHub has one built in: the **GitHub Container Registry** (part of *GitHub Packages*), at `ghcr.io`.

An image name in a registry has the form:

```
ghcr.io/<owner>/<image>:<tag>
        │        │       └─ version, e.g. 1.0, latest, a git SHA
        │        └─ any name, e.g. tickets-backend
        └─ your GitHub username or organization, in lowercase
```

| Image                                   | Built from                                                        |
|-----------------------------------------|-------------------------------------------------------------------|
| `ghcr.io/<owner>/tickets-backend:<tag>`  | [backend/Dockerfile.multistage](backend/Dockerfile.multistage)    |
| `ghcr.io/<owner>/tickets-frontend:<tag>` | [frontend/Dockerfile.multistage](frontend/Dockerfile.multistage)  |

## Contents

1. [Create a Personal Access Token (PAT)](#1-create-a-personal-access-token-pat)
2. [Log in](#2-log-in)
3. [Build, tag and push](#3-build-tag-and-push)
   - [Images for more than one CPU architecture (buildx)](#images-for-more-than-one-cpu-architecture-buildx)
4. [Visibility and linking to the repository](#4-visibility-and-linking-to-the-repository)
5. [Pull and run from the registry](#5-pull-and-run-from-the-registry)
6. [Pushing from Jenkins](#6-pushing-from-jenkins)
7. [Pushing from GitHub Actions (no PAT needed)](#7-pushing-from-github-actions-no-pat-needed)
8. [Pulling from Kubernetes (image pull secret)](#8-pulling-from-kubernetes-image-pull-secret)
9. [Common errors](#common-errors)

---

## 1. Create a Personal Access Token (PAT)

`docker login` does not accept your GitHub password. You need a token:

1. GitHub → your avatar → **Settings → Developer settings → Personal access tokens → Tokens (classic)**
   (direct link: <https://github.com/settings/tokens/new?scopes=write:packages>).
2. **Generate new token (classic)**, give it a name (e.g. `ghcr docker-playground`) and an expiration date.
3. Select the scopes:
   - `read:packages`: enough to **pull** images
   - `write:packages`: needed to **push** images (it also selects `read:packages`)
   - `delete:packages`: only if you want to delete images from the command line
4. **Generate token** and copy it now. GitHub shows it only once. Save it to a file outside the repository, e.g. `~/github-image-repo.txt`.

> Use a **classic** token. Fine-grained tokens do not support the Container Registry yet.

Treat the token like a password: do not commit it, and do not paste it in a Dockerfile, `compose.yaml`, `.env` or a Jenkinsfile.

## 2. Log in

Pass the token on **stdin**, so it does not end up in your shell history or in `ps`:

```bash
export GHCR_USER=your-github-username       # lowercase

cat ~/github-image-repo.txt | docker login ghcr.io -u "$GHCR_USER" --password-stdin
# Login Succeeded
```

Docker stores the credentials in `~/.docker/config.json` (or in the OS keychain with Docker Desktop). `docker logout ghcr.io` removes them.

## 3. Build, tag and push

Build from the repository root, giving the image its registry name directly:

```bash
docker build -t ghcr.io/$GHCR_USER/tickets-backend:1.0  -f backend/Dockerfile.multistage  backend
docker build -t ghcr.io/$GHCR_USER/tickets-frontend:1.0 -f frontend/Dockerfile.multistage frontend

docker push ghcr.io/$GHCR_USER/tickets-backend:1.0
docker push ghcr.io/$GHCR_USER/tickets-frontend:1.0
```

Or add a registry name (an image can have several tags) to images you have already built, e.g. in section 3 of the [README](README.md#3-walkthrough-one-container-at-a-time):

```bash
docker tag tickets-backend:multistage  ghcr.io/$GHCR_USER/tickets-backend:1.0
docker tag tickets-frontend:multistage ghcr.io/$GHCR_USER/tickets-frontend:1.0
```

Push a `latest` tag too, if you want `docker pull` without a tag to work:

```bash
docker tag  ghcr.io/$GHCR_USER/tickets-backend:1.0 ghcr.io/$GHCR_USER/tickets-backend:latest
docker push ghcr.io/$GHCR_USER/tickets-backend:latest
```

Layers that already exist in the registry are not uploaded again (`Layer already exists`), so the second push is much faster.

> **Which tag?** `latest` is convenient but says nothing about *what* is inside and changes with every push. For anything you deploy, use a tag that never changes and points back to the code, e.g. the git commit: `docker build -t ghcr.io/$GHCR_USER/tickets-backend:$(git rev-parse --short HEAD) ...`. The Jenkins pipelines use `<short commit>-<build number>` (section 6).

### Images for more than one CPU architecture (buildx)

#### The problem

An image contains **compiled binaries**: the JRE, nginx, `sh`, `busybox`, ... These are built for one CPU architecture, and `docker build` produces an image for the architecture of the machine it runs on:

| You build on                              | Your image is   | Runs on                                          |
|-------------------------------------------|-----------------|--------------------------------------------------|
| a typical laptop/PC, Codespaces, Jenkins  | `linux/amd64`   | most servers and cloud VMs                       |
| a Mac with Apple silicon (M1/M2/M3/...)   | `linux/arm64`   | ARM servers (AWS Graviton, Raspberry Pi 4/5, ...) |

So an image built on a Mac and pushed to ghcr.io fails on an `amd64` server, and vice versa, with:

```
exec /usr/bin/java: exec format error
```

Check what you have:

```bash
docker image inspect ghcr.io/$GHCR_USER/tickets-backend:1.0 --format '{{.Os}}/{{.Architecture}}'
# linux/amd64
```

#### The solution: one tag, several platforms

A tag in a registry can point to a **manifest list** (also called an *image index*): a small table with one image per platform. `docker pull` (and Kubernetes) reads the table and downloads **only** the image that matches the machine. The official images you build on (`eclipse-temurin`, `node`, `nginx-unprivileged`, ...) all work this way, which is why the same `FROM` line works on a Mac and on a PC.

```
ghcr.io/<owner>/tickets-backend:1.0        ← manifest list
 ├─ linux/amd64  → image for Intel/AMD
 └─ linux/arm64  → image for ARM
```

**buildx** is the Docker CLI plugin that builds such images. Since Docker 23, `docker build` is already an alias for `docker buildx build`. What buildx adds is the `--platform` flag with **several** values:

```bash
docker buildx build --platform linux/amd64,linux/arm64 \
  -f backend/Dockerfile.multistage \
  -t ghcr.io/$GHCR_USER/tickets-backend:1.0 \
  --push backend
```

- `--platform linux/amd64,linux/arm64`: BuildKit builds the Dockerfile **once per platform**, in parallel.
- `--push`: pushes all the images and the manifest list in one step. You do not run a separate `docker push`.

Check the result in the registry:

```bash
docker buildx imagetools inspect ghcr.io/$GHCR_USER/tickets-backend:1.0
# Name:      ghcr.io/<owner>/tickets-backend:1.0
# MediaType: application/vnd.oci.image.index.v1+json
# Manifests:
#   Platform: linux/amd64
#   Platform: linux/arm64
```

#### What you need: emulation (QEMU)

The `RUN` lines of the Dockerfile (`mvn package`, `npm ci`, `addgroup`, ...) must **execute** binaries of the target architecture. To run `arm64` binaries on an `amd64` machine (or the other way round), the kernel needs the **QEMU** emulator. Without it, the build fails like this:

```
exec /bin/sh: exec format error
ERROR: process "/bin/sh -c npm ci" did not complete successfully
```

| Where                         | QEMU                                                                                 |
|-------------------------------|--------------------------------------------------------------------------------------|
| Docker Desktop (Mac, Windows) | already included, nothing to do                                                      |
| Linux, Codespaces, Jenkins    | install it once per machine (it lasts until the next reboot): `docker run --privileged --rm tonistiigi/binfmt --install all` |

Then `docker buildx ls` lists the extra platforms (`linux/arm64`, `linux/arm/v7`, ...) next to the builder.

#### Where the image goes: `--push` or `--load`

A multi-platform image can always be **pushed**. Whether it can also stay in your local image list depends on Docker's image store:

- **containerd image store** (default in Docker Desktop and in new installations of Docker Engine 29+; check with `docker info -f '{{.DriverStatus}}'`, it shows `io.containerd.snapshotter.v1`): a multi-platform build is kept locally too, and `docker image ls --tree` shows the platforms:
  ```
  IMAGE                        ID             DISK USAGE   CONTENT SIZE
  tickets-frontend:multi       cda9d13e9202        119MB         52.2MB
  ├─ linux/amd64               8524f445eb64       92.4MB         25.9MB
  └─ linux/arm64               b9a99d6028f0       26.3MB         26.3MB
  ```
- **Older (classic) image store**: it can hold only one platform per tag. Either use `--push`, or create a separate builder once and use it for multi-platform builds:
  ```bash
  docker buildx create --name multi --driver docker-container --use
  ```

#### Make it fast: build natively, emulate only what is needed

Emulation is **slow**. `mvn package` or `npm ci` under QEMU can take 5–10 times longer. But the *output* of the build stage does not depend on the CPU: a `.jar` is Java bytecode, and `dist/` is HTML/JS/CSS. So run the build stage on the machine's own platform and use the result in every target image. BuildKit provides the `BUILDPLATFORM` variable for this:

```dockerfile
# Stage 1 always runs natively (e.g. amd64), even when building for arm64
FROM --platform=$BUILDPLATFORM maven:3.9-eclipse-temurin-25 AS build
...
# Stage 2 is per target platform: arm64 JRE in the arm64 image, amd64 in the amd64 image
FROM eclipse-temurin:25-jre-alpine
COPY --from=build /build/target/app.jar app.jar
```

Now Maven and npm run **once**, at full speed. For the backend, only the runtime stage's `RUN addgroup ...` still runs under QEMU. The frontend runtime stage has no `RUN`, so the frontend can be built for `arm64` **without QEMU at all**.

> This works only when the build output does not depend on the CPU. If a build stage compiles native code (C/C++, Go without `GOARCH`, npm packages with native add-ons that end up in the final image), it has to run per target platform, or cross-compile using the `TARGETPLATFORM` / `TARGETARCH` variables.

#### Do you need it?

- **No**, when you build on the same architecture you deploy on. Jenkins on an `amd64` server deploying to `amd64` servers can keep the plain `docker build` of the Jenkinsfiles.
- **Yes**, when you build on a Mac and deploy to a typical server, or when the image must run on both (e.g. teammates on Macs and PCs pulling the same tag).

## 4. Visibility and linking to the repository

- Your packages are listed under the **Packages** tab of your GitHub profile (or organization).
- New packages are **private**. To let anyone pull without logging in: open the package → **Package settings → Change visibility → Public**.
- To show the package on the repository page, connect it: **Package settings → Connect repository**, or add the OCI `source` label when building (the Jenkins pipelines do this):
  ```bash
  docker build --label org.opencontainers.image.source=https://github.com/<owner>/docker-playground ...
  ```
  or in the Dockerfile:
  ```dockerfile
  LABEL org.opencontainers.image.source=https://github.com/<owner>/docker-playground
  ```

## 5. Pull and run from the registry

On any machine (log in first if the package is private):

```bash
docker pull ghcr.io/$GHCR_USER/tickets-backend:1.0
docker run -d --name tickets-backend --network tickets-net -e DB_HOST=tickets-db \
  -p 8080:8080 ghcr.io/$GHCR_USER/tickets-backend:1.0
```

In Compose, use `image:` instead of `build:`, and Compose pulls the images instead of building them:

```yaml
services:
  backend:
    image: ghcr.io/<owner>/tickets-backend:1.0
  frontend:
    image: ghcr.io/<owner>/tickets-frontend:1.0
```

> **Private images:** `compose.yaml` has no place for a token. Compose uses the credentials saved by `docker login`, so on every machine that pulls private images, log in first (section 2) and then run `docker compose pull` / `docker compose up`. For a machine that only pulls, a token with just `read:packages` is enough.

If a service has **both** `build:` and `image:`, `docker compose build` tags the built image with that name and `docker compose push` pushes it.

## 6. Pushing from Jenkins

[backend/Jenkinsfile](backend/Jenkinsfile) and [frontend/Jenkinsfile](frontend/Jenkinsfile) end with two stages:

| Stage          | What it does                                                                                     |
|----------------|--------------------------------------------------------------------------------------------------|
| `Docker build` | `docker build -f Dockerfile.multistage`, tagged `<short commit>-<build number>` (e.g. `3272ae3-17`) **and** `latest`, with the OCI `source`/`revision` labels |
| `Docker push`  | logs in to `ghcr.io` with the token from Jenkins credentials and pushes **both** tags             |

The `<commit>-<build>` tag is unique and tells you exactly which commit and which Jenkins build produced an image. Deploy that one; `latest` is only a convenience.

### 6.1 Store the token in Jenkins

1. Create a PAT with `write:packages` (section 1).
2. Jenkins → **Manage Jenkins → Credentials → System → Global credentials → Add Credentials**:
   - **Kind:** `Secret text`
   - **Secret:** the token
   - **ID:** `docker-push-secret` (the Jenkinsfiles look it up by this id)
   - **Description:** e.g. `ghcr.io push token`
3. Required plugins: *Docker Pipeline*, *Credentials Binding*, *JUnit*. The agent needs Docker, and the Jenkins user must be allowed to use it (member of the `docker` group).

### 6.2 Point the pipelines at your account

At the top of each Jenkinsfile, in `environment`, change:

```groovy
REGISTRY_USER = 'tsadimas'                                         // your GitHub username, lowercase
SOURCE_REPO   = 'https://github.com/tsadimasteaching/docker-playground'  // your fork
```

The images become `ghcr.io/<REGISTRY_USER>/tickets-backend` and `ghcr.io/<REGISTRY_USER>/tickets-frontend`.

To run the pipeline **without** pushing (e.g. before you have created the credential), use **Build with Parameters** and untick `PUSH_IMAGE`. The tests and the image build still run.

### 6.3 How the token is handled

```groovy
withCredentials([string(credentialsId: 'docker-push-secret', variable: 'DOCKER_TOKEN')]) {
    sh '''
        export DOCKER_CONFIG=$(mktemp -d)
        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

        echo "$DOCKER_TOKEN" | docker login $REGISTRY -u $REGISTRY_USER --password-stdin
        docker push $IMAGE:$TAG
        docker push $IMAGE:latest
    '''
}
```

- `withCredentials` exposes the token **only** to this block, not to the build/test stages, and Jenkins masks it (`****`) in the console log.
- `sh '''...'''` with **single** quotes: the shell expands `$DOCKER_TOKEN`, not Groovy. With double quotes Groovy would paste the secret into the command text, and Jenkins warns about it.
- `--password-stdin`: the token is never a command-line argument, so it does not show up in `ps`.
- A temporary `DOCKER_CONFIG` directory: the login is not left in `~/.docker/config.json` of the Jenkins user, where any later job on the same agent could use it, and two jobs running in parallel do not overwrite each other's login.
- The two tags are pushed **explicitly**. `docker push --all-tags` would also push any older tags of the same image still on the agent.

## 7. Pushing from GitHub Actions (no PAT needed)

In a workflow, use the automatic `GITHUB_TOKEN` instead of a personal token. The job needs `packages: write` permission:

```yaml
permissions:
  contents: read
  packages: write

steps:
  - uses: actions/checkout@v4
  - uses: docker/login-action@v3
    with:
      registry: ghcr.io
      username: ${{ github.actor }}
      password: ${{ secrets.GITHUB_TOKEN }}
  - uses: docker/build-push-action@v6
    with:
      context: backend
      file: backend/Dockerfile.multistage
      push: true
      tags: ghcr.io/${{ github.repository_owner }}/tickets-backend:${{ github.sha }}
```

In any other CI system, store the PAT as a **secret** of that system (as in section 6), never in the repository.

## 8. Pulling from Kubernetes (image pull secret)

If the packages are private, the cluster needs credentials to pull them. Create a secret of type `docker-registry` with a token that has `read:packages`, and reference it from the Deployment with `imagePullSecrets`.

**Quick way**: let `kubectl` build it:

```bash
kubectl create secret docker-registry registry-credentials \
  --docker-server=ghcr.io \
  --docker-username=<GITHUB-USERNAME> \
  --docker-password="$(cat ~/github-image-repo.txt)"
```

**Manual way**: useful to understand what is stored in the secret. Create a file named `.dockerconfig.json` (do **not** commit it):

```json
{
  "auths": {
    "https://ghcr.io": {
      "username": "REGISTRY_USERNAME",
      "password": "REGISTRY_TOKEN",
      "auth": "BASE_64_BASIC_AUTH_CREDENTIALS"
    }
  }
}
```

Generate `BASE_64_BASIC_AUTH_CREDENTIALS` with `echo -n <USER>:<TOKEN> | base64`, then:

```bash
kubectl create secret docker-registry registry-credentials --from-file=.dockerconfigjson=.dockerconfig.json
```

Use it in the Deployment:

```yaml
spec:
  template:
    spec:
      imagePullSecrets:
        - name: registry-credentials
      containers:
        - name: spring
          image: ghcr.io/<owner>/tickets-backend:3272ae3-17
```

The full Kubernetes setup is in the [kubernetes-playground](https://github.com/tsadimasteaching/kubernetes-playground) repository.

## Common errors

| Error | Cause |
|---|---|
| `denied: denied` / `unauthorized` on login | Wrong username, or you used your password instead of the token, or the token expired |
| `denied: permission_denied: The token provided does not match expected scopes` | Token without `write:packages` |
| `invalid reference format: repository name must be lowercase` | Owner or image name contains capitals: use lowercase |
| `manifest unknown` on pull | The tag does not exist (check the spelling, or push it first) |
| `exec format error` when the container starts | Image built for another CPU architecture (see [buildx](#images-for-more-than-one-cpu-architecture-buildx)) |
| `exec format error` **during** `docker buildx build --platform ...` | QEMU is not installed on the build machine (see [buildx](#images-for-more-than-one-cpu-architecture-buildx)) |
| Jenkins: `Could not find credentials entry with ID 'docker-push-secret'` | The credential is missing or has another id (section 6.1), or run with `PUSH_IMAGE` unticked |
| Jenkins: `permission denied while trying to connect to the Docker daemon socket` | The Jenkins user is not in the `docker` group on the agent (restart Jenkins after adding it) |
| Kubernetes: `ErrImagePull` / `ImagePullBackOff` | Private image without `imagePullSecrets`, or a wrong token in the secret |

## Links

- [Working with the Container registry (ghcr.io)](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [Managing personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-secure/managing-your-personal-access-tokens)
- [Jenkins: using credentials](https://www.jenkins.io/doc/book/using/using-credentials/)
- [Jenkins: Credentials Binding (`withCredentials`)](https://www.jenkins.io/doc/pipeline/steps/credentials-binding/)
- [Kubernetes: pull an image from a private registry](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/)

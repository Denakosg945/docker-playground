# Running the backend pipeline in Jenkins

Step-by-step: create a Jenkins job that runs [Jenkinsfile](Jenkinsfile) of this directory. The pipeline builds and tests the Spring Boot app, builds the Docker image and pushes it to `ghcr.io`.

```
Build ─► Test ─► Package ─► Docker build ─► Docker push
└──── inside maven:3.9-eclipse-temurin-25 ────┘                (only if PUSH_IMAGE is ticked)
```

How to install Jenkins itself: [../Jenkins.md](../Jenkins.md).

## 1. Before you start

On the Jenkins machine you need:

- [ ] **Jenkins** running ([../Jenkins.md, section 1](../Jenkins.md#1-installation)).
- [ ] **Docker**, usable by the `jenkins` user. Check with:
  ```bash
  sudo -u jenkins docker ps
  ```
  If you get `permission denied`, run `sudo usermod -aG docker jenkins && sudo systemctl restart jenkins`.
- [ ] The plugins **Docker Pipeline**, **Git**, **Pipeline**, **Credentials Binding**, **JUnit** and **Timestamper** (*Manage Jenkins → Plugins*). All of them except *Docker Pipeline* come with the suggested plugins.

You do **not** need Java or Maven on the Jenkins machine: the Build, Test and Package stages run inside the `maven:3.9-eclipse-temurin-25` container.

## 2. Fork the repository and set your account

The pipeline pushes to `ghcr.io/<REGISTRY_USER>/tickets-backend`, so it must point to **your** GitHub account:

1. Fork <https://github.com/tsadimasteaching/docker-playground> on GitHub.
2. In your fork, edit the `environment` block at the top of [Jenkinsfile](Jenkinsfile):
   ```groovy
   REGISTRY_USER = 'your-github-username'                              // lowercase!
   SOURCE_REPO   = 'https://github.com/your-github-username/docker-playground'
   ```
3. Commit and push. Jenkins reads the Jenkinsfile **from the repository**, not from your laptop, so local changes that are not pushed are not used.

If you only want to build and test, without pushing, you can skip this step and run with `PUSH_IMAGE` unticked (section 5).

## 3. Add the registry token (only for pushing)

1. On GitHub, create a classic personal access token with the scope `write:packages` ([../ContainerRegistry.md, section 1](../ContainerRegistry.md#1-create-a-personal-access-token-pat)).
2. In Jenkins: **Manage Jenkins → Credentials → System → Global credentials (unrestricted) → Add Credentials**
   - **Kind:** `Secret text`
   - **Secret:** the token
   - **ID:** `docker-push-secret`. It must be exactly this: the Jenkinsfile looks the credential up by this id.
   - **Description:** e.g. `ghcr.io push token`
3. **Create**.

## 4. Create the job

1. Jenkins dashboard → **New Item**.
2. Name: e.g. `tickets-backend`, type **Pipeline** → **OK**.
3. In the configuration page, go to the **Pipeline** section at the bottom:

   | Field | Value |
   |-------|-------|
   | Definition | **Pipeline script from SCM** |
   | SCM | **Git** |
   | Repository URL | `https://github.com/<your-github-username>/docker-playground.git` |
   | Credentials | `- none -` for a public repository (for a private one see [../Jenkins.md, section 5](../Jenkins.md#private-repositories-over-ssh)) |
   | Branch Specifier | `*/main` (or the branch you work on) |
   | Script Path | **`backend/Jenkinsfile`** |
   | Lightweight checkout | leave ticked |

4. Optional, under **Triggers**: tick **GitHub hook trigger for GITScm polling** to build on every push. It needs a webhook in GitHub that can reach your Jenkins: see [../Jenkins.md, section 5](../Jenkins.md#5-github-integration).
5. **Save**.

You don't need to set anything else in the form. The build parameters, the timeout, how many builds to keep etc. are defined in the Jenkinsfile itself (`parameters { }` and `options { }`), and Jenkins copies them into the job configuration after the first build.

> **Script Path** is the most common mistake. The Jenkinsfile is not in the repository root, so the default value `Jenkinsfile` gives `Unable to find Jenkinsfile`.

## 5. Run it

### The first build

Click **Build Now**.

Jenkins learns about the `PUSH_IMAGE` parameter only by running the Jenkinsfile, so the first build runs with the **default** value: `PUSH_IMAGE = true`. If you have not created the `docker-push-secret` credential (section 3), Build, Test, Package and Docker build succeed but **Docker push fails** with `Could not find credentials entry with ID 'docker-push-secret'`. That's expected; continue with the next build.

### Later builds

After the first build, the button is **Build with Parameters**:

- `PUSH_IMAGE` ticked: the whole pipeline, including the push to `ghcr.io`.
- `PUSH_IMAGE` unticked: everything except the push. The `Docker push` stage is shown as skipped.

The first build is slow because it downloads the `maven` image and all Maven dependencies. Later builds reuse them (the Maven repository is kept in the workspace, `.m2/repository`) and take much less time.

## 6. What to look at

On the job page and the page of each build (#1, #2, ...):

| Where | What you see |
|-------|--------------|
| **Console Output** | The full log, with a timestamp on every line (`timestamps()`) |
| **Stages** / **Pipeline Overview** (*Pipeline Graph View* plugin) | Each stage, its duration and its log |
| **Tests** / **Test Result** | The JUnit results of `mvn test`, with a trend graph on the job page after a few builds |
| **Build Artifacts** | `backend/target/app.jar` |
| End of the console log | `Backend image: ghcr.io/<user>/tickets-backend:<commit>-<build>` |

After a successful push, the image is in GitHub under your profile → **Packages → tickets-backend**. The first push creates it as **private**; see [../ContainerRegistry.md, section 4](../ContainerRegistry.md#4-visibility-and-linking-to-the-repository) to make it public. Try it:

```bash
docker pull ghcr.io/<your-github-username>/tickets-backend:latest
```

## 7. When something fails

| Error in the console log | Cause and fix |
|--------------------------|---------------|
| `Unable to find backend/Jenkinsfile from git ...` or `... Jenkinsfile` | Wrong **Script Path** or branch in the job configuration (section 4) |
| `Invalid agent type "docker" specified` | The **Docker Pipeline** plugin is not installed |
| `Invalid option type "timestamps"` | The **Timestamper** plugin is not installed |
| `docker: not found` | Docker is not installed on the Jenkins machine, or Jenkins runs in a container without the Docker CLI ([../Jenkins.md, option B](../Jenkins.md#option-b-jenkins-in-a-container)) |
| `permission denied while trying to connect to the Docker daemon socket` | The `jenkins` user is not in the `docker` group, or Jenkins was not restarted after adding it (section 1) |
| `Can not write to /root/.m2/copy_reference_file.log` | Only a warning from the image's entrypoint; ignore it |
| `Could not find credentials entry with ID 'docker-push-secret'` | Credential missing or with another id (section 3), or run with `PUSH_IMAGE` unticked |
| `denied: permission_denied` / `unauthorized` on push | Token without `write:packages`, expired, or `REGISTRY_USER` is not the owner of the token (section 2) |
| `invalid reference format: repository name must be lowercase` | `REGISTRY_USER` contains capitals |
| `There are test failures` in the Test stage | A test failed: open **Tests** in the build to see which one and why. The later stages do not run |
| `Timeout has been exceeded` | The build took more than 30 minutes (`timeout(...)` in `options`); usually a slow first download of the image and dependencies. Run it again |

To check the Jenkinsfile for syntax errors before you push it, see [../Jenkins.md, section 9](../Jenkins.md#9-editor-support-and-linting).

## Multibranch alternative

Instead of a plain *Pipeline* job you can create a **Multibranch Pipeline**: *New Item → Multibranch Pipeline*, *Branch Sources → Git* (or *GitHub*) with your fork, and under *Build Configuration* set **Script Path** to `backend/Jenkinsfile`. Jenkins then creates one job per branch that contains `backend/Jenkinsfile` and builds new branches automatically. The rest of this guide is the same.

# Jenkins

How to install Jenkins on a Linux VM (Ubuntu/Debian), set it up for the pipelines of this repo ([backend/Jenkinsfile](backend/Jenkinsfile), [frontend/Jenkinsfile](frontend/Jenkinsfile)), and a short reference of the declarative pipeline syntax.

## Contents

1. [Installation](#1-installation)
2. [First login and plugins](#2-first-login-and-plugins)
3. [Jobs for this repository](#3-jobs-for-this-repository)
4. [Declarative pipeline syntax](#4-declarative-pipeline-syntax)
5. [GitHub integration](#5-github-integration)
6. [Deploying with SSH and Ansible](#6-deploying-with-ssh-and-ansible)
7. [Email notifications (SendGrid)](#7-email-notifications-sendgrid)
8. [Administration](#8-administration)
9. [Editor support and linting](#9-editor-support-and-linting)
10. [Links](#10-links)

---

## 1. Installation

### Option A: on the VM (recommended for this course)

**Java.** Jenkins itself only needs a JRE. Current LTS releases run on **Java 21 or Java 25** (Java 17 is no longer supported). Only LTS Java versions are supported, so not e.g. Java 26. See the [Java support policy](https://www.jenkins.io/doc/book/platform-information/support-policy-java/).

```bash
sudo apt update
sudo apt install fontconfig openjdk-21-jre     # or openjdk-25-jre
java -version
```

> You need the full **JDK** (`openjdk-21-jdk`) only if a pipeline runs `mvn` / `javac` **directly on the Jenkins machine**. The Jenkinsfiles of this repo build inside the `maven:3.9-eclipse-temurin-25` and `node:24-alpine` containers, so the JDK is not needed for them, only Docker (see below).

Install Java **before** Jenkins, otherwise the service fails to start with `jenkins: failed to find a valid Java installation`.

**Jenkins (LTS).** Add the Jenkins apt repository and install the package:

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install jenkins
```

The signing key is replaced from time to time (the key file name contains the year). If `apt update` complains about `NO_PUBKEY` or an expired key, copy the current commands from <https://www.jenkins.io/doc/book/installing/linux/>.

Start it and make it start at boot:

```bash
sudo systemctl enable --now jenkins
sudo systemctl status jenkins
```

The Jenkins home directory (jobs, plugins, credentials, workspaces) is `/var/lib/jenkins`, and the service runs as the user `jenkins`.

If it does not start, read the log with `journalctl -u jenkins.service`. To use a port other than 8080 (e.g. because the backend of this repo already uses it), run `sudo systemctl edit jenkins`, add

```ini
[Service]
Environment="JENKINS_PORT=8081"
```

and restart with `sudo systemctl restart jenkins`.

**Docker.** The pipelines of this repo run `docker`, so install Docker Engine (<https://docs.docker.com/engine/install/ubuntu/>) and let the `jenkins` user use it:

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins      # the new group applies only after a restart
sudo -u jenkins docker ps           # check: must work without "permission denied"
```

> Membership in the `docker` group is equivalent to **root** on that machine. That is acceptable on a lab VM that only runs Jenkins; in production use separate build agents.

### Option B: Jenkins in a container

Handy for trying Jenkins out on your laptop:

```bash
docker run -d --name jenkins --restart unless-stopped \
  -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts-jdk21
```

- `-v jenkins_home:...` keeps all data in a named volume, so it survives `docker rm`.
- Port `50000` is used only by inbound agents; you can leave it out if you have none.
- The home directory here is `/var/jenkins_home`, not `/var/lib/jenkins`.

> The official image contains **no Docker CLI**, so the `docker build` / `docker push` stages of this repo will fail in it. To run them you need a custom image with the Docker CLI plus access to a Docker daemon (see the "Docker" section of <https://www.jenkins.io/doc/book/installing/docker/>). For the course, Option A is simpler.

Image documentation: <https://hub.docker.com/r/jenkins/jenkins>

### Open the port / put nginx in front

- Allow inbound TCP **8080** in the VM's firewall (on Azure: the Network Security Group of the VM; on GCP: a firewall rule) and go to `http://<public_ip>:8080`.
- Better: leave 8080 closed to the world, put **nginx** in front of Jenkins as a reverse proxy, and use HTTPS (e.g. a Let's Encrypt certificate with certbot). Jenkins' own guide: <https://www.jenkins.io/doc/book/system-administration/reverse-proxy-configuration-with-jenkins/reverse-proxy-configuration-nginx/>. A step-by-step walkthrough: <https://medium.com/@pavan.thirumalagiri68/how-to-install-jenkins-and-nginx-reverse-proxy-with-ssl-certificate-539d43319040>

## 2. First login and plugins

The setup wizard asks for the initial admin password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword                 # Option A
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword  # Option B
```

Choose **Install suggested plugins**, then create your admin user.

Plugins to install afterwards (*Manage Jenkins → Plugins → Available plugins*):

| Plugin | Why |
|--------|-----|
| [Docker Pipeline](https://plugins.jenkins.io/docker-workflow/) | `agent { docker { ... } }` in the Jenkinsfiles of this repo |
| [Pipeline Graph View](https://plugins.jenkins.io/pipeline-graph-view/) | Graph of the stages and their logs. Replaces **Blue Ocean** and **Pipeline: Stage View**, which are no longer actively developed |
| [GitHub](https://plugins.jenkins.io/github/) | Webhooks from GitHub (section 5) |
| [SSH Agent](https://plugins.jenkins.io/ssh-agent/) | `sshagent(...)` for deployments over SSH (section 6) |
| [Ansible](https://plugins.jenkins.io/ansible/) | `ansiblePlaybook(...)` (section 6) |

*Git*, *Pipeline*, *Credentials Binding*, *JUnit* and *Timestamper* (needed for `timestamps()`) come with the suggested plugins.

## 3. Jobs for this repository

For each component create a job: *New Item → Pipeline* (or *Multibranch Pipeline*, which creates one job per branch):

- *Definition*: **Pipeline script from SCM**, SCM: **Git**, repository URL of your fork, branch `*/main`
- *Script Path*: `backend/Jenkinsfile` or `frontend/Jenkinsfile`

To push the images to `ghcr.io`, the pipelines need a credential of kind *Secret text* with id **`docker-push-secret`**; see [ContainerRegistry.md, section 6](ContainerRegistry.md#6-pushing-from-jenkins). Without it, run the job with the `PUSH_IMAGE` parameter unticked.

With *Pipeline script from SCM* Jenkins checks out the repository before the pipeline starts, so the Jenkinsfile needs no `git` step.

## 4. Declarative pipeline syntax

Full reference: <https://www.jenkins.io/doc/book/pipeline/syntax/>. Your Jenkins also has a snippet generator at `http://<JENKINS-URL>/job/<job-name>/pipeline-syntax/`, which writes the Groovy for any step from a form.

Declarative Pipeline follows Groovy syntax, with these rules:

- The top level must be a `pipeline { }` block.
- No semicolons: each statement on its own line.
- Blocks contain only **sections**, **directives**, **steps** or assignments.
- A property reference is treated as a call without arguments, so `input` means `input()`.

The smallest useful pipeline:

```groovy
pipeline {
    agent any
    stages {
        stage('Example') {
            steps {
                echo 'Hello World'
            }
        }
    }
}
```

### Sections

| Section  | Required | What it does |
|----------|----------|--------------|
| `agent`  | yes (top level) | **Where** the pipeline, or one stage, runs: `any`, `none`, `label 'xyz'`, `docker { image '...' }`. See [agent parameters](https://www.jenkins.io/doc/book/pipeline/syntax/#agent-parameters) |
| `stages` | yes | One or more `stage` directives, e.g. Build, Test, Deploy |
| `steps`  | yes (in each stage) | The commands of a stage |
| `post`   | no | Steps that run when the pipeline or a stage ends, depending on its result |

`post` supports the conditions `always`, `changed`, `fixed`, `regression`, `aborted`, `failure`, `success`, `unstable`, `unsuccessful` and `cleanup`:

```groovy
pipeline {
    agent any
    stages {
        stage('Example') {
            steps {
                echo 'Hello World'
            }
        }
    }
    post {
        always  { echo 'I will always say Hello again!' }
        failure { echo 'Something went wrong' }
    }
}
```

### Directives

| Directive     | Where | What it does |
|---------------|-------|--------------|
| `environment` | pipeline or stage | Environment variables for all steps (or only the stage's) |
| `options`     | pipeline or stage | e.g. `timeout(...)`, `timestamps()`, `buildDiscarder(...)`, `disableConcurrentBuilds()` |
| `parameters`  | pipeline | Parameters the user gives when starting a build (`string`, `booleanParam`, `choice`, ...), read as `params.NAME` |
| `triggers`    | pipeline | Automatic starts: `cron(...)`, `pollSCM(...)`, `githubPush()` |
| `tools`       | pipeline or stage | Puts a tool configured in *Manage Jenkins → Tools* on the `PATH`. Supported: `maven`, `jdk`, `gradle` |
| `input`       | stage | Pauses and waits for a person to approve |
| `when`        | stage | Runs the stage only if a condition holds |

All of them in use: [backend/Jenkinsfile](backend/Jenkinsfile) (`parameters`, `options`, `environment`, `when`, `post`).

**tools**: the name must match the one you gave in *Manage Jenkins → Tools*:

```groovy
pipeline {
    agent any
    tools {
        maven 'maven-3.9'
    }
    stages {
        stage('Example') {
            steps {
                sh 'mvn --version'
            }
        }
    }
}
```

**input**: the stage waits for approval before it runs its agent and `when`. Parameters of the input are available as environment variables in the stage:

```groovy
pipeline {
    agent any
    stages {
        stage('Example') {
            input {
                message 'Should we continue?'
                ok 'Yes, we should.'
                submitter 'alice,bob'
                parameters {
                    string(name: 'PERSON', defaultValue: 'Mr Jenkins', description: 'Who should I say hello to?')
                }
            }
            steps {
                echo "Hello, ${PERSON}, nice to meet you."
            }
        }
    }
}
```

**when**: with more than one condition, **all** of them must be true (like `allOf`). `anyOf` stops at the first true one:

```groovy
pipeline {
    agent any
    stages {
        stage('Example Build') {
            steps {
                echo 'Hello World'
            }
        }
        stage('Example Deploy') {
            when {
                branch 'production'
                environment name: 'DEPLOY_TO', value: 'production'
            }
            steps {
                echo 'Deploying'
            }
        }
    }
}
```

> `branch` works only in **Multibranch** jobs. In a plain Pipeline job `BRANCH_NAME` is not set and the stage is always skipped.

### Sequential and parallel stages

A stage can contain its own `stages` (run one after the other) or `parallel` (run at the same time). `failFast true` aborts the other parallel branches as soon as one fails:

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'This stage runs first'
            }
        }
        stage('Checks') {
            failFast true
            parallel {
                stage('Unit tests') {
                    steps { echo 'unit tests' }
                }
                stage('Lint') {
                    steps { echo 'lint' }
                }
                stage('Integration') {
                    stages {
                        stage('Start DB')  { steps { echo 'start db' } }
                        stage('Run tests') { steps { echo 'run tests' } }
                    }
                }
            }
        }
    }
}
```

The Jenkinsfiles of this repo use nested `stages` to run Build, Test and Package in one container (`stage('Build & Test')`).

### Matrix

Runs the same stages for every combination of the axes (here 2 × 3 = 6 runs, in parallel):

```groovy
pipeline {
    agent any
    stages {
        stage('Test') {
            matrix {
                axes {
                    axis {
                        name 'PLATFORM'
                        values 'linux', 'windows'
                    }
                    axis {
                        name 'BROWSER'
                        values 'chrome', 'firefox', 'safari'
                    }
                }
                excludes {
                    exclude {
                        axis { name 'PLATFORM'; values 'linux' }
                        axis { name 'BROWSER';  values 'safari' }
                    }
                }
                stages {
                    stage('Run') {
                        steps {
                            echo "Testing ${BROWSER} on ${PLATFORM}"
                        }
                    }
                }
            }
        }
    }
}
```

### The `script` step

Runs a block of Scripted Pipeline (plain Groovy) inside Declarative Pipeline: variables, loops, `if`. Use it as an escape hatch for small things; move larger code to a [Shared Library](https://www.jenkins.io/doc/book/pipeline/shared-libraries/).

```groovy
steps {
    script {
        def browsers = ['chrome', 'firefox']
        for (b in browsers) {
            echo "Testing the ${b} browser"
        }
    }
}
```

### Shell steps

- `sh 'one command'`, or `sh '''...'''` for several lines.
- In **single** quotes, `$VAR` is expanded by the **shell**; in **double** quotes, `${VAR}` is replaced by **Groovy** before the shell sees it. Never put secrets in double-quoted strings.
- `sh` runs `/bin/sh`, which on Ubuntu is **dash**: `source` does not exist there. Use `. venv/bin/activate` instead of `source venv/bin/activate`, or start the script with `#!/bin/bash`. (Changing *Manage Jenkins → System → Shell executable* to `/bin/bash` also works, but then the Jenkinsfile depends on a server setting.)
- `sh(script: '...', returnStdout: true).trim()` returns the output of the command, e.g. the git commit in the `Docker build` stage of this repo.

Example for a Python project:

```groovy
stage('Test') {
    steps {
        sh '''
            python3 -m venv venv
            . venv/bin/activate
            pip install -r requirements.txt
            python manage.py test
        '''
    }
}
```

### Running another job

```groovy
stage('Run the ansible pipeline') {
    steps {
        build job: 'ansible', wait: true,
              parameters: [string(name: 'TARGET', value: 'staging')]
    }
}
```

`wait: false` starts the other job without waiting for it to finish.

## 5. GitHub integration

### Start a build on every push (webhook)

1. In the job: *Triggers* → tick **GitHub hook trigger for GITScm polling** (or `triggers { githubPush() }` in the Jenkinsfile; the job must be run once by hand for it to take effect).
2. In GitHub: repository → *Settings → Webhooks → Add webhook*
   - *Payload URL*: `http://<JENKINS-URL>/github-webhook/` (the trailing `/` is required)
   - *Content type*: `application/json`, event: *Just the push event*

GitHub must be able to reach Jenkins, so this does not work with `localhost` or a private IP. For a local Jenkins use *Poll SCM* (`triggers { pollSCM('H/5 * * * *') }`) instead.

### Private repositories over SSH

1. Create a key pair **as the `jenkins` user**:
   ```bash
   sudo -iu jenkins
   ssh-keygen -t ed25519 -C jenkins -f ~/.ssh/id_ed25519 -N ''
   cat ~/.ssh/id_ed25519.pub
   ```
2. Add the **public** key in GitHub as a *Deploy key* of the repository (*Settings → Deploy keys*, read-only is enough), or under your account's *SSH keys*.
3. Add the **private** key in Jenkins: *Manage Jenkins → Credentials → (global) → Add Credentials → SSH Username with private key*, username `git`. Choose this credential in the job's SCM settings and use the `git@github.com:<owner>/<repo>.git` URL.
4. **Host key verification**: Jenkins refuses to connect to a host it does not know (`No ECDSA host key is known for github.com`). Either:
   - *Manage Jenkins → Security → Git Host Key Verification Configuration* → **Accept first connection** (fine for a lab), or
   - keep *Known hosts file* and add GitHub's keys once:
     ```bash
     sudo -iu jenkins sh -c 'ssh-keyscan github.com >> ~/.ssh/known_hosts'
     ```

For HTTPS instead of SSH, add a credential of kind *Username with password* with your GitHub username and a personal access token as the password.

## 6. Deploying with SSH and Ansible

### SSH Agent plugin

Store the private key of the target server as an *SSH Username with private key* credential (e.g. id `deploy-ssh`). Inside `sshagent` the key is available to `ssh`, `scp` and `ansible`, without being written to disk:

```groovy
stage('Deploy') {
    steps {
        sshagent(credentials: ['deploy-ssh']) {
            sh 'ssh -o StrictHostKeyChecking=accept-new deploy@<SERVER-IP> "uname -a"'
        }
    }
}
```

`StrictHostKeyChecking=accept-new` trusts the server the first time and then checks it; `=no` would never check.

### Ansible

Install Ansible on the Jenkins machine (`sudo apt install ansible`) and the *Ansible* plugin. Then either call it from `sh` inside `sshagent`, or use the plugin step:

```groovy
stage('Deploy') {
    steps {
        ansiblePlaybook(
            playbook: 'ansible/playbooks/deploy.yml',
            inventory: 'ansible/hosts.yml',
            credentialsId: 'deploy-ssh',
            limit: 'production')
    }
}
```

Keep the playbooks in the repository and use paths **relative to the workspace**, not paths into another job's workspace (`/var/lib/jenkins/workspace/<other-job>/...`): that workspace may be empty, out of date or deleted.

If the playbook itself has to `git clone` from the server using the key of Jenkins, enable agent forwarding in `ansible.cfg`:

```ini
[defaults]
inventory = ./hosts.yml
host_key_checking = False

[ssh_connection]
ssh_args = -o ForwardAgent=yes -o ControlMaster=auto -o ControlPersist=60s
```

or in `~/.ssh/config` of the `jenkins` user:

```
Host <HOST-IP>
  ForwardAgent yes
```

## 7. Email notifications (SendGrid)

1. *Manage Jenkins → System → Jenkins Location*: set **System Admin e-mail address**. Use an address you verify as a *Sender* in SendGrid (<https://www.twilio.com/docs/sendgrid/ui/sending-email/sender-verification>), otherwise SendGrid rejects the mail.
2. Create an API key in SendGrid (*Settings → API Keys*, permission *Mail Send*).
3. *Manage Jenkins → System → E-mail Notification*:
   - SMTP server `smtp.sendgrid.net`, port `587`, **Use TLS**
   - *Use SMTP Authentication*: username `apikey` (literally), password: the API key
   - *Test configuration by sending test e-mail* to check.
4. In the pipeline:
   ```groovy
   post {
       failure {
           mail to: 'team@example.com',
                subject: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "See ${env.BUILD_URL}"
       }
   }
   ```

More: <https://medium.com/@perezmark.tomcat/how-to-configure-email-notification-in-jenkins-pipeline-using-the-mailer-plugin-2e134e356134>

## 8. Administration

### Change the Jenkins URL (new IP or hostname)

*Manage Jenkins → System → Jenkins Location → Jenkins URL*. If you cannot open the UI, edit the file `jenkins.model.JenkinsLocationConfiguration.xml` in the Jenkins home (`/var/lib/jenkins`):

```xml
<jenkinsUrl>http://<NEW-IP>:8080/</jenkinsUrl>
```

and restart:

```bash
sudo systemctl restart jenkins
```

### Reset the admin password

<https://www.jenkins.io/doc/book/system-administration/admin-password-reset-instructions/>

### See the files of a build

*Workspace* is shown in a Pipeline job only per build: open a build → *Workspaces* (left menu) → choose the node. The files are also on disk in `/var/lib/jenkins/workspace/<job-name>`.

### Disk space

- Every `docker build` leaves images and build cache behind. The pipelines of this repo remove their own tagged image in `post { always { ... } }`; clean the rest from time to time:
  ```bash
  sudo -u jenkins docker system prune -af    # unused images, containers, networks, build cache
  ```
- Keep only the last builds of each job: `options { buildDiscarder(logRotator(numToKeepStr: '10')) }` (used in this repo), or a default for all jobs with the [Build Discarder](https://plugins.jenkins.io/build-discarder/) plugin.

## 9. Editor support and linting

**Validate a Jenkinsfile against your Jenkins** before committing. Create an API token (your user → *Security → API Token*) and run:

```bash
curl -s -X POST --user <user>:<api-token> \
  -F "jenkinsfile=<backend/Jenkinsfile" \
  http://<JENKINS-URL>/pipeline-model-converter/validate
# Jenkinsfile successfully validated.
```

In VS Code, the extension *Jenkins Pipeline Linter Connector* does the same from the editor. Settings:

```
jenkins.pipeline.linter.connector.url   = http://<JENKINS-URL>/pipeline-model-converter/validate
jenkins.pipeline.linter.connector.user  = <username>
jenkins.pipeline.linter.connector.pass  = <api-token>
```

Guide: <https://dev.to/nicoavila/how-to-validate-your-jenkinsfile-locally-before-committing-334l>

**Offline lint / format** of Groovy and Jenkinsfiles: [npm-groovy-lint](https://www.npmjs.com/package/npm-groovy-lint)

```bash
npx npm-groovy-lint backend/Jenkinsfile
```

**IntelliJ IDEA**: map `Jenkinsfile` to the Groovy file type for syntax highlighting: <https://stackoverflow.com/questions/47796757/jenkinsfile-syntax-highlighting-in-java-project-using-intellij-idea>

**Handy CLI tools on the Jenkins machine**, for reading JSON/YAML in `sh` steps:

```bash
sudo apt install jq
sudo snap install yq     # yq v4 (mikefarah). The old v3 has a different syntax
```

## 10. Links

- Installing Jenkins on Linux: <https://www.jenkins.io/doc/book/installing/linux/>
- Pipeline syntax: <https://www.jenkins.io/doc/book/pipeline/syntax/>
- Pipeline steps reference: <https://www.jenkins.io/doc/pipeline/steps/>
- Integrating GitHub with Jenkins: <https://www.blazemeter.com/blog/how-to-integrate-your-github-repository-to-your-jenkins-project>
- SSH Agent plugin: <https://plugins.jenkins.io/ssh-agent/>
- Ansible in a Jenkins pipeline with Ansible Vault secrets: <http://www.inanzzz.com/index.php/post/jme8/using-ansible-in-jenkins-pipeline-to-deploy-application-secrets-encrypted-with-ansible-vault>
- Pushing the images of this repo to ghcr.io from Jenkins: [ContainerRegistry.md](ContainerRegistry.md#6-pushing-from-jenkins)

**Project Overview**



This project demonstrates a CI/CD workflow that retrieves application code from GitHub, builds a Docker image, pushes the image to Docker Hub, and deploys the container on a local Ubuntu machine using Jenkins.



**Tools and Technologies**



| Technology | Purpose |
| --- | --- |
| GitHub | Source code repository |
| Jenkins | CI/CD automation |
| Docker | Containerization |
| Docker Hub | Container image registry |
| Ubuntu | Local deployment server |
| Node.js | Sample application |



**Project Architecture**


```text
Developer
   |
   v
GitHub Repository
   |
   v
Jenkins Pipeline
   |
   v
Build Docker Image
   |
   v
Push Image to Docker Hub
   |
   v
Pull Image on Ubuntu
   |
   v
Deploy Docker Container
   |
   v
Node.js Application
```

**Setup**


### Step 1: Install Java

Jenkins currently requires Java 21 or newer. Use the [official Jenkins installation guide](https://www.jenkins.io/doc/book/installing/linux/) for supported versions.

**Update packages:**

```bash
sudo apt update
```

**Install Java:**

```bash
sudo apt install fontconfig openjdk-21-jre -y
```

**Verify Java:**

```bash
java -version
```

### Step 2: Install Jenkins

**Add the current Jenkins LTS repository signing key:**

```bash
sudo mkdir -p /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
```

**Add the Jenkins repository:**

```bash
echo 'deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/' | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
```

**Install Jenkins:**

```bash
sudo apt update
```

```bash
sudo apt install jenkins -y
```

**Enable and start Jenkins:**

```bash
sudo systemctl enable jenkins
```

```bash
sudo systemctl start jenkins
```

**Verify status:**

```bash
sudo systemctl status jenkins
```

**Get the initial administrator password (keep it private):**

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

**Access Jenkins locally:**

```text
http://localhost:8080
```

### Step 3: Install Docker

For a new setup, follow the [official Docker Engine installation guide for Ubuntu](https://docs.docker.com/engine/install/ubuntu/). The Ubuntu `docker.io` package is a distribution-provided alternative, not the same package as Docker's official `docker-ce` installation. Avoid mixing installation methods.

**If using Ubuntu's `docker.io` package:**

```bash
sudo apt install docker.io -y
```

**Enable Docker:**

```bash
sudo systemctl enable docker
```

**Start Docker:**

```bash
sudo systemctl start docker
```

**Verify:**

```bash
docker --version
```

### Step 4: Give Jenkins Access to Docker

**Security warning:** Membership in the `docker` group grants root-level privileges. Use this approach only on a trusted local learning machine, or use a dedicated isolated Jenkins build agent.

**Add the Jenkins service account to the Docker group:**

```bash
sudo usermod -aG docker jenkins
```

**Restart Jenkins so the new group membership is applied:**

```bash
sudo systemctl restart jenkins
```

**Verify group membership:**

```bash
id jenkins
```

Look for `docker` in the listed groups. The Jenkins agent that actually runs the pipeline must have Docker access.

### Step 5: Install Jenkins Plugins

From **Manage Jenkins → Plugins**, install the plugins needed for your pipeline:

- Pipeline
- Git
- Credentials Binding
- Docker Pipeline (if using Docker Pipeline-specific steps in your Jenkinsfile)

### Step 6: Add Docker Hub Credentials

In **Manage Jenkins → Credentials**, add a credential:

| Field | Value |
| --- | --- |
| Kind | Username with password |
| Username | Your Docker Hub username |
| Password | Docker Hub access token (recommended) |
| ID | `dockerhub` |

> Never put Docker Hub passwords or tokens directly into your Jenkinsfile or GitHub repository.

### Step 7: Create a Jenkins Pipeline Job

1. Open the Jenkins dashboard.
2. Click **New Item**.
3. Enter **NodeJS-CICD**.
4. Select **Pipeline** and click **OK**.
5. Under **Pipeline**, choose **Pipeline script from SCM**.
6. Choose **Git** and enter your GitHub repository URL.
7. Set the correct branch (for example, `*/main`).
8. Set **Script Path** to `Jenkinsfile` and save.

**GitHub repository:** [SakshiChaugule04/nodejs-app](https://github.com/SakshiChaugule04/nodejs-app)

### Step 8: Execute the Pipeline

Open **NodeJS-CICD** and click **Build Now**.

**Intended pipeline flow:**

```text
GitHub Checkout
      |
      v
Docker Build
      |
      v
Docker Login
      |
      v
Docker Push
      |
      v
Docker Pull
      |
      v
Deploy Container
      |
      v
Application Live
```

> These stages describe the intended workflow. They must be implemented in your actual `Jenkinsfile`; this README alone does not configure them.

---

## Verification

**Check running containers:**

```bash
docker ps
```

**Check Docker images:**

```bash
docker images
```

**Open the application:**

```text
http://localhost:3000
```

**Expected application response (if configured in your Node.js app):**

```text
DevOps CI/CD Project Working
```

> The application must listen on port 3000, and the container must publish that port to the Ubuntu host. This expected output is not proof of a completed deployment.

## Project Screenshots

After running the project, add your own screenshots to a `screenshots/` folder and uncomment these lines:

<!-- ![Jenkins Pipeline](screenshots/jenkins-pipeline.png) -->
<!-- ![Docker Hub Image](screenshots/docker-hub.png) -->
<!-- ![Running Application](screenshots/application.png) -->

Suggested screenshots: Jenkins dashboard, successful pipeline, Docker Hub image, running Docker container, and Node.js application.

## Security Notes

- Use a Docker Hub access token stored in Jenkins Credentials.
- Restrict Jenkins access and avoid publishing it openly on the internet.
- Do not include credentials in screenshots or commits.
- Avoid granting Docker daemon access to untrusted users or jobs.



## Author

**Sakshi Chaugule**  
GitHub: [@SakshiChaugule04](https://github.com/SakshiChaugule04)








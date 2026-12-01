# TaskTrack App

## About the Project

TaskTrack is a simple web application that helps users manage their daily tasks. Users can add tasks, mark them as completed, and delete tasks.

I built this project using Python and Flask, and used Docker to run the application inside a container.

## Technologies Used

- Python
- Flask
- HTML and CSS
- Docker
- Git and GitHub

## Project Structure

```text
TaskTrack-App/
├── .github/
│   └── workflows/
│       └── ci.yml
├── docs/
│   ├── screenshots/
│   └── notes.md
├── src/
│   ├── app.py
│   └── templates/
│       └── index.html
├── .dockerignore
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── Makefile
├── README.md
└── requirements.txt
```

## How to Run the Project

Make sure Docker Desktop is running before starting the application.

Build the Docker image:

```bash
docker build -t tasktrack-app .
```

Run the container:

```powershell
docker run -d -p 5000:5000 `
  --name tasktrack-container `
  tasktrack-app
```

Open the application in your browser:

http://localhost:5000

## Screenshots

The following screenshots show the application and Docker setup.

### 1. Project Working

![Project Working](docs/screenshots/project-working.png)

### 2. Docker Build

![Docker Build](docs/screenshots/docker-build-success.png)

### 3. Docker Container Running

![Docker Container Running](docs/screenshots/container-running.png)

### 4. Docker Project

![Docker Project](docs/screenshots/docker-project-working.png)

### 5. GitHub Commits

![GitHub Commits](docs/screenshots/github-commits.png)
### 6. GitHub Commits History

![GitHub Commits History](docs/screenshots/github-commits-history.png)
## How to Stop the Container

To stop the running container, use:

```bash
docker stop tasktrack-container
```

## How to Clean Up

To remove the stopped container, use:

```bash
docker rm tasktrack-container
```

To remove the Docker image, use:

```bash
docker rmi tasktrack-app
```

## Application Testing

After starting the container, open the following URL in your browser:

http://localhost:5000

The application can be tested by performing the following actions:

- Add a new task.
- Mark a task as completed.
- Delete a task.

These tests help verify that the main application features are working correctly.

## Configuration

- Application port: 5000
- Docker port mapping: 5000:5000
- Container name: tasktrack-container
- Docker image name: tasktrack-app

## Docker Compose

Docker Compose makes it easier to build and run the application using a single command.

Build and start the application:

```bash
docker compose up --build -d
```

Check the running container:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs
```

Stop the application:

```bash
docker compose down
```

## Healthcheck

The Dockerfile includes a HEALTHCHECK instruction to automatically monitor the application.

Docker checks the application every 30 seconds to make sure it is responding.

To check the container health status, use:

```bash
docker ps
```

A healthy application displays the status:

```text
Up (healthy)
```

## Makefile

The project includes a Makefile to simplify common Docker commands.

The following commands are available:

| Command | Description |
|---|---|
| `make up` | Build and start the application |
| `make down` | Stop and remove containers |
| `make build` | Build the Docker image |
| `make logs` | Display application logs |
| `make ps` | Display container status |
| `make clean` | Stop containers and remove the local image |

GNU Make must be installed to use these commands.

## GitHub Actions CI

The project uses GitHub Actions for Continuous Integration (CI).

The workflow is triggered automatically when changes are pushed to the main branch or when a pull request targets main.

The workflow performs the following steps:

1. Checks out the repository.
2. Validates the Docker Compose configuration.
3. Builds the Docker image.

A successful workflow run confirms that the Docker configuration is valid and the image can be built.

## Additional Screenshots

### 7. Healthcheck Status

![Healthcheck Healthy](docs/screenshots/healthcheck-healthy.png)

### 8. Makefile Execution

![Makefile Success](docs/screenshots/makefile-up-success.png)

### 9. GitHub Actions CI

![GitHub Actions Success](docs/screenshots/github-actions-success.png)


---

# Assignment 3 – Deploying to a VPS (Production Deployment)

In this assignment, the TaskTrack App from Assignment 2 was deployed to a remote Linux server and run inside Docker, simulating a real production deployment.

## Production URL

**Live URL:** https://6b0e9d29cf0b28df1f8bb141-3edbe6.node-eu-11b2.iximiuz.com

> **Note:** The server is an iximiuz Labs playground, which is a temporary VM. The link only works while the playground is running, so the screenshots below are the proof of the deployment.

## VPS Provider and Plan

| Item | Details |
|------|---------|
| Provider | [iximiuz Labs](https://labs.iximiuz.com) (recommended by the instructor) |
| Server type | Ubuntu 26.04 Playground (Linux VM) |
| Resources | 4 vCPU, 10 GiB RAM |
| Region | Europe |
| Plan | Free plan (1 hour session) |
| Access | Web-based terminal in the browser |

> ClawCloud Run (the provider suggested in the assignment) shut down in May 2026, so iximiuz Labs was used instead.

## How to Deploy TaskTrack on a VPS

### 1. Check if Git and Docker are installed
```bash
git --version
docker --version
docker compose version
```

### 2. Install Docker (if it is not installed)
```bash
sudo apt-get update
sudo apt-get install -y docker.io docker-compose-v2
sudo systemctl start docker
```

### 3. Clone the repository
```bash
git clone https://github.com/aseelrami333-dotcom/TaskTrack-App.git
cd TaskTrack-App
```

### 4. Build and run the container
```bash
sudo docker compose up --build -d
```

### 5. Verify the deployment
```bash
sudo docker ps
curl http://localhost:5000
```
The container status should show `Up (healthy)` and port `5000` should be mapped.

### 6. Make the app accessible from the internet
On iximiuz Labs, open **Expose HTTP(S) Ports**, enter port `5000`, enable **Public**, and click **Expose**. This generates the public Production URL.

On a regular VPS, the app is available at:
```
http://<SERVER_IP>:5000
```
(Port `5000` must be allowed in the server firewall.)

### 7. Stop the application
```bash
sudo docker compose down
```

## Deployment Screenshots

### 1. VPS Ready
![VPS Ready](docs/screenshots/assignment3/01-vps-ready.png)

### 2. Docker Not Installed Initially
![Docker Not Found](docs/screenshots/assignment3/02-docker-not-found.png)

### 3. Git and Docker Installation Verification
![Git and Docker Installed](docs/screenshots/assignment3/03-git-docker-installed.png)

### 4. Cloning the Repository
![Git Clone](docs/screenshots/assignment3/04-git-clone.png)

### 5. Docker Build Process
![Docker Build](docs/screenshots/assignment3/05-docker-build.png)

### 6. Running Container
![Container Running](docs/screenshots/assignment3/06-container-running.png)

### 7. Exposing Port 5000 to Get the Production URL
![Production URL](docs/screenshots/assignment3/07-production-url.png)

### 8. Project Working on the VPS
![Project in Browser](docs/screenshots/assignment3/08-project-in-browser.png)

## Deployment Notes

The challenges I faced during deployment and how I solved them are documented in [docs/notes.md](docs/notes.md).




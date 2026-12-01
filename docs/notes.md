# Technical Notes

 ## 1. Biggest Docker Challenge

One of the main challenges was making sure that the application worked correctly inside the Docker container. I needed to build the image, run the container, and make the application accessible through the browser.

I solved this by building the Docker image, running the container with the correct port mapping, and checking its status using `docker ps`. I also tested the application through `http://localhost:5000` to make sure it was working correctly.

 ## 2. Most Important Git/GitHub Lesson

The most important lesson I learned was how to manage a project using Git and GitHub. I learned how to initialize a repository, track files, create commits with meaningful messages, connect a local project to a remote repository, and push changes to GitHub.

This helped me understand how developers organize their work and keep track of project changes.

---

# Assignment 3 – VPS Deployment Notes

## Challenges I Faced and How I Solved Them

### 1. The recommended VPS provider was not available
The assignment recommended ClawCloud Run (run.claw.cloud). When I opened the link, the browser showed `DNS_PROBE_FINISHED_NXDOMAIN`. After searching, I found that ClawCloud Run had shut down its service in May 2026.
**Solution:** I used **iximiuz Labs** (Ubuntu 26.04 Playground) instead, as recommended by the instructor. It gives a real Linux VM with a web-based terminal.

### 2. Docker was not installed on the server
Running `docker --version` returned `docker: command not found`. Git was already installed (`git version 2.53.0`).
**Solution:** I installed Docker and Docker Compose using the package manager:
`sudo apt-get update` and `sudo apt-get install -y docker.io docker-compose-v2`.

### 3. Docker was installed but not running
During installation, the output showed `policy-rc.d denied execution of start`, which means the Docker service was installed but not started.
**Solution:** I started it manually with `sudo systemctl start docker`, then checked that it was working with `sudo docker ps`.

### 4. Permission to use Docker without sudo
The command `newgrp docker` was not found, so my user could not run Docker commands directly.
**Solution:** I used `sudo` before every Docker command (for example, `sudo docker compose up --build -d`).

### 5. Cloning the repository twice
I accidentally ran `git clone` a second time and got the error `destination path 'TaskTrack-App' already exists`.
**Solution:** This was not a real problem. The first clone had already worked, so I just entered the folder with `cd TaskTrack-App`.

### 6. Accessing the app from the browser
The app was running inside the VM on port 5000, but `localhost:5000` only works from inside the server.
**Solution:** I tested it from inside the server with `curl http://localhost:5000`, then used the **Expose HTTP(S) Ports** feature in iximiuz Labs to publish port 5000 and get a public URL.

### 7. Limited session time
The free plan gives a playground session of only **1 hour**, and the VM is deleted after that.
**Solution:** I prepared all the commands before starting, worked step by step, and took the screenshots during the process so I would not need to repeat anything.

## What I Learned
- How to access and work on a remote Linux server through a terminal.
- How to check for and install software on Ubuntu using `apt-get`.
- How to start system services using `systemctl`.
- How to deploy a Dockerized project on a server using `git clone` and `docker compose`.
- How to check that a container is healthy and reachable (`docker ps`, `curl`).
- The difference between `localhost` inside a server and a public URL that can be accessed from the internet.
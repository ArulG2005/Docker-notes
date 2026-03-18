# Installing Docker

## Overview

Docker runs on Windows, macOS, and Linux. This guide covers installation on all three platforms.

---

## Installing on Windows

### Requirements
- Windows 10 (build 19041 or later) or Windows 11
- 64-bit processor with hardware virtualization enabled
- At least 4 GB RAM

### Step-by-Step

1. **Download Docker Desktop**
   Go to [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop) and click "Download for Windows."

2. **Run the Installer**
   Double-click the downloaded `.exe` file and follow the prompts.

3. **Choose Backend**
   During installation, you'll be asked to use **WSL 2** (Windows Subsystem for Linux) — select this option. It's faster and more reliable than the Hyper-V backend.

4. **Enable WSL 2 (if not already enabled)**
   Open PowerShell **as Administrator** and run:
   ```powershell
   wsl --install
   ```
   Restart your computer after this.

5. **Start Docker Desktop**
   After installation, launch Docker Desktop from the Start menu. Wait for the Docker icon in the system tray to show "Docker Desktop is running."

6. **Verify Installation**
   Open a terminal (PowerShell, Command Prompt, or Git Bash) and run:
   ```bash
   docker --version
   ```
   You should see something like:
   ```
   Docker version 24.0.7, build afdd53b
   ```

---

## Installing on macOS

### Requirements
- macOS 12 (Monterey) or later
- Apple Silicon (M1/M2/M3) or Intel chip
- At least 4 GB RAM

### Step-by-Step

1. **Download Docker Desktop**
   Go to [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop) and choose the version for your chip (Apple Silicon or Intel).

2. **Install**
   Open the downloaded `.dmg` file and drag Docker to your Applications folder.

3. **Start Docker Desktop**
   Open Docker from Applications. You'll see a Docker icon in the top menu bar.

4. **Verify Installation**
   ```bash
   docker --version
   ```

---

## Installing on Linux (Ubuntu/Debian)

### Step-by-Step

1. **Remove old versions** (if any)
   ```bash
   sudo apt remove docker docker-engine docker.io containerd runc
   ```

2. **Update package index and install prerequisites**
   ```bash
   sudo apt update
   sudo apt install ca-certificates curl gnupg
   ```

3. **Add Docker's official GPG key**
   ```bash
   sudo install -m 0755 -d /etc/apt/keyrings
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
   sudo chmod a+r /etc/apt/keyrings/docker.gpg
   ```

4. **Add the Docker repository**
   ```bash
   echo \
     "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
     $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
     sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
   ```

5. **Install Docker Engine**
   ```bash
   sudo apt update
   sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
   ```

6. **Run Docker without sudo** (recommended)
   ```bash
   sudo usermod -aG docker $USER
   ```
   Log out and log back in for this to take effect.

7. **Verify Installation**
   ```bash
   docker --version
   ```

---

## Installing on Linux (CentOS/RHEL/Fedora)

```bash
# Remove old versions
sudo yum remove docker docker-client docker-client-latest docker-common

# Install prerequisites
sudo yum install -y yum-utils

# Add Docker repo
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

# Install Docker
sudo yum install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Start Docker
sudo systemctl start docker
sudo systemctl enable docker

# Run without sudo
sudo usermod -aG docker $USER
```

---

## Verify Everything Works

Run this command to test your Docker installation:

```bash
docker run hello-world
```

You should see output like:

```
Hello from Docker!
This message shows that your installation appears to be working correctly.
...
```

What just happened:
1. Docker looked for the `hello-world` image on your machine — didn't find it.
2. Downloaded (pulled) the image from Docker Hub.
3. Created a container from that image.
4. The container ran, printed the message, and exited.

---

## Useful Post-Installation Commands

```bash
# Check Docker version (detailed)
docker version

# Check system-wide Docker info
docker info

# Check if Docker daemon is running
docker ps
```

---

## Docker Desktop vs Docker Engine

| Feature | Docker Desktop | Docker Engine |
|---------|---------------|---------------|
| Platform | Windows, macOS | Linux only |
| Includes | GUI + CLI + Compose + Kubernetes | CLI + Daemon only |
| License | Free for personal/small business | Free and open-source |
| Best for | Development on desktop | Servers and production |

> **Note:** On Linux, you can install either Docker Desktop (with GUI) or just Docker Engine (CLI only). For servers, Docker Engine is the standard choice.

---

## Troubleshooting Common Installation Issues

### "docker: command not found"
- Docker is not installed or not in your PATH.
- On Linux, make sure you installed `docker-ce-cli`.
- On Windows/Mac, make sure Docker Desktop is running.

### "Cannot connect to the Docker daemon"
```bash
# Linux: Start the Docker service
sudo systemctl start docker

# Windows/Mac: Start Docker Desktop application
```

### "Permission denied" on Linux
```bash
# Add yourself to the docker group
sudo usermod -aG docker $USER
# Then log out and log back in
```

### WSL 2 Issues on Windows
```powershell
# Update WSL
wsl --update

# Set WSL 2 as default
wsl --set-default-version 2
```

---

**Next:** [Docker Images →](03-docker-images.md)

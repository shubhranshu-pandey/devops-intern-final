![CI](https://github.com/shubhranshu-pandey/devops-intern-final/actions/workflows/ci.yml/badge.svg)

# DevOps Internship Final Project

**Name:** Shubhranshu Pandey  
**Date:** 07-Oct-2025

---

## Project Overview

This project demonstrates a small but realistic **DevOps workflow** using open-source tools. The workflow includes:

- Linux scripting basics
- Docker containerization
- CI/CD with GitHub Actions
- Nomad job deployment
- Monitoring with Grafana Loki

Each step produces real output for the next, simulating a complete DevOps pipeline.

---

## Step-by-step instructions

### Prerequisites

- Git and Python 3
- Bash (Linux or macOS)
- Docker running locally
- A Nomad client and cluster for the deployment exercise

### 1. Clone and run

```bash
git clone https://github.com/shubhranshu-pandey/devops-intern-final.git
cd devops-intern-final
python3 hello.py
```

Expected output: `Hello, DevOps!`

### 2. Linux scripting

From the repository root:

```bash
bash scripts/sysinfo.sh
```

Displays the current user, date and disk usage.

### 3. Docker containerization

```bash
docker build -t hello-devops .
docker run --name hello-devops hello-devops
docker logs hello-devops
docker rm hello-devops
```

The Python program prints once and exits. Keeping the named container until after reading its logs makes the log inspection reproducible.

### 4. CI with GitHub Actions

The [CI workflow](.github/workflows/ci.yml) executes `hello.py` in a clean Python environment on pushes to `main`.

### 5. Nomad deployment

With Nomad running and the `hello-devops:latest` image available on the Docker-enabled Nomad client:

```bash
nomad job run nomad/hello.nomad
nomad job status hello
```

The included job demonstrates container scheduling. The sample application exits immediately and is not a long-running web service.

### 6. Logging with Grafana Loki

[Monitoring notes](monitoring/loki_setup.txt) describe the Loki and Grafana exercise. To query container logs in Loki, configure a log collector to forward Docker logs and attach a matching label, then configure Grafana to reach Loki over a shared network. The collector configuration is not included in this repository.

For the standalone example, use the `docker logs` command in step 3.

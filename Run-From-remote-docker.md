# Connect Windows Workstation to Docker on UbuntuHost

This guide shows how to use **Docker on Windows** to connect to a **remote Ubuntu Docker daemon**.

---

## 1. Enable Remote Docker Access on Ubuntu

On the Ubuntu host, edit the Docker service configuration:

```bash
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo nano /etc/systemd/system/docker.service.d/override.conf
```

Add the following:
```ini
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd -H unix:///var/run/docker.sock -H tcp://0.0.0.0:2375
```

Reload and restart Docker:
```bash
sudo systemctl daemon-reload
sudo systemctl restart docker
sudo systemctl status docker
```

> ⚠️ Port **2375** is **unencrypted and unauthenticated** — use only on a trusted private network.

---

## 2. Check Docker on Ubuntu

Verify Docker is listening:
```bash
sudo netstat -tuln | grep 2375
```
or:
```bash
curl http://localhost:2375/version
```

---

## 3. Configure Windows to Use Ubuntu Docker

On Windows PowerShell:

```powershell
docker context create ubuntu-docker --docker "host=tcp://192.168.10.22:2375"
docker context use ubuntu-docker
```

Confirm connection:
```powershell
docker info
```

You should see:
```
Operating System: Ubuntu 24.04 LTS
Name: ubuntu-host
```

---

## 4. (Optional) Make Ubuntu Docker the Default

Add this line to your PowerShell profile:

```powershell
docker context use ubuntu-docker
```

To edit your profile:
```powershell
notepad $PROFILE
```

---

## 5. Use Supabase or Other Tools

Once the context is active, commands like:
```powershell
supabase start
docker ps
```
will run on your **Ubuntu Docker host** instead of Docker Desktop.

---

### Summary

| Step | Action | Command |
|------|---------|----------|
| 1 | Enable TCP Docker socket | `-H tcp://0.0.0.0:2375` |
| 2 | Create context in Windows | `docker context create ubuntu-docker` |
| 3 | Use Ubuntu context | `docker context use ubuntu-docker` |
| 4 | Verify connection | `docker info` |
| 5 | Run Supabase locally | `supabase start` |

---

**Author:** G. LaMar Kirby  
**Date:** 2025-10-06  
**File:** `Connect-Windows-To-Ubuntu-Docker.md`

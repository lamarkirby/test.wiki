
# 🐳 Docker Remote Deployment Guide (Ubuntu Host)

This guide sets up secure SSH-based Docker context for remote management of containers on an Ubuntu host from your Windows machine.

---

## 🔹 1. Generate SSH Keys (Windows PowerShell)

Run this in **PowerShell (as Administrator)**:

```powershell
ssh-keygen -t ed25519 -C "docker-ubuntu"
```
When prompted for file location, press **Enter** to accept the default.

If it hangs, press **Enter again** or open a new PowerShell window and re-run the command.

---

## 🔹 2. Copy Public Key to Ubuntu Host

Replace `192.168.10.22` and `lkirby` with your server details:

```powershell
scp $env:USERPROFILE\.ssh\id_ed25519.pub lkirby@192.168.10.22:~/.ssh/authorized_keys
```

Enter your Ubuntu password when prompted.

---

## 🔹 3. Verify SSH Access

Test passwordless login:

```powershell
ssh lkirby@192.168.10.22
```

If it logs in without a password, success 🎉

---

## 🔹 4. Create Docker Context

```powershell
docker context create ubuntu-host --docker "host=ssh://lkirby@192.168.10.22"
```

---

## 🔹 5. Switch Context

```powershell
docker context use ubuntu-host
```

Verify:
```powershell
docker ps
```
You should see your remote containers (e.g., Technitium, Jellyfin, MongoDB, RabbitMQ).

---

## 🔹 6. (Optional) Set as Default Context

```powershell
docker context use ubuntu-host
```

This makes future Docker commands automatically run on your Ubuntu host.

---

## ✅ Example Output

```
CONTAINER ID   IMAGE                          COMMAND                  CREATED        STATUS                    PORTS                                                                                                          NAMES
ec37590d1336   technitium/dns-server:latest   "/usr/bin/dotnet /op…"   2 weeks ago    Up 18 minutes             192.168.10.22:53->53/tcp, 0.0.0.0:5380->5380/tcp   technitium-dns
84e5fcb5bca2   jellyfin/jellyfin              "/jellyfin/jellyfin"     4 months ago   Up 18 minutes (healthy)   0.0.0.0:8096->8096/tcp                             jellyfin
184064beaa64   mongo                          "docker-entrypoint.s…"   5 months ago   Up 18 minutes             0.0.0.0:27017->27017/tcp                            mongo
087a52493bce   rabbitmq:3-management          "docker-entrypoint.s…"   7 months ago   Up 18 minutes             0.0.0.0:15672->15672/tcp                            rabbitmq
```

---

## 🧰 Troubleshooting

- If `ssh-keygen` hangs → open a new PowerShell and re-run.
- If `scp` fails → ensure `~/.ssh` exists on Ubuntu:  
  ```bash
  mkdir -p ~/.ssh && chmod 700 ~/.ssh
  ```
- If Docker fails to connect → try:  
  ```powershell
  docker context rm ubuntu-host
  docker context create ubuntu-host --docker "host=ssh://lkirby@192.168.10.22"
  ```

---

**Now you can manage your Ubuntu-hosted containers remotely with full Docker CLI access! 🚀**

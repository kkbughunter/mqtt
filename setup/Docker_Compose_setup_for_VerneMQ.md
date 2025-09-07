Perfect 🚀 — here’s a simple **Docker Compose setup for VerneMQ** on Ubuntu 24 so you can test clustering and MQTT connections quickly.

---

### 1️⃣ Create a file `docker-compose.yml`

```yaml
version: "3.8"

services:
  vernemq:
    image: vernemq/vernemq:latest
    container_name: vernemq
    restart: always
    environment:
      - DOCKER_VERNEMQ_ALLOW_ANONYMOUS=on   # allow anonymous clients (for testing)
      - DOCKER_VERNEMQ_ACCEPT_EULA=yes
    ports:
      - "1883:1883"   # MQTT
      - "8080:8080"   # HTTP management API
```

---

### 2️⃣ Start VerneMQ

```bash
docker compose up -d
```

---

### 3️⃣ Verify it’s running

```bash
docker ps
```

You should see a `vernemq` container running, listening on **1883** and **8080**.

---

### 4️⃣ Test MQTT publish/subscribe

On your Ubuntu server, install an MQTT client (like `mosquitto-clients`):

```bash
sudo apt update && sudo apt install -y mosquitto-clients
```

* Subscribe:

```bash
mosquitto_sub -h localhost -t test/topic -v
```

* Publish:

```bash
mosquitto_pub -h localhost -t test/topic -m "Hello VerneMQ"
```

You should see the message come through ✅.

### Check logs to confirm startup:
```bash
sudo docker logs -f vernemq
```
---

### 5️⃣ (Optional) Multi-node clustering

If you want to scale later, just add another `vernemq` service in `docker-compose.yml` and configure environment variables like `DOCKER_VERNEMQ_DISCOVERY_NODE=vernemq@<node-ip>` to join them. (I can give you a 2-node setup example if you want.)

---

Nice 👍 running **EMQX in Docker** is clean and easy to maintain. Here’s the setup for Ubuntu 24:

---

## 🔹 Step 1: Stop Mosquitto container (if running)

If you had Mosquitto running in Docker:

```bash
sudo docker stop mosquitto
sudo docker rm mosquitto
```

---

## 🔹 Step 2: Run EMQX container

Run EMQX with all important ports exposed:

```bash
sudo docker run -d --name emqx \
  -p 1883:1883 \        # MQTT TCP
  -p 8883:8883 \        # MQTT over TLS
  -p 8083:8083 \        # MQTT over WebSocket
  -p 8084:8084 \        # MQTT over WebSocket + TLS
  -p 18083:18083 \      # Dashboard
  emqx/emqx:latest
```

---

## 🔹 Step 3: Verify container

Check if it’s running:

```bash
sudo docker ps
```

Logs:

```bash
sudo docker logs -f emqx
```

---

## 🔹 Step 4: Access Dashboard

On your browser:

```
http://<your-server-ip>:18083
```

Default login:

* **User:** `admin`
* **Pass:** `public`

---

## 🔹 Step 5: Test MQTT

Install `mosquitto-clients` if not already:

```bash
sudo apt install mosquitto-clients -y
```

**Publish:**

```bash
mosquitto_pub -h localhost -p 1883 -t test/topic -m "Hello EMQX"
```

**Subscribe:**

```bash
mosquitto_sub -h localhost -p 1883 -t test/topic
```

You should see the message appear 🎉

---

Great question 👍 — by default, if your server restarts, Docker containers **don’t auto-start** unless you tell them to.

For your **EMQX container**, you just need to enable a restart policy when you run it.

---

### 🔹 Option 1: Add restart policy when running

```bash
sudo docker run -d --name emqx \
  --restart=always \
  -p 1883:1883 \
  -p 8883:8883 \
  -p 8083:8083 \
  -p 8084:8084 \
  -p 18083:18083 \
  emqx/emqx:latest
```

👉 `--restart=always` means:

* If EMQX crashes → Docker restarts it.
* If the host reboots → Docker restarts it automatically.

---

### 🔹 Option 2: Update restart policy of existing container

If you already have EMQX running:

```bash
sudo docker update --restart=always emqx
```

---

### 🔹 Option 3: Use Docker Compose

If you define EMQX in a `docker-compose.yml`:

```yaml
version: "3.8"

services:
  emqx:
    image: emqx/emqx:latest
    container_name: emqx
    restart: always
    ports:
      - "1883:1883"
      - "8883:8883"
      - "8083:8083"
      - "8084:8084"
      - "18083:18083"
```

Then simply run:

```bash
docker compose up -d
```

Docker Compose will also ensure it restarts after reboot.

---

⚡ Recommendation: If you plan to add MongoDB, Spring Boot, Grafana etc., **Docker Compose** is the cleanest way to manage them as a stack.

👉 Do you want me to write a **full docker-compose.yml** for EMQX + MongoDB (and maybe future Spring Boot app)?

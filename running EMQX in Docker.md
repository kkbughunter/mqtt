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

👉 Do you want me to also add **Docker Compose setup** for EMQX + MongoDB together (so you can run the whole stack with one command)?
